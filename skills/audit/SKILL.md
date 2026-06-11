---
name: audit
description: "Use to score an existing project against keel standards — coverage floor, gates, secrets, decision-log and memory hygiene. Returns GREEN/YELLOW/RED findings with fixes. Invoke with: /audit"
---

# /audit — Score an existing project against the floor

Most projects don't arrive on the harness clean. They arrive with code that was written
before the gates existed, decisions made and never logged, a memory file that's either empty
or a swamp. `/audit` is the cold read: it inspects what's actually on disk and scores it
against keel's standards — the floor in [`../../constitution/LAWS.md`](../../constitution/LAWS.md),
the gates in [`../../process/GATES.md`](../../process/GATES.md), the test pyramid in
[`../../process/QA.md`](../../process/QA.md) — and hands back GREEN/YELLOW/RED findings with
the concrete fix for each. It does not fix them. It tells you the truth so the pipeline can.

## When to use

- A project predates the harness and needs to be brought up to standard before it ships.
- A periodic health check on a project already on the chain.
- Before a release, when you want an honest read on whether the floor actually holds.

The output is a scored report and a phase setting — not a pile of edits. Fixing is the
pipeline's job (ARCHITECT scopes, PLAN sizes, BUILD does, QUALITY verifies). One agent
fixing twenty findings in one pass loses context and ships new bugs. Score, file, hand off.

## What you do

Ground yourself first. **Read the files fresh** — do not trust a read from earlier in the
session. Code changes between runs; a stale read produces a stale audit. Then inspect, and
for every check report **GREEN**, **YELLOW**, or **RED** with one line of evidence: a file
path, a grep result, a command's output. A check you cannot verify is not GREEN — it's RED
until proven. **RED is a floor violation.** **YELLOW is bounded debt** that should be logged
in the decision log with a revisit trigger — not a silent compromise.

1. **Identify the project.** If no path is given, use the current directory. Read `STATUS.md`
   for the phase and the board, the project's Company Context for its filters, the
   `README.md`, and enough of the source layout to know its shape. Read the locked stack
   from **D-001** in the decision log — you'll audit against *that* stack, not a stack you'd
   have picked.

