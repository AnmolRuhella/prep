# Progress

Tick a week when all 7 days are done. Tick a must-do only when you can teach it out loud.

**Started on:** _______________  
**Language for interviews:** TypeScript / Java / _____  
**Target companies:** _______________

## Weeks

- [ ] [Week 0](weeks/week-00.md) — optional warmup (before 24 Aug)
- [ ] [Week 1](weeks/week-01.md) — JS/TS + DSA hashing (24–30 Aug)
- [ ] [Week 2](weeks/week-02.md) — React core + SQL (31 Aug–6 Sep)
- [ ] [Week 3](weeks/week-03.md) — Frontend depth: Autocomplete (7–13 Sep)
- [ ] [Week 4](weeks/week-04.md) — Virtual list, data table, Next.js (14–20 Sep)
- [ ] [Week 5](weeks/week-05.md) — Backend APIs + authz (21–27 Sep)
- [ ] [Week 6](weeks/week-06.md) — Redis, Kafka, ClickHouse (28 Sep–4 Oct)
- [ ] [Week 7](weeks/week-07.md) — DevOps + production (5–11 Oct)
- [ ] [Week 8](weeks/week-08.md) — HLD (12–18 Oct)
- [ ] [Week 9](weeks/week-09.md) — LLD + fullstack design (19–25 Oct)
- [ ] [Week 10](weeks/week-10.md) — Mocks + weak spots (26 Oct–1 Nov)

## Artifacts shipped

- [ ] Typed fetch client + error model
- [ ] Auth screen + session cookie flow
- [ ] Autocomplete (debounce, a11y, cache)
- [ ] Virtual list
- [ ] Data table + sort/filter
- [ ] Orders API (idempotency + pagination)
- [ ] Job worker + Redis + retries/DLQ
- [ ] Kafka consumer (idempotent) + event pipeline writeup
- [ ] ClickHouse table design for analytics (even if local-only notes)
- [ ] Docker + CI + deploy + dashboard
- [ ] 8 timed HLD writeups
- [ ] Rate limiter + booking LLD coded
- [ ] 8 STAR stories
- [ ] 4 full mocks in week 10

## Track must-dos

Copy of the bar. Master lists live in [`tracks/`](tracks/).

### Frontend — [tracks/frontend.md](tracks/frontend.md)

- [ ] JS core: event loop, closures, this, prototypes, promises, memory
- [ ] TypeScript: generics, narrowing, utility types, API typing
- [ ] React internals: render, hooks, context, concurrent, Suspense
- [ ] Perf: memo, virtualization, splitting, CWV, waterfall, bundles
- [ ] Browser: CORS, cookies vs tokens, storage, CSP, rendering pipeline
- [ ] CSS: flex/grid, stacking, responsive, a11y, design tokens
- [ ] Next.js: SSR/SSG/RSC, routing, data fetching, auth cookies
- [ ] Testing: RTL, Jest, Playwright
- [ ] Frontend architecture: state, module boundaries, design system
- [ ] Machines: Autocomplete, Virtual list, Data table

### Backend — [tracks/backend.md](tracks/backend.md)

- [ ] API design: REST, versioning, idempotency, pagination, errors
- [ ] AuthN/Z: sessions, JWT, OAuth, RBAC, CSRF, refresh rotation
- [ ] SQL: indexes, EXPLAIN, transactions, isolation, N+1, migrations
- [ ] Caching: Redis, TTLs, stampede, write-through vs aside (see data-infra)
- [ ] Queues: Kafka (or jobs), at-least-once, retries, DLQ, idempotent consumers
- [ ] Concurrency: races, locks, optimistic updates, jobs
- [ ] Observability: logs, metrics, traces, SLIs/SLOs
- [ ] Testing: unit, integration, contract tests
- [ ] Security: OWASP, injection, secrets, rate limits
- [ ] Build: auth + orders API with cache, jobs, tests

### DevOps — [tracks/devops.md](tracks/devops.md)

- [ ] Docker: multi-stage builds, layers, healthchecks, compose
- [ ] CI/CD: lint/test/build, preview envs, gates, rollback
- [ ] K8s basics: pods, deployments, services, probes, HPA
- [ ] Cloud: VPC, ALB, S3, RDS, IAM, CDN (pick AWS or GCP)
- [ ] Releases: blue-green, canary, feature flags, circuit breakers
- [ ] Ops: dashboards, alerting, on-call, incident timeline
- [ ] IaC: Terraform basics, env parity, secrets
- [ ] Prod security: network, secrets, dependency scanning

### Redis / Kafka / ClickHouse — [tracks/data-infra.md](tracks/data-infra.md)

**Redis (must)**
- [ ] Cache-aside, TTL, eviction, stampede, invalidation
- [ ] Session, rate limiter, distributed lock, hot/big key
- [ ] RDB vs AOF; Redis is not the source of truth

**Kafka (must)**
- [ ] Topic, partition, offset, consumer group; order per partition
- [ ] At-least-once, commit offset, idempotent consumer, lag, DLQ
- [ ] Hot partition, fan-out via extra consumer groups

**ClickHouse (must)**
- [ ] OLAP vs OLTP, columnar, MergeTree, ORDER BY ≠ Postgres PK
- [ ] Partition by time, batch inserts, denormalize, Kafka duplicates
- [ ] Analytics copy — not checkout / point lookups

- [ ] Combined HLD: API → Postgres → Kafka → Redis + ClickHouse

### System design — [tracks/system-design.md](tracks/system-design.md)

- [ ] Estimations: QPS, storage, bandwidth, latency budget
- [ ] Foundations: CAP, replication, sharding, consistent hashing
- [ ] Caching, CDN, invalidation at scale
- [ ] Async: queues, fan-out, exactly-once illusions
- [ ] Search, feed, ranking pipelines
- [ ] HLD: URL shortener, chat, newsfeed, notifications, tickets
- [ ] HLD: e-commerce checkout + payments + inventory
- [ ] LLD: rate limiter, LRU, parking lot, splitwise, booking
- [ ] Frontend LLD: component tree, state, API contracts
- [ ] 8 timed mocks (45 min HLD + 45 min LLD)

### DSA — [tracks/dsa.md](tracks/dsa.md)

- [ ] Arrays, hashing, two pointers, sliding window — 40 problems
- [ ] Stack, heap, intervals, binary search — 25 problems
- [ ] Trees + BST — 25 problems
- [ ] Graphs: BFS/DFS, topo, shortest path, union-find — 25 problems
- [ ] DP: 1D, knapsack, LIS, grid, strings — 25 problems
- [ ] 12 mixed timed sets (90 min, 2 problems)
- [ ] One interview language only

### Behavioral — [tracks/behavioral.md](tracks/behavioral.md)

- [ ] 8 STAR stories written
- [ ] Scope / tradeoff story
- [ ] Production incident story
- [ ] Mentorship story
- [ ] Disagreement with a lead
- [ ] Tech debt story
- [ ] Frontend + backend + product alignment
- [ ] 3 hiring-manager mocks

## Weekly scoreboard

Fill this on Sunday. Hours are a target, not a guilt metric.

| Week | Hours | DSA problems | Artifact | Mock? | Notes |
|---|---|---|---|---|---|
| 0 |  |  |  |  |  |
| 1 |  |  |  |  |  |
| 2 |  |  |  |  |  |
| 3 |  |  |  |  |  |
| 4 |  |  |  |  |  |
| 5 |  |  |  |  |  |
| 6 |  |  |  |  |  |
| 7 |  |  |  |  |  |
| 8 |  |  |  |  |  |
| 9 |  |  |  |  |  |
| 10 |  |  |  |  |  |
