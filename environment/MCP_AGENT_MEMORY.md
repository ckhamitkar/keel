# Agent-memory MCP — the history

**Capability, not vendor.** `keel` requires an agent-memory service exposed over MCP — a
queryable store of the team's decisions, lessons, and context that an operator (human or
agent) can search. Any implementation will do.

## What it provides

The markdown memory ([`../memory/`](../memory/)) is the *discipline* — human-curated,
signal-dense, read linearly at pre-flight. The agent-memory MCP is the *query layer* on top:
instead of reading the whole memory, an operator asks it directly —

- *Have we hit this problem before?*
- *Why did we decide X? Is there a precedent for Y?*
- *What's the context on this subsystem that isn't in the code?*

This is what lets a new operator inherit *years of accumulated judgment* without reading
years of logs — and what stops the team re-litigating questions it already answered.

## The seam — read this twice

The harness ships the memory MCP **empty.** It fills with *your* team's decisions over time.
The contents — the actual judgments, precedents, and context — are the most valuable and
most private thing an organization has, and they **never travel with this repo.** What ships
is the mechanism and the discipline for filling it (the write-at-retro loop in
[`../memory/HOW_MEMORY_WORKS.md`](../memory/HOW_MEMORY_WORKS.md)); what stays private is
everything ever written into it.

This is the same rule as everywhere else in `keel`: **structure ships, content stays.** The
power to remember travels; the memories don't.

## Wiring (sketch)

1. Install the agent-memory MCP server of choice (it starts empty).
2. Register it with the agent runtime.
3. Wire the retro step to *write* durable items into it, and the pre-flight step to *read*
   from it — closing the flywheel.
4. Keep the curated markdown memory as the human-readable source of truth; treat the MCP as
   the index over it, not a replacement for the discipline.
