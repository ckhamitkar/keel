# How memory works — the flywheel

Memory is what stops an organization from paying for the same lesson twice. It has two
tiers and one rule.

## Two tiers

1. **Curated long-term memory** — [`MEMORY.template.md`](MEMORY.template.md). Signal-dense,
   human-reviewed, kept short. Status, key decisions, hard-won lessons, pending actions,
   the credentials needed to act. This is what a new operator reads at pre-flight to inherit
   the team's judgment in ten minutes.

2. **The daily chronicle** — [`chronicle.template.md`](chronicle.template.md). Raw,
   timestamped, written as work happens. The unfiltered log. Periodically, its durable
   content gets rolled up into the curated memory and the rest is left to history.

Optionally, both are also served through an **agent-memory MCP** (see
[`../environment/MCP_AGENT_MEMORY.md`](../environment/MCP_AGENT_MEMORY.md)) so an operator
can *query* the memory ("have we hit this before?") instead of reading it linearly. The MCP
ships empty; it fills with the team's own decisions.

## The loop

```
pre-flight:  READ memory  → ground yourself before acting
   work:     ...
   retro:    WRITE memory  → what was learned, decided, or burned on
   rollup:   curate chronicle → long-term memory; prune
```

Read at the start, write at the end. The retro is the write; the pre-flight is the read.
That's the entire mechanism by which the org learns.

## The one rule: signal, not volume

Most organizations fail memory in one of two directions — they drown in documents nobody
reads, or they remember nothing. The rule that avoids both:

> **Write down what would cost the next person real time or real harm to rediscover.
> Nothing else.**

Concretely:

- **Record:** a decision and its *why*; a bug that was non-obvious and how it was actually
  fixed; a constraint that isn't visible in the code; a precedent that should stop a future
  debate.
- **Refuse to record:** anything the code already says; anything derivable from git history;
  a play-by-play of routine work; status that's true only today. If it's not signal for a
  *future* operator, it's noise that buries the signal that is.

Keep the curated memory short on purpose — under a couple hundred lines. A memory that grows
without pruning stops being read, and a memory that isn't read isn't memory. Consolidate
ruthlessly; a smaller, sharper memory is worth more than a complete one.
