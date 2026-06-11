---
name: release
description: "Use when work has passed QUALITY and is ready to ship. Deploys to staging, runs the human safety-and-grounding gate, then promotes to production on human sign-off. Invoke with: /release"
---

# /release — Promote to production, behind the human gate

Shipping is the moment the harness touches the real world. Everything before this was
reversible — a branch, a draft, a green test. Production is not. So `/release` is built
around one Law: **a human signs anything that changes the world, and nothing reaches
production except through STAGING.** The machine earns the artifact's way to staging on the
automated gates; a person then verifies it's *safe* and that it's *true* before it goes live.

This skill runs two phases of the chain:

- **STAGING** — deploy to a staging environment, then the human safety-and-grounding gate.
- **RELEASE** — promote staging → production, once that gate has signed off. Release Manager + human.

Two kinds of step live here:

- **AUTO** — you run these without asking.
- **HUMAN GATE** — you stop, present the result, and wait for a person to sign off on the record.

Never skip a HUMAN GATE. Reaching production without one is RED — the always-RED floor, not a preference.

## When to use

After QUALITY, and only after. QUALITY answers *is the code correct* — tests green, coverage
at or above 80%, linter clean, no secret in the diff, no known bug in the shipped path. A
single RED there means there's nothing to release yet; send it back. `/release` does not
re-litigate correctness — it assumes the machine already proved it, and turns its attention
to the two things a machine can't sign for: safety and truth.

If you find yourself fixing a failing test here, you're in the wrong phase.

## What you do

1. **Pre-flight — confirm QUALITY passed.** Pull the latest; never release from a stale
   branch. Read STATUS.md. Every QUALITY review role must be GREEN (a logged YELLOW is fine —
   it's a bounded, recorded caveat; a RED is not). If anything is RED, stop and name the
   blocking role. The gate that lets a RED through was never a gate.

2. **Clean-tree gate (HARD — blocks release).** Refuse to build a release artifact from a
   dirty working tree:

   ```bash
   if [ -n "$(git status --porcelain)" ]; then
     echo "DIRTY WORKING TREE — refusing to build a release artifact."
     git status --short
     echo "Commit intentional changes, stash WIP, or .gitignore what shouldn't be tracked. Then re-run."
     exit 1
   fi
   ```

   No override flag. A production artifact must trace to a git SHA — otherwise the thing that's
   live in the world exists only on someone's disk, one mistake away from un-rebuildable.
   Cheap reversibility is a Law; this is where it's enforced.

3. **Build the release artifacts (AUTO).** Produce the release build the project's locked
   stack defines — the deployable artifact, versioned, reproducible from the committed source.
   Record the version and the SHA it came from. The stack is the project's; keel takes no
   position on *how* you build, only that the output traces to source.

4. **Deploy to STAGING (AUTO).** Push the artifact to the staging environment — a faithful
   stand-in for production where a person can exercise the real thing before real users can.
   Staging is not optional and not skippable: it's the only road to production. Confirm the
   deploy succeeded and the staged build is reachable before presenting anything.

5. **HUMAN GATE — safety.** Stop. A person verifies, on staging, that nothing here can cause
   irreversible harm: the domain's safety floors fire (from the Company Context safety
   appendix), destructive paths require confirmation, the irreversible stays gated behind a
   human. The machine already checked correctness; the person checks that *correct* and *safe*
   are not the same thing. Wait for an explicit sign-off.

6. **HUMAN GATE — grounding.** A person verifies the staged build is *true*: it does what it
   claims, the outputs are accurate against reality, nothing is confidently wrong. This is the
   "check your notes" floor applied to the whole product, not a single change. Wait for sign-off.

7. **RELEASE — promote staging → production (HUMAN GATE).** Only after both gates have signed
   off: promote the *same* staged artifact to the deploy target. Present the promotion summary
   — version, SHA, what's changing, what it touches — and ask for the final go. On *yes*, the
   Release Manager promotes; the human's approval is what authorizes it, on the record. Promote
   the artifact that was verified — never rebuild between staging and production.

8. **Record the decision.** Log the release in `process/DECISION_LOG.md` as a D-NNN entry:
   version, SHA, who signed the safety and grounding gates, the date. This is the on-record
   human signature the Law requires — not a courtesy, the artifact.

9. **Update STATUS and hand off to RETRO.** Set the phase, log the released version, commit
   (`chore: release vX.Y.Z`). Then prompt: *"Live. Run /retro to capture what we learned —
   surface any release issues now, before they're forgotten."* RETRO writes to memory after
   release, so the next one is paid for once.

## What it produces

- A release artifact, versioned and traceable to a committed SHA.
- A staged deploy, verified by a human for safety and grounding.
- A production deploy of that same verified artifact.
- A D-NNN decision-log entry recording the version, the SHA, and the human sign-offs.
- STATUS on RELEASE, a clean commit, and a hand-off to RETRO.

## Rules

- **Nothing reaches production except through STAGING.** No direct-to-prod path exists, and
  building one is RED.
- **A human signs the safety gate and the grounding gate** — both, on the record, before any
  promotion. The machine checks correctness; the person checks safe-and-true.
- **Promote the verified artifact.** What ships to production is the exact build a human
  signed off on staging — never a rebuild, never "it's basically the same."
- **Clean tree or no build.** Every production artifact traces to a SHA. No override.
- **YELLOW ships with a caveat; RED does not ship.** A logged QUALITY YELLOW is fine here. A
  RED — including reaching prod without the staging gate — stops the line regardless of who's
  waiting.
- **The release is a logged decision.** D-NNN, every time. An unlogged ship makes the org lie
  to itself about what's live.
- Don't pad. Build, stage, gate, promote, record, hand off.

## What you must not do

- Don't deploy straight to production, "just this once," for any deadline or any seniority.
  The always-RED floor doesn't bend under pressure — that's the entire point of it.
- Don't sign the human gates *for* the human. You present; a person decides. Approving on
  their behalf is the one thing this skill exists to prevent.
- Don't rebuild between staging and production. A fresh artifact is an unverified artifact.
- Don't re-run QUALITY's checks as the release gate. Correctness was proven upstream; here you
  verify safety and grounding, which a green test suite cannot.
- Don't fix failing tests or chase coverage here — that's a RED kicked back to QUALITY, not a
  release task.
- Don't skip the decision-log entry because the release "went fine." The record is the
  signature; no record, no sign-off.
- Don't touch the deploy target before the gates clear. Staging first, human next, production last.
