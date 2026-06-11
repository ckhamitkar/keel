# Code-intelligence MCP — the maps

**Capability, not vendor.** `keel` requires a code-intelligence service exposed over MCP;
it does not require a specific one. Any tool that indexes the codebase into a queryable
graph of symbols, edges, and files will do.

## What it provides

A senior's superpower in an unfamiliar codebase is a *mental map* — they know where things
live and what's connected to what. A junior doesn't have it and takes weeks to build it.
The code-intelligence MCP hands that map over on day one. Typical queries:

- *What is the symbol X, and where is it defined?*
- *What calls this? What does this call?*
- *What would changing this break?* (blast radius)
- *Where does the work for feature Y actually live?*
- *Show me these related symbols' source at once.*

Answered from a pre-built index in milliseconds — not a week of grep-and-read. This is what
lets a new operator *navigate* like they've been here for months.

## The seam

The harness ships the **wiring**, never the index. The index is built from *your* code and
stays in *your* environment — it is not part of this repo and never travels with it. Point
the tool at the repo at install time (step 4 of [`INSTALL.md`](INSTALL.md)); the map is
yours.

## Wiring (sketch)

1. Install the code-intelligence MCP server of choice.
2. Register it with the agent runtime (the standard MCP server config).
3. Index the repo; confirm the index is ready before relying on it.
4. Convention: **consult the graph before writing or editing code, not during.** For
   "does X exist / where is X / how does Y work," ask the index first — it already did the
   search a grep-and-read loop would repeat.

> Grep is the fallback for when the index isn't built or doesn't cover something — not the
> default. The default is: ask the map.
