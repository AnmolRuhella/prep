# Backend

Tick when you can teach it and have used it in the orders API (or equivalent).

## Core

- [ ] API design: REST, versioning, idempotency, pagination, error contracts
- [ ] AuthN/Z: sessions, JWT, OAuth, RBAC, CSRF, refresh rotation
- [ ] SQL: indexes, `EXPLAIN ANALYZE`, transactions, isolation, N+1, migrations
- [ ] Caching: Redis — full list in [data-infra.md](data-infra.md)
- [ ] Queues: Kafka + jobs — full list in [data-infra.md](data-infra.md)
- [ ] Analytics store: ClickHouse vs Postgres — [data-infra.md](data-infra.md)
- [ ] Concurrency: races, locks, optimistic updates, background jobs
- [ ] Observability: logs, metrics, traces, SLIs/SLOs, error budgets
- [ ] Testing: unit, integration, contract tests, fixtures
- [ ] Security: OWASP, injection, secrets, rate limits, least privilege
- [ ] Build: auth service + orders API with cache, jobs, and tests

## Speak these out loud

- [ ] Checkout is double-charging → idempotency + unique constraints
- [ ] List endpoint is 2s → indexes, N+1, payload, cache
- [ ] Cache shows stale stock → TTL vs write path vs pub/sub (**Redis**)
- [ ] Worker processed twice → dedup key, at-least-once (**Kafka**)
- [ ] Dashboard over 30 days of events → **ClickHouse**, not Postgres/Redis
- [ ] How do you auth a SPA + API? → cookies vs bearer, CSRF, refresh

## Notes I wrote

- [ ] `notes/sql-indexes.md`
- [ ] `notes/cache-invalidation.md`
- [ ] `notes/auth-cookie-flow.md`
- [ ] `notes/redis.md`
- [ ] `notes/kafka.md`
- [ ] `notes/clickhouse.md`
