---
name: new
description: "Use to define and stand up a new project. Runs the multi-agent product factory to score an opportunity against the business model stored in the repo and produce a founding PRD; on the human (CEO) HITL agreement, scaffolds the project and the engineering layer (ARCHITECT onward) begins. Invoke with: /new"
---

# /new — Define and stand up a new project

A project is not a folder with code in it. It's a folder that knows what it's for, knows how
to make decisions, remembers them, and stops the line when something's wrong. `/new` turns the
first into the second in two acts: **define** — run the product factory to turn an evaluated
idea into a pressure-tested PRD — then **scaffold** — lay down the skeleton the rest of the
chain operates on. Definition first, because a new thing earns a real product document before
it earns a directory.

## When to use

After — and only after — the idea has passed **EVALUATE**. [`/evaluate`](../evaluate/SKILL.md)
answers *should this exist*; `/new` answers *define it, then make it real to work on*. If the
idea hasn't cleared its decision-filters, you'd be defining and scaffolding something the panel
might kill. Score it first.

The output is a defined product (a PRD) and a project skeleton sitting at the **start of the
phase chain**, ready for ARCHITECT. Nothing here designs the *system* or writes product code —
that's later, and doing it now is off-road.

---

## Act 1 — Define: run the product factory

A single mind, asked to define a product, settles on an answer the moment it's asked and
defends that first answer for the rest of the meeting. The factory exists to stop that. It
convenes a panel of role agents, makes them disagree on the record, and only then lets the
product definition form. The PRD that comes out has survived *every* concern, not persuaded
*one*.

**Rigor proportional to reversibility.** A large or hard-to-reverse new product gets the full
panel below. A small, reversible one gets a lighter pass — a few roles, one round. Spend the
ceremony where the decision is expensive to unwind; don't tax a throwaway with a thirteen-role
debate.

### The panel — thirteen concerns, no single owner

Each role holds one concern and speaks only to it. No role owns the definition outright; the
**Product Owner mediates**, the rounds surface disagreement, the conflict matrix resolves it.

| Role | Concern |
|---|---|
| **Product Owner** | Strategy & balance — lead mediator; owns the roadmap and final MVP scope. |
| **Architect** | Infrastructure — stack, scalability, system shape. |
| **Finance** | Unit economics — ROI, LTV/CAC, budget. |
| **Marketing** | Positioning — messaging and go-to-market. |
| **Sales** | Revenue — monetization, pricing tiers, the closing pitch. |
| **Business Analyst** | Competitive landscape — market research, success metrics (KPIs). |
| **Engineering** | Feasibility — sprint estimate, implementation constraints. |
| **QA** | Reliability — edge cases, test strategy, acceptance criteria. |
| **UI/UX** | User delight — journey maps, interface principles. |
| **Security** | Hardening — threat model, data privacy. |
| **Users (Voice of Customer)** | Empathy — real pain points and desires, not assumed ones. |
| **Legal** | Compliance — IP, terms, regulatory risk. |
| **Data/Analytics** | Instrumentation — telemetry, data loops, how success gets measured. |

Add or drop roles as the domain demands; the shape holds — one concern per voice, the product
has to survive all of them.

### The rounds — consensus-building, not voting

1. **Round 1 — independent.** Each role answers from its concern alone, blind to the others.
   Any role proposing a path must first name **at least three candidate options with honest
   pros and cons**. One option named = the role hasn't done the work; send it back.
2. **Round 2 — collision.** Surface the disagreements. Roles read each other and revise or dig
   in. Dissents are recorded, not smoothed over.
3. **Round 3 — resolution.** The Product Owner mediates toward a definition. Unresolved
   conflicts go to the conflict matrix; what the matrix doesn't cover escalates to the PO, then
   to a human.

### The operating principles (what makes the PRD trustworthy)

1. **Explore before constraining.** The dominant failure of an agent system is assuming the
   answer the moment the question is asked. Exercise the design space first — alternatives,
   prior art, options the prompt didn't suggest — *before* settling. Three real options precede
   every recommendation.
2. **Priorities, not blockers.** The Company Context priorities are strong defaults, not walls.
   A role may propose a path that violates one *only after* exploring alternatives that honor it
   and showing why they fall short. Naked override is rejected; reasoned, on-the-record override
   is welcomed.
3. **Consensus over authority.** No role owns a decision alone — not even the natural lead on
   its own turf. Dissents are heard and recorded even when one voice is obviously the expert.
4. **Dissents and alternatives are first-class outputs.** The PRD records the chosen path *and*
   the alternatives considered and why each lost — with the trigger that should reopen them.
   A decision without its recorded alternatives can't be re-evaluated when the constraint that
   shaped it lifts.

### The trump filter — score against the business model stored in the repo

