# AI in a pipeline where being wrong is a fine

**Domain:** accounts payable, electronic invoicing · **Constraint:** tax
regulation, where an error is not a bug but a liability

---

## The problem

Purchase invoices arrived through every channel a supplier could think of: the
tax authority's electronic invoicing system, email attachments, portals,
photographs. Someone classified each one by hand, line by line, and posted it.

Anything that failed to get posted was money the company had already earned and
was silently giving away — deductible cost and recoverable tax that simply
evaporated because nobody knew the invoice existed.

The obvious answer is "automate the classification." The obvious answer is also
how you get fined.

## What I measured first

Before building anything, I established the two numbers that would govern the
design:

- **Agreement with the humans.** A frozen set of already-classified invoices,
  scored against what the accountants had decided. Not "does it look right" —
  a percentage, comparable between versions.
- **Completeness.** The authority's records are the source of truth for what was
  purchased. Reconciling those against what was posted in the ERP gives an exact
  count of what is missing, which is a much better target than accuracy alone.

## What I decided

The system reads each invoice line by line, classifies concept and location from
the document itself, and pre-computes withholdings against the official tables.
Three design decisions came from the regulated context, not from the technology:

1. **Full automation stops at the confidence boundary.** About 85% of lines are
   posted automatically. The remainder are routed to a human with the model's
   suggestion attached — a queue, not a blockage.
2. **The number that governs is agreement, not accuracy.** It sits at 98–99%
   against manual review and is measured every time the logic changes. Without
   that number, "we improved it" is an opinion.
3. **Nothing irreversible happens without a person.** The system proposes; a
   human posts. In a domain where the cost of a wrong entry is a penalty and a
   correction filing, autonomy has to be earned against reversibility, not
   against model quality.

A backtest against a single real month found a **mid-five-figure USD sum in
invoices that had never made it into the manual register at all** — a completeness
gap, not an accuracy one, and invisible to any process that only checks the
invoices it already knows about.

## What happened

The month-end reconciliation went from an assembly exercise to a control: the
question changed from "what did we post" to "what exists that we have not
posted."

There was also a failure worth recording. An automated writer, running on a
schedule, overwrote a set of cells a human had filled in by hand. The data was
recovered from document revision history, and the job was paused until the
write path could distinguish machine-owned cells from human-owned ones. **A
system that writes into a space humans also write into needs to know which cells
are not its own** — that is now a rule.

## The rule I left behind

**Autonomy scales with reversibility, not with model quality.**

Reading and proposing can run unattended. Anything that writes to a system of
record, moves money, or contacts a person earns a human in the loop regardless
of how good the accuracy number looks that week.

And: **an evaluation is the health check for a model.** A fixed set of cases, a
comparable number, reported per criterion. It exists before the system is
trusted, not after it is doubted.

---

> The most valuable output was not the automation. It was discovering that the
> real problem was completeness, and the process had no way to see it.
