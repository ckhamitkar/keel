# Cadence — the heartbeat

The phase chain says how a *piece of work* moves. The cadence says how the *org breathes*
day to day. An organization without a rhythm is just a folder of documents. These rituals
aren't ceremony — together they form the loop that compounds judgment over time.

## The work loop

```
TODO → PLAN → BUILD → QUALITY → RELEASE → RETRO → (memory) → TODO
```

- **TODO / triage** — the backlog, and how the next thing gets chosen. Anyone can add
  (fire-and-forget). Triage scores the backlog against the Company Context filters and the
  current constraint, and orders it. You never start your day wondering what to work on.
- **PLAN → BUILD → QUALITY → RELEASE** — the phase chain ([`PHASES.md`](PHASES.md)).
- **RETRO** — the close-out. Not optional. (See below — it's the write-path into memory.)

## The daily rhythm

- **Open** — a morning brief: what's red on the board, what's escalated, what the constraint
  is today, what to pick up. (Read the memory; ground yourself before you act.)
- **Work** — pull from triage, run the loop.
- **Close** — queue what's next, run the retro on what you finished.

The shape is parameterizable — solo or team, one machine or many — but the three beats
(orient → work → close) are fixed.

## Retro is the write-path into memory

This is the single most important ritual, and the reason the cadence exists at all:

> **Pre-flight reads memory. Retro writes it.**

A session ends → the retro captures what was learned (a gotcha, a decision, a dead end) →
it rolls into the memory layer → the *next* operator reads it at pre-flight and doesn't
repeat it. That loop is how the org gets smarter instead of merely older. Skip the retro
and the memory never fills, and "we don't relitigate" quietly becomes false.

The sprint *does* the work. The retro *makes the org smarter*. The memory *keeps it smart*.
Drop any one and the flywheel stops. See
[`../memory/HOW_MEMORY_WORKS.md`](../memory/HOW_MEMORY_WORKS.md).

## Pacing: the constraint sets the speed

Throughput is governed by the one bottleneck, not by everyone working flat out (Theory of
Constraints). Identify the constraint — it might be a human reviewer, a build machine, a
single senior's attention — and pace the rest of the system to feed it without piling up
ahead of it. Working faster *upstream* of the constraint doesn't ship anything sooner; it
just grows a queue. Protect the constraint; don't drown it.
