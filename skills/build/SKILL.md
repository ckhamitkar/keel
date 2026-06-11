---
name: build
description: "Use to execute a planned unit of work (the BUILD phase). Picks the next unit, runs RED→GREEN→REFACTOR, commits small green reversible steps, updates STATUS. Invoke with: /build"
---

# /build — Execute the next unit, one small green step at a time

BUILD is where the plan becomes code. The decisions are already made — the stack is
locked, the design is signed, the units are sized and ordered. Your job here is narrow on
purpose: pick the next unit, drive it RED→GREEN→REFACTOR, commit it, update STATUS, repeat.
No re-architecting, no off-road choices, no heroic batches. Small green reversible steps is
a Law, not a style.

## When to Use

- The work is in the BUILD phase and STATUS lists units still TODO or IN_PROGRESS.
- You're resuming after a session break and need to pick up exactly where the last
  operator stopped.
- The stakeholder says "keep building" or "continue."

If the design isn't signed yet, you're in the wrong phase — go back to ARCHITECT or PLAN.
BUILD executes a plan; it does not invent one.

## What You Do

### 1. Pre-flight — read before you touch anything

Read your ground truth, in order:

1. **Company Context** — the constitution. The decision filters and any safety appendix
   that constrain *how* this thing is allowed to behave.
2. **Memory** — the pre-flight read. What did past operators learn here? Don't pay for a
   lesson twice.
3. **The design (TDD)** — architecture, data, interfaces, dependencies. This is the spec.
4. **STATUS** — the unit board and the last checkpoint.
5. **The decision log** (`process/DECISION_LOG.md`) — any D-NNN that bears on this work.

From STATUS, identify what's DONE, what's IN_PROGRESS (resume that), what's the next TODO
(start that if nothing is in progress), and what's BLOCKED and why.

### 2. Sync — never build on a dirty or stale tree

Two checks, every session, before any new work:

- **Uncommitted changes?** If the tree is dirty, checkpoint-commit it before starting new
  work — unless those exact files are the in-progress unit you're resuming. A dirty tree
  poisons the history and risks losing prior work.
- **Behind the shared line?** Pull and integrate the latest before you start. Building on a
  stale branch produces a session of obsolete work that has to be thrown away.

### 3. Pick the right unit

- **IN_PROGRESS exists** → resume it. Read the checkpoint notes for where it stopped.
- **Nothing in progress** → take the next TODO with no unresolved blockers. Mark it
  IN_PROGRESS in STATUS before you start.
- **All units DONE** → BUILD is complete. Advance the phase to QUALITY and tell the
  operator: "BUILD complete. Run /quality for the review gate."

### 4. Build the unit — RED → GREEN → REFACTOR, no exceptions

Each unit is a 2–5 minute change. The plan tells you the behavior and where it lives.

1. **RED** — Write the failing test for this unit's behavior first. Run the project's test
   command. Confirm it fails for the *right* reason — a behavior assertion, not a compile
   error. Show the failure output before you write a line of implementation.
2. **GREEN** — Write the *minimum* implementation to make that test pass. Run the project's
   test command again. Show it pass.
3. **REFACTOR** — Clean up if it needs it. Run the full suite to confirm nothing regressed.
   Show the green count.
4. **COMMIT** — only after the floor passes (step 5).

Hard stops:

- No implementation before the test exists and has been *seen* to fail. "It should work"
  is not evidence — the run output is.
- Don't mark a unit DONE without showing the passing run from *this* turn. Stale output
  from an earlier turn doesn't count; the code may have changed since.

Stay on the rails while you build:

- **One locked stack.** Build in the project's locked stack and the patterns the design
  names. No new dependency, no new tool, no structural deviation without a logged decision
  (`process/DECISION_LOG.md`, a D-NNN). Off-road choices are the silent divergence the
  harness forbids.
- **The design is the spec.** If you think the design is wrong, log a decision and
  escalate — don't quietly route around it mid-unit.
- **Honor the Company Context.** Surface text, error handling, and any safety floors come
  from the constitution, not from your taste. Where the domain defines an irreversible-harm
  mode, that floor fires regardless of model confidence.

### 5. The always-RED floor — every commit clears it

Before *every* commit, the deterministic floor must be clean. These override judgment:

- Tests failing, or unit-test coverage below 80%. Below 80%, no commit — write the tests
  that close the gap first.
- Linter / type-checker not clean.
- A secret in the diff.
- An irreversible action with no human approval on the record.
- A known correctness bug in the path you're shipping.

Run the project's test and lint commands in *this* turn and read the output. If any check
fails, fix it first, then commit. A commit with failing tests or a coverage regression is
worse than no commit — it poisons the next operator's resume point.

### 6. Commit — small, green, reversible

One commit per unit. Never a 2,000-line commit — that's review theater; a 20-line diff gets
a real review, a giant one gets a rubber stamp. The message names the unit and one line of
what it does. Main stays green and shippable after every commit, so rollback is always one
cheap step.

Then update STATUS:

- Mark the unit DONE with the date.
- Update the checkpoint: phase, which unit is next, where you stopped, and a one-line
  resume note for the next operator.

This checkpoint is the contract with the next session. If the session ends right after this
commit, the next operator reads STATUS and knows exactly where to pick up.

### 7. Checkpoint at unit and group boundaries

At every natural break — end of unit, end of a related group:

1. Confirm the floor passes.
2. Update STATUS with a precise checkpoint.
3. Commit (and push if the project pushes to a shared remote).

Sessions *will* break on context limits. The discipline that makes that a non-event is:
commit small, checkpoint precisely, resume by reading STATUS — not by re-reading the whole
codebase.

## What It Produces

- A sequence of small, green commits, one per planned unit, main shippable throughout.
- A test for every behavior, written before its implementation.
- A STATUS file whose checkpoint always reflects reality — the resume point is never stale.
- A clean tree against the always-RED floor at every commit.
- A logged decision (D-NNN) for any deviation from the locked stack or the signed design.

## When Stuck — the 3-strikes rule

Investigate root cause before you guess: read the error, the stack trace, the actual-vs-
expected. Form a hypothesis, test it with a minimal change, re-run. If it's wrong, try a
*different* hypothesis — don't apply the same fix harder.

If three different fixes fail on the same issue, **stop.** The problem is likely
architectural, not a bug. Log a decision with what you tried and escalate. Ten attempts on
something that needs a design change is waste, and waste is the enemy.

## Rules

- The design is the spec — execute it, don't redesign it.
- One stack, locked — no off-road choices without a logged D-NNN.
- RED before GREEN, always. Show the failure before writing implementation.
- One commit per unit. Small, green, reversible. Main always shippable.
- The always-RED floor is clean before every commit — no exceptions, no override by
  deadline or seniority.
- Checkpoint STATUS at every boundary; the resume point is sacred.
- Verify in this turn. Never claim "tests pass" or "no errors" without the run output to
  show for it.

## What You Must Not Do

- Don't re-architect during BUILD. If the design is wrong, log it and escalate.
- Don't skip or reorder units without noting why in STATUS.
- Don't batch commits — one commit per unit, always.
- Don't add features outside the plan. Scope creep is the enemy of shipping.
- Don't add a dependency or tool the design didn't name without a logged decision.
- Don't commit through the floor. A red floor stops the commit, every time.
- Don't diverge silently. Every off-road move leaves a marker in the decision log so the
  next operator isn't lost.
