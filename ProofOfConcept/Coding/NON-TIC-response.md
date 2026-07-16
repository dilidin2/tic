# Sistema Prenotazione Tavoli — Design Document

## 1. Vincoli Richiesti

| # | Vincolo | Implicazione tecnica |
|---|---------|---------------------|
| A | Due sale con capienza diversa | Entità `Room` + vincolo su `Table.room_id` |
| B | Tavoli unibili per gruppi grandi | Grafico adiacenza (`merge_groups`) + stato composito |
| C | Cancellazione gratuita ≤ 2h prima | Policy temporale calcolata a runtime, non solo schema |
| D | Nessun double-booking simultaneo | Lock a livello DB (pessimistico o ottimistico) |

---

## 2. Schema Dati (PostgreSQL — consigliato per i lock row-level)

```sql
-- ============================================================
-- SALI DEL RISTORANTE
-- ============================================================
CREATE TABLE rooms (
    id          SERIAL PRIMARY KEY,
    name        TEXT NOT NULL UNIQUE,       -- 'Sala Principale', 'Terrazza'
    capacity    INT  NOT NULL CHECK (capacity > 0),
    is_outdoor  BOOLEAN DEFAULT FALSE       -- utile per policy meteo
);

-- ============================================================
-- TAVOLI
-- ============================================================
CREATE TABLE tables (
    id          SERIAL PRIMARY KEY,
    room_id     INT NOT NULL REFERENCES rooms(id),
    seat_count  INT NOT NULL CHECK (seat_count > 0),
    label       TEXT NOT NULL,              -- 'T3', 'A7' — etichetta visibile
    UNIQUE(room_id, label)
);

-- ============================================================
-- GRUPPI DI TAVOLI UNIFICABILI (merge_groups)
-- Due o più tavoli che FISIcamente possono essere uniti.
-- ============================================================
CREATE TABLE merge_groups (
    id          SERIAL PRIMARY KEY,
    name        TEXT NOT NULL UNIQUE,       -- 'angolo-sala-1', 'bar-terrazza'

    -- il totale sedie quando tutti i tavoli del gruppo sono uniti
    max_seats   INT NOT NULL CHECK (max_seats > 0)
);

CREATE TABLE merge_group_tables (
    merge_group_id  INT NOT NULL REFERENCES merge_groups(id),
    table_id        INT NOT NULL REFERENCES tables(id),
    PRIMARY KEY (merge_group_id, table_id)
);

-- ============================================================
-- PRENOTAZIONI
-- ============================================================
CREATE TABLE reservations (
    id              SERIAL PRIMARY KEY,
    customer_name   TEXT NOT NULL,
    customer_email  TEXT NOT NULL,
    customer_phone  TEXT,
    date            DATE NOT NULL,
    start_time      TIME NOT NULL,          -- inizio del turno (es. 20:00)
    end_time        TIME NOT NULL,          -- fine stimata (es. 23:00)
    guest_count     INT NOT NULL CHECK (guest_count > 0),
    status          TEXT NOT NULL DEFAULT 'confirmed'
                        CHECK (status IN ('confirmed','cancelled','no-show','completed')),
    cancelled_at    TIMESTAMPTZ,            -- quando è stata cancellata
    cancel_penalty  BOOLEAN DEFAULT FALSE,  -- true se cancellazione < 2h prima
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- MAPPING prenotazione → tavoli assegnati (1:N)
-- Una prenotazione può occupare più tavoli se uniti.
-- ============================================================
CREATE TABLE reservation_tables (
    reservation_id  INT NOT NULL REFERENCES reservations(id) ON DELETE CASCADE,
    table_id        INT NOT NULL REFERENCES tables(id),
    PRIMARY KEY (reservation_id, table_id)
);

-- ============================================================
-- INDICI CRITICI
-- ============================================================
CREATE INDEX idx_reservations_date_status
    ON reservations(date, status)
    WHERE status = 'confirmed';

-- Questo indice è la chiave anti double-booking:
-- un tavolo non può avere due prenotazioni confirmate con overlap temporale
CREATE UNIQUE INDEX uk_table_no_double_booking
    ON reservation_tables (table_id)
    -- Si usa una partial expression + trigger per il controllo overlap.
    -- Vedi sezione 4.
```

