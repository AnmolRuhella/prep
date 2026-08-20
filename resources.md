# Resources

Use one primary per track. Extra tabs are procrastination.

| Track | Primary | Practice |
|---|---|---|
| DSA | [NeetCode 150](https://neetcode.io/practice) or Blind 75 + 50 | Timed LeetCode in your interview language |
| Frontend | [React docs](https://react.dev) + [web.dev CWV](https://web.dev/explore/learn-core-web-vitals) | Build the machines in week files; [GreatFrontEnd](https://www.greatfrontend.com) |
| Backend | Designing Data-Intensive Applications (selected chapters) | Your own API + `EXPLAIN ANALYZE` |
| Redis | [Redis docs: data types + caching](https://redis.io/docs/latest/develop/data-types/) | Cache-aside on your orders API |
| Kafka | Official Kafka intro + consumer groups | Draw partitions; one idempotent consumer |
| ClickHouse | [ClickHouse intro / MergeTree](https://clickhouse.com/docs/en/engines/table-engines/mergetree-family/mergetree) | Design one events table; skip cluster ops |
| DevOps | Docker + Kubernetes official docs, one cloud path | Ship the same app to a VM or K8s |
| HLD | Alex Xu vol. 1 + [Hello Interview](https://www.hellointerview.com) | 8 timed designs with a peer |
| LLD | A patterns book or Grokking LLD | Code the design in 45 min |
| Behavioral | Your tickets and postmortems | STAR out loud, 2 min each |

## DSA pattern map (by week)

| Pattern | Examples | Week |
|---|---|---|
| Hash + array | Two Sum, subarray sum, anagrams | 1 |
| Window / pointers | Longest substring, container water | 1–2 |
| Stack / heap | Daily temperatures, k frequent, merge k | 2–3 |
| Binary search | Search range, min in rotated, kth | 3 |
| Trees | LCA, serialize, views, BST | 4–5 |
| Graphs | Islands, course schedule, Dijkstra | 5–6 |
| DP | House robber, LIS, edit distance, knapsack | 7–8 |
| Mixed timed | Company-tag mediums | 9–10 |

## HLD 45-minute structure

| Minute | Move |
|---|---|
| 0–5 | Clarify functional + non-functional; pick 2–3 core flows |
| 5–10 | Back-of-envelope: QPS, storage, payload, SLA |
| 10–20 | High-level boxes: client, API, data, async |
| 20–35 | Deep dive the hard part (hot key, fan-out, consistency) |
| 35–42 | Failure modes, scale path, security |
| 42–45 | Summarize tradeoffs you chose |

## Interview language

Stay in **one** language for DSA and production talk. For fullstack that is usually TypeScript or Java.
