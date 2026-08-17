# An audit that became a discipline

**Domain:** engineering quality · **Outcome:** 65 findings, 59 real bugs, one
standard that now governs everything

---

## The problem

An accounting module was producing numbers that were wrong in ways nobody could
see. Nothing errored. Nothing crashed. The figures were plausible, internally
consistent, and incorrect — the most expensive kind of defect, because the
system keeps reporting confidently while the decisions made on top of it drift.

## What I measured first

Reading the code would not have found them; several had been read past many
times. The only method that worked was comparing **what the code produced
against what reality said**, one figure at a time, against source documents.

That is slow and it is the point. Sixty-five findings came out of it.
**Fifty-nine were real bugs.** Six were my misreading, which is a healthy ratio
— an audit that confirms everything it suspects is not auditing.

The recurring shapes were worth more than the individual fixes:

- **Mixed formats at ingestion.** Two date conventions in one column, silently
  undercounting by roughly 6× depending on how it was parsed.
- **A metric defined twice.** Tax-inclusive in one place, tax-exclusive in
  another, inflating a headline by 19% until someone noticed the number was
  suspiciously close to the tax rate.
- **Timezone drift.** Timestamps stored in UTC, business days lived locally, and
  a five-hour gap assigning evening transactions to the wrong day.
- **Records not deduplicated at source**, because retries and streaming inserts
  will always eventually duplicate.

## What I decided

Fixing 59 bugs is not an achievement if the sixtieth arrives next month. So each
fix had to satisfy four conditions before it counted as done:

1. A query run **before**, capturing the wrong result.
2. The same query run **after**, capturing the right one.
3. A check that would have failed before the fix and passes now.
4. That check running on a schedule, telling someone when it stops passing.

Condition four is what makes three worth doing. A test that only runs when
someone remembers it protects nothing.

## What happened

The module got a daily health check with ten assertions and has stayed correct
since. But the durable output was the standard: the recurring shapes became a
written playbook of construction rules — normalise at ingestion, one definition
in one place, one timezone discipline, re-running must be free, deduplicate at
source — that now governs every new module rather than that one.

Later work added rules that came from later failures, including two that cost
real money: validate every front-end change on the device users actually hold,
and give every program a board showing whether it pays.

## The rule I left behind

**A claim is not true until something checks it.** "It's working now" is a
hypothesis; the system is fixed when a query says so and keeps saying so
tomorrow, without you.

And the corollary that generalises furthest: **every bug that gets fixed leaves
behind the check that would have caught it.** That is what turns a fix into
progress instead of a coincidence.

The full standard is published as
[deployment-playbook](../../deployment-playbook).

---

> The audit was the expensive way to learn this. The playbook is what stops it
> from being expensive twice.
