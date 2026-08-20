# Week 5 — Backend APIs + authz

**Dates:** Mon 21 Sep – Sun 27 Sep 2026  
**Status:** [ ] not started · [ ] in progress · [ ] done  
**Exit bar:** Orders API with idempotency keys and cursor pagination. Draw authZ for 3 roles. Trees + graphs start are fluent.

Days completed: [ ] Mon [ ] Tue [ ] Wed [ ] Thu [ ] Fri [ ] Sat [ ] Sun

---

### Mon 21 Sep — Day 1
**Theme:** Tree review + REST

- [ ] **DSA 90m** — Mixed trees: LCA of Binary Tree, Path Sum II, or Vertical Order (pick 2 mediums).
- [ ] **Track 90m** — REST: resources, error contract, versioning. Sketch `/orders` (create, get, list).
- [ ] **Notes 30m** — Idempotency key on POST.

**Done?** [ ]  
**Log:**

---

### Tue 22 Sep — Day 2
**Theme:** Graphs start + pagination

- [ ] **DSA 90m** — Number of Islands, Clone Graph, Max Area of Island.
- [ ] **Track 90m** — Cursor vs offset pagination. Implement list orders with cursor. Why offset breaks at scale.
- [ ] **Notes 30m** — Next-cursor in the JSON.

**Done?** [ ]  
**Log:**

---

### Wed 23 Sep — Day 3
**Theme:** Graphs + authZ

- [ ] **DSA 90m** — Course Schedule, Course Schedule II, Pacific Atlantic Water Flow.
- [ ] **Track 90m** — RBAC: admin, seller, buyer. Middleware vs per-handler checks. 401 vs 403.
- [ ] **Notes 30m** — Draw the matrix: role × action × resource.

**Done?** [ ]  
**Log:**

---

### Thu 24 Sep — Day 4
**Theme:** Graph BFS + sessions

- [ ] **DSA 90m** — Rotting Oranges, Shortest Path in Binary Matrix, Walls and Gates (or 01 Matrix).
- [ ] **Track 90m** — Sessions vs JWT vs opaque tokens. Refresh rotation. CSRF if cookies.
- [ ] **Notes 30m** — “How do you auth a SPA + API?” spoken answer.

**Done?** [ ]  
**Log:**

---

### Fri 25 Sep — Day 5
**Theme:** Union-find intro + SQL in the API

- [ ] **DSA 90m** — Redundant Connection or Number of Connected Components, Graph Valid Tree.
- [ ] **Track 90m** — Orders table + unique idempotency constraint. Transactions around create. N+1 on list with items — fix it.
- [ ] **Notes 30m** — `EXPLAIN` on the list query.

**Done?** [ ]  
**Log:**

---

### Sat 26 Sep — Day 6 (weekend 6h)
- [ ] **Mock 2h** — Implement a slice of the API timed (create order + get) with tests.
- [ ] **Design 2h** — Checkout at a high level (inventory + payments). Don’t boil the ocean.
- [ ] **Project 2h** — Tests: duplicate POST does not double-charge. README for the API.

**Done?** [ ]  
**Log:**

---

### Sun 27 Sep — Day 7
- [ ] Graph mixed timed (2 problems)
- [ ] Teach idempotency + unique constraint
- [ ] STAR #5: you aligned frontend, backend, and product
- [ ] Tick Orders API on PROGRESS

**Week 5 recap**

| | |
|---|---|
| Hours this week | |
| DSA problems finished | |
| Still weak | |
| Artifact link | |

**Sunday log:**
