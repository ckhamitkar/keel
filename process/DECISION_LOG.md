# The decision log — the escape hatch

`keel` is opinionated. This file is what keeps opinionated from becoming authoritarian.

Every position the harness takes can be overruled — by anyone, on the record, with a
reason. The decision log is where that happens. Using it is *encouraged*, not punished.
The only thing the harness forbids is **silent divergence**: changing how things work
without writing down that you did, and why. That's the one move that makes an org lie to
itself.

## When to log

- You're overruling a harness default (stack, task size, a gate condition).
- You're taking a YELLOW — a bounded, known compromise — at the QUALITY gate.
- You're making a choice that the next person would otherwise re-open from scratch.
- You're choosing between real alternatives and the reasoning matters more than the pick.

If a future operator would benefit from knowing *why*, it goes here. If it's reversible and
obvious, just decide and move — don't log noise.

## Format

```
## D-NNN — <short title>
- Date: <YYYY-MM-DD>
- Phase: <where in the chain this came up>
- Question: <what was actually being decided>
- Options considered: <the real alternatives, briefly>
- Decision: <what we chose>
- Rationale: <why — this is the part that compounds>
- Revisit when: <the trigger that should reopen this, or "stable">
```

The **Revisit when** line is what makes the log a living thing instead of an archive. A
decision made under a constraint that later disappears should reopen automatically when the
constraint lifts — say so, so the future operator knows the call had an expiry.

## Why this is the anti-rigidity mechanism

A harness with strong opinions and no exit is the process-heavy cage that good engineers
flee. A harness with strong opinions *and a documented exit* is a paved road: it carries you
by default, and when you genuinely need to leave it, you can — you just leave a marker so the
next person isn't lost. Strong spine, documented exits. That combination is the whole
difference between an org you'd want to work in and one you'd escape.
