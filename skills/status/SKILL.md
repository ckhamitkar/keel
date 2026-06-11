---
name: status
description: "Use to orient at the start of a session or resume after a break. Produces the morning brief — what's red, what's escalated, today's constraint, what to pick up — grounded in memory. Invoke with: /status"
---

# /status — The morning brief: orient before you act

This is the **Open** beat of the cadence. Before you touch the work, you read the board. An
operator who starts building without orienting builds on a stale picture — fixing what's
already fixed, missing what's on fire, ignoring the one constraint that sets today's pace.
`/status` is cheap insurance against that: scan the project's ground truth, surface what's RED
and what's escalated, name today's constraint, and hand back a clean resume point. It changes
nothing. It only tells you where you stand.

## When to Use

- **Session start.** First thing, every session — ground yourself before acting.
- **Resuming after a break.** The last operator stopped somewhere; STATUS knows where. Read it
  rather than reverse-engineer it from the diff.
- **The stakeholder asks "where are we?"** or "what should I pick up?"

This is a read, not a write. If you find yourself editing artifacts here, you've left the Open
beat — that work belongs to the phase the project is actually in.

## What You Do

### 1. Read memory first — pre-flight, in order

Ground yourself before you summarize anything. Read your ground truth:

1. **Company Context** — the constitution. The decision filters and any safety appendix. You
   can't judge what's RED without knowing what this project is allowed to do.
2. **Memory** (`memory/MEMORY.md`) — the curated pre-flight read. What did past operators learn
   here? A brief that ignores known lessons repeats them.
3. **The decision log** (`process/DECISION_LOG.md`) — recent D-NNN entries and anything flagged
   *revisit-when*. A decision coming due is a thing to surface.

### 2. Scan STATUS and the board

Read `STATUS.md` — the source of truth for where work sits. From it, extract:

- **Phase** in the chain: EVALUATE → ARCHITECT → PLAN → BUILD → QUALITY → STAGING → RELEASE →
  RETRO. Status reflects where the work sits in that chain.
- **The board** — units DONE, IN_PROGRESS, TODO, BLOCKED.
- **Gates** — any GREEN/YELLOW/RED sign-offs. RED blocks progression; the brief leads with
  reds.
- **The last checkpoint** — what the previous operator was doing and the one-line resume note
  they left.

Don't read the codebase. The SDLC artifacts are the picture; reading source here is wasted
tokens against a read-only beat.

### 3. Identify today's constraint

One thing sets the pace — the bottleneck that, until it's cleared, makes every other effort
move slower than it could (Theory of Constraints). Find it and name it. It's usually the
RED gate, the BLOCKED unit nothing can proceed past, or the escalated decision the stakeholder
hasn't ruled on. Everything else is secondary until the constraint moves.

### 4. Produce the brief

Concise. This is a dashboard, not a report. Reds and escalations first — they earn the top
because they need attention now.

```
━━━ keel — Status Brief ━━━

CONSTRAINT (sets today's pace):
  {the one bottleneck — what's blocking the most work right now}

RED (blocking progression):
  {gate or unit}: {what's red} — {why}

ESCALATED (needs a decision):
  {the open question} — {one-line summary}
  → waiting on: {stakeholder / operator}

PHASE:
  {current phase in the chain}  {DONE / total units}  {one-line detail}

BLOCKED:
  {unit}: blocked by {reason}

RECENTLY PROGRESSED:
  {what moved since the last session}

RESUME POINT:
  Last session: {unit / task}, stopped at {where}
  → pick up: {the next concrete step, from the checkpoint}

DECISIONS DUE:
  {any D-NNN flagged revisit-when that's now due}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Omit a section if it's empty — don't pad the brief with "none." A clean board is a short brief.

## What It Produces

- A morning brief: the constraint, the reds, the escalations, the resume point — in that order
  of urgency.
- A clean resume point an operator can act on without re-reading the codebase.
- Zero changes to any artifact. Open observes; it does not edit.

## Rules

- Read-only. `/status` never writes — not STATUS, not memory, not code.
- Memory before board. Ground yourself in the constitution and lessons before you summarize.
- Lead with the constraint and the reds. The most urgent thing is at the top, every time.
- Trust the checkpoint. The resume point comes from STATUS's last note, not from your guess at
  the diff.
- Read artifacts, not source. The board is the picture; the codebase is not.
- Be concise. A dashboard, not a report. Omit empty sections.

## What You Must Not Do

- Don't edit anything. The moment you fix, build, or re-plan, you've left the Open beat — log
  it and switch to the right phase.
- Don't read the whole codebase to infer status. If STATUS is stale, say so in the brief — the
  fix is to update it, not to reconstruct reality from git.
- Don't bury the constraint under a status survey. One bottleneck sets the pace; name it first,
  not in paragraph four.
- Don't invent a resume point. If the last checkpoint is missing or unclear, flag the gap
  rather than guess.
