---
name: quality
description: "Use when a BUILD is complete and must pass the QUALITY gate. Runs QA, Security, and Design in parallel; each returns GREEN/YELLOW/RED. A single RED blocks the ship. Invoke with: /quality"
---

# /quality — The gate that cannot bend

A gate is only real if it cannot bend under pressure. `/quality` is that gate. It takes a
finished BUILD and puts it in front of every concern that could stop it — at once, in
parallel, adversarially. QA asks if it breaks. Security asks if it leaks. Design asks if it
serves the user. Each holds one concern and can stop the line on it alone. The work doesn't
advance because it's late or because someone senior wants it to; it advances because it
survived every reviewer. A gate that yields to "just ship it" was decorative all along.

## When to use

After BUILD is complete — every planned task done, `STATUS.md` showing the work closed out —
and before STAGING. This is the boundary between *built* and *cleared to stage*. If tasks are
still open, you're gating an unfinished thing; finish BUILD first.

The output is a verdict: GREEN, YELLOW, or RED, with the evidence behind it logged. Nothing
here writes product code — fixes go back to BUILD. `/quality` judges; it does not patch.

## What you do

1. **Gather the build state.** Read `STATUS.md` to confirm every task is closed. Read the
   project's locked stack and the Company Context — its per-role filters are where this
   project's RED conditions come from beyond the floor. Then run the ground truth:
   - the project's **test command** — every test must pass;
   - the project's **coverage command** — unit coverage on testable files;
   - the project's **linter / type-checker** — must come back clean.
   These three are not opinions. A failing test, dirty linter, or sub-80% coverage is RED
   before any reviewer speaks.

2. **Spawn the reviewers in parallel.** QA, Security, and Design — and **Finance** where the
   domain's economics can bite. Each gets the same build state and returns a short
   assessment (a few sentences, not a report) ending in **GREEN / YELLOW / RED**. They run at
   once, not in sequence — the work must survive every concern, and you want them disagreeing.

   - **QA — *does this survive the real failure mode?*** Tests all green (any failing test is
     automatic RED). Coverage at or above 80% on testable files. And the *shape*: the test
     pyramid — many unit, some integration, few E2E (see [`../../process/QA.md`](../../process/QA.md)).
     Coverage is a floor under the shape, not a substitute for it; 80% of lines run by tests
     that assert nothing is theater. An inverted pyramid — leaning on slow E2E because the
     code wasn't written to be unit-tested — is the trap, and QA names it. Untested logic on
     the path being shipped is RED.
   - **Security — *does this keep the thing we must never expose?*** No secret in the diff
     (automatic RED). No irreversible action reachable without human approval. Data handled
     the way the Company Context's Security filter requires — no surprise egress, no quiet
     exposure of what was promised to stay private. Dependencies free of known-vulnerable
     versions.
   - **Design — *does this serve the user's actual reality, not ours?*** The flow a real user
     walks, judged against the Company Context's Design filter — not whether it satisfies the
     literal request, but whether it solves the user's actual problem. Something that
     technically works but confuses the person it's for has failed QUALITY even with every
     test green.
   - **Finance (when the domain needs it) — *does this protect the unit economics?*** That
     what ships matches what EVALUATE costed — that a margin assumption didn't quietly erode in
     the build.

3. **Apply the always-RED floor — before reading verdicts.** These are not per-project
   opinions. They're the engineering floor from [`../../constitution/LAWS.md`](../../constitution/LAWS.md)
   and [`../../process/GATES.md`](../../process/GATES.md), and any one of them is RED no matter
   what a reviewer says:
   - tests failing, **or unit coverage below 80%** — below 80%, no ship;
   - the linter / type-checker not clean;
   - a secret in the diff;
   - an irreversible action with no human approval;
   - a known correctness bug in the path being shipped;
   - reaching production without passing STAGING's human safety-and-grounding gate.

   Where the domain has irreversible-harm modes, the Company Context's safety appendix defines
   **floors** — e.g. *a crisis signal routes to a human regardless of model confidence.* A
   floor is not reviewed and cannot be YELLOW'd; it fires deterministically, above model
   judgment. Honor those here too.

4. **Render the verdict.** Collapse the reviewers and the floor into one of three:

   - **GREEN** — every reviewer GREEN and the floor clean. Ships. Advance to STAGING.
   - **YELLOW** — a known, bounded compromise, no RED anywhere. Ships *with a logged caveat*:
     write it into [`../../process/DECISION_LOG.md`](../../process/DECISION_LOG.md) with its
     **revisit trigger**, in the `D-NNN / Revisit-when` form. Not a silent debt — a debt on
     the record. Then advance.
   - **RED** — any reviewer RED, or any floor item tripped. Blocked. Does not advance. No
     override by deadline, no override by seniority. Log the failing items, send them back to
     BUILD as targeted fixes, and re-run `/quality` on the fixed items when they return.

   A single RED stops the line. That is the whole point.

   ```
   Verdict:    GREEN | YELLOW | RED
   Tests:      [pass/fail, count]      — any fail ⇒ RED
   Coverage:   [% on testable files]   — below 80% ⇒ RED
   Lint/types: [clean | dirty]         — dirty ⇒ RED
   QA / Security / Design [/ Finance]: [GREEN/YELLOW/RED each, one line why]
   Floor:      [clean | tripped: <which>]
   YELLOWs:    [logged to DECISION_LOG as D-NNN with revisit-when] or none
   User check: "Solves the user's actual problem, or just the literal request?" [answer]
   ```

## Rules

- The floor is checked first and overrides every verdict. Reviewers can't GREEN past a tripped
  floor; seniority and deadlines can't either.
- A single RED stops the line. The gate is real only because it cannot bend.
- YELLOW ships only *on the record* — a logged caveat with a revisit trigger in the decision
  log. An unlogged compromise is a silent RED→ship, which is the one thing the gate exists to
  prevent.
- Reviewers run in parallel and are adversarial by design. You want them disagreeing — the work
  must survive every concern, not the average of them.
- The floor conditions are the project's RED conditions plus whatever the Company Context's
  filters add. RED is objective, written down — not a mood.
- Coverage is a floor under the test pyramid's shape, never a substitute for it.

## What you must not do

- Don't fix the code — `/quality` judges, BUILD repairs. A reviewer who finds a RED logs it and
  sends it back; it does not patch it in place.
- Don't let a deadline, a demo, or a senior override a RED. The honest path for real pressure is
  YELLOW, logged — never a quiet override in the dark.
- Don't YELLOW a floor item. Floors don't bend; only filters inform a YELLOW.
- Don't skip a reviewer to save time, or collapse them into one pass. Parallel and adversarial
  is the design; serializing it lets concerns hide behind each other.
- Don't advance to STAGING on a RED, or to production around STAGING's human gate.
- Don't treat 80% coverage as done. A green number over a tangled, E2E-heavy pyramid is theater.
- Don't pad. Review, verdict, evidence, hand off.
