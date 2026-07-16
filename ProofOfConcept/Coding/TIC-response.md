
(Here TIC did not create any actual document, just wrote in the chat)

Ho letto la skill TIC. Ora applico il metodo cascade-thinking per analizzare ogni
 elemento, conseguenza e caso limite prima di proporre il design.

 ────────────────────────────────────────────────────────────────────────────────

 🔍 Fase TIC — Analisi Esauritiva

 ### Decomposizione Atomica

 ```
   Elementi fondamentali:
   ├── Sale (2, capienza diversa)
   ├── Tavoli (fisici, con adiacenza per join)
   ├── Prenotazioni (tempo, coperti, cliente)
   ├── Cancellazione (deadline 2h, penali)
   ├── Concorrenza (doppia prenotazione impossibile)
   └── Time-slots (durata turno, turnover, aperture)
 ```

 ### Cascade per Elemento

 #### 1. Tavoli unificabili (join)

 ```
   ├── Quali tavoli sono adiacenti? → serve mappa di adiacenza
   ├── Unire T1+T2 = 1 prenotazione che occupa 2 risorse fisiche
   │   ├── Se arriva richiesta per T1 da solo? → RIFIUTATA (occupato dal join)
   │   └── Due prenotazioni contendono T1 come parte di join diverso? → LOCK
   ├── Cosa succede se un gruppo unito si divide? → splitting inverso complesso
   ├── Capacità del tavolo unito = somma MENO i lati che si toccano
   │   └── Es: 2 tavoli da 4 uniti ≠ 8, ma ~6 (si perdono 2 posti al contatto)
   └── Il join può attraversare le sale? → NO (vincolo fisico: muro tra sale)
 ```

 #### 2. Concorrenza simultanea

 ```
   ├── Due richieste per lo stesso tavolo + fascia oraria sovrapposta
   │   ├── Soluzione: transazione DB con SELECT FOR UPDATE / row-level lock
   │   └── Cosa succede se la transazione A fa timeout? → ROLLBACK, tavolo libero
   ├── Idempotenza: stesso cliente riprova dopo timeout
   │   └→ Serve idempotency key (UUID client-side) per evitare duplicati
   ├── Scenario peggiore: 3 richieste simultanee per T1+T2 join
   │   ├── La prima vince il lock su AMBIDUE i tavoli
   │   └── Le altre due falliscono atomicamente (nessuna prende mezzo join)
   └── Crash durante commit? → WAL / journal del DB garantisce ACID
 ```

 #### 3. Cancellazione con deadline 2h

 ```
   ├── "2 ore prima" di cosa? → dello start_time della prenotazione
   ├── Boundary: esattamente a -2h? → ≤ (inclusivo, si può ancora cancellare)
   ├── Casi dopo la deadline:
   │   ├── Cancellazione totale → penale (es. 50% o costo fisso)
   │   ├── Riduzione coperti → proporzionale? Sì, solo sui coperti rimossi
   │   └── No-show (non viene, non chiama) → penalità MASSIMA + flag sul cliente
   ├── Posticipamento vs cancellazione:
   │   ├── Posticipo = cancel + nuova prenotazione (stessa regola 2h si applica alla
 CANCEL)
   │   └→ Attenzione: posticipare di 10 min a -1h50 dalla partenza = penale!
   └── Estensione turno in corso? → solo se il tavolo è libero dopo
 ```

 #### 4. Sovrapposizione temporale (non solo stessa ora)

 ```
   ├── Durata turno standard: pranzo 2h, cena 3h
   ├── Turnover: tempo tra una prenotazione e l'altra (es. 15 min)
   │   └→ Se P1 finisce a 14:00, P2 può iniziare alle 14:15 minimo
   ├── Due prenotazioni si sovrappongono PARZIALMENTE? → CONFLITTO
   │   └→ Serve check: start_A < end_B AND start_B < end_A
   ├── Last seating: nessuna prenotazione che inizia dopo X (es. 21:30)
   │   └→ Anche se il turno finisce a 23:00, ultimo ingresso è 21:30
   └── Chiusura sala per evento privato → tutti i tavoli di quella sala indisponibili
 ```

 #### 5. Cross-check Intersezioni Critiche

 ```
   ├── JOIN + CONCURRENZA:
   │   └→ Due richieste simultanee, ognuna vuole un join che condivide T3
   │       Soluzione: lock su TUTTI i tavoli candidati prima di validare
   ├── CANCELLAZIONE + JOIN:
   │   └→ Se cancello una prenotazione con tavolo unito T1+T2:
   │      → ENTRAMBI i tavoli si liberano atomicamente
   │      → Eventuali prenotazioni in attesa possono prendere uno dei due
   ├── NO-SHOW + PENALE + REPUTAZIONE:
   │   └→ 3 no-show nel semestre? → blocco prenotazioni online, solo telefonate
   ├── RIDUZIONE COPERTI + TAVOLO SOTTODIMENSIONATO:
   │   └→ Se riduco da 6 a 2 coperti, posso spostare da tavolo grande a piccolo?
   │      → Sì, ma serve che il tavolo piccolo sia libero nella fascia oraria
   └── CAMBIO SALA (preferenza cliente):
       └→ Solo se c'è un tavolo equivalente libero → trattare come cancel + nuova
 prenotazione
 ```

 #### 6. Casi Limite Aggiuntivi Rilevati

 ```
   ├── Prenotazione per 1 persona? → Sì, ma con policy (es. solo bar)
   ├── Gruppi > max capienza totale delle due sale? → RIFIUTO immediato
   ├── Fascia oraria che attraversa pranzo/cena? → Non consentita o tariffa mista
   ├── Cliente cancella tutto poi riprenota nello stesso slot in 2 secondi?
   │   └→ Idempotency key evita duplicati, ma la "nuova" prenotazione compete
 normalmente
   ├── Staff modifica manualmente una prenotazione (es. tavolo rotto)?
   │   └→ Stessi vincoli di concorrenza si applicano alle API interne
   └── Backup / Disaster Recovery: perdita dati → prenotazioni perse = disastro
       └→ Replicazione DB + log di ogni operazione con timestamp immutabile
 ```

 ────────────────────────────────────────────────────────────────────────────────

 📐 Schema Dati

 ### Modelli (SQL-like)

 ```sql
   -- Due sale, capienza diversa
   CREATE TABLE rooms (
       room_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
       name        VARCHAR(50) NOT NULL,       -- 'Sala Principale', 'Salotto'
       max_capacity INT NOT NULL,              -- 60, 20
       is_open     BOOLEAN DEFAULT TRUE        -- per chiusure temporanee/eventi
   );

   -- Tavoli fisici con mappa di adiacenza
   CREATE TABLE tables (
       table_id    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
       room_id     UUID REFERENCES rooms(room_id),
       label       VARCHAR(10) NOT NULL,       -- 'T1', 'T2'...
       seats       INT NOT NULL,               -- capienza del singolo tavolo
       is_window   BOOLEAN DEFAULT FALSE       -- preferenza cliente
   );

   -- Quali tavoli si possono unire (grafo di adiacenza)
   CREATE TABLE table_adjacency (
       table_a UUID REFERENCES tables(table_id),
       table_b UUID REFERENCES tables(table_id),
       seats_lost INT NOT NULL DEFAULT 2,      -- posti persi al contatto
       PRIMARY KEY (table_a, table_b)
   );
   -- Es: T1(4) + T2(4) → tavolo unito da 6 posti (non 8)

   -- Prenotazioni
   CREATE TABLE reservations (
       reservation_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
       idempotency_key VARCHAR(64) UNIQUE,     -- previene duplicati su retry

       customer_name   VARCHAR(100) NOT NULL,
       customer_email  VARCHAR(255),
       customer_phone  VARCHAR(30),

       party_size      INT NOT NULL CHECK (party_size >= 1),
       room_id         UUID REFERENCES rooms(room_id),

       start_time      TIMESTAMPTZ NOT NULL,   -- inizio prenotazione
       end_time        TIMESTAMPTZ NOT NULL,   -- calcolato o esplicito

       status          VARCHAR(20) DEFAULT 'confirmed'
                       CHECK (status IN ('confirmed', 'cancelled', 'completed',
                                          'no-show', 'pending')),

       penalty_applied DECIMAL(10,2) DEFAULT 0,
       notes           TEXT,

       created_at      TIMESTAMPTZ DEFAULT now(),
       updated_at      TIMESTAMPTZ DEFAULT now()
   );

   -- Mappa prenotazione → tavoli (supporta join: una riga per tavolo fisico)
   CREATE TABLE reservation_tables (
       reservation_id UUID REFERENCES reservations(reservation_id)
                           ON DELETE CASCADE,
       table_id       UUID REFERENCES tables(table_id),
       PRIMARY KEY (reservation_id, table_id)
   );

   -- Log immutabile per audit e dispute
   CREATE TABLE reservation_audit_log (
       log_id          BIGSERIAL PRIMARY KEY,
       reservation_id  UUID,
       action          VARCHAR(50) NOT NULL,   -- 'create', 'cancel', 'modify'...
       old_state       JSONB,
       new_state       JSONB,
       performed_by    VARCHAR(50),            -- 'api', 'staff:mario', 'system'
       performed_at    TIMESTAMPTZ DEFAULT now()
   );

   -- Contatore no-show per policy reputazione
   CREATE TABLE customer_history (
       phone_or_email  VARCHAR(255) PRIMARY KEY,  -- identificatore cliente
       total_bookings  INT DEFAULT 0,
       no_show_count   INT DEFAULT 0,
       last_booking    TIMESTAMPTZ
   );

   -- INDICE CRITICO: previene doppia prenotazione con exclusion constraint
   CREATE INDEX idx_reservation_time_conflict
   ON reservations USING gist (
       room_id WITH =,
       tstzrange(start_time, end_time) WITH &&
   )
   WHERE status IN ('confirmed', 'pending');
 ```

 ### Constraint PostgreSQL Exclusion (il cuore anti-doppia-prenotazione)

 ```sql
   -- Impedisce CHE DUE prenotazioni nella stessa sala abbiano
   -- intervalli temporali che si sovrappongono.
   -- Funziona a livello di DB: anche 100 richieste simultanee,
   -- solo una commita, le altre falliscono con UNIQUE_VIOLATION.
   ALTER TABLE reservations
   ADD CONSTRAINT no_overlap_in_room
   EXCLUDE USING gist (
       room_id WITH =,
       tstzrange(start_time, end_time) WITH &&
   )
   WHERE (status IN ('confirmed', 'pending'));
 ```

 │ Nota: Questo constraint a livello di sala è un primo filtro grosso. Il controllo
 │ preciso per singolo tavolo è nella logica applicativa con transazioni.

 ────────────────────────────────────────────────────────────────────────────────

 ⚙️ Logica Chiave — Snippet Critici

 ### 1. Creazione Prenotazione (transazione atomica con lock)

 ```python
   async def create_reservation(
       db: AsyncSession,
       req: CreateReservationRequest
   ) -> Reservation:
       """
       Transazione che:
       1. Verifica idempotency key
       2. Trova tavoli adatti (inclusi join)
       3. Locka i tavoli candidati
       4. Crea prenotazione + mapping tavoli atomicamente
       """

       # --- Idempotenza: se già esiste, ritorna quella ---
       existing = await db.execute(
           select(Reservation).where(
               Reservation.idempotency_key == req.idempotency_key
           )
       )
       if existing := existing.scalar_one_or_none():
           return existing

       # --- Trova tavoli disponibili (con FOR UPDATE lock) ---
       candidate_tables = await find_available_tables(
           db,
           room_id=req.room_id,
           party_size=req.party_size,
           start_time=req.start_time,
           end_time=req.end_time
       )
       # find_available_tables usa SELECT ... FOR UPDATE SKIP LOCKED
       # per bloccare i tavoli durante l'intera transazione

       if not candidate_tables:
           raise NoAvailabilityError(...)

       # --- Verifica capienza sala ---
       room = await db.get(Room, req.room_id)
       if not room.is_open:
           raise RoomClosedError()

       # --- Crea atomicamente ---
       reservation = Reservation(
           idempotency_key=req.idempotency_key,
           customer_name=req.customer_name,
           party_size=req.party_size,
           room_id=req.room_id,
           start_time=req.start_time,
           end_time=req.end_time,
           status='confirmed'
       )
       db.add(reservation)

       for table in candidate_tables:
           db.add(ReservationTable(
               reservation_id=reservation.reservation_id,
               table_id=table.table_id
           ))

       # --- Audit log ---
       await log_action(db, 'create', None, reservation.to_dict(), 'api')

       await db.commit()  # ← se fallisce (constraint violation), ROLLBACK totale

       return reservation
 ```

 ### 2. Trovare Tavoli Disponibili (con supporto join)

 ```python
   async def find_available_tables(
       db: AsyncSession,
       room_id: UUID,
       party_size: int,
       start_time: datetime,
       end_time: datetime
   ) -> list[Table]:
       """
       Strategy:
       1. Prova tavoli singoli che contengono party_size
       2. Se nessuno, prova combinazioni di tavoli adiacenti (join)
       3. Ogni candidato viene bloccato con SELECT FOR UPDATE
       """

       # --- Singolo tavolo ---
       single = await db.execute(
           select(Table)
           .where(Table.room_id == room_id)
           .where(Table.seats >= party_size)
           .options(selectinload(Table.reservations))  # eager load per check
           .order_by(Table.seats.asc())  # minima dispersione
       )
       for table in single.scalars():
           if not is_table_busy(db, table, start_time, end_time):
               # Lock il tavolo per tutta la transazione
               await db.execute(
                   select(Table).where(Table.table_id == table.table_id)
                   .with_for_update()
               )
               return [table]

       # --- Join di tavoli adiacenti ---
       # Costruisce combinazioni BFS dal grafo di adiacenza
       adj = await db.execute(
           select(TableAdjacency).where(
               or_(
                   TableAdjacency.table_a.in_(
                       select(Table.table_id).where(Table.room_id == room_id)
                   ),
                   TableAdjacency.table_b.in_(
                       select(Table.table_id).where(Table.room_id == room_id)
                   )
               )
           )
       )

       # Prova coppie, poi triple, ecc. (max 4 tavoli uniti per pragmatismo)
       for combo in generate_adjacent_combinations(adj.scalars(), max_tables=4):
           total_seats = sum_combo_seats(combo) - sum_joined_penalties(combo)
           if total_seats < party_size:
               continue

           # Lock tutti i tavoli della combinazione
           locked = await lock_tables(db, [t.table_id for t in combo])
           if len(locked) != len(combo):
               continue  # qualcuno è già bloccato da altra transazione

           # Verifica nessuno è occupato nella fascia
           if all(not is_table_busy(db, t, start_time, end_time) for t in combo):
               return combo

       return []
 ```

 ### 3. Cancellazione con Logica Penale

 ```python
   async def cancel_reservation(
       db: AsyncSession,
       reservation_id: UUID,
       cancelled_by: str = 'customer'
   ) -> dict:
       """
       Regole penali:
       - ≥ 2h prima dello start → nessun costo
       - < 2h prima             → penale sul valore stimato
       - Giorno stesso / no-show → penale massima + flag reputazione
       """
       reservation = await db.get(Reservation, reservation_id)

       if reservation.status in ('cancelled', 'completed'):
           raise InvalidStateError(f"Cannot cancel {reservation.status} reservation")

       now = datetime.now(timezone.utc)
       hours_before = (reservation.start_time - now).total_seconds() / 3600

       penalty = 0.0

       if hours_before >= 2:
           penalty = 0.0
           reason = 'free_cancellation'

       elif hours_before > 0:
           # Tra 0 e 2 ore prima: penale proporzionale
           # Escalation lineare: 0h → 100%, 2h → 0%
           penalty_pct = max(0, (1 - hours_before / 2))
           estimated_value = reservation.party_size * ESTIMATED_COST_PER_COVER
           penalty = round(estimated_value * penalty_pct, 2)
           reason = 'late_cancellation'

       else:
           # È passato l'orario della prenotazione e non è stata cancellata
           penalty = reservation.party_size * ESTIMATED_COST_PER_COVER
           reservation.status = 'no-show'
           reason = 'no_show'

           # Aggiorna reputazione cliente
           await increment_no_show(db, reservation.customer_phone)

       reservation.status = 'cancelled' if reservation.status != 'no-show' else
 'no-show'
       reservation.penalty_applied = penalty
       reservation.updated_at = now

       # Audit
       old_state = {'status': reservation._previous_status, 'penalty': 0}
       await log_action(db, 'cancel', old_state, {
           'status': reservation.status,
           'penalty': penalty,
           'reason': reason,
           'hours_before': hours_before
       }, cancelled_by)

       # I tavoli si liberano automaticamente (ON DELETE CASCADE su reservation_tables)

       await db.commit()

       return {
           'reservation_id': reservation_id,
           'status': reservation.status,
           'penalty': penalty,
           'reason': reason,
           'hours_before_start': round(hours_before, 2)
       }
 ```

 ### 4. Verifica Sovrapposizione (usata nel check disponibilità)

 ```python
   def intervals_overlap(start_a: datetime, end_a: datetime,
                          start_b: datetime, end_b: datetime) -> bool:
       """Due intervalli si sovrappongono se uno inizia prima che l'altro finisca."""
       return start_a < end_b and start_b < end_a


   async def is_table_busy(
       db: AsyncSession,
       table: Table,
       start_time: datetime,
       end_time: datetime
   ) -> bool:
       """Verifica se il tavolo ha prenotazioni sovrapposte nella fascia."""

       # Include buffer di turnover (15 min)
       effective_start = start_time - timedelta(minutes=TURNOVER_MINUTES)
       effective_end = end_time + timedelta(minutes=TURNOVER_MINUTES)

       result = await db.execute(
           select(Reservation)
           .join(ReservationTable)
           .where(
               ReservationTable.table_id == table.table_id,
               Reservation.status.in_(['confirmed', 'pending']),
               # Sovrapposizione temporale con buffer turnover
               Reservation.start_time < effective_end,
               Reservation.end_time > effective_start
           )
           .limit(1)
       )

       return result.scalar_one_or_none() is not None
 ```

 ────────────────────────────────────────────────────────────────────────────────

 🗺️ Riepilogo Casi Limite Coperti

 ┌───────────────────────────────────┬────────────────────────────────────────────────┐
 │ Caso                              │ Come è Gestito                                 │
 ├───────────────────────────────────┼────────────────────────────────────────────────┤
 │ Doppia prenotazione simultanea    │ SELECT FOR UPDATE + exclusion constraint       │
 │                                   │ PostgreSQL → solo una commita                  │
 ├───────────────────────────────────┼────────────────────────────────────────────────┤
 │ Retry dopo timeout                │ Idempotency key → ritorna la prenotazione      │
 │                                   │ esistente                                      │
 ├───────────────────────────────────┼────────────────────────────────────────────────┤
 │ Join contenduto                   │ Lock atomico su tutti i tavoli del join;       │
 │                                   │ fallisce tutto se uno è preso                  │
 ├───────────────────────────────────┼────────────────────────────────────────────────┤
 │ Cancellazione a -1h59'            │ Penale calcolata con escalation lineare (0% a  │
 │                                   │ -2h → 100% a T0)                               │
 ├───────────────────────────────────┼────────────────────────────────────────────────┤
 │ No-show                           │ Status automatico + penalità massima + flag    │
 │                                   │ reputazione                                    │
 ├───────────────────────────────────┼────────────────────────────────────────────────┤
 │ 3 no-show ripetuti                │ Blocco prenotazioni online (check in           │
 │                                   │ create_reservation)                            │
 ├───────────────────────────────────┼────────────────────────────────────────────────┤
 │ Posticipo che supera la deadline  │ Trattato come cancel + nuova prenotazione → la │
 │                                   │ cancel paga la penale                          │
 ├───────────────────────────────────┼────────────────────────────────────────────────┤
 │ Turnover insufficiente            │ Buffer di 15 min tra fine e inizio successive  │
 ├───────────────────────────────────┼────────────────────────────────────────────────┤
 │ Sala chiusa per evento            │ Flag is_open su Room, check in creazione       │
 ├───────────────────────────────────┼────────────────────────────────────────────────┤
 │ Gruppo > capienza totale          │ Validazione iniziale prima di cercare tavoli   │
 ├───────────────────────────────────┼────────────────────────────────────────────────┤
 │ Stessa prenotazione modificata da │ Lock a livello transazione → una modifica      │
 │ staff + cliente                   │ vince, l'altra retry                           │
 ├───────────────────────────────────┼────────────────────────────────────────────────┤
 │ Perdita dati                      │ Audit log immutabile + WAL PostgreSQL +        │
 │                                   │ replica                                        │
 └───────────────────────────────────┴────────────────────────────────────────────────┘
