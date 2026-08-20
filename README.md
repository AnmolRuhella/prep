# SDE 2 Fullstack Interview Prep

Daily tracker for a 10-week plan. Target role: **SDE 2 Fullstack** (frontend, backend, DevOps, Redis/Kafka/ClickHouse, system design, DSA, behavioral).

**Start date:** Monday 24 Aug 2026  
**End date:** Sunday 1 Nov 2026  
**Cadence:** 3.5h weekdays · 6h weekends

## How to use this repo every day

1. Open [PROGRESS.md](PROGRESS.md) and find the current week.
2. Open that week file under [`weeks/`](weeks/).
3. Tick today's boxes as you finish them.
4. Write 2–4 lines in that day's **Log**.
5. When a must-do is truly done, tick it in [`tracks/`](tracks/).

GitHub renders `- [ ]` as checkboxes. Commit at the end of the day if you want a streak on `main`.

## Start here today

| If today is | Open |
|---|---|
| Before 24 Aug 2026 | Optional warmup in [weeks/week-00.md](weeks/week-00.md) |
| 24 Aug – 30 Aug | [weeks/week-01.md](weeks/week-01.md) |
| 31 Aug – 6 Sep | [weeks/week-02.md](weeks/week-02.md) |
| 7 Sep – 13 Sep | [weeks/week-03.md](weeks/week-03.md) |
| 14 Sep – 20 Sep | [weeks/week-04.md](weeks/week-04.md) |
| 21 Sep – 27 Sep | [weeks/week-05.md](weeks/week-05.md) |
| 28 Sep – 4 Oct | [weeks/week-06.md](weeks/week-06.md) — Redis, Kafka, ClickHouse |
| 5 Oct – 11 Oct | [weeks/week-07.md](weeks/week-07.md) |
| 12 Oct – 18 Oct | [weeks/week-08.md](weeks/week-08.md) |
| 19 Oct – 25 Oct | [weeks/week-09.md](weeks/week-09.md) |
| 26 Oct – 1 Nov | [weeks/week-10.md](weeks/week-10.md) |

Started late? Ignore calendar dates and treat **Week 1, Day 1** as whenever you begin. Keep the sequence.

## Daily operating system

**Weekday (3.5h)**

| Block | Time | Rule |
|---|---|---|
| DSA | 90 min | 1 timed medium, then review. Same language every day. |
| Track of the week | 90 min | Build or design. Do not only read. |
| Notes | 30 min | Write the *why*, not the API. |

**Weekend (6h)**

| Block | Time | Rule |
|---|---|---|
| Mock | 2h | 45 min problem + 15 min review, twice |
| System design | 2h | One HLD or one LLD, timed |
| Project | 2h | Ship a thin vertical slice |

## What SDE 2 tests

SDE 1 is “can you implement.” SDE 2 is “can you design, ship, and operate.” Interviewers look for tradeoffs, production instincts, and owning a feature across UI, API, data, and deploy.

Typical loop: OA/DSA → frontend machine → backend API/SQL → HLD → LLD/fullstack → hiring manager.

## Folder map

```
PROGRESS.md          overall checkboxes (weeks + must-dos)
weeks/               one file per week, day-by-day tasks
tracks/              evergreen curriculum (incl. Redis / Kafka / ClickHouse)
notes/               your short writeups (create as you go)
resources.md         books, sites, problem lists
```

## Non-negotiable

Every week you must produce an **artifact**: a component, an API, a design writeup, or a mock recap. Reading without shipping will not move you to SDE 2.
