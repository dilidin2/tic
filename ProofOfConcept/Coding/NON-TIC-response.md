# 💻 Coding — Non-TIC Output (Control)

## Sistema Prenotazione Tavoli — Design Document

### 1. Required Constraints

| # | Constraint | Technical implication |
|---|---------|---------------------|
| A | Two rooms with different capacity | `Room` entity + constraint on `Table.room_id` |
| B | Joinable tables for large groups | Adjacency graph (`merge_groups`) + composite state |
| C | Free cancellation ≤ 2h before | Temporal policy calculated at runtime, not just schema |
| D | No simultaneous double-booking | DB-level lock (pessimistic or optimistic) |

---

### 2. Data Schema (PostgreSQL — recommended for row-level locks)

```sql
-- ============================================================
-- RESTAURANT ROOMS
-- ============================================================
CREATE TABLE rooms (
    id          SERIAL PRIMARY KEY,
    name        TEXT NOT NULL UNIQUE,       -- 'Sala Principale', 'Terrazza'
    capacity    INT  NOT NULL CHECK (capacity > 0),
    is_outdoor  BOOLEAN DEFAULT FALSE       -- useful for weather policy
);

-- ============================================================
-- TABLES
-- ============================================================
CREATE TABLE tables (
    id          SERIAL PRIMARY KEY,
    room_id     INT NOT NULL REFERENCES rooms(id),
    seat_count  INT NOT NULL CHECK (seat_count > 0),
    label       TEXT NOT NULL,              -- 'T3', 'A7' — visible label
    UNIQUE(room_id, label)
);

-- ============================================================
-- JOINABLE TABLE GROUPS (merge_groups)
-- Two or more tables that PHYSICALLY can be joined.
-- ============================================================
CREATE TABLE merge_groups (
    id          SERIAL PRIMARY KEY,
    name        TEXT NOT NULL UNIQUE,       -- 'angolo-sala-1', 'bar-terrazza'

    -- total seats when all tables in group are joined
    max_seats   INT NOT NULL CHECK (max_seats > 0)
);

CREATE TABLE merge_group_tables (
    merge_group_id  INT NOT NULL REFERENCES merge_groups(id),
    table_id        INT NOT NULL REFERENCES tables(id),
    PRIMARY KEY (merge_group_id, table_id)
);

-- ============================================================
-- RESERVATIONS
-- ============================================================
CREATE TABLE reservations (
    id              SERIAL PRIMARY KEY,
    customer_name   TEXT NOT NULL,
    customer_email  TEXT NOT NULL,
    customer_phone  TEXT,
    date            DATE NOT NULL,
    start_time      TIME NOT NULL,          -- turn start (e.g., 20:00)
    end_time        TIME NOT NULL,          -- estimated end (e.g., 23:00)
    guest_count     INT NOT NULL CHECK (guest_count > 0),
    status          TEXT NOT NULL DEFAULT 'confirmed'
                        CHECK (status IN ('confirmed','cancelled','no-show','completed')),
    cancelled_at    TIMESTAMPTZ,            -- when cancelled
    cancel_penalty  BOOLEAN DEFAULT FALSE,  -- true if cancellation < 2h before
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- RESERVATION → ASSIGNED TABLES MAPPING (1:N)
-- A reservation can occupy multiple tables if joined.
-- ============================================================
CREATE TABLE reservation_tables (
    reservation_id  INT NOT NULL REFERENCES reservations(id) ON DELETE CASCADE,
    table_id        INT NOT NULL REFERENCES tables(id),
    PRIMARY KEY (reservation_id, table_id)
);

-- ============================================================
-- CRITICAL INDICES
-- ============================================================
CREATE INDEX idx_reservations_date_status
    ON reservations(date, status)
    WHERE status = 'confirmed';

-- This index is the key anti double-booking:
-- a table cannot have two confirmed reservations with temporal overlap
CREATE UNIQUE INDEX uk_table_no_double_booking
    ON reservation_tables (table_id)
    -- Uses partial expression + trigger for overlap control.
    -- See section 4.
```

> **Note:** The "no double-booking" constraint CANNOT be expressed with a simple `UNIQUE` because it depends on temporal overlap, not just `table_id`. Solved with a combination of **pessimistic locking** (section 4) and an **exclusion trigger** (optional, see section 6).

---

### 3. Relational Diagram (textual)

```
rooms 1──N tables
              │
              ├──N merge_group_tables N──1 merge_groups
              │
              └──N reservation_tables N──1 reservations
```

---

### 4. Core Logic: Create Reservation (Anti Double-Booking)

The fundamental problem: **two simultaneous requests for the same table**.

#### Strategy: Pessimistic row-level locking

