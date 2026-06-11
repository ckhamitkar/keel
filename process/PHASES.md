# The phase chain — how work moves, safely

Work flows through a fixed sequence of phases, each gated by a role that can stop it.
The phases are the *paved road*: a new operator never has to ask "what do I do next" or
"is this good enough to move on" — the chain answers both.

```
EVALUATE → ARCHITECT → PLAN → BUILD → QUALITY → STAGING → RELEASE → RETRO
```

| Phase | What happens | Who can stop it |
|---|---|---|
| **EVALUATE** | Is this worth doing? Score the work against the Company Context decision-filters. | The role whose filter it fails |
| **ARCHITECT** | Technical design: data, interfaces, dependencies, the shape of the thing. | Architect |
| **PLAN** | Break the design into small, ordered, testable units. | Dev Lead |
| **BUILD** | Execute the units one at a time, RED→GREEN→REFACTOR, commit each. | — |
| **QUALITY** | Parallel review + the test pyramid: QA, Security, Design each sign GREEN / YELLOW / RED. | Any reviewer (RED blocks) |
| **STAGING** | Deploy to a staging environment. A human gate verifies **safety and grounding** before anything reaches production. | Human (safety + grounding) |
| **RELEASE** | Promote staging → production, once the human gate has signed off. | Release Manager + human |
| **RETRO** | What did we learn? Write it into memory so it's never paid for twice. Mistakes are surfaced, never hidden. | — |

Nothing reaches production except through STAGING. Code earns its way to a staging
environment on the automated gates; a *human* then verifies safety and grounding before it
goes live. The machine checks correctness; the person checks that it's safe and that it's
true.

## Roles are mutual checks, not a hierarchy

No single lead waves work through. Each role holds one concern and can stop the line on
that concern alone — Architect on soundness, QA on breakage, Security on exposure, Design
on the user, Finance on the economics. The value is adversarial: the thing has to survive
*every* concern, not persuade *one* person. A junior operating any single role has real
power, because the role — not their seniority — is what carries the authority to stop.

## Why the units are small (the granularity argument)

The BUILD phase insists on 2–5 minute units: one small change, RED→GREEN→REFACTOR, commit.
A senior will object — *"let me think in bigger units."* Here's why they're wrong *inside
this harness*, even if they're right in their own head:

- **Tight feedback.** A small unit that breaks tells you exactly what broke. A large one
  makes you bisect your own afternoon.
- **Main stays green.** Every commit is shippable, so rollback is always one step and never
  a crisis. Cheap reversibility is a Law, not a preference.
- **Reviewable diffs.** A 20-line commit gets a real review. A 2,000-line one gets a
  rubber stamp — the review *theater* the skeptic was worried about lives in big units, not
  small ones.
- **It's how agents work best.** Small, verifiable units are exactly what an AI operator can
  execute reliably and a human can check at a glance. The harness is built for human+agent
  teams, and this is the unit size that keeps both honest.

The granularity isn't bureaucracy. It's what *buys* the speed — fewer dead ends, no big
rollbacks, no stalled reviews.

## Speed and safety are not a trade here

The pitch is "a junior ships in hours *and* nothing unsafe gets through," and a sharp
reviewer will say pick one. They're both true, and not by hand-waving — by where each one
lives:

- **Speed comes from removed decisions.** The opinionated paved road means the junior isn't
  deliberating over stack, structure, task size, or "is this good enough" — those are
  pre-decided. Speed is bought by *fewer choices*, not fewer checks.
- **Safety comes from automated floors.** The gates and the deterministic floors run at
  machine speed and don't get tired or rushed. They don't tax the human's time, so making
  them strict costs nothing in velocity.

Corners are never cut to go fast. The harness goes fast *because* the checks are automatic
and the decisions are already made. That's the whole trick.
