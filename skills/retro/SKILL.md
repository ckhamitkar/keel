---
name: retro
description: "Use to close out finished work (the RETRO phase). Captures what was learned, surfaces mistakes, and writes them into gotchas and memory so they are never paid for twice. Invoke with: /retro"
---

# /retro — The write-path into memory

Every other phase spends the org's judgment. RETRO is the one that *replenishes* it. A
session ends — a release that was accepted, a release that was rejected, a dead end that ate
an afternoon — and the operator who lived it holds something the next operator doesn't: what
this turn actually cost, and why. RETRO is the ritual that moves that out of one head and
into the memory layer, so pre-flight reads it and nobody pays for it a second time.

This is the most important beat in the cadence, and the easiest to skip — the work feels
done, the temptation is to move on. Skip it and the memory never fills, gotchas/ stays empty,
and "we don't relitigate" quietly becomes false (see [`../../process/CADENCE.md`](../../process/CADENCE.md)).
The Law of Learning is concrete here: *every mistake is paid for once.* A lesson not written
down is paid for again — and learnings are **surfaced, owned, and written down, never hidden**
([`../../constitution/LAWS.md`](../../constitution/LAWS.md)).

## When to use

- After a release — whether it was **accepted or rejected**. A rejection is the richer retro.
- After a failure that cost real time: a build that broke, a fix that didn't, a wrong turn.
- After any "we should have known this" moment, regardless of outcome.
- At the close of any meaningful session — RETRO is the close beat of the daily rhythm.

If nothing was learned that a future operator would re-derive, the retro is short — say so and
stop. Most sessions have at least one thing worth a line.

## What you do

1. **Gather what happened.** From the session, or from the operator: *what happened* (the
   rejection, the break, the dead end, the clean ship); *what it cost* (time burned, a release
   delayed, harm avoided); *what should have been done differently* — or, on a win, what's
   worth locking in so it repeats. Name the mistake plainly. A retro that launders a failure
   into a neutral "learning" has already failed the Law of Learning — surface it, own it.

2. **Extract the durable lessons.** Separate signal from log. The test is one question:
   *would the next operator lose real time or take real harm rediscovering this?* If yes, it's
   a lesson. If it's something the code already says, something git history shows, or status
   that's true only today — it is **not** a lesson, and recording it just buries the lessons
   that are (the one rule, [`../../memory/HOW_MEMORY_WORKS.md`](../../memory/HOW_MEMORY_WORKS.md)).

3. **Write the gotchas + memory.** This is the write itself — the whole point of the phase.

   - **gotchas/** — for a hard-won, reusable lesson (scar tissue), add an entry in the
     [`../../gotchas/`](../../gotchas/) format: **Symptom / Cause / Fix / Class**. Write the
     *symptom* in the words someone will type when they're stuck — searchability is the point.
     A session can produce several; write them all.
   - **Curated memory** — fold the signal-dense version into `memory/MEMORY.md`: a status
     change, a hard-won lesson, a pending action, a precedent that should stop a future debate.
     Short lines. This is what the next operator reads at pre-flight.
   - **Chronicle** — append the raw, timestamped account to `memory/chronicle.md`: what was
     done, what shipped, what was learned, what's blocked, what's next. The unfiltered log;
     curated memory gets the distilled version, the chronicle keeps the detail.
   - **Decision log** — if the session made a call worth not re-opening (an override, a YELLOW
     taken at QUALITY, a path chosen between real alternatives), log it in
     [`../../process/DECISION_LOG.md`](../../process/DECISION_LOG.md) as `D-NNN` with its
     **Revisit-when** trigger.

   If a lesson has now recurred, that's a signal in itself: a gotcha that didn't prevent the
   repeat wants promoting — into a checklist item, a gate condition, or a deterministic check
   that blocks rather than reminds. A lesson paid for twice should be made impossible to pay a
   third time.

4. **Prune.** Curated memory earns its keep by staying short — under a couple hundred lines.
   While you're in it, consolidate: collapse stale lines, drop status that's no longer true,
   fold duplicates together. A memory that grows without pruning stops being read, and a memory
   that isn't read isn't memory. A smaller, sharper memory is worth more than a complete one.

What it produces: one or more **gotchas/** entries, an updated **memory/MEMORY.md**, a
**memory/chronicle.md** append, and — where a call was made — a **D-NNN** in the decision log.
Together these are the inheritance the next pre-flight reads.

## Rules

- RETRO is not optional. The close-out is part of the loop, not a courtesy after it.
- Surface mistakes; never hide them. A retro that hides the failure breaks the Law of Learning
  at its root — the whole org loses the lesson to protect one ego.
- Record only what would cost the next operator real time or harm to rediscover. Refuse to
  record what the code or git already says.
- Write the gotcha symptom in the words someone will type when stuck. If it can't be found, it
  wasn't written down.
- Keep curated memory short and prune as you write. The chronicle holds the volume; MEMORY.md
  holds the signal.
- A lesson that recurred gets promoted, not just re-logged. Twice is a system problem.

## What you must not do

- Don't skip the write. A retro that "captured the learning" in conversation and wrote nothing
  to gotchas/ or memory/ captured nothing — the context will be compacted and the lesson lost.
- Don't launder a failure into a tidy neutral. Name the mistake; that's what makes it payable
  once instead of forever.
- Don't dump the play-by-play into curated memory. Routine work, today-only status, and
  anything derivable from git is noise that buries the signal.
- Don't let MEMORY.md grow unpruned. An unread memory is not memory.
- Don't re-litigate a logged decision here. If it has a `D-NNN`, it's settled unless its
  Revisit-when trigger fired.
- Don't pad. Gather, extract, write, prune — then stop.