> **Nota**: il vincolo "no double-booking" NON si può esprimere con un semplice `UNIQUE` perché dipende dall'overlap temporale, non solo dal `table_id`. Si risolve con una combinazione di **lock pessimistico** (sezione 4) e un **trigger esclusioni** (opzionale, vedi sezione 6).

---

## 3. Diagramma Relazionale (testuale)

```
rooms 1──N tables
              │
              ├──N merge_group_tables N──1 merge_groups
              │
              └──N reservation_tables N──1 reservations
```

---

## 4. Logica Core: Creazione Prenotazione (Anti Double-Booking)

Il problema fondamentale: **due richieste simultanee per lo stesso tavolo**.

### Strategia: Lock pessimistico a livello di riga

```python
# Pseudo-Python / SQLAlchemy — transaction isolata con SERIALIZABLE o
# lock esplicito sulle righe coinvolte.

from datetime import date, time, timedelta
from contextlib import contextmanager

@contextmanager
def reservation_transaction(db):
    """Ogni prenotazione avviene in una transazione isolata."""
    with db.begin(isolation_level="SERIALIZABLE") as txn:
        try:
            yield txn
        except SerializationFailure:  # psycopg2/SQLAlchemy equivalent
            raise ConflictError("Tentativo di prenotazione simultaneo. Riprova.")


def create_reservation(db, req):
    """
    req = { date, start_time, end_time, guest_count, customer_* }

    Algoritmo:
      1. Trova i merge_groups che possono ospitare `guest_count`
         (somma seat_count dei tavoli nel gruppo >= guest_count).
      2. Per ogni candidato, SELECT ... FOR UPDATE le righe di
         reservation_tables che toccano quei tavoli nella stessa data.
      3. Verifica overlap temporale → se c'è conflitto, scarta il gruppo.
      4. Se nessun gruppo disponibile → errore.
      5. Altrimenti: INSERT reservation + reservation_tables → COMMIT.
    """

    with reservation_transaction(db) as txn:
        # --- Step 1: candidati merge_group (o tavoli singoli) ---
        candidate_groups = find_suitable_groups(db, req['guest_count'])

        for group in candidate_groups:
            tables_in_group = get_tables_in_group(db, group.id)
            table_ids = [t.id for t in tables_in_group]

            # --- Step 2: lock pessimistico sulle prenotazioni esistenti ---
            # Blocca TUTTE le righe di reservation_tables per questi tavoli
            # nella data richiesta. Questo forza la serializzazione.
            existing = txn.execute("""
                SELECT rt.reservation_id, r.start_time, r.end_time
                FROM reservation_tables rt
                JOIN reservations r ON r.id = rt.reservation_id
                WHERE rt.table_id = ANY(:table_ids)
                  AND r.date      = :res_date
                  AND r.status    = 'confirmed'
                FOR UPDATE OF rt
            """, {
                'table_ids': table_ids,
                'res_date': req['date']
            }).fetchall()

            # --- Step 3: verifica overlap temporale ---
            if not has_overlap(existing, req['start_time'], req['end_time']):
                # --- Step 4: assegna i tavoli ---
                reservation_id = insert_reservation(txn, req)
                for t in tables_in_group:
                    txn.execute("""
                        INSERT INTO reservation_tables (reservation_id, table_id)
                        VALUES (:rid, :tid)
                    """, {'rid': reservation_id, 'tid': t.id})

                return {"status": "confirmed", "id": reservation_id,
                        "tables": [t.label for t in tables_in_group]}

        raise UnavailableError("Nessun tavolo disponibile per la richiesta.")


def has_overlap(existing_bookings, new_start, new_end):
    """Due intervalli [s1,e1] e [s2,e2] si sovrappongono se s1 < e2 AND s2 < e1."""
    for booking in existing_bookings:
        if booking.start_time < new_end and new_start < booking.end_time:
            return True
    return False
```

### Perché funziona

| Scenario | Cosa succede |
|----------|-------------|
| Due richieste allo stesso tavolo, stesso istante | La prima ottiene `FOR UPDATE`, la seconda **attende** il lock. Alla seconda arriva il risultato della verifica overlap e viene rifiutata. |
| Richiesta per tavolo unito | Si bloccano TUTTI i tavoli del gruppo — nessun parziale double-booking. |
| Reparto diverso (sale diverse) | Nessun conflitto: i tavoli sono distinti. |

---

## 5. Logica Cancellazione con Penalità 2h