```python
# Pseudo-Python / SQLAlchemy — isolated transaction with SERIALIZABLE or
# explicit lock on involved rows.

from datetime import date, time, timedelta
from contextlib import contextmanager

@contextmanager
def reservation_transaction(db):
    """Each reservation happens in an isolated transaction."""
    with db.begin(isolation_level="SERIALIZABLE") as txn:
        try:
            yield txn
        except SerializationFailure:  # psycopg2/SQLAlchemy equivalent
            raise ConflictError("Simultaneous booking attempt. Retry.")


def create_reservation(db, req):
    """
    req = { date, start_time, end_time, guest_count, customer_* }

    Algorithm:
      1. Find merge_groups that can host `guest_count`
         (sum of seat_count in group >= guest_count).
      2. For each candidate, SELECT ... FOR UPDATE rows in
         reservation_tables touching those tables on same date.
      3. Verify temporal overlap → if conflict, discard group.
      4. If no group available → error.
      5. Otherwise: INSERT reservation + reservation_tables → COMMIT.
    """

    with reservation_transaction(db) as txn:
        # --- Step 1: candidate merge_groups (or single tables) ---
        candidate_groups = find_suitable_groups(db, req['guest_count'])

        for group in candidate_groups:
            tables_in_group = get_tables_in_group(db, group.id)
            table_ids = [t.id for t in tables_in_group]

            # --- Step 2: pessimistic lock on existing reservations ---
            # Locks ALL rows in reservation_tables for these tables
            # on the requested date. This forces serialization.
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

            # --- Step 3: verify temporal overlap ---
            if not has_overlap(existing, req['start_time'], req['end_time']):
                # --- Step 4: assign tables ---
                reservation_id = insert_reservation(txn, req)
                for t in tables_in_group:
                    txn.execute("""
                        INSERT INTO reservation_tables (reservation_id, table_id)
                        VALUES (:rid, :tid)
                    """, {'rid': reservation_id, 'tid': t.id})

                return {"status": "confirmed", "id": reservation_id,
                        "tables": [t.label for t in tables_in_group]}

        raise UnavailableError("No table available for the request.")


def has_overlap(existing_bookings, new_start, new_end):
    """Two intervals [s1,e1] and [s2,e2] overlap if s1 < e2 AND s2 < e1."""
    for booking in existing_bookings:
        if booking.start_time < new_end and new_start < booking.end_time:
            return True
    return False
```

#### Why it works

| Scenario | What happens |
|----------|-------------|
| Two requests same table, same instant | First gets `FOR UPDATE`, second **waits** for lock. Second arrives at overlap check and is rejected. |
| Request for joined table | ALL tables in group are locked — no partial double-booking. |
| Different department (different rooms) | No conflict: tables are distinct. |

---

### 5. Cancellation Logic with 2h Penalty

```python
from datetime import datetime, timedelta

def cancel_reservation(db, reservation_id):
    """
    Policy: free cancellation if >= 2 hours before start.
    Otherwise: set cancel_penalty = TRUE (commercial handling separate).
    """
    now = datetime.now(timezone.utc)

    reservation = db.execute("""
        SELECT id, date, start_time, status
        FROM reservations WHERE id = :rid FOR UPDATE
    """, {'rid': reservation_id}).fetchone()

    if reservation.status == 'cancelled':
        raise AlreadyCancelledError()

    # Builds absolute datetime of reservation start
    booking_datetime = datetime.combine(
        reservation.date,
        reservation.start_time,
        tzinfo=timezone.utc   # adapt to restaurant timezone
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

    # Release tables: delete rows in reservation_tables
    db.execute("""
        DELETE FROM reservation_tables WHERE reservation_id = :rid
    """, {'rid': reservation_id})

    return {
        "status": "cancelled",
        "penalty_applied": penalty_applies,
        "hours_until_booking": round(hours_until_booking, 1)
    }
```

#### Cancellation edge cases

| Case | Behavior |
|------|--------------|
| Cancellation 3h before | ✅ Free (`cancel_penalty = FALSE`) |
| Cancellation 1h before | ❌ Penalty (`cancel_penalty = TRUE`) |
| Cancellation AFTER start | ❌ Penalty + possible `no-show` flag if customer doesn't arrive |
| Double cancellation | Idempotent error — already cancelled, no effect |
| Same evening cancellation, tomorrow's reservation | ✅ Free (calculation based on absolute datetime) |

---

### 6. Table Joining — Assignment Logic