2. **The coverage floor + the test pyramid.** This is the heaviest gate, so weigh it
   heaviest.
   - **Tests pass.** Run the project's test command. Any failing test is **RED** — stop and
     report it; a green audit on a red suite is a lie.
   - **Unit-test coverage at or above 80%** on testable files. Run the project's coverage
     command, exclude generated files from the denominator, report the cleaned number *and*
     a verdict. Below 80% with untested logic remaining is **RED** — no ship. (Hardware- or
     platform-bound code whose testable logic has been extracted to a unit is exempt from
     the denominator; document the exemption or it doesn't count.)
   - **The shape, not just the number.** Coverage is necessary, not sufficient. Check the
     pyramid: a wide unit base, fewer integration tests at the seams, a few E2E on the paths
     that hurt if they break. An inverted pyramid — leaning on slow E2E because the code
     was written too tangled to unit-test — is **YELLOW** at best, with the fix being
     smaller units. 80% of lines run by tests that assert nothing is theater; flag it.

3. **Groundedness.** The Law: don't decide or ship on unchecked assumptions. Does the code
   read current state before acting, check precedent, verify before it trusts? For
   model-driven paths, is output grounded in a checked source rather than asserted? Ungrounded
   action on a path that can cause harm is **RED**; elsewhere, **YELLOW** with the fix named.

4. **Secrets.** No API keys, tokens, or passwords in source or in the diff history you can
   see. Grep for the obvious shapes and for credentials inlined where they should be read
   from the environment. **Any secret in source is RED** — non-negotiable, this one never
   bends. Name the file and line; do not paste the secret into the report.

5. **Locked-stack discipline.** The Law is one locked stack per project, chosen once at D-001.
   Walk the dependency manifest and the imports against it. A dependency that isn't on the
   locked stack and isn't backed by a logged decision is an off-road choice — **YELLOW**,
   with the fix being either a D-NNN entry justifying it or its removal. Variety is a cost
   the next operator pays.

6. **Decision-log hygiene.** Open `process/DECISION_LOG.md`. Is D-001 (the locked stack)
   present? Are entries in the `D-NNN / Revisit-when` format with a real *why*, not just a
   *what*? Are the YELLOWs this audit would expect — known compromises in the code — actually
   logged, or are they silent debt? An unlogged compromise is the failure the log exists to
   prevent: **YELLOW**, fix is to write it down with its revisit trigger.

7. **Memory upkeep.** Open `memory/MEMORY.md` against the rule in
   [`../../memory/HOW_MEMORY_WORKS.md`](../../memory/HOW_MEMORY_WORKS.md): signal, not volume.
   Is it short (under a couple hundred lines) and current, or has it grown into something
   nobody reads? Does it carry the durable lessons and decisions a new operator needs in ten
   minutes — or play-by-play noise, status that's true only today, and things the code
   already says? A bloated, stale, or empty memory is **YELLOW**; the fix is consolidation,
   not addition.

8. **The gates hold.** Confirm the project's QUALITY gate is real and not decorative: the
   linter / type-checker runs clean, the always-RED conditions from
   [`../../process/GATES.md`](../../process/GATES.md) are actually enforced, and nothing
   reaches production except through STAGING and its human safety-and-grounding gate. Any
   irreversible action with no human in the loop is a **Protection** (Law 1) violation — **RED**.

9. **Commit discipline.** Spot-check the history: small, green, reversible steps with main
   kept shippable — not heroic thousand-line commits that can't be rolled back. Sustained
   large, mixed commits are **YELLOW**; the fix is granularity going forward.

## The findings report

Re-read every file you score — never report from a cached read. Format:

```
━━━ <project> — Audit ━━━
Date: <YYYY-MM-DD>   Phase (from STATUS): <phase>   Locked stack (D-001): <stack>

VERDICT:  GREEN / YELLOW / RED        SHIP? <YES if no RED / NO if any RED>

  Coverage + pyramid     GREEN / YELLOW / RED   — <one-line evidence>
  Groundedness           GREEN / YELLOW / RED   — <evidence>
  Secrets                GREEN / YELLOW / RED   — <evidence>
  Locked-stack           GREEN / YELLOW / RED   — <evidence>
  Decision-log hygiene   GREEN / YELLOW / RED   — <evidence>
  Memory upkeep          GREEN / YELLOW / RED   — <evidence>
  Gates hold             GREEN / YELLOW / RED   — <evidence>
  Commit discipline      GREEN / YELLOW / RED   — <evidence>

🔴 RED  (floor violations — block the ship):
  1. [area] what's wrong → the concrete fix
  ...
🟡 YELLOW  (bounded debt — log with a revisit trigger):
  1. [area] what's wrong → the fix + the D-NNN that should carry it
  ...
🟢 GREEN  (holds):
  - [area] ...
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Then set the phase and hand off — don't fix:

- **Any RED** → phase **ARCHITECT** (the floor is breached; it needs design, not patching).
- **YELLOW only** → phase **PLAN** (real but bounded; size the fixes into tasks).
- **All GREEN** → phase **QUALITY** (just collect the sign-offs).

File the report where the next operator will read it (the project's discussion thread or
STATUS), set the phase, and say which skill is next: ARCHITECT, PLAN, or QUALITY. Then stop.

## Rules

- Read fresh, every run. A stale read is a stale audit.
- Verify, don't assume. Run the command; don't infer a check passed from a section header
  being present. A check you can't verify is RED.
- RED = a floor violation, and the floor does not bend — not for a demo, not for a deadline,
  not for seniority. A single RED means SHIP? NO.
- YELLOW = bounded debt taken *on the record*, with a revisit trigger in the decision log.
  Never compromise in the dark.
- Audit against the project's *own* locked stack (D-001) and its *own* Company Context
  filters — not the stack or the priorities you'd have chosen.
- Every finding carries its fix. An audit that names a problem without the fix is half a
  report.
- Keep it cheap. Read what you need — STATUS, the manifest, the decision log, memory, the
  test layout, and spot-checks — not every file in the tree.

## What you must not do

- Don't fix anything. Don't write product code. The pipeline fixes; you score and hand off.
  One agent fixing a long list loses context and ships new breakage — that's why the chain
  exists.
- Don't pass a check you couldn't verify. Absence of evidence is RED, not GREEN.
- Don't YELLOW a floor. Coverage below 80%, a secret in source, a failing test, an
  irreversible action with no human gate — these are RED, always, no exceptions.
- Don't overwrite the project's artifacts. If STATUS, the decision log, or memory are
  missing, note it as a finding — don't silently regenerate them here.
- Don't paste secrets into the report. Name the file and line; that's enough to fix it.
- Don't pad. Score, file, set the phase, hand off.