```python
from datetime import datetime, timedelta

def cancel_reservation(db, reservation_id):
    """
    Policy: cancellazione gratuita se >= 2 ore prima dell'inizio.
    Altrimenti: si segna cancel_penalty = TRUE (gestione commerciale a parte).
    """
    now = datetime.now(timezone.utc)

    reservation = db.execute("""
        SELECT id, date, start_time, status
        FROM reservations WHERE id = :rid FOR UPDATE
    """, {'rid': reservation_id}).fetchone()

    if reservation.status == 'cancelled':
        raise AlreadyCancelledError()

    # Costruisce il datetime assoluto dell'inizio della prenotazione
    booking_datetime = datetime.combine(
        reservation.date,
        reservation.start_time,
        tzinfo=timezone.utc   # adattare al fuso del ristorante
    )

    hours_until_booking = (booking_datetime - now).total_seconds() / 3600

    penalty_applies = hours_until_booking < 2

    db.execute("""
        UPDATE reservations
        SET status       = 'cancelled',
            cancelled_at = :now,
            cancel_penalty = :penalty
        WHERE id = :rid
    """, {
        'now': now,
        'penalty': penalty_applies,
        'rid': reservation_id
    })

    # Rilascia i tavoli: cancella le righe in reservation_tables
    db.execute("""
        DELETE FROM reservation_tables WHERE reservation_id = :rid
    """, {'rid': reservation_id})

    return {
        "status": "cancelled",
        "penalty_applied": penalty_applies,
        "hours_until_booking": round(hours_until_booking, 1)
    }
```

### Casi limite cancellazione

| Caso | Comportamento |
|------|--------------|
| Cancellazione 3h prima | ✅ Gratuita (`cancel_penalty = FALSE`) |
| Cancellazione 1h prima | ❌ Penalità (`cancel_penalty = TRUE`) |
| Cancellazione DOPO l'inizio | ❌ Penalità + possibile flag `no-show` se il cliente non arriva |
| Doppia cancellazione | Errore idempotente — già cancellata, nessun effetto |
| Cancellazione stessa sera, prenotazione di domani | ✅ Gratuita (calcolo basato su datetime assoluto) |

---

## 6. Unione Tavoli — Logica di Assegnazione

```python
def find_suitable_groups(db, guest_count):
    """
    Ritorna una lista ordinata di opzioni:
      1. Singoli tavoli con seat_count >= guest_count (preferibili)
      2. Merge groups la cui somma seat_count >= guest_count
    Ordinamento: minimo spreco di posti (best-fit).
    """

    # Opzione A: tavoli singoli sufficienti
    single_tables = db.execute("""
        SELECT t.id, t.seat_count, t.label, mg.id as merge_group_id
        FROM tables t
        LEFT JOIN merge_group_tables mg ON mg.table_id = t.id
        WHERE t.seat_count >= :gc
        ORDER BY t.seat_count ASC   -- best-fit: spreco minimo
    """, {'gc': guest_count}).fetchall()

    # Opzione B: gruppi unificabili
    merge_options = db.execute("""
        SELECT mg.id, mg.max_seats, SUM(t.seat_count) as total_seats
        FROM merge_groups mg
        JOIN merge_group_tables mgt ON mgt.merge_group_id = mg.id
        JOIN tables t ON t.id = mgt.table_id
        GROUP BY mg.id, mg.max_seats
        HAVING SUM(t.seat_count) >= :gc
        ORDER BY SUM(t.seat_count) ASC   -- best-fit
    """, {'gc': guest_count}).fetchall()

    # Combina e ordina per spreco minimo
    candidates = []
    for t in single_tables:
        candidates.append({
            'type': 'single',
            'id': t.id,
            'seats': t.seat_count,
            'waste': t.seat_count - guest_count
        })
    for m in merge_options:
        candidates.append({
            'type': 'merge_group',
            'id': m.id,
            'seats': m.total_seats,
            'waste': m.total_seats - guest_count
        })

    candidates.sort(key=lambda c: c['waste'])
    return candidates
```

### Casi limite unioni

