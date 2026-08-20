# Week 6 — Redis, Kafka, ClickHouse

**Dates:** Mon 28 Sep – Sun 4 Oct 2026  
**Status:** [ ] not started · [ ] in progress · [ ] done  
**Exit bar:** Name when to use Redis vs Kafka vs ClickHouse vs Postgres. Cache stampede, Kafka at-least-once + idempotent consumer, ClickHouse as OLAP copy — all teachable.

**Topic list:** [tracks/data-infra.md](../tracks/data-infra.md)

Days completed: [ ] Mon [ ] Tue [ ] Wed [ ] Thu [ ] Fri [ ] Sat [ ] Sun

---

### Mon 28 Sep — Day 1
**Theme:** Redis as cache

- [ ] **DSA 90m** — Network Delay Time, Cheapest Flights Within K Stops (or Path with Minimum Effort).
- [ ] **Track 90m** — Redis data types + **cache-aside** on `GET /orders/:id`. TTL, key names. **Must cover:** cache-aside vs write-through, eviction, big/hot key.
- [ ] **Notes 30m** — Stampede: TTL expires, DB melts. Write the fix (lock / jitter / stale-while-revalidate) in `notes/redis.md`.

**Done?** [ ]  
**Log:**

---

### Tue 29 Sep — Day 2
**Theme:** Redis beyond cache

- [ ] **DSA 90m** — Word Ladder (or Alien Dictionary if you have premium), Reconstruct Itinerary *or* a second Dijkstra.
- [ ] **Track 90m** — **Must cover:** invalidation, session store, **rate limiter** (INCR+TTL), **distributed lock** (`SET NX EX` and why it lies), pub/sub vs Streams. RDB vs AOF in 10 lines.
- [ ] **Notes 30m** — “Why not Redis as the order database?” spoken answer.

**Done?** [ ]  
**Log:**

---

### Wed 30 Sep — Day 3
**Theme:** Kafka mental model

- [ ] **DSA 90m** — Climbing Stairs, House Robber, House Robber II.
- [ ] **Track 90m** — **Must cover:** topic, **partition**, offset, **consumer group**. Ordering is per partition. Key choice. Retention vs compaction. Kafka vs Redis list vs SQS vs “Postgres as queue”.
- [ ] **Notes 30m** — Draw one topic, 3 partitions, 2 consumer groups (email + analytics).

**Done?** [ ]  
**Log:**

---

### Thu 1 Oct — Day 4
**Theme:** Kafka produce / consume

- [ ] **DSA 90m** — Coin Change, Maximum Product Subarray, Word Break.
- [ ] **Track 90m** — **Must cover:** acks + idempotent producer, **commit offset** before vs after work, **at-least-once**, **idempotent consumer**, lag, poison / DLQ, **hot partition**, rebalance.
- [ ] **Notes 30m** — `notes/kafka.md`. Worker processed twice = dedup key, not “exactly-once Kafka magic”.

**Done?** [ ]  
**Log:**

---

### Fri 2 Oct — Day 5
**Theme:** ClickHouse

- [ ] **DSA 90m** — Longest Increasing Subsequence, Partition Equal Subset Sum, Decode Ways.
- [ ] **Track 90m** — **Must cover:** OLAP vs OLTP, **columnar** + **MergeTree**, ORDER BY is not a Postgres PK, **PARTITION BY** time, batch inserts, denormalize / expensive JOINs, duplicates from Kafka (`ReplacingMergeTree` at talk level). What never goes in ClickHouse (checkout, passwords).
- [ ] **Notes 30m** — `notes/clickhouse.md` + “30 days of click events — why not Postgres/Redis?”

**Done?** [ ]  
**Log:**

---

### Sat 3 Oct — Day 6 (weekend 6h)
**Theme:** Wire the three together

- [ ] **Mock 2h** — Speak: stale Redis stock, Kafka duplicate, ClickHouse for a dashboard. Then code or stub Redis cache + idempotent Kafka consumer.
- [ ] **Design 2h** — Event pipeline HLD: API → Postgres → **Kafka** → (Redis hot path, **ClickHouse** analytics). 45 min timed. `notes/hld-event-pipeline.md`.
- [ ] **Project 2h** — Compose: Redis + (optional Kafka). Orders: cache GET, publish `order_placed`. Document how a ClickHouse table would look even if you don’t run CH locally.

**Done?** [ ]  
**Log:**

---

### Sun 4 Oct — Day 7
- [ ] DP 1D review timed
- [ ] Teach out loud: Redis vs Kafka vs ClickHouse vs Postgres (one minute each)
- [ ] STAR #6: tech debt you paid without stalling delivery
- [ ] Tick Redis / Kafka / ClickHouse must-dos on [tracks/data-infra.md](../tracks/data-infra.md) and PROGRESS

**Week 6 recap**

| | |
|---|---|
| Hours this week | |
| DSA problems finished | |
| Still weak (which of the three?) | |
| Artifact / notes | |

**Sunday log:**
