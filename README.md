# Revenue Runaway Audit

Most contractors are losing money in their own office and cannot see it — the calls they missed while on a job, the bids that went quiet, the work that never got billed. They are not careless. They are carrying the whole thing alone, at the desk at 9:40 at night, and no one ever built them a system to catch what falls through.

This folder catches it. Drop a contractor's real documents into `inbox/`, and it produces a **Revenue Runaway Audit** — a conservative, defensible dollar figure for what is running out the back door, ranked by size, with the math shown and the three fixes that plug it.

Built by Jen (branded+Flow) for the AAA Wildcard competition. The real problem it solves for me is in [`brief.md`](brief.md).

## How to use it

1. **Drop documents** into [`inbox/`](inbox/) — discovery notes, a pricing sheet, a phone log, open bids, an A/R export, the website. Four to six is enough.
2. **Tell Claude:** "Run the Revenue Runaway Audit on the inbox."
3. **Read the audit** and walk the owner through it line by line.

## How it is built

This is an Interpretable Context Methodology folder — every file does one job and is plain English you can read and edit:

- `CLAUDE.md` — the map Claude reads first: routing and the house rules
- `brief.md` — the real problem this solves
- `identity.md` — who the auditor is
- `rules.md` — how the audit runs
- `examples.md` — one full run, inbox to finished audit
- `reference/` — the knowledge, one job per file
- `inbox/` — where the contractor's documents go

## What it will not do

It quantifies leaks and names fixes. It never promises the owner more sales or a number of leads, sets prices, or sends anything to a customer. The owner closes the work. branded+Flow runs the office.