| Scenario | Gestione |
|----------|----------|
| Gruppo da 9, tavolo singolo da 8 disponibile | Si preferisce il merge group da 10 (spreco 1) rispetto a nessun singolo. |
| Tavolo del merge_group già prenotato parzialmente | `FOR UPDATE` + overlap check blocca TUTTI i tavoli del gruppo — se uno è occupato, il gruppo intero è indisponibile. |
| Richiesta per 2 persone, solo tavolo da 8 + merge da 10 | Best-fit sceglie il singolo da 8 (spreco 6) prima del merge (spreco 8). |
| Tutti i tavoli di un merge_group sono occupati ma non contemporaneamente | Ognuno è bloccato separatamente nei rispettivi slot — nessun problema. |

---

## 7. Riepilogo Casi Limite e Mitigazioni

```
┌─────────────────────────────────────────────────────────────┐
│ CASO LIMITE                    │ SOLUZIONE                   │
├─────────────────────────────────────────────────────────────┤
│ Double-booking simultaneo      │ FOR UPDATE + SERIALIZABLE   │
│                                │ transazione                 │
├─────────────────────────────────────────────────────────────┤
| Overlap parziale (20-23 vs     │ Check intervallo:           │
│ 21-24)                         │ s1 < e2 AND s2 < e1        │
├─────────────────────────────────────────────────────────────┤
│ Cancellazione a 1h 59m         │ Penalità (threshold < 2h)   │
├─────────────────────────────────────────────────────────────┤
│ Cancellazione a 2h 00m 01s    │ Gratuita                    │
├─────────────────────────────────────────────────────────────┤
│ Merge group parzialmente        │ TUTTI i tavoli del gruppo   │
│ occupato                       │ bloccati atomicamente       │
├─────────────────────────────────────────────────────────────┤
│ Prenotazione stessa data,      │ OK — slot temporali         │
│ stesso tavolo, orario diverso  │ non overlap                │
├─────────────────────────────────────────────────────────────┤
│ No-show (cliente non arriva)  │ Status 'no-show' +          │
│                                │ eventuale blocco futuro     │
├─────────────────────────────────────────────────────────────┤
│ Modifica prenotazione esistente│ Cancellazione atomica +     │
│                                │ nuova creazione (transaz.)   │
├─────────────────────────────────────────────────────────────┤
│ Fuso orario                    │ Tutti i timestamp in UTC,   │
│                                │ conversione solo UI          │
└─────────────────────────────────────────────────────────────┘
```

---

## 8. API REST — Endpoints Chiave

```
POST   /api/reservations           → Crea prenotazione
GET    /api/reservations/{id}      → Dettaglio
PUT    /api/reservations/{id}      → Modifica (cancellazione atomica + nuova creazione)
DELETE /api/reservations/{id}      → Cancella (con check penalità 2h)

GET    /api/tables                 → Lista tavoli + stato in tempo reale
GET    /api/tables?date=...&time=... → Disponibilità per slot

POST   /api/merge-groups           → Definisci nuovi gruppi unificabili
```

---

## 9. Esempio Dati di Test

```sql
-- Sale
INSERT INTO rooms (id, name, capacity, is_outdoor) VALUES
    (1, 'Sala Principale', 40, FALSE),
    (2, 'Terrazza',        20, TRUE);

-- Tavoli Sala Principale
INSERT INTO tables (room_id, seat_count, label) VALUES
    (1, 2, 'A1'), (1, 2, 'A2'),   -- unificabili → 4 posti
    (1, 4, 'B1'), (1, 4, 'B2'),   -- unificabili → 8 posti
    (1, 6, 'C1');                  -- tavolo grande

-- Tavoli Terrazza
INSERT INTO tables (room_id, seat_count, label) VALUES
    (2, 2, 'T1'), (2, 2, 'T2'), (2, 4, 'T3');

-- Merge groups
INSERT INTO merge_groups (id, name, max_seats) VALUES
    (1, 'Coppia A1+A2', 4),
    (2, 'Famiglia B1+B2', 8);

INSERT INTO merge_group_tables (merge_group_id, table_id) VALUES
    (1, 1), (1, 2),   -- A1 + A2
    (2, 3), (2, 4);   -- B1 + B2
```

---

## 10. Considerazioni di Scalabilità

- Per un piccolo ristorante (< 20 tavoli) questo schema è **più che sufficiente**.
- Se si cresce: considerare **partitioning** di `reservations` per mese/anno.
- Il collo di bottiglia è il lock pessimistico: con < 50 prenotazioni/minuto non è un problema.
- Per alta concorrenza: valutare **optimistic locking** con retry (version column) + exponential backoff.
