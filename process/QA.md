# QA and the test pyramid

QA is not a phase you survive on the way to shipping. It is the thing that has saved more
hours of head and heartache than any other discipline here. Treat it as load-bearing,
because it is.

## The pyramid

Build tests in the proportions that pay off — many cheap ones at the base, few expensive
ones at the top:

```
        ╱ E2E ╲          few   — slow, brittle, but prove the whole flow works
      ╱ integration ╲    some  — components talking to each other
    ╱─── unit tests ───╲  many — fast, isolated, pinpoint the break exactly
```

- **Unit (the base, the bulk).** Fast, pure, isolated. When one fails it tells you *exactly*
  what broke — no bisecting your afternoon. This is why the BUILD phase insists on small,
  testable units instead of behemoths: **you can only build a wide unit base if the code is
  written in small, understandable pieces.** Big, tangled functions can't be unit-tested
  well, so they erode the whole pyramid. Granularity and testability are the same virtue.
- **Integration (the middle).** Components wired together — the seams where unit tests can't
  see. Fewer of these; they're slower and cover the interactions, not the internals.
- **E2E (the tip).** The critical user flows, end to end, on something close to real. Few,
  because they're slow and brittle — but the ones you have should cover the paths that, if
  broken, *hurt*.

Inverting the pyramid — leaning on slow E2E tests because the code wasn't written to be
unit-tested — is the classic trap: brittle, slow, and it still misses the precise failures a
unit test would have caught in milliseconds.

## The floor

- **Unit-test coverage at or above 80%. Below 80%, no ship.** (From the Laws; enforced at the
  [`GATES.md`](GATES.md) QUALITY gate.)
- Coverage is necessary, not sufficient. 80% of the lines run by tests that assert nothing is
  theater. The number is a floor under the *shape*, not a substitute for it.

## Why this earns its own page

Most regressions are paid for in the worst place — in production, by a user, at the cost of
trust. The pyramid moves that cost left: to a unit test that fails in milliseconds on the
developer's machine, where fixing it is cheap and nobody gets hurt. Every hour spent at the
base of the pyramid buys back many at the top, and many more in incidents that never happen.

QA and more QA. It is the cheapest insurance an engineering org can buy, and the discipline a
junior most needs handed to them on day one — because they haven't yet felt the heartache
that teaches it.