```python
def find_suitable_groups(db, guest_count):
    """
    Returns an ordered list of options:
      1. Single tables with seat_count >= guest_count (preferred)
      2. Merge groups whose sum seat_count >= guest_count
    Ordering: minimum seat waste (best-fit).
    """

    # Option A: sufficient single tables
    single_tables = db.execute("""
        SELECT t.id, t.seat_count, t.label, mg.id as merge_group_id
        FROM tables t
        LEFT JOIN merge_group_tables mg ON mg.table_id = t.id
        WHERE t.seat_count >= :gc
        ORDER BY t.seat_count ASC   -- best-fit: minimum waste
    """, {'gc': guest_count}).fetchall()

    # Option B: joinable groups
    merge_options = db.execute("""
        SELECT mg.id, mg.max_seats, SUM(t.seat_count) as total_seats
        FROM merge_groups mg
        JOIN merge_group_tables mgt ON mgt.merge_group_id = mg.id
        JOIN tables t ON t.id = mgt.table_id
        GROUP BY mg.id, mg.max_seats
        HAVING SUM(t.seat_count) >= :gc
        ORDER BY SUM(t.seat_count) ASC   -- best-fit
    """, {'gc': guest_count}).fetchall()

    # Combine and order by minimum waste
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

#### Join edge cases

| Scenario | Handling |
|----------|----------|
| Group of 9, single table of 8 available | Prefers merge group of 10 (waste 1) over no single. |
| Merge group table already partially booked | `FOR UPDATE` + overlap check locks ALL group tables — if one is occupied, entire group unavailable. |
| Request for 2 people, only table of 8 + merge of 10 | Best-fit chooses single of 8 (waste 6) before merge (waste 8). |
| All merge group tables occupied but not simultaneously | Each locked separately in respective slots — no problem. |

---

### 7. Edge Cases & Mitigations Summary

```
┌─────────────────────────────────────────────────────────────┐
│ CASE                           │ SOLUTION                    │
├─────────────────────────────────────────────────────────────┤
│ Simultaneous double-booking    │ FOR UPDATE + SERIALIZABLE   │
│                                │ transaction                 │
├─────────────────────────────────────────────────────────────┤
| Partial overlap (20-23 vs      │ Interval check:           │
│ 21-24)                         │ s1 < e2 AND s2 < e1       │
├─────────────────────────────────────────────────────────────┤
│ Cancellation at 1h 59m         │ Penalty (threshold < 2h)  │
├─────────────────────────────────────────────────────────────┤
│ Cancellation at 2h 00m 01s    │ Free                      │
├─────────────────────────────────────────────────────────────┤
│ Merge group partially          │ ALL group tables           │
│ occupied                       │ locked atomically          │
├─────────────────────────────────────────────────────────────┤
│ Same date, same table,         │ OK — time slots            │
│ different time                 │ don't overlap              │
├─────────────────────────────────────────────────────────────┤
│ No-show (customer doesn't     │ 'no-show' status +         │
│ arrive)                        │ possible future block      │
├─────────────────────────────────────────────────────────────┤
│ Modify existing reservation    │ Atomic cancellation +      │
│                                │ new creation (transaction)  │
├─────────────────────────────────────────────────────────────┤
│ Timezone                       │ All timestamps in UTC,     │
│                                │ conversion only in UI      │
└─────────────────────────────────────────────────────────────┘
```

---

### 8. REST API — Key Endpoints

```
POST   /api/reservations           → Create reservation
GET    /api/reservations/{id}      → Details
PUT    /api/reservations/{id}      → Modify (atomic cancellation + new creation)
DELETE /api/reservations/{id}      → Cancel (with 2h penalty check)

GET    /api/tables                 → Table list + real-time status
GET    /api/tables?date=...&time=... → Availability for slot

POST   /api/merge-groups           → Define new joinable groups
```

---

### 9. Test Data Example

```sql
-- Rooms
INSERT INTO rooms (id, name, capacity, is_outdoor) VALUES
    (1, 'Sala Principale', 40, FALSE),
    (2, 'Terrazza',        20, TRUE);

-- Sala Principale Tables
INSERT INTO tables (room_id, seat_count, label) VALUES
    (1, 2, 'A1'), (1, 2, 'A2'),   -- joinable → 4 seats
    (1, 4, 'B1'), (1, 4, 'B2'),   -- joinable → 8 seats
    (1, 6, 'C1');                  -- large table

-- Terrazza Tables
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

### 10. Scalability Considerations

- For a small restaurant (< 20 tables) this schema is **more than sufficient**.
- If scaling: consider **partitioning** `reservations` by month/year.
- Bottleneck is pessimistic locking: with < 50 bookings/minute it's not an issue.
- For high concurrency: evaluate **optimistic locking** with retry (version column) + exponential backoff.

---

## ⚠️ Non-TIC Observations

> The control output produces a solid, functional design that covers the **explicit requirements**. However, compared to the TIC version it notably misses:
>
> - **No idempotency keys** — no protection against client retries after timeout
> - **No turnover buffer** — back-to-back reservations with zero cleanup time
> - **No audit log** — no immutable operation history for disputes
> - **No reputation tracking** — no mechanism to handle repeat no-shows
> - **No last-seating constraint** — reservations can start arbitrarily late
> - **No room closure flag** — no `is_open` check for events/maintenance
> - **Penalty is binary** (yes/no) instead of proportional/linear escalation
> - **No disaster recovery consideration** — no WAL/replica mention
