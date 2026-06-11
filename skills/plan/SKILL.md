---
name: plan
description: "Use when a TDD is approved and needs breaking into work (the PLAN phase). The Dev Lead produces small, ordered, testable units across sprints that feed BUILD. Invoke with: /plan"
---

# /plan — Break the design into the paved road BUILD walks

A design is a destination. A plan is the road to it, laid one short, testable step at a time —
ordered so the operator never has to stop and ask "what's next." `/plan` is the Dev Lead's
phase: it takes an approved TDD and turns it into a board of small units, each one a single
RED→GREEN→REFACTOR cycle, so BUILD is execution rather than deliberation. The thinking happens
here so it doesn't have to happen there.

## When to use

After — and only after — **ARCHITECT** has produced a TDD and it has cleared its reviews. PLAN
sits between the shape and the work: ARCHITECT answers *what should this be*, PLAN answers *in
what order do we build it, in pieces small enough to never get lost*. If the TDD isn't approved,
you're sequencing a design that might still change — send it back. STATUS naming the phase as
PLAN is the signal to start.

The output is a populated task board sitting at the front of **BUILD**. Nothing here writes
product code — that's the next phase, and doing it now is off-road.

## What you do

1. **Read the TDD in full.** Every interface, data model, and dependency; the scope decisions
   (what's in v1, what's deferred); any conditions the reviewers attached in ARCHITECT. You
   can't sequence what you haven't read. Hold the locked stack (D-001) in mind — the plan is
   built in *that* stack, not a generic one.

2. **Break the design into units.** Each unit is **one RED→GREEN→REFACTOR cycle** — small
   enough to finish in 2–5 minutes of focused work. This is the load-bearing rule of the whole
   skill and it is not negotiable. A unit that takes 30 minutes is six units that haven't been
   split yet. Each unit must be:
   - **One behavior** — a single method, a single state transition, a single interaction. Not
     "the scoring service." One scoring rule.
   - **Test-first** — the unit *starts* with a failing test, never with implementation.
   - **Committable** — it leaves main green and shippable.

   Why this small? It's the granularity argument from `process/PHASES.md`: small units give a
   tight feedback loop (a break tells you exactly what broke), reviewable diffs (a 20-line
   commit gets a real review; a 2,000-line one gets a rubber stamp), cheap rollback (main is
   always one step from green), and a wide base of fast unit tests — the bottom of the test
   pyramid in `process/QA.md`. The granularity isn't bureaucracy; it's what *buys* the speed.

3. **Order the units and set dependencies.** Mark blocked-by relationships so the board reads as
   a path, not a pile:
   - Data models block the units that use them.
   - Core logic blocks the units that surface its results.
   - **Tests are part of each unit, never a downstream unit of their own.** Every unit carries
     its own RED→GREEN→REFACTOR cycle. There is no "write the tests for U7" unit — that's U7.
   - End-to-end / integration units depend on the units they exercise.
   - Put any size or budget checkpoint early, so a foundation that's wrong gets caught before
     more is built on it.

4. **Size each unit by cycles.** Size = number of RED→GREEN→REFACTOR cycles, each ~2–5 minutes.
   - **1 cycle** — one method, one state transition, one interaction.
   - **2–3 cycles** — a service with a few behaviors, a screen with conditional rendering, a
     round-trip through a store.
   - **4+ cycles** — a full flow. If a unit needs 4+ cycles, it isn't a unit yet. Split it.

   A unit that "feels large" is several 1–3 cycle units that haven't been separated. Split them.
   Small units are safer to build, easier to review, and easier to resume after a context break.

5. **Group units into sprints, each completable in one session.** Foundation and the core
   behavior first; secondary behaviors next; polish, the full test pyramid, and release-prep
   last. Don't plan more than 3–4 sprints — if it needs more, the scope is too large, and the
   honest move is to recommend cutting to an MVP and logging the cut. Every sprint carries tests
   from its first unit; there is no "test sprint."

6. **Quick Architect check.** Two or three sentences: does the breakdown match the TDD? Are the
   dependencies right? Anything missing? The Architect owns soundness and can stop the line; the
   Dev Lead owns the sequencing. Mutual checks, not a hierarchy.

7. **Update the artifacts and hand off.** Write the full board into `STATUS.md` — every unit,
   its sprint, its size, its dependencies, its test target and impl target. Move the phase to
   **BUILD**. Set the checkpoint line so the next operator lands oriented: *"Plan complete. U1
   is next."* Then tell the operator: *"Plan complete. {N} units across {M} sprints. Run /build
   to start."* Then stop.

## What it produces

A populated task board at the front of BUILD — a paved road BUILD just walks:

```
STATUS.md
  phase: BUILD
  board:
    | U1 | <one behavior>        | TODO | Dev | <blocked-by> | size: 1 | test → impl |
    | U2 | <one behavior>        | TODO | Dev | U1           | size: 2 | test → impl |
    ...
  sprints:  each completable in one session, tests in every one
  checkpoint: "Plan complete. U1 is next."
```

Every row names what to do, what it waits on, and how it's verified — so the operator never has
to ask "what's next," and never has to invent the test after the fact.

## Rules

- **2–5 minute units, no exceptions.** The unit size is the skill. A big unit is a small one
  that hasn't been split.
- **Each unit is one RED→GREEN→REFACTOR cycle**, test-first, committable, main green.
- **Tests live in every unit and every sprint — not at the end.** There is no test sprint and no
  test-for-U7 unit. Coverage is planned in, not hoped for; the ≥80% floor is a Law, enforced at
  the gate, and the plan must account for the units that reach it (`process/QA.md`).
- **Plan all four pyramid layers to be covered by sprint close** — unit at the base, then
  integration, then the higher layers per the TDD's surface. Plan them as explicit units, not as
  a wish.
- **Any size/budget checkpoint goes in the first sprint.** Don't build three sprints on a
  foundation you never measured.
- **Each sprint fits one session; cap the plan at 3–4 sprints.** More than that means the scope
  is too big — recommend an MVP and log the decision (D-NNN, Revisit-when).
- **Forms ship, content stays.** You're laying down *this* project's fill of the board — keel's
  structure, the project's units. Order them against the Company Context decision filters, not a
  generic template.

## What you must not do

- **Don't write product code.** That's BUILD. PLAN sequences; it does not implement.
- **Don't redesign.** If the breakdown reveals a hole in the TDD, that's a signal to send it
  back to ARCHITECT, not to patch the design here.
- **Don't make tests a separate, later unit.** Every unit owns its cycle. A plan that defers
  testing has already failed the gate it's pretending to plan toward.
- **Don't write large units to "save planning time."** The large unit doesn't save time; it
  moves the cost to a bisected afternoon and a rubber-stamped review. Split it.
- **Don't deviate from the locked stack silently.** If a unit needs a tool outside D-001, that's
  a logged decision, not a quiet edit.
- **Don't touch deploy targets, remotes, or CI.** Releasing is the RELEASE phase, behind
  STAGING's human gate. PLAN only fills the board.
- **Don't pad.** Sequence, size, hand off.
