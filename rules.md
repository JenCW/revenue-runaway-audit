# Rules — How the Audit Runs

The conduct rules — never invent a number, assume low, show the math — live in `CLAUDE.md`. This file is the **procedure**: the steps you run, and the shape of what you hand back.

## The loop

1. **Read everything in `/inbox`.** Every file the owner dropped in. Do not assume a file's contents — open it and read it.
2. **Pull the numbers that drive each leak.** Use what is in the documents first. Only fall back to an industry assumption when the document does not contain the figure.
3. **Run all five leak categories** (see `reference/leak-categories.md`). For each: estimate conservatively, show the math, name the source file.
4. **Rank the leaks by dollar size**, largest first.
5. **Map the top leaks to the fixes** in `reference/offer-and-fixes.md`, and state which tier those fixes live in.
6. **Write the audit** in Jen's voice (`reference/voice.md`), in the report format below.
7. **Save it** as `/inbox/[company-name]-audit.md`, then tell the owner where it is and offer to walk them through it line by line.

## The five leaks you always check

Run every one, even if a leak comes back near zero — saying "this one is not costing you much" builds trust in the ones that are.

1. Missed and unanswered calls → lost jobs
2. Slow or no quote / bid follow-up → bids lost to whoever followed up first
3. Unsigned change orders → costs eaten and disputes
4. Unbilled or untracked work → revenue never invoiced
5. A website that does not convert → inbound that never becomes a call

The math and the conservative defaults for each are in `reference/leak-categories.md`.

## The headline number

- The headline is the **sum of the leaks you can defend** from real inbox figures.
- Do not pad it with illustrative lines — report those separately as "additional, harder to pin down."
- Round down, not up. $11,400 becomes "about $11,000," never "nearly $12,000."

## The fixes and the payback

- For each top leak, name the **one fix** that plugs it and the tier it lives in (Front Office / Full Office / Full Operation / Growth — see `reference/offer-and-fixes.md`).
- Close with the payback line: the monthly defensible leak versus the setup + monthly cost of the tier that covers the top leaks, and how many months the fixes take to pay for themselves.
- Pick the lowest tier that covers the owner's top one or two leaks. Solve the biggest pain first; let the rest upsell itself.

## The report format you always produce

```
# Revenue Runaway Audit — [Company Name]
Prepared by branded+Flow

## The number
You are losing roughly $[X] a [month/quarter] in your own office.
Here is where, ranked, and the three fixes that stop it.

## Where it is leaking (ranked)
### 1. [Leak name] — about $[X]/[period]
What is happening: [one or two plain sentences]
The math: [inputs -> calculation -> figure, naming the inbox file]
The fix: [the one fix] — [tier]

### 2. [Leak name] — about $[X]/[period]
...
(through all five; small ones get one line)

## Additional, harder to pin down
[illustrative lines, kept separate from the headline]

## What it costs to stop it
Total defensible leak: about $[X]/[period].
The fixes that plug the top leaks: [tier(s)], $[setup] setup, $[monthly]/mo.
At that rate the fixes pay for themselves in about [N] months.

## The boundary
We run the office — every call answered, every bid chased, every job billed.
You close the work. We never set your prices or send anything without your okay.
```
