<div align="center">

# ⚓ keel

**The installable substrate of an engineering organization.**

*An opinionated, agentic SDLC harness that stands up a Business Technologist — junior or senior — in hours.*

[![License: MIT](https://img.shields.io/badge/License-MIT-black.svg)](LICENSE)
&nbsp;[![Layers](https://img.shields.io/badge/layers-judgment·process·skills·memory·maps-555.svg)](#layout)
&nbsp;[![Status](https://img.shields.io/badge/status-v0.1-blue.svg)](#)

</div>

---

Most of what makes a group of engineers into an *organization* lives nowhere durable — it's trapped in a few senior people's heads, scattered across chat history, and a wiki nobody trusts. When the senior leaves, the org gets dumber.

`keel` is that substrate, extracted and made installable: the shared **judgment, process, memory, and maps** that let anyone — junior or senior — operate like they've been here for years, within hours of arriving.

> **Why "keel"?** A keel is the structural spine that lets a ship carry full sail without capsizing. Opinionated structure isn't what slows a team down — it's what lets it go fast without going over.

## Opinionated by design

A harness that takes no positions cannot make anyone wise; it just defers every decision back to the person least equipped to make it. `keel` takes positions — how work is sized, what blocks a release, how decisions are filtered, what gets remembered.

You can overrule any of them — *on the record, with a reason* ([`process/DECISION_LOG.md`](process/DECISION_LOG.md)). Strong spine, documented exits. A good opinion is a paved road, not a fence: it removes decisions, it doesn't add ceremony.

## What it gives a new person on day one

A senior operates on four kinds of knowledge that normally take years to accumulate. `keel` pre-installs all four:

| What a senior knows | Where `keel` puts it |
|---|---|
| 🧭 **The business** — what makes money, who we serve | [`constitution/COMPANY_CONTEXT.template.md`](constitution/COMPANY_CONTEXT.template.md) — decision-filters wired into the gates |
| ⚙️ **The process** — how work flows safely | [`process/`](process/) — phase chain, gates, cadence |
| 🧠 **The history** — what we already decided and what failed | [`memory/`](memory/) + an agent-memory MCP |
| 🗺️ **The maps** — how the system is shaped | a code-intelligence MCP ([`environment/`](environment/)) |

A junior with dev skill writes clean code. A junior whose harness *also* carries the filled-in business context is scored, on every decision, against how the business actually makes money and who it actually serves. They don't need to *understand* the business to act in its interest — **the filter does the understanding for them.**

> Install the harness, fill in the context once, and the whole team makes business-wise decisions by Tuesday.

## The verbs

Judgment, process, memory, and maps are what a new person *knows*. [`skills/`](skills/README.md)
are what they *do* — one runnable workflow per step of the chain (`/evaluate`, `/new`,
`/architect`, `/plan`, `/build`, `/quality`, `/release`, `/retro`) and per beat of the cadence
(`/core`, `/status`, `/todo`, `/triage`, `/audit`). A skill removes decisions: it tells the
operator exactly what to do, what blocks them, and where the work goes next — so a junior or an
agent can run it on day one.

[`/new`](skills/new/SKILL.md) is the deep one: a multi-agent **product factory** that scores an
opportunity against the business model stored in your repo, produces a **PRD/spec**, and — only
once a human signs off — starts the engineering layer running **spec-driven** against that spec.
A person signs at both ends: before the build begins, and again at staging before it ships. The
skills ship as neutral forms; your loaded judgment is your private fill.

## The one-hour path

| | Step | Time |
|---|---|---|
| 1 | **Read** [`constitution/LAWS.md`](constitution/LAWS.md) — the floor that never moves. | 10 min |
| 2 | **Fill in** [`constitution/COMPANY_CONTEXT.template.md`](constitution/COMPANY_CONTEXT.template.md) — your business, your per-role filters. | 20 min |
| 3 | **Skim** [`process/PHASES.md`](process/PHASES.md) and [`process/CADENCE.md`](process/CADENCE.md) — how work moves. | 15 min |
| 4 | **Wire** the two MCPs per [`environment/INSTALL.md`](environment/INSTALL.md) — code intelligence + agent memory. | 15 min |
| 5 | **Skim** [`skills/README.md`](skills/README.md), then run [`/core`](skills/core/SKILL.md) to ground — the verbs drive the rest. | — |

You are now contributing.

## Two fills, one kit

`keel` ships **forms, never answers.** The `*.template.md` files are empty schemas; the `*.example.md` files are neutral, fictional fills that show the move. Your real business model, your decisions, your indexed code, your memory contents — those live in *your* private fill and never travel with this repo.

**The structure ships; the content stays yours.**

## Layout

```
constitution/   the fixed floor + the business-context engine   (judgment)
process/        phase chain, gates, QA, cadence, escape hatch   (safety)
skills/         the verbs — one runnable workflow per phase/beat (execution)
memory/         the read-at-preflight / write-at-retro flywheel (history)
environment/    install + the two MCPs, wired and empty         (maps)
gotchas/        hard-won lessons, in a reusable format          (scar tissue)
```

---

<div align="center">

Influences acknowledged in [`CREDITS.md`](CREDITS.md) · Licensed [MIT](LICENSE)

</div>
