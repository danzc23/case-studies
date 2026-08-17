# The network wasn't growing and nobody knew why

**Domain:** commercial diagnosis · **Role:** framed the question, built the
measurement, delivered the finding

---

## The problem

Total revenue was up. New locations were opening. Every headline number pointed
the right way — and the business felt wrong. Store managers described quieter
days. Nobody could reconcile the two, so the conversation kept resolving in
favour of the numbers.

## What I measured first

Total revenue in a network that is opening locations cannot answer the question,
because the population being measured changes every month. So I built the only
comparison that holds the population fixed: **same-store sales on matched
weeks**.

Two design decisions did the work:

- **Matched week, not matched date.** Comparing week 33 to week 33 aligns
  weekends and holidays. Comparing calendar dates does not, and the noise it
  introduces is larger than the effect being measured.
- **Only locations open in both periods.** Obvious, and the reason it was not
  already being done: the location master had legacy records where the same
  physical store appeared under two identities after a systems migration. Those
  invented false closures and false openings, which quietly flattered every
  year-over-year figure anyone had run.

Fixing the identity records came before any analysis. It always does.

## What I decided

The finding was unambiguous once the population was held fixed:

- Same-store sales **down about 6% year to date**, and **down about 13% in
  units** — the gap between the two being price, not demand.
- Every point of network growth was coming from **new locations**, not from the
  existing ones performing better.
- Franchised locations were falling faster than company-owned ones, which
  pointed at execution rather than market.

The business was not growing. It was opening.

This is textbook Simpson's paradox: a trend that reverses when you stop
averaging over a changing population. It is also the single most common way a
retail network convinces itself it is healthy while its unit economics decay.

## What happened

The conclusion changed the investment conversation from "where do we open next"
to "what is happening to traffic in what we already have" — a different question
with a different budget attached.

It also produced an uncomfortable secondary finding: several locations were
below the revenue threshold at which a store contributes anything at all. Some
were young and ramping. Some were mature and bleeding. Those two look identical
in a snapshot and require opposite decisions, so I made the age of each location
a required field in the report rather than a lookup.

## The rule I left behind

**Never present an aggregate without the matched-population version beside it.**

And a signal added to the engineering playbook: *when totals rise while the
per-unit metric falls, you are averaging over a changing population and reading
it as growth.* It is now on the list of things that stop a review.

## What I would do differently

Run this monthly from the start rather than building it in response to a
suspicion. The measurement is not expensive; the year of decisions made without
it was.

---

> The hardest part of this case was not the analysis. It was that the wrong
> number was the flattering one, and it had been in every deck for a year.
