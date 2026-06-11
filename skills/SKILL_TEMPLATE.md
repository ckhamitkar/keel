# SKILL_TEMPLATE — the anatomy of a keel skill

A skill is a **verb**: one workflow an operator runs to move work through a phase or a beat
of the cadence. It is not a document to read — it is instructions to *execute*. This file is
the form. Copy it to `skills/<name>/SKILL.md`, fill it, keep your fill yours.

A good skill removes decisions. It tells the operator exactly what to do, what blocks them,
and where the work goes next — so a junior or an agent can run it on day one without having
earned the scars. Match keel's voice: opinionated, second-person, positions not surveys,
short declaratives. No padding, no ceremony.

---

## The form

```markdown
---
name: <name>
description: "Use when <trigger>. <one line of what it does>. Invoke with: /<name>"
---

# /<name> — <Title>

<One or two sentences: the failure mode this skill exists to prevent, stated sharply.
Why running this beats not running it.>

## When to Use

- <Concrete trigger>
- <Concrete trigger>

**When NOT to use it** — <the boundary; rigor proportional to reversibility. Say what this
skill is *not* for, so it isn't run as ceremony.>

## What You Do

1. **<Step>.** <What to do, and the floor it must respect.>
2. **<Step>.** <...>
3. **<Step>.** <...>

## What It Produces

<The concrete artifact or state change — a verdict, a file, a gate result, a commit.
What the next operator/phase reads.>

## Rules

- <A non-negotiable for this skill, tied to a Law or a gate.>
- <...>

## What You Must Not Do

- <The adjacent skill's job — name it, so this skill stays in its lane.>
- <The shortcut that breaks a floor.>
```

---

## Conventions every skill follows

**Frontmatter.**
- `name` — lowercase, the invocation (`/<name>`).
- `description` — starts with "Use when…", ends with "Invoke with: /<name>". This is what a
  dispatcher reads to decide relevance, so front-load the trigger and the keywords.

**Hook into keel's vocabulary — don't reinvent it.** A skill earns its place by composing the
substrate, not duplicating it:
- **Phases** ([`../process/PHASES.md`](../process/PHASES.md)) — name the phase the skill serves;
  hand off to the next one explicitly at the end.
- **Gates** ([`../process/GATES.md`](../process/GATES.md)) — return **GREEN / YELLOW / RED** where
  the skill reviews work. A YELLOW always carries a logged caveat and a revisit trigger.
- **Filters vs Floors** — Filters (the Company Context per-role questions) *inform*; Floors
  (deterministic safety rules) *end* a decision. Never let a skill YELLOW a floor.
- **Company Context** ([`../constitution/COMPANY_CONTEXT.template.md`](../constitution/COMPANY_CONTEXT.template.md))
  — score against *the project's* filters; never hardcode a specific business's answers.
- **Decision log** ([`../process/DECISION_LOG.md`](../process/DECISION_LOG.md)) — log overrules,
  YELLOWs, and choices worth not re-opening, in `D-NNN` format with a *Revisit-when* trigger.
- **Memory** ([`../memory/HOW_MEMORY_WORKS.md`](../memory/HOW_MEMORY_WORKS.md)) — a skill that
  starts work reads memory at pre-flight; a skill that finishes work writes it at retro. Record
  only what would cost the next operator real time or harm to rediscover.
- **The Laws** ([`../constitution/LAWS.md`](../constitution/LAWS.md)) — Protection, Sovereignty,
  Learning, Interoperability. A skill never invents a rule that contradicts them.

**Stay in your lane.** Each skill owns one verb. The `What You Must Not Do` section names the
adjacent skills' jobs so responsibilities don't blur — the Interoperability Law in miniature:
prefer composing the shared skill over duplicating its work inside yours.

**Stack-agnostic.** keel takes no position on language, framework, or platform. Refer to "the
project's locked stack," "the project's test command," "the deploy target" — never a specific
tool. The stack is the project's choice, logged once as a decision.

**Optional sub-files.** A skill that needs reference material or evaluation cases can add
`skills/<name>/references/` or `skills/<name>/evals/` beside its `SKILL.md`. Keep the `SKILL.md`
itself the runnable spine; push bulk to sub-files so the verb stays scannable.

**Forms ship, content stays.** The skill you publish encodes the *method*. The judgment you've
loaded into your private copy — your domain heuristics, your shortcuts, your hard cases — is
your fill, and it doesn't travel with the repo.
