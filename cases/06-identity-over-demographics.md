# Identity beats demographics

**Domain:** media efficiency and measurement design

---

## The problem

Digital media was being bought the way it usually is: by age, gender and city.
It is the default because those are the fields the ad platform puts in front of
you, not because anyone had tested whether they predict anything.

Meanwhile we owned something the platform did not have — a transaction history
linking real people to what they actually buy, how often, and at what value.

## What I measured first

I built the cross-source analysis first and the campaign second: loyalty
identity joined to point-of-sale transactions joined to ad platform events,
about 1.5 million transactions, framed as nine explicit hypotheses so that the
result could disprove me rather than decorate a decision already made.

Two measurement problems had to be solved before any of it was readable:

- **Identity matching between the loyalty base and transactions capped around
  44%.** That ceiling is the real constraint on every measurement downstream,
  and it is not an algorithm problem — it is an operational one, solved by
  enrolling customers at the moment of redemption rather than by better fuzzy
  matching. Naming it as policy rather than engineering was half the value.
- **Conversions were leaking out of the ad platform's count.** A creative
  arriving mislabelled dropped out of attribution entirely, which makes the
  algorithm learn from an incomplete picture and makes every efficiency number
  wrong in an unknown direction.

## What I decided

Audiences built from **consumption identity** — what someone actually buys —
rather than demographics.

The efficiency gap was not marginal. Acquisition cost came in **four to six
times better** on identity-based audiences than on demographic ones. Within the
test, video outperformed static by roughly 6×, and one placement drove the
majority of purchases on a small share of spend.

The honest caveat, stated at the time: this was measured inside the test window
with platform-side conversion tracking. It is a strong directional result and it
is not the same thing as a clean incrementality experiment with a holdout. I
said so in the deck, next to the number.

The broader finding was more useful than the efficiency: **demographics were not
predicting value at all.** The single most predictive thing about a customer was
what they had already bought — which meant the highest-return work was not
better targeting, it was capturing identity at the counter in the first place.

## What happened

Media allocation shifted onto identity-based audiences, redirecting a meaningful
share of annual budget. Roughly **USD $125K a year** in addressable opportunity
was sized across the findings, the largest single piece being the second
purchase: winning it within fourteen days of the first.

That became the north-star metric — one number, agreed, that all the acquisition
programs point at.

## The rule I left behind

**Fix the instrument before you interpret the reading.** Any diagnosis has to
first ask whether the measurement broke, before concluding the business did.

That rule later became a node in an agent that automates this kind of
investigation: [growth-anomaly-agent](../../growth-anomaly-agent) checks
attribution integrity *before* it reports a collapse — because the first time,
finding that out took weeks.

---

> The study did not end in a slide deck. It ended in five executable campaigns
> and one north-star metric, which is the only form in which analysis survives
> contact with an operating business.