This is the whole reason the business model lives in the repo: the factory scores *any*
opportunity against it, automatically. Drop in an opportunity; the panel reads the stored model
(`COMPANY_CONTEXT.md`) and returns a verdict grounded in *this* business, not a generic notion
of "good." Every part of the definition must pass the project's non-negotiable filters — the
questions the business cannot afford to get wrong. A definition that fails a trump filter is
rejected **regardless of how much the panel likes it.** Enthusiasm is not a filter.

### Conflict resolution

Resolve predictable collisions with a small, explicit matrix so they don't re-litigate every
run — e.g. *UX vs Security → Product Owner decides; Sales vs Engineering → the MVP scope wins.*
Where the matrix is silent, the PO mediates; where the PO can't, surface to a human. Record the
resolution either way.

### The PRD — what Act 1 emits

Write the founding product document to the new project as `PRD.md`. Cover the thirteen
dimensions, the alternatives, and a confidence-tagged verdict:

```
1.  The Opportunity        — what, for whom, the decision it forces
2.  Voice of the Customer  — the real pain, evidenced not assumed
3.  Market & Competition   — landscape, differentiation, KPIs
4.  Financial Viability    — unit economics, LTV/CAC, budget
5.  Monetization & Pricing — model, tiers, the path to revenue
6.  Positioning & GTM      — message and route to first users
7.  Architecture           — stack, scale, system shape (stack-agnostic)
8.  Feasibility & Estimate — sprint sizing, implementation constraints
9.  Reliability & QA       — edge cases, test strategy, acceptance criteria
10. UX & User Journey      — the path to value, interface principles
11. Security & Privacy     — threat model, data handling
12. Legal & Compliance     — IP, terms, regulatory exposure
13. Instrumentation        — telemetry and the loops that prove it works

— Alternatives Considered  — major forks, and why each lost (with revisit triggers)
— Recommendation           — GO / NO-GO / NEEDS-MORE-VALIDATION, confidence-tagged
```

A **NEEDS-MORE-VALIDATION** verdict is a legitimate, valuable outcome: it names the assumption
the product hinges on and the cheapest way to test it before any scaffolding or build cost is
spent. Don't scaffold past it — go validate.

---

## The CEO gate — human-in-the-loop, before the engineering layer begins

The factory *recommends*; the human *commits*. A GO PRD is a recommendation, not a launch order.
Present it to the CEO — the person who owns the bet — and the engineering layer
(ARCHITECT → PLAN → BUILD) begins **only on their explicit HITL agreement.** No agreement, no
scaffold, no engineering.

This is the front-of-chain mirror of the STAGING gate. keel puts a human signature on both ends
of anything that changes the world: a person signs before scarce engineering capacity is
committed to *building* a thing (here), and a person signs before it reaches *production*
([`/release`](../release/SKILL.md)). The machine pressure-tests and recommends; the human carries
the irreversible decision. Committing a team to build a product is exactly the hard-to-reverse,
capacity-consuming call the Protection Law reserves for a person — so it waits for one.

On agreement, proceed to Act 2; the engineering layer is live. Without it, the PRD holds —
iterate it, validate the open assumption, or shelve it on the record. The verdict never
auto-starts engineering on its own.

## The PRD is the spec — keel runs spec-driven from here

The CEO-approved PRD is not a document that gets filed and forgotten. It is **the spec the
engineering layer builds to.** From this point keel is spec-driven:

- **ARCHITECT** designs *to the spec* — the TDD is the PRD made technical, not a fresh start.
- **PLAN** breaks the spec into small, ordered, testable units.
- **BUILD** implements those units — what the spec says, not what the operator improvises.
- **QUALITY** checks the build against the spec's acceptance criteria (PRD dimension 9); the spec
  is what GREEN / YELLOW / RED is measured against.

The spec is the contract between the human's intent and the engineering layer's output.
Divergence isn't a quiet edit in BUILD — it's a logged decision
([`process/DECISION_LOG.md`](../../process/DECISION_LOG.md)) that, when it changes scope, goes back
through the spec. That's what keeps a fast, agent-driven engineering layer building the *right*
thing: a human approves the spec once, and everything downstream is held to it.

---

## Act 2 — Scaffold: stand up the skeleton from the spec

With the CEO's HITL agreement on the GO PRD, lay down the project the rest of the chain operates
on.

1. **Name the project and create its directory.** Short, unambiguous, lowercase. The name is
   load-bearing — STATUS, memory, and the decision log all refer to it. Suggest two or three and
   let the owner pick; don't decide identity for them.

2. **Lock the stack.** keel mandates none. Record the stack the project will use — chosen once,
   here, by the owner, informed by the PRD's Architecture section — as decision **D-001** in
   `process/DECISION_LOG.md`. From here a deviation is a logged decision, not a quiet edit (Law:
   one locked stack per project). If the owner hasn't chosen, surface it as the first thing
   ARCHITECT must settle — don't pick for them.

