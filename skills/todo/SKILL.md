---
name: todo
description: "Use to capture backlog items cleanly. Anyone can add fire-and-forget; each item carries a goal-ancestry tag (or is flagged an orphan) and feeds /triage. Invoke with: /todo"
---

# /todo — capture the item without breaking stride

A backlog is only useful if adding to it is frictionless. `/todo` is the cheap, fire-and-forget
write side of the backlog: you have an idea mid-build, you drop it, you keep working. It does not
plan, score, or schedule — that's `/triage`'s job, later. Its one discipline is that every item
it writes carries a **goal-ancestry tag** tracing it back to a project goal, phase, or sprint —
or is marked an orphan for review. That single tag is what keeps the backlog from rotting into a
junk drawer: each task has to justify why it exists before it earns a line.

> A clean backlog isn't one that's short. It's one where every item can name the goal it serves.

## When to Use

- Any time — mid-build, mid-review, mid-anything — when you spot work that shouldn't be done now
  but shouldn't be lost either. Drop it and return to what you were doing.
- When the operator (you, an agent, or the person driving the agent) says "add this to the
  backlog," "don't forget to…," or names a follow-up that's out of scope for the current task.
- This is the **write** side of the TODO → PLAN → BUILD → QUALITY → RELEASE → RETRO → TODO
  cadence. Anyone can add here; `/triage` scores and orders it later. Do not reach for this when
  you need to *prioritize* — that's `/triage`.

## What You Do

You are the operator. Keep it to three steps and a one-line confirmation. Speed is the point.

1. **Capture the item.** Take the description as given. Don't expand it into a spec, don't solve
   it, don't second-guess whether it's worth doing — capture is not curation. One quick grep of
   `TODO.md` for the obvious keywords first: if a near-identical item already exists, say so and
   stop rather than adding a duplicate.

2. **Tag its goal-ancestry.** Every new item must carry exactly one `parent:` tag tracing it to
   the project's goals or its current work. Pick the tightest fit:
   - `goal:{short-phrase}` — ties to one of **this project's goals** from the Company Context
     (e.g. `goal:reduce-onboarding-drop-off`).
   - `phase:{component}/{phase-or-feature}` — ties to a specific component's phase or feature
     goal (e.g. `phase:checkout/release`, `phase:auth/fix-token-refresh`).
   - `sprint:{short-phrase}` — ties to the active sprint target (e.g. `sprint:w17-rollout`).
   - `parent:orphan` — only when no goal honestly fits. Flag it in your reply so `/triage` can
     decide. An item that can't name an ancestor probably doesn't belong in the backlog; the
     orphan tag makes that visible instead of burying it.

3. **Place it in TODO.md.** Read `TODO.md`, drop the new line in the right section in the
   standard format, and stop. Touch only the line you're adding — do not re-sort, re-score, or
   edit any other item; that's `/triage`'s job. Don't touch the file's timestamp; `/triage` owns
   it.

Then confirm in **one line** — `Added: {item summary} (parent:{tag})` — and nothing more. The
operator is mid-flow; don't break their concentration.

## The Item Format

```
- [ ] **{Component}: {Description}** — {context, if any}. `parent:{tag}`
```

The component prefix says *where*, the description says *what*, the optional context says *why
now*, and the `parent:` tag says *which goal earns it a line*. That's the whole contract.

## Rules

- **Fast.** Read, add one line, confirm. This is fire-and-forget; if it takes real deliberation,
  you're doing `/triage`'s job in the wrong skill.
- **Don't triage.** Just capture, tag, place. `/triage` scores and schedules.
- **Goal-ancestry is mandatory for new items.** Every new line carries a `parent:` tag (or
  `parent:orphan`, flagged). This rule is **new-only** — do not retroactively tag old items;
  `/triage` folds ancestry into its re-score pass as it touches them.
- **Orphans are visible, not hidden.** An item with no honest ancestor gets `parent:orphan` and a
  note in your reply — never a forced or invented tag. Orphans that survive two triage cycles get
  deleted; that pressure is the point.
- **Don't duplicate.** Grep first. If it's already there, point at it.
- **Don't modify other items.** Touch only the new line. No re-sorting, no re-scoring.
- **If genuinely ambiguous, ask ONE question** — "does this serve {goal} or is it an orphan?" —
  then add based on the answer. One question, not an interview.
- **Forms ship, content stays.** The `parent:` tags resolve against *this* project's goals from
  the Company Context decision filters, not a generic template.

## What You Must Not Do

- **Don't score or prioritize.** No P0/P1, no sprint assignment, no ordering. Capture is not
  triage; pretending otherwise corrupts both.
- **Don't solve the item.** A TODO is a pointer to future work, not the work. If you find
  yourself designing the fix, stop and just write the line.
- **Don't expand scope.** Capture what was said. One item in, one item written.
- **Don't invent a parent to dodge the orphan flag.** A false ancestor is worse than an honest
  orphan — it hides the question instead of surfacing it.
- **Don't re-sort or rewrite the backlog.** You add a line. Everything else is `/triage`.
- **Don't pad.** Capture, tag, place, confirm. Then return the operator to their flow.
