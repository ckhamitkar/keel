# Company Context — the business model, made operational

**This is a form. It ships empty. You fill it in once, at the start of an engagement,
and from then on it makes every operator business-wise.**

The Laws are fixed. *This* is where a specific company's reality gets entered — who it
serves, how it makes money, what it must protect. On its own that would just be a
strategy doc nobody reads. The power is that the bottom section — the **decision
filters** — gets wired into the gates ([`../process/GATES.md`](../process/GATES.md)), so
the business model is consulted on *every* build decision, automatically, by people who
have never read the strategy.

> Fill this in your private copy. The repo ships only this blank form and a neutral
> worked example. Your answers are yours and never travel with `keel`.

---

## 1. Who we serve

- The user, in one sentence: `___`
- The real-world constraints they live under (device, money, time, literacy, environment,
  trust): `___`
- What they're trying to get done, and what failure costs them: `___`

## 2. How the business makes money

- The unit of value we sell, and what it costs us to deliver one: `___`
- The unit economics in one line (what's the margin, what protects it): `___`
- The cash-flow reality that pricing must respect: `___`

## 3. The moat

- What compounds over time and is hard to copy: `___`
- What we must never erode, even under deadline pressure: `___`

## 4. The decision filters  ← this is the part that does the work

Translate the three sections above into **one sharp yes/no question per role.** A filter
is good when a junior can apply it without understanding the whole business — the
question carries the understanding for them.

**The derivation method:** take each role's natural concern and bind it to the *binding
constraint* from sections 1–3. The filter is always of the form *"Does this decision
hold against «the thing the business cannot afford to get wrong»?"*

| Role | Natural concern | Bind it to → filter question |
|---|---|---|
| **Architect** | Will it hold and scale? | `Does this hold under ____ (the binding technical constraint)?` |
| **Finance** | Does it pay? | `Does this protect ____ (the unit economics / margin)?` |
| **Design** | Does it serve the user? | `Does this serve ____ (the user's actual reality, not ours)?` |
| **QA** | Will it break? | `Does this survive ____ (the real failure mode that hurts most)?` |
| **Security** | Can it be abused or leaked? | `Does this keep ____ (the thing we must never expose)?` |

Add roles as the domain demands; the form is the same — concern, bound to constraint,
expressed as a question a junior can answer.

## 5. Domain safety appendix (optional)

If the domain has irreversible-harm modes (health, finance, safety-critical), state the
deterministic floors here — the rules that override model judgment every time. These are
not filters (which inform a decision); they are *floors* (which end it). See how floors
sit above the gates in [`../process/GATES.md`](../process/GATES.md).

- Floor: `____ always triggers ____ , regardless of model output.`
