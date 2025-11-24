# DB Design — high level (Sprint 1)

## Principles
- One primary Postgres instance per command-side service (isolated schema + backups).
- Read-model uses separate Postgres optimized for queries.
- Outbox table in each command DB to guarantee atomic write + publish.
- Use UUID primary keys for entities (traceability).
- Use Liquibase for migrations.

## Per-service DB (high-level)
- auth-db
    - users (id UUID PK, email, password_hash, enabled, created_at)
    - user_roles (user_id FK, role)
    - outbox_event (event_id, event_name, payload, created_at, published, version)

- driver-db
    - drivers (id, name, license, status, created_at)
    - driver_locations (append-only stream: driver_id, latitude, longitude, recorded_at)
    - outbox_event

- rider-db
    - riders (id, email, default_payment_token, created_at)
    - outbox_event

- payment-db
    - ledger_entries (id, amount, currency, status, related_event_id, created_at)
    - idempotency_keys (event_id, processed_at)
    - outbox_event

- read-model-db
    - trips (id, rider_id, driver_id, status, start_ts, end_ts, fare)
    - indexes optimized for queries (rider_id, driver_id, status)
