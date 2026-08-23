# Rep Log

A daily tracker for sales hours, training, and the Big 3 — plus a dashboard for
streaks and consistency.

**Live:** https://cren99.github.io/rep-log/

## What it tracks

| Lane | How it scores |
|---|---|
| **Sales** | Hours against a daily target (default 4h), logged in 15-minute steps |
| **Workout** | Done / not done, with a note for what you did |
| **Big 3** | Three tasks you name each day; partial credit for 1 or 2 of 3 |
| **Everything else** | Any daily commitments you add yourself |

Each day gets a **day score** — every lane weighs the same, and the Big 3 gives
fractional credit. Clear **80%** and the day counts toward your streak.

**Rest days** pause the streak instead of breaking it, so a deliberate day off
doesn't wipe out weeks of work. They're excluded from the hit-rate stats too.

## Dashboard

Current streak, sales hours vs. the Mon–Fri target, workouts and Big 3 tasks
closed over 30 days, an 18-week consistency heatmap, weekly sales against
target, and a hit rate per commitment. Everything has hover detail, and the last
14 days are also available as a plain table.

## Running it

One self-contained file — no build, no dependencies, no server:

```bash
open index.html
```

## Your data

Everything is saved in `localStorage` in whichever browser you use, so a phone
and a laptop keep separate logs. There's no account and nothing leaves the
device. Use **Back up or restore your data** in the footer to move a log between
browsers.

It ships with 18 weeks of sample data so the dashboard isn't empty on the first
visit. **Clear everything** in the footer wipes it when you're ready to track
for real.