3. **Fill the Company Context.** Copy `constitution/COMPANY_CONTEXT.template.md` into the project
   and fill it from what the PRD established — who it serves, how it pays, what it must protect,
   and the **per-role decision filters** at the bottom. This is the part that does the work: the
   filters wire into the gates, so every later decision is scored against the business without
   anyone re-reading the strategy. A blank Company Context means a project that can't tell GREEN
   from RED — fill it, don't defer it.

4. **Lay down the SDLC artifacts:**
   - **`PRD.md`** — the founding product document from Act 1. The first thing ARCHITECT reads.
   - **`STATUS.md`** — the board. Phase set to **ARCHITECT** (EVALUATE and definition are behind
     you), an empty task list, today's date.
   - **`process/DECISION_LOG.md`** — seeded with **D-001** (locked stack) in `D-NNN / Revisit-when`
     format, plus the PRD's recorded alternatives as their own entries. The escape hatch starts
     open and already remembers what was decided.
   - **The memory files** — copy `memory/MEMORY.template.md` → `MEMORY.md` and
     `memory/chronicle.template.md` → today's chronicle. Curated memory carries the EVALUATE
     verdict, the PRD recommendation, and the locked stack as its first entries. Pre-flight reads
     these; retro writes them.
   - **A project `README.md`** — one paragraph: what this is, who it serves, its phase, and the
     pointers (PRD, STATUS, decision log, Company Context, memory). Cold-landing orientation in a
     minute.

5. **Wire it into the chain.** The skeleton points forward. STATUS names the current phase; the
   artifacts cross-link (README → PRD → STATUS → decision log → Company Context → memory) so an
   operator can walk the project from any entry point.

6. **First commit.** `git init` if needed, stage everything, one commit: the defined-and-scaffolded
   skeleton — small, green, reversible, like every commit after it. Main is shippable from line one.

7. **Hand off.** Tell the owner the product is defined and the skeleton is up; next phase is
   ARCHITECT: *"Run /architect to turn the PRD into a TDD."* Then stop.

## What it produces

```
<project>/
  README.md                    one-paragraph orientation + pointers
  PRD.md                       the founding product definition (13 dimensions + alternatives + verdict)
  STATUS.md                    phase: ARCHITECT, empty board, today's date
  COMPANY_CONTEXT.md           filled — who/pay/protect + per-role filters
  process/
    DECISION_LOG.md            seeded with D-001 (locked stack) + the PRD's recorded alternatives
  memory/
    MEMORY.md                  curated; EVALUATE verdict + PRD recommendation + locked stack
    chronicle for today        (empty, fills as work happens)
```

The stack the files live in is the project's own — keel ships the structure, the project brings
the stack.

## Rules

- EVALUATE before `/new`. Defining and scaffolding an unscored idea is building on sand.
- Three options before a recommendation, every time. Single-option answers are incomplete work.
- The trump filter is absolute — it overrides panel enthusiasm and seniority.
- The factory recommends; the CEO commits. The engineering layer begins only on the human's
  explicit HITL agreement — never on the verdict alone.
- The approved PRD is the spec. ARCHITECT, PLAN, BUILD, and QUALITY are held to it; a scope
  change is a logged decision routed back through the spec, not a quiet edit in BUILD.
- Alternatives get recorded, or the PRD is incomplete. Reasons-lost are what let a future
  operator re-open the call when the constraint lifts.
- Rigor proportional to reversibility — full panel for a big new product, a light pass for a
  small reversible one.
- The stack is locked here, on the record (D-001). One stack per project is a Law.
- The Company Context gets *filled*, not copied blank. Empty filters can't gate anything.
- Phase lands on ARCHITECT — `/new` is the boundary between defining and designing.
- Forms ship, content stays: you're laying down *this project's* fill of keel's templates.
- One small, green, reversible commit. The skeleton obeys the same floors the product will.

## What you must not do

- Don't run EVALUATE — that's its own skill, and it gates this one.
- Don't emit a GO PRD that hasn't passed the trump filter, however exciting the idea.
- Don't let one role's confidence stand in for consensus — the value is adversarial.
- Don't hardcode any specific business's priorities into the panel; they come from the project's
  Company Context, every run.
- Don't design the system or pick the architecture — that's ARCHITECT. You record the *stack* the
  owner locked and the PRD's intent; you don't decide the *shape*.
- Don't write product code — BUILD is four phases away.
- Don't create a remote, set up CI, or touch any deploy target — releasing is the RELEASE phase's
  job, behind STAGING's human gate.
- Don't pad. Define, scaffold, commit, hand off.
