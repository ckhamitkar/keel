# Gates — what blocks a ship

A gate is a point where work is reviewed and can be stopped. `keel` has two kinds, and the
difference matters:

- **Filters** *inform* a decision — the Company Context questions a reviewer weighs.
- **Floors** *end* a decision — deterministic rules that override judgment every time.

Floors sit above everything, including the model and the senior. Filters live inside the
QUALITY gate.

## The QUALITY gate: GREEN / YELLOW / RED

At the QUALITY phase, each review role inspects the work *in parallel* and returns one of:

- **GREEN** — ships. Meets the bar on this role's concern.
- **YELLOW** — ships *with a logged caveat*. A known, bounded compromise, written into the
  decision log with its revisit trigger. Not a silent debt.
- **RED** — blocked. Does not advance until resolved. No override by deadline, no override
  by seniority.

A single RED stops the line. This is deliberate: the gate is only real if it cannot bend
under pressure. A gate that yields to "just ship it" was decorative all along.

### What is always RED

These are not negotiable per project — they're the engineering floor from
[`../constitution/LAWS.md`](../constitution/LAWS.md), enforced here:

- Tests failing, or **unit-test coverage below 80%**. No exceptions — below 80%, no ship.
- The linter / type-checker not clean.
- A secret in the diff.
- An irreversible action with no human approval.
- A known correctness bug in the path being shipped.
- Reaching production without passing through STAGING and its human safety-and-grounding gate.

Coverage is necessary but not sufficient — see the test pyramid in [`QA.md`](QA.md): the
*shape* of the tests matters as much as the number.

### Defining RED for *your* domain

Beyond the floor, each project sets its own RED conditions from the Company Context. The
QA filter ("does this survive the real failure mode?") is where most of them come from.
Write them down so RED is objective, not a mood.

## On the time you'll be tempted to override the gate

You will be. A demo tomorrow, a customer waiting, a senior saying "we'll fix it after." The
harness's answer is the YELLOW path: if the compromise is real and bounded, take it *on the
record* with a revisit trigger — that's honest, and reversible. What you don't get is a
silent RED→ship. The discipline isn't "never compromise"; it's "never compromise in the
dark." A logged YELLOW makes the org smarter. An unlogged override makes it lie to itself.

## Floors override gates

Where the domain has irreversible-harm modes, the Company Context safety appendix defines
floors — e.g. *a crisis signal routes to a human regardless of model confidence.* A floor
is not reviewed and cannot be YELLOW'd. It fires deterministically, above the stochastic
parts of the system. This is how a fast, AI-driven pipeline stays safe: the floors are the
part that never moves.
