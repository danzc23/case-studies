# How much of the new store is actually new?

**Domain:** capital allocation · **Method:** difference-in-differences

---

## The problem

The network was expanding, and every new location looked like a success on its
own P&L. The question nobody could answer: how much of that revenue was
genuinely new, and how much had simply moved across the street from a location
we already owned?

Without an answer, expansion looks better than it is — and the error compounds,
because each new site is justified by the apparent performance of the last one.

## What I measured first

A before-and-after comparison of nearby locations would have been useless:
seasonality, promotions and category trends move every store at once, so any
change gets attributed to the opening.

I used **difference-in-differences** instead. For each opening:

- **Treated group**: existing locations inside the overlap radius.
- **Control group**: comparable locations of similar size and format, outside
  any overlap.
- The estimate is the change in the treated group **minus** the change in the
  control group — which subtracts everything that moved both.

The delivery channel needed separate treatment, because catchment there is
defined by the marketplace's delivery zones rather than by walking distance.
Two stores that share nothing on foot can compete directly for the same
delivery addresses.

## What I decided

- Cannibalisation across the network ran at roughly **USD $0.3M a year**.
- About **27% of new-location revenue** was taken from existing locations rather
  than created.
- Roughly **70% of the effect was in delivery**, not in-store — the opposite of
  where the planning conversation had been focused.
- Net of cannibalisation, expansion was still clearly positive. The decision was
  never "stop opening." It was "stop assuming the gross number is the net one."

## What happened

Two changes came out of it. Site selection gained a **minimum-distance rule
defined by delivery zone overlap**, not by street distance. And new-location
business cases started being written net of expected cannibalisation, which
moved a couple of marginal sites out of the plan.

## The rule I left behind

**Any claim of incremental revenue needs a comparison group.** Before-and-after
is not evidence; it is a description of the calendar.

This generalises well beyond store openings — it is the same discipline that
makes a reactivation campaign honest, and the reason a control group is now
mandatory on anything that claims a lift.

## Honest limits

Difference-in-differences rests on the assumption that treated and control
locations would have moved in parallel without the opening. I checked that
assumption on pre-period trends and it held reasonably, but "reasonably" is the
right word. The estimate is a good decision input, not a precise figure, and I
presented it that way.

---

> The finding that changed the decision was not the total. It was that most of
> the cannibalisation was happening in a channel nobody was looking at.
