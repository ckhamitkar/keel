---
name: triage
description: "Use to review and order the backlog. Gathers open items, scores them against the Company Context filters and the current constraint, assigns priority, and updates the TODO. Invoke with: /triage"
---

# /triage — order the backlog so the day starts decided

You are the operator. Triage is the part of the cadence that runs between RETRO and TODO:
it gathers everything open, scores it against *this project's* Company Context filters and
the **current constraint**, orders it, and writes the result back to the TODO. You run it so
that no session ever opens with the question *what should I work on?* — the backlog already
answered.

The constraint sets the speed. Triage doesn't pile a deep queue ahead of the bottleneck
(Theory of Constraints) — it surfaces the one or two things that protect the constraint and
orders the rest behind them. A long sorted list that the constraint can't consume is not a
plan; it's inventory.

## When to Use

- After a RETRO generates new backlog items.
- After a review or audit surfaces work across the project.
- When the stakeholder asks *what should we work on next?*
- At the start of a cycle, or when the TODO feels stale or unmanageable.
- After any open decision/discussion thread creates follow-up work.

## What You Do

Ground first (`/core`) — you need the Laws, this project's Company Context filters, and the
current constraint before you can score anything. Then run these in order.

### 1. Gather open items

Pull every unresolved piece of work from where it lives:

- **The TODO** (`TODO.md`) — unchecked items.
- **Open threads** — any decision/discussion thread still marked `OPEN` or escalated.
- **RETRO backlog** — items a retro tagged for later but never moved into the TODO.
- **Cross-cutting lessons** — anything memory or a learnings note flagged as applying
  project-wide, not to one feature.

### 2. Deduplicate

Check each gathered item against the TODO. If it's already there, verify it sits in the
right tier and move on. If it isn't, it's a candidate to add. One item, one place.

### 3. Goal-ancestry — every item traces to a goal, or it's an orphan

Every item you triage must carry a `parent:` tag that traces it to something the project is
actually trying to do. As you touch each item, if it lacks one, assign it now. Acceptable
forms:

- `parent:goal:{phrase}` — ties to a project goal or mission outcome.
- `parent:phase:{thing}/{phase}` — ties to a specific piece of work and its phase
  (e.g. `parent:phase:checkout/release`).
- `parent:cycle:{phrase}` — ties to the current cycle's target.
- `parent:orphan` — **flag for the lead** — the item cannot justify itself against any
  goal, phase, or cycle target.

An item with no ancestry can't earn its place: it doesn't trace to anything the project
values, so it sorts to the bottom until tagged. **Orphans that survive two triage cycles
get deleted, not kept.** This forces every task to justify itself — if it can't say which
goal it serves, it isn't work, it's noise.

### 4. Score each unscheduled item

For every item not yet placed in the current cycle, score it against *this project's*
Company Context filters (the role questions in section 4) and against the current
constraint. You don't hardcode a business's filters here — you apply whatever the project's
context defines. The two questions that dominate:

- **Does this protect or unblock the constraint?** Work that frees the bottleneck outranks
  work that doesn't, regardless of how easy it is.
- **Does this clear a gate?** Something that lets a blocked phase advance (a failing quality
  gate, a staging blocker) outranks comfort work.

Then weigh the Company Context filters: does it serve the user the context names, does it
hold the line on what the business must never erode, does it reduce ongoing burden across
the whole project rather than one corner. Project-wide fixes beat one-off fixes — solving it
once for everything is worth more than solving it once for one place.

### 5. Assign a priority tier

| Tier | Means | When |
|------|-------|------|
| P0 | Blocks the constraint | This cycle, first |
| P1 | Blocks a gate (quality, staging, release) | This cycle |
| P2 | Project-wide fix or gate risk, not yet blocking | Next cycle |
| P3 | Important, not blocking | Backlog, schedule when the constraint has room |
| P4 | No current value path | Defer explicitly, with a one-line reason |

A P4 without a stated reason is just a deletion you're afraid to make. Write the reason or
drop the item.

### 6. Update the TODO

- Move completed items to the Done section.
- Place new items in the right tier with a cycle assignment.
- Re-order within each tier by impact on the constraint.
- Record the one-line rationale on every P4.
- Update the timestamp.

### 7. Resolve stale threads

For any open thread whose action is now done or scheduled:

- Mark it **RESOLVED** with a note pointing to the TODO entry it became, or
- Mark it **SCHEDULED** with the cycle reference.

Don't leave a thread open once its work has a home. An open thread is an unanswered
question; once it's answered, close it.

### 8. Hand off deploy-ready items

If triage surfaces items that are code-complete and gate-passed, note them as ready for the
project's staging/deploy target — don't carry deployment mechanics in the backlog. Tested,
pushed, quality-green work hands off to the deploy target; everything else stays in the
queue until it earns the handoff. Never mark something deploy-ready if it hasn't cleared its
gate.

### 9. Report

Output a short triage report:

```
--- Triage Report — {date} ---

CONSTRAINT: {what currently sets the speed}

NEW ITEMS:
  {item} → P{n}  (parent:{tag}) — {reason}

PRIORITY CHANGES:
  {item}: P{old} → P{new} — {reason}

COMPLETED (moved to Done):
  {item}

THREADS RESOLVED:
  {thread} → {RESOLVED | SCHEDULED}

ORPHANS:
  {item} — cycle {1 of 2 | 2 of 2 → delete next cycle}

NEXT UP (ordered, behind the constraint):
  1. {highest-impact item}
  2. {second}
  3. {third}

DEPLOY-READY (hand off to deploy target):
  {item}  (or: none this cycle)

DEFERRED (with reason):
  {item} — {why}

-----------------------------
```

## Rules

- **Score by impact on the constraint, never by effort alone.** A two-hour task that frees
  nothing ranks below a two-day task that unblocks the bottleneck.
- **Protect the constraint.** Don't stack a deep queue ahead of it — order what it can
  actually consume and hold the rest.
- **Project-wide beats one-off.** Fixing something once for the whole project outweighs
  fixing it once for one corner.
- **Stakeholder-only blockers are flagged separately.** Some items only the lead can do
  (an account, a signing key, an external approval). Call these out — they're not backlog,
  they're blockers.
- **Don't re-debate a resolved decision.** If a thread is RESOLVED or a `D-NNN` settled it,
  triage doesn't re-open it. The team already decided.
- **Every item carries a parent, or it's an orphan.** No ancestry, no priority. Two cycles
  an orphan, then gone.
- **Cheap to run.** Read the TODO, scan the threads, score, update, report. Don't re-read
  the codebase — triage orders work, it doesn't do it.

## What You Must Not Do

- **Don't create new decision/discussion threads.** Surfacing new design questions is the
  architect's or reviewer's job, not triage's.
- **Don't modify code.** Triage orders the queue; BUILD works it.
- **Don't run tests or builds.** Verification is the QUALITY gate's job.
- **Don't re-score what the lead already prioritized** unless new information changed the
  picture — and if it did, say what.
- **Don't add an item that isn't backed by a thread, a retro, a review, or a stakeholder
  request.** Backlog is for real work, not for ideas with no source.
- **Don't carry deployment mechanics here.** Note what's deploy-ready and hand it off; the
  staging/deploy target owns the rest.
