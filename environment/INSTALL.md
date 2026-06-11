# Install — standing up a new operator in an hour

The goal of this file is concrete: a talented person who has never seen your codebase is
contributing, well, within an afternoon. Not because they're brilliant — because the
substrate did the carrying.

## Prerequisites

- The project's agent runtime / CLI of choice.
- A code-intelligence MCP and an agent-memory MCP (see the two files beside this one). Any
  vendor; `keel` wires the *capability*, not a brand.

## The one-hour path

1. **Clone the harness into the project.** It lives alongside the code, as files the team
   owns — nothing phones home (Law of Sovereignty).

2. **Read [`../constitution/LAWS.md`](../constitution/LAWS.md).** Ten minutes. This is the
   floor you can trust without having earned the scars.

3. **Confirm the [`../constitution/COMPANY_CONTEXT.template.md`](../constitution/COMPANY_CONTEXT.template.md)
   is filled.** If you're the first in, fill it — twenty minutes with whoever knows the
   business. If it's already filled, read it. This is where you inherit *why the company
   does what it does*, compressed into five decision-filters you can apply immediately.

4. **Index the code.** Point the code-intelligence MCP at the repo
   ([`MCP_CODE_INTELLIGENCE.md`](MCP_CODE_INTELLIGENCE.md)). Now you can ask *where does X
   live, what calls it, what breaks if I change it* — the senior's mental map, on tap.

5. **Connect memory.** Wire the agent-memory MCP ([`MCP_AGENT_MEMORY.md`](MCP_AGENT_MEMORY.md))
   and read [`../memory/MEMORY.template.md`](../memory/MEMORY.template.md). Now you inherit
   the team's accumulated judgment and won't re-litigate settled questions.

6. **Skim [`../process/PHASES.md`](../process/PHASES.md) and
   [`../process/CADENCE.md`](../process/CADENCE.md).** You now know how work moves and what
   blocks it.

That's the install. You have the business, the maps, the history, and the process. You're a
contributor — and, with the filters doing the understanding for you, a *business-wise* one.

## What "installed" means

The test isn't "the files are present." It's: **can a new person make a decision that
protects the business, on day one, without being told the strategy?** When the answer is
yes — because they applied a filter and it carried the understanding — the harness is
installed.
