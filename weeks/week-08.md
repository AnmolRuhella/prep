# Week 8 — High-level design

**Dates:** Mon 12 Oct – Sun 18 Oct 2026  
**Status:** [ ] not started · [ ] in progress · [ ] done  
**Exit bar:** One full 45-min HLD with numbers, deep dive, and tradeoffs. Estimations are automatic.

Days completed: [ ] Mon [ ] Tue [ ] Wed [ ] Thu [ ] Fri [ ] Sat [ ] Sun

Use the 45-minute structure in [resources.md](../resources.md). Write each design in `notes/hld-*.md`.

---

### Mon 12 Oct — Day 1
**Theme:** Estimations + URL shortener (redo, SDE 2 bar)

- [ ] **DSA 90m** — Mixed timed: 1 medium array/hash + 1 medium tree.
- [ ] **Track 90m** — QPS, storage, bandwidth drills. Redo URL shortener with numbers. 301 vs 302, uniqueness, cache.
- [ ] **Notes 30m** — Capacity cheat sheet (you will reuse all week).

**Done?** [ ]  
**Log:**

---

### Tue 13 Oct — Day 2
**Theme:** Chat

- [ ] **DSA 90m** — Mixed: 1 graph + 1 sliding window.
- [ ] **Track 90m** — Chat/WhatsApp: websocket vs long poll, fan-out, presence, ordering, media.
- [ ] **Notes 30m** — Online vs offline delivery.

**Done?** [ ]  
**Log:**

---

### Wed 14 Oct — Day 3
**Theme:** Newsfeed

- [ ] **DSA 90m** — Mixed: 1 heap + 1 binary search.
- [ ] **Track 90m** — Feed: push vs pull, fan-out-on-write, ranking, celebrities problem.
- [ ] **Notes 30m** — Why Twitter and Instagram choose differently.

**Done?** [ ]  
**Log:**

---

### Thu 15 Oct — Day 4
**Theme:** Notifications + rate limiter (HLD)

- [ ] **DSA 90m** — Mixed: 1 DP + 1 stack.
- [ ] **Track 90m** — Notifications: templates, preferences, retries, **Kafka fan-out** (email vs push = two consumer groups). Then rate limiter: token bucket vs sliding window, **Redis**.
- [ ] **Notes 30m** — Where the limiter lives (gateway vs service).

**Done?** [ ]  
**Log:**

---

### Fri 16 Oct — Day 5
**Theme:** Ticket booking

- [ ] **DSA 90m** — Mixed timed set (2 problems, 70+20).
- [ ] **Track 90m** — Tickets: inventory, locking, waitlist, payments. Overbooking vs underbooking.
- [ ] **Notes 30m** — Isolation level you pick and why.

**Done?** [ ]  
**Log:**

---

### Sat 17 Oct — Day 6 (weekend 6h)
- [ ] **Mock 2h** — Full HLD with a peer or recorded: pick feed **or** chat. Strict 45 min. Name **Redis** (hot) and **Kafka** (fan-out) on the diagram.
- [ ] **Design 2h** — Event analytics pipeline: API → Postgres → **Kafka** → **ClickHouse** dashboards + **Redis** cache. Or file store if this is already solid. `notes/hld-event-pipeline.md`.
- [ ] **Project 2h** — Clean up the week’s `notes/hld-*.md` so each is one page + one diagram in text.

**Done?** [ ]  
**Log:**

---

### Sun 18 Oct — Day 7
- [ ] Re-do the weakest HLD from memory in 30 min
- [ ] DSA light (2 mediums)
- [ ] STAR #8: mentoring or raising the bar
- [ ] Count HLD writeups on PROGRESS (aim 5+ this week)

**Week 8 recap**

| | |
|---|---|
| Hours this week | |
| HLD writeups | |
| Still weak | |
| Best design this week | |

**Sunday log:**
