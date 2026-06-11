# Company Context — worked example (fictional)

> A neutral, invented company so you can see the move. This is **not** anyone's real
> business — it's a generic usage-billed developer-tools API, chosen because its
> economics are easy to follow. Replace every line in your private copy.

**Company:** *Parsel* — a pay-as-you-go API that turns messy documents into structured
JSON. Developers call it per request and are billed per request.

---

## 1. Who we serve

- The user: a developer integrating document parsing into their own product, on a deadline.
- Constraints: they judge us in the first five minutes; if the first call is confusing or
  slow, they leave and never come back. They're cost-sensitive at scale.
- Job & failure cost: get a correct parse into their app fast. A wrong parse that *looks*
  right is worse than an error — it corrupts their downstream data silently.

## 2. How the business makes money

- Unit of value: one successful API call. Cost to deliver: compute per call.
- Unit economics: gross margin per call is thin and volume-driven; anything that raises
  per-call compute without raising price destroys the model.
- Cash-flow reality: customers expect usage billing in cents; no seat licenses, no minimums.

## 3. The moat

- Compounds: accuracy on messy real-world inputs (a data flywheel) and time-to-first-call.
- Never erode: trust in correctness. A silent wrong parse, shipped at scale, is existential.

## 4. The decision filters

| Role | Filter question (derived) |
|---|---|
| **Architect** | *Does this hold at 10× request volume without raising per-call compute cost?* |
| **Finance** | *Does this protect gross margin per call — or are we adding cost we can't price?* |
| **Design** | *Does this shorten time-to-first-successful-call for a developer who's never seen us?* |
| **QA** | *Does this fail loudly on a bad input rather than returning a confident wrong parse?* |
| **Security** | *Does this keep one tenant's documents fully isolated from every other tenant's?* |

Notice what happened: a junior reviewing a pull request doesn't need to know Parsel's
strategy. They just ask *"does this fail loudly on bad input?"* — and they've just made a
decision that protects the moat. The filter carried the understanding.

## 5. Domain safety appendix

Not safety-critical, so no hard floors — but the QA filter encodes the one rule that
matters most: **never return a confident wrong answer.** In a health or finance domain,
this section would instead list deterministic floors (e.g. *"any crisis signal routes to a
human immediately, regardless of model confidence"*) that override model judgment every
time.
