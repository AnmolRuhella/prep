# Redis · Kafka · ClickHouse

SDE 2 bar: you can **pick the right tool**, name the failure mode, and sketch the pipeline. You do not need to be a DBA.

**When to use which**

| Need | Tool | Not this |
|---|---|---|
| Cache, session, lock, rate limit, hot key | **Redis** | Kafka (too heavy), ClickHouse (wrong workload) |
| Durable event log, replay, many independent consumers | **Kafka** | Redis lists (not a log), Postgres as a queue |
| Analytics, dashboards, time-series rollups, high-cardinality GROUP BY | **ClickHouse** | Postgres for huge scans, Redis for history |
| Row lookup, transactions, relations | **Postgres** | ClickHouse (poor at UPDATEs / point reads) |

Classic fullstack pipeline: **API writes Postgres → emit Kafka event → Redis for hot path → ClickHouse for analytics UI.**

Tick a box only when you can teach it in 3 minutes.

---

## Redis — must cover

These are the interview topics. Bold = say them out loud in a design round.

### Data model
- [ ] **Strings, hashes, lists, sets, sorted sets** — pick one type per use case
- [ ] Key design: `user:{id}:session`, TTL on every cache key
- [ ] **Big key / hot key** — why `KEYS *` and huge hashes hurt

### Caching (highest yield)
- [ ] **Cache-aside** (lazy) vs write-through vs write-behind
- [ ] **TTL + eviction** (LRU / LFU / volatile vs allkeys)
- [ ] **Stampede / thundering herd** when TTL expires — lock, jitter, stale-while-revalidate
- [ ] Invalidation: TTL vs delete-on-write vs version / pub-sub
- [ ] Cache what? (read-heavy, expensive, OK to be slightly stale)

### Other SDE 2 uses (not only cache)
- [ ] **Session store**
- [ ] **Rate limiter** — INCR + TTL, or sorted set sliding window
- [ ] **Distributed lock** — `SET key val NX EX`; why naive locks fail (crash, expiry)
- [ ] Pub/Sub vs **Streams** (pub/sub is fire-and-forget; streams can persist)
- [ ] Leaderboards / ranking with sorted sets

### Reliability (talk level, not ops-deep)
- [ ] Persistence: **RDB vs AOF** — lose some data vs slower writes
- [ ] Replication (replica lag) vs **Cluster** (hash slots, reshard)
- [ ] Pipelines vs MULTI/EXEC vs Lua (atomicity)
- [ ] What Redis is **bad** at: huge datasets as source of truth, complex queries, durability like Kafka

### Speak these
- [ ] Cache shows stale stock
- [ ] TTL expires and DB melts (stampede)
- [ ] Rate limit a user across 10 API nodes
- [ ] Why not use Redis as the order database?

**Write:** `notes/redis.md`

---

## Kafka — must cover

Bold = the design-round vocabulary.

### Mental model
- [ ] **Topic / partition / offset / consumer group**
- [ ] **Ordering is per partition only** — key choice (e.g. `userId`) decides order
- [ ] Log, not a queue: many consumer groups can **replay** the same data
- [ ] Retention (time/size) vs **compaction** (last value per key)

### Produce
- [ ] Acks (`0` / `1` / `all`), retries, **idempotent producer**
- [ ] What happens if the producer retries without idempotency (duplicates)
- [ ] Batching and linger (throughput vs latency)

### Consume
- [ ] Consumer group = competing consumers on partitions
- [ ] **Commit offset**: auto vs manual, before vs after processing
- [ ] **At-least-once** (default story) vs at-most-once vs exactly-once (hard)
- [ ] **Idempotent consumer** — unique key in DB; this is the SDE 2 answer
- [ ] **Lag** is the metric; stuck partition vs slow handler
- [ ] Poison message → skip / DLQ topic, don’t block the partition forever

### vs other queues
- [ ] Kafka vs Redis list/streams vs SQS vs RabbitMQ vs “table as queue”
- [ ] When Kafka is overkill (low volume, one consumer, you just need a job)

### Scale and failure
- [ ] **Hot partition** — bad key (all events `userId=0` or null)
- [ ] Fan-out: notifications, search indexer, analytics each in their own group
- [ ] Rebalance: consumer joins/leaves, stop-the-world pause
- [ ] Schema evolution at high level (JSON today; compatibility if you use Avro)

### Skip for now (unless they push)
Kafka Connect internals, ksqlDB, MirrorMaker, full EOS transactions, ISR math.

### Speak these
- [ ] Worker processed the same event twice
- [ ] How do you add a new consumer without breaking the old one?
- [ ] Notifications fan-out to email, push, and ClickHouse
- [ ] Why not Redis pub/sub for order events you must not lose?

**Write:** `notes/kafka.md`

---

## ClickHouse — must cover

Bold = why companies put it next to Postgres.

### Mental model
- [ ] **OLAP vs OLTP** — scans + aggregations vs row lookups + transactions
- [ ] **Columnar storage** — why `SUM` / `GROUP BY` on billions of rows is feasible
- [ ] Postgres stays source of truth; ClickHouse is the **analytics copy**
- [ ] Inserts are **batched**; tiny row-by-row inserts are a smell

### Table design
- [ ] **MergeTree** — the engine you actually name in interviews
- [ ] **ORDER BY / primary key ≠ Postgres PK** — it sorts data, it does not enforce uniqueness
- [ ] **PARTITION BY** (usually month or day) — drop old data, prune queries
- [ ] Denormalize; **JOINs are expensive** compared to Postgres
- [ ] Duplicates happen (Kafka at-least-once) → `ReplacingMergeTree` or `-If` states / `FINAL` (know the tradeoff)
- [ ] TTL on old partitions

### Queries you should be able to describe
- [ ] Time-series: events per minute, p95-ish rollups
- [ ] Dashboard: funnel, top-N, GROUP BY day
- [ ] Why `SELECT *` and `UPDATE`/`DELETE` of many rows are the wrong shape
- [ ] Materialized views for rollups (high level)

### Pipeline (this is the fullstack picture)
- [ ] **Kafka → ClickHouse** (consumer or Kafka table engine) for event analytics
- [ ] What you **do not** put in ClickHouse: checkout transactions, user passwords, row-level locks
- [ ] How the UI talks to it: read-only analytics API, not the same as the OLTP API

### Cluster talk (shallow)
- [ ] Replica for HA; shard + Distributed table for scale
- [ ] ClickHouse Keeper / ZooKeeper exists; you don’t implement it

### Skip for now
AggregatingMergeTree recipes, skip indexes deep dive, dictionaries, cluster ops.

### Speak these
- [ ] “We need a dashboard over 30 days of click events” → why not Postgres / Redis
- [ ] Kafka duplicates landed in ClickHouse — what now?
- [ ] Point-get user by id → why ClickHouse is the wrong store

**Write:** `notes/clickhouse.md`

---

## Combined designs (do these)

- [ ] **Hot path:** `GET /orders/:id` → Redis cache-aside → Postgres
- [ ] **Events:** order placed → Kafka topic `orders` keyed by `orderId`
- [ ] **Analytics:** Kafka consumer writes ClickHouse `order_events`; dashboard GROUP BY day
- [ ] Full HLD one-pager: `notes/hld-event-pipeline.md`

## Notes

- [ ] `notes/redis.md`
- [ ] `notes/kafka.md`
- [ ] `notes/clickhouse.md`
- [ ] `notes/hld-event-pipeline.md`
