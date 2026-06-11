# skills/ — the verbs of the harness

The constitution is the harness's **judgment**, `process/` its **rules**, `memory/` its
**history**. `skills/` are its **verbs** — the executable workflows that actually move work
through the phase chain. A constitution tells you *what blocks a ship*; a skill is what you
*run* to get there. Each is invoked as `/<name>` and drives one step of the
[phase chain](../process/PHASES.md) or the [cadence](../process/CADENCE.md).

## Forms ship, content stays — these are exemplars

Like the rest of keel, the skills here are **neutral, generic forms.** They encode the
*method* — how to evaluate, how to gate, how to retro — with zero business-specific content.
Your real, loaded skills — the ones carrying your domain heuristics, your product judgment,
your hard-won shortcuts — are *your* private fill. They never travel with this repo.

Read these to learn the shape. Fork them, fill them, and keep the fill yours.

## The skills

### The phase chain — one skill per step

| Skill | Phase | What it does |
|---|---|---|
| [`/evaluate`](evaluate/SKILL.md) | EVALUATE | Role panel scores an idea against the Company Context filters → GO / NO-GO. |
| [`/new`](new/SKILL.md) | (define → scaffold) | Runs the **product factory** to score an opportunity against the stored business model and produce a **PRD/spec**; on the **CEO's HITL agreement**, scaffolds the project and the engineering layer begins. The approved PRD is the spec the rest of the chain builds to (spec-driven). |
| [`/architect`](architect/SKILL.md) | ARCHITECT | Turns the spec into a TDD; Architect, QA, Security, Design sign. |
| [`/plan`](plan/SKILL.md) | PLAN | Dev Lead breaks the TDD into small, ordered, testable units. |
| [`/build`](build/SKILL.md) | BUILD | Executes a unit RED→GREEN→REFACTOR, commits small/green/reversible. |
| [`/quality`](quality/SKILL.md) | QUALITY | QA, Security, Design review in parallel; GREEN/YELLOW/RED; one RED blocks. |
| [`/release`](release/SKILL.md) | STAGING → RELEASE | Deploys to staging, runs the human safety-and-grounding gate, promotes on sign-off. |
| [`/retro`](retro/SKILL.md) | RETRO | Captures learnings into gotchas + memory so nothing is paid for twice. |

### The cadence — cross-cutting

| Skill | What it does |
|---|---|
| [`/core`](core/SKILL.md) | Pre-flight. Loads the Laws, the Company Context, and curated memory so you're grounded before any work. Run it first, every session. |
| [`/status`](status/SKILL.md) | The "Open" beat — the morning brief: what's RED, what's escalated, today's constraint, what to pick up. |
| [`/todo`](todo/SKILL.md) | Capture backlog items fire-and-forget, each tagged with goal-ancestry; feeds triage. |
| [`/triage`](triage/SKILL.md) | Score and order the backlog against the Company Context filters and the current constraint. |
| [`/audit`](audit/SKILL.md) | Score an existing project against keel standards — coverage floor, gates, secrets, decision-log and memory hygiene. |

## How they hook together

```
/core ──(every session, pre-flight)
   │
/evaluate ─→ /new ─→ [CEO HITL gate] ─→ /architect ─→ /plan ─→ /build ─→ /quality ─→ /release ─→ /retro
   GO/NO-GO   PRD/spec   human signs      TDD          units     code       gate        staging+    memory
                         the spec                                                        human sign

cadence around it:  /status (orient) · /todo (capture) · /triage (order) · /audit (inspect)
```

A human signs at both ends: the **CEO gate** before the engineering layer begins, the
**STAGING gate** before anything reaches production. The machine moves fast in between
*because* the decisions are pre-made and the checks are automatic.

## Authoring your own

See [`SKILL_TEMPLATE.md`](SKILL_TEMPLATE.md) for the anatomy of a keel skill and the
conventions every skill follows.
