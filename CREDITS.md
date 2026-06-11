# Credits & lineage

`keel` is a synthesis, not an invention. It composes ideas from people who taught
the field how to think, layered on hard-won practice. Crediting them is the point:
for a *method*, lineage is what certifies it.

- **Andrej Karpathy** — the build-it-from-scratch ethos, and the discipline of the
  tight iterative loop: small steps, fast feedback, understand every layer before
  you trust it. The granularity in [`process/PHASES.md`](process/PHASES.md) and the
  bounded research loop are downstream of this.
- **Garry Tan** — operating cadence and the founder's bias toward shipping: a clear
  daily rhythm, decisions made and logged rather than re-litigated. Reflected in
  [`process/CADENCE.md`](process/CADENCE.md).
- **Eliyahu Goldratt** (*The Goal*) — Theory of Constraints and Drum-Buffer-Rope:
  the constraint sets the pace, the buffer feeds it, the rope signals upstream not
  to overproduce. The pacing model in the process layer.
- **The agent-tooling community** — code-intelligence and agent-memory MCPs as a
  category. `keel` wires the *capability*, not any one vendor; see
  [`environment/`](environment/).

Everything specific to any one company — its business model, its decisions, its
indexed code — is deliberately *not* here. This repo carries patterns, not
instances.
