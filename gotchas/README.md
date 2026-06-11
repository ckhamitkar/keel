# Gotchas — hard-won lessons, in a reusable format

Scar tissue is an asset if it's written down. This is where lessons that cost real time get
recorded so they're paid for exactly once (the Law of Learning, made concrete). Most of a
team's gotchas are specific to its own stack and belong in its *private* memory — this file
holds the **format** plus a few genuinely general lessons to seed it.

## Format

```
### <short, searchable title>
- **Symptom:** what you see when you hit it (so the next person can find this by searching).
- **Cause:** the actual mechanism, not the surface.
- **Fix:** what to do instead.
- **Class:** the general principle, so it transfers beyond this exact case.
```

Searchability is the whole point: write the *symptom* in the words someone will type when
they're stuck.

## A few general ones (seed)

### Debug-only code paths vanish in release builds
- **Symptom:** behavior that works in development silently disappears in the production build.
- **Cause:** dead-code elimination strips branches the compiler thinks are unreachable in
  release.
- **Fix:** drive such paths from explicit build-time configuration, not from a debug flag the
  optimizer can prove away.
- **Class:** *the optimizer is allowed to delete anything it can prove you don't need —
  "obviously reachable" in your head is not a proof.*

### Edge caches lie about what you just shipped
- **Symptom:** you deploy a fix, and the old version keeps serving — sometimes for some users
  only.
- **Cause:** a CDN / edge cache is serving a stale copy; your origin is correct.
- **Fix:** verify against the origin and a hard cache-bust before concluding the deploy
  failed; compare a content hash, not a visual glance.
- **Class:** *between you and the user there are caches you didn't write; "I shipped it" and
  "they see it" are different claims — verify the second one.*

### Models parrot the phrases you put in their instructions
- **Symptom:** a model echoes back a refusal or guardrail phrase verbatim, in the wrong place.
- **Cause:** verbatim strings in the prompt become tokens the model will happily reproduce.
- **Fix:** enforce guardrails in a deterministic post-process step, not by trusting the model
  to follow phrasing instructions.
- **Class:** *a stochastic component cannot be the thing that enforces a hard rule — put the
  floor in deterministic code (see [`../process/GATES.md`](../process/GATES.md)).*

### False precision in a safety-relevant UI
- **Symptom:** a number shown to four decimals reads as certainty the system doesn't actually
  have.
- **Cause:** rendering a model's point estimate as if it were measured truth.
- **Fix:** show buckets or a range with an uncertainty band where the underlying signal is
  uncertain.
- **Class:** *presentation makes a claim; don't let the UI assert more confidence than the
  system earned.*
