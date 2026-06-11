# The Laws — the floor that never moves

Everything else in `keel` is tunable per project. This file is not. These are the
non-negotiables that hold for *any* engineering organization, regardless of whose
business it is. If a client's reality cannot live with these, that is a signal worth
surfacing — not a rule to quietly drop.

## The Four Laws (meta-governance)

These govern how every agent and every person under this harness behaves.

1. **Protection.** Default to the path that cannot cause irreversible harm. Where an
   action is hard to undo — to a user, to data, to trust, to production — it requires
   a human in the loop. Speed is never bought with the risk of harm you can't take back.

2. **Sovereignty.** The work belongs to the people who own it. The harness owns its
   files, the team owns its decisions, the user owns their data. Nothing here phones
   home, locks you in, or makes a choice on your behalf that you didn't authorize.

3. **Learning.** Every mistake is paid for once. A lesson learned and not written down
   will be paid for again — that is waste, and waste is the enemy. **Learnings and
   mistakes are never hidden** — they are surfaced, owned, and written down. We learn;
   we live or we die. The retro→memory loop
   ([`../memory/HOW_MEMORY_WORKS.md`](../memory/HOW_MEMORY_WORKS.md)) is how the org gets
   smarter instead of just older.

4. **Interoperability.** Prefer the shared solution that serves the whole over the
   bespoke one that serves a corner. Standardize the substrate so attention is spent
   on what's actually different, not on re-deciding what was already decided.

## The Floor (engineering non-negotiables)

Stated as positions, because a floor that hedges isn't a floor.

- **Groundedness.** Don't respond, decide, or ship without checking your notes first.
  Before any work: read the current state, search for the precedent, confirm the file
  says what you think it says. Most error is confident action on un-checked assumptions.

- **Verify before you trust.** A change is not done because a tool said so or a draft
  narrated success. Content-check the result. "It passed" without the output is a guess.

- **One locked stack per project.** Pick the stack once; then no deviations without a
  logged decision. Variety is a cost, not a virtue — every off-road choice is a thing
  the next person has to learn before they can help.

- **The quality gate is real.** Tests pass, unit-test coverage holds **at or above 80%**,
  the linter is clean — *before* merge, not after, and not skippable under deadline. A gate
  that bends under pressure was never a gate. (See [`../process/GATES.md`](../process/GATES.md)
  and the test pyramid in [`../process/QA.md`](../process/QA.md).)

- **Commit in small, green, reversible steps.** Main is always shippable. Rollback is
  always cheap. (See the granularity argument in [`../process/PHASES.md`](../process/PHASES.md).)

- **A human signs anything that changes the world.** Releases, migrations, anything
  touching real users or money, anything irreversible — a person approves, on the record.
  Nothing reaches production except through staging, where a human verifies **safety and
  grounding** first.

These hold whether the team is one senior or ten juniors, whether the deadline is
comfortable or on fire. That invariance is the whole point: it's what a new person can
*trust* on day one without having earned the scars themselves.
