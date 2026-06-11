---
name: evaluate
description: "Use to decide whether an idea is worth building (the EVALUATE phase). A role panel scores it against the project's Company Context filters and returns GO/NO-GO. Invoke with: /evaluate"
---

# /evaluate — Should this exist?

EVALUATE is the first phase in the chain, and the cheapest place to say no. Everything after it
costs more — design, planning, code, the team's attention. The whole job here is to spend a few
minutes and a few tokens deciding whether the idea earns the months that ARCHITECT through RELEASE
would pour into it. A panel of role agents scores it against the project's **Company Context
decision filters** and returns a single verdict: GO, or NO-GO with the filter that killed it named.

The point isn't a vote. It's that any one role's filter can stop the idea — because each role is
bound to a real constraint, and an idea that fails the constraint shouldn't proceed no matter how
well it does on the others. EVALUATE is where the business model gets to object before anyone's
invested in being right.

## When to use

- A new idea needs scoring before it enters the chain. EVALUATE answers *should this exist*; only
  after a GO does `/new` make it real to work on.
- The project's STATUS shows phase **EVALUATE**, or the stakeholder says "evaluate this."

Run this *before* scaffolding. Scoring an idea after you've built its skeleton is grading your own
homework.

## What you do

1. **Confirm the idea.** If it wasn't passed in, ask the stakeholder for it in one or two
   sentences. Keep it tight — a fuzzy idea scores like a fuzzy idea, so sharpen it before the panel
   sees it, don't paper over it.

2. **Load the filters.** Read the project's `COMPANY_CONTEXT.md` — specifically the **decision
   filters** section, the one sharp yes/no question per role. These *are* the rubric. You score
   against whatever this project's Company Context defines, never a hardcoded business's economics.
   If the filters are blank, stop: an unfilled Company Context can't gate anything, and that gap is
   the first finding.

3. **Run the panel — roles in parallel.** Spawn a sub-agent per role. Each gets the idea plus the
   project's Company Context, applies *its own* filter, and returns a 3-4 sentence assessment ending
   in a **GREEN / YELLOW / RED** call. The roles are mutual checks — each guards one thing the others
   can't see:

   - **Architect** — soundness. *Does this hold under the project's binding technical constraint?*
     Can it be built on the project's locked stack within its limits, or does it need something the
     stack can't give?
   - **Finance** — economics. *Does this protect the unit economics the Company Context names?*
     Does it pay for itself the way this business makes money, or only under a model that isn't this
     one's?
   - **Security** — exposure. *Does this keep what the Company Context says must never be exposed?*
     What data does it touch, how sensitive, and can it leak or be abused?
   - **Design** — the user. *Does this serve the user's actual reality, not ours?* Does it fit the
     real-world constraints (device, time, literacy, trust) the Company Context describes?
   - **QA** — breakage. *Does this survive the real failure mode that hurts most?* Is the core logic
     testable to the 80% floor, and where does it break under the conditions that actually occur?
   - **User Proxy** — the user's reality. *Would this user actually use this, in their context?* Who
     opens it, when, on what, and why would they tell someone else about it?

   Add roles if the domain demands — the form is the same: a concern, bound to a constraint,
   expressed as one question. Keep each agent terse; this phase should be cheap.

4. **Synthesize.** Collect the calls. The verdict is not an average — it's a floor test against the
   filters:
   - **Any RED → NO-GO.** A RED means the idea fails a constraint the business can't afford to get
     wrong. Name the role and quote its filter. Don't smooth it over by pointing at the GREENs.
   - **YELLOWs → GO with logged caveats.** A bounded, known concern doesn't block, but it travels —
     written into the decision log with its revisit trigger, never carried silently.
   - **All GREEN/YELLOW → GO.**

5. **Log the verdict.** Write the decision to `process/DECISION_LOG.md` in `D-NNN` format — the
   question, the per-role calls, the verdict, the rationale, and a **Revisit-when** line (the
   trigger that should reopen a NO-GO, or "stable" for a clean GO). The reasoning is the part that
   compounds; the next idea in this space will reference it.

6. **Update memory and STATUS.** EVALUATE writes its result so the next operator inherits it: the
   verdict goes into curated memory, and STATUS reflects the outcome. Pre-flight reads these; this
   is where the read pays off.

7. **Hand off.** On a GO, point forward: *"Passed EVALUATE — run /new to scaffold it."* On a NO-GO,
   say what failed and why, and stop. Don't soften a NO-GO into a maybe.

## The verdict

The output is one line, and it's unambiguous:

```
GO        — <idea>. All filters clear (caveats logged: <none | D-NNN…>).
NO-GO     — <idea>. Fails <Role>'s filter: "<the filter question>". <one sentence why>.
```

A GO sends the idea to `/new` at the start of the chain. A NO-GO sends it back to whoever proposed
it, with the exact constraint it broke — so the next version can be aimed at the real problem, not
guessed at.

## Rules

- Score against *this project's* Company Context filters. Never hardcode a business's economics or
  invent a rubric — the filters are the rubric, and they're the project's, not yours.
- Any one role's RED is enough to NO-GO. The panel is a set of mutual checks, not a majority vote;
  a single failed constraint stops the idea.
- Name the failing filter. "NO-GO" without the role and its question is a verdict no one can act on.
- A YELLOW ships *on the record* — logged with a revisit trigger. A bounded compromise is fine; a
  silent one is the move the harness forbids.
- Cheap and fast. EVALUATE is the front door, not the building. A few sentences per role, one
  logged verdict, done.

## What you must not do

- Don't design the system or pick the architecture — that's ARCHITECT, two phases on. EVALUATE
  decides *whether*, not *how*.
- Don't scaffold the project — that's `/new`, and it's gated on this skill's GO. Building the
  skeleton of an unscored idea is the off-road move this phase exists to prevent.
- Don't write product code — BUILD is far down the chain.
- Don't override a RED by enthusiasm or deadline. Floors and failed filters end the decision; they
  don't bend because someone wants the idea to win.
- Don't pad the panel. Six terse assessments and a verdict, not six essays.
