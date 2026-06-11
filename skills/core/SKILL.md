---
name: core
description: "Use at the start of every session before any work. Loads the Laws, the project's Company Context (filters), and curated memory so the operator is grounded before acting. Invoke with: /core"
---

# /core — ground before you act

This is the pre-flight. Every other skill in `keel` assumes it ran first. It does one
thing: it loads the lens through which the next decision gets made — the Laws that never
move, *this project's* Company Context, and the memory of what's already been learned — so
that you act grounded instead of from a blank page.

It carries no business of its own. The mission, the economics, the locked stack, the
domain floors — none of that lives here. Those live in **this** project's filled-in
context, and this skill's only job is to load them into the room before you touch anything.

> A senior never starts cold. They open with what they already know about the floor, the
> business, and the history. `/core` is that opening, made into a step anyone can run.

## When to Use

- At the **start of every session**, before writing code, reviewing a design, evaluating
  an idea, or running any other `keel` skill.
- After a context compaction or a long break, to re-ground.
- Any time you're unsure whether the current decision respects the Laws, the business, or a
  past decision — re-run it and read.

If you skipped it and you're already mid-work, stop and run it now. Confident action on
un-checked assumptions is where most error comes from.

## What You Do

You are the operator — the person, the agent, or the person driving the agent. Run these
in order. Read; don't skim.

1. **Read the Laws.** Open [`constitution/LAWS.md`](../../constitution/LAWS.md). These are
   the floor that never moves — the Four Laws (Protection, Sovereignty, Learning,
   Interoperability) and the engineering non-negotiables. You don't get to YELLOW these.
   Hold them above everything that follows.

2. **Load this project's Company Context.** Open the filled-in
   [`constitution/COMPANY_CONTEXT.template.md`](../../constitution/COMPANY_CONTEXT.template.md)
   — who this business serves, how it makes money, what it must never erode. The part that
   does the work is **section 4, the decision filters**: one sharp yes/no question per role.
   You apply those filters; you don't need to understand the whole business — the question
   carries the understanding for you. If the form is still blank, that's your first finding:
   it must be filled before any work proceeds (see [`environment/INSTALL.md`](../../environment/INSTALL.md)).

3. **Note the domain floors.** If the Company Context has a safety appendix (section 5),
   read it now. Floors *end* decisions where filters only *inform* them — they fire above
   model judgment, every time. Carry them so you recognize one the moment a build approaches it.

4. **Read memory.** Open the curated [`memory/MEMORY.md`](../../memory/MEMORY.md) — status,
   key decisions and their *why*, hard-won lessons, pending actions, the context needed to
   act. This is the pre-flight READ in the memory loop
   ([`memory/HOW_MEMORY_WORKS.md`](../../memory/HOW_MEMORY_WORKS.md)); the retro does the
   WRITE. Reading it is how you inherit the team's judgment in ten minutes and avoid
   re-litigating what's settled. If an agent-memory MCP is wired, you may *query* it instead
   of reading linearly — "have we hit this before?"

5. **Scan recent decisions.** Skim [`process/DECISION_LOG.md`](../../process/DECISION_LOG.md)
   for D-NNN entries relevant to what you're about to touch — overrules, logged YELLOWs,
   choices marked "don't re-open." Silent divergence from a logged decision is the one move
   the harness forbids.

6. **Know where you are in the chain.** Hold the phase chain in mind —
   EVALUATE → ARCHITECT → PLAN → BUILD → QUALITY → STAGING → RELEASE → RETRO — and identify
   which phase the work sits in, so you reach for the right next skill.

You're now grounded. Proceed to the skill the work actually needs.

## What This Produces

Nothing on disk. `/core` writes nothing — it is a load, not a change. Its output is a
grounded operator: one who knows the floor, carries this project's filters and floors, has
the relevant history in hand, and knows which phase they're in. State that you've grounded
and name anything that needs flagging (an empty Company Context, a stale memory, a relevant
open decision) before you continue.

## Rules

- **This skill runs first.** Before any other `keel` skill, before any code, before any
  review. No exceptions — groundedness is a Law, not a courtesy.
- **Read the actual files.** Don't act from what you remember the Laws or the context to
  say. Open them. Content-check. The whole point is to replace assumption with the source.
- **The Laws are fixed; the context is per-project.** Never carry one project's business,
  filters, or stack into another. `/core` loads *this* project's content, whatever it is.
- **Filters inform, floors end.** Keep the two straight from the start — a filter is a
  weighed yes/no; a floor is a hard stop that overrides judgment.
- **Apply the filters without needing the strategy.** You don't have to understand the
  whole business to act in its interest. Run the role question; the filter does the
  understanding.
- **If the form is empty, that's the work.** An unfilled Company Context means the harness
  can't make business-wise decisions yet. Surface it and get it filled before proceeding.

## What You Must Not Do

- **Don't hardcode any specific business into this skill.** No mission, no economics, no
  product names, no locked stack, no domain rules belong here. They live in the project's
  Company Context. This skill loads; it does not contain.
- **Don't skip it because the task "looks small."** The small task built on an un-checked
  assumption is exactly the one that violates a floor or re-opens a settled decision.
- **Don't treat memory as optional.** Skipping the READ is how an org pays for the same
  lesson twice — which Learning, the third Law, exists to prevent. We learn; we live or we die.
- **Don't override a Law or a floor here.** This skill has no authority to relax them. A
  per-project default can be overruled on the record in the decision log; the Laws and the
  domain floors cannot.
- **Don't write anything.** `/core` is read-only. The write happens at RETRO, not at
  pre-flight.
