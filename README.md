# AI SDLC

A software development lifecycle for teams where agents write most of the code and people stay
accountable for it. Twenty-two documents, a working set of enforcement gates, and the research behind both.

It exists because of one finding, which everything else follows from:

> **An agent builds to the shape of the check.** A weak gate does not give you the same product less
> verified — it gives you a *different, smaller* product.

So this is built out of gates rather than guidance. Where a rule could not be enforced, it says so and
names the tier it is stuck at.

## Start here

| If you want | Read |
|---|---|
| The five-minute version | [`docs/README.md`](docs/README.md) |
| Why any of this | [`docs/01-why.md`](docs/01-why.md) |
| The per-ticket loop | [`docs/04-build-loop.md`](docs/04-build-loop.md) |
| Every check, with its code | [`docs/06-enforcement.md`](docs/06-enforcement.md) |
| What it changes, and what it costs | [`docs/18-outcomes.md`](docs/18-outcomes.md) |
| **What it does not do** | [`docs/14-limits.md`](docs/14-limits.md) |

## Honest status

**These documents were written before the experiments that tested them, and the experiments did not go
our way.** Read this section before the rest.

Two controlled pilots ran on 8 August 2026 — each with an arm A built with this process and an arm B
given the same brief without it, both scored by instruments committed to git *before either arm started*.

| | Pilot 1 — detailed PRD | Pilot 2 — two-paragraph brief |
|---|---|---|
| Measured | 27 sealed acceptance cases, 7 traps | 14 sealed ambiguities, 4 tier-1 |
| Arm A — process | 27/27, traps 7/7 | 13/14, **tier-1 4/4** |
| Arm B — control | **27/27, traps 7/7** | 11/14, **tier-1 4/4** |

**The correctness claim is not supported.** A dead heat on pilot 1, where the control was ~2.3× faster and
shipped more tests at higher coverage. On pilot 2 the pre-registered falsifier fired: the control surfaced
every tier-1 ambiguity too, in a design document it committed twenty minutes before its first line of
code. It also was not a bare model — a free, already-installed design plugin was active, so the honest
baseline is *"AI with the free tools a developer already has"*, and this process did not beat it on either
primary metric.

What survived is narrower, and was not what these documents set out to argue: **custody of decisions**
(the control *closed* the open client questions; arm A *tracked* them with an owner and a date) and
**divergence** — the same brief produced two defensible products differing on privacy, on authentication,
and on whether leave already taken can be recorded at all. None of those differences is visible from the
brief and none is a bug.

Still open, and honestly so: the review agent's dismissal rate, a defect baseline, and whether one person
can pick up another's phase from the artefacts alone. **No client project has run on this.** n = 2, one
model, one machine, one developer — directional, never a rate.

The internal-pilot asymmetry these documents were built on — requirements with a check behind them
arriving **8 of 8** against **0 of 7** for requirements written only as prose — still stands, and is still
one sample.

Read [`docs/14-limits.md`](docs/14-limits.md) before believing any of it. All four blocking questions and
their current state are in [`research/open-questions.md`](research/open-questions.md); everything behind
the two pilots is in `devx-commerce/ai-sdlc-evidence`, which is private.

## Layout

```
docs/       22 documents, plus their index. The conclusions
research/   sources, an adjudication ledger, open questions, experiments. The working-out
scripts/    check-docs.sh — verifies the set after any edit
```

`docs/` describes a companion starter repository, inlined across
[`docs/06-enforcement.md`](docs/06-enforcement.md),
[`docs/07-repository.md`](docs/07-repository.md) and
[`docs/08-templates.md`](docs/08-templates.md) — every file, with the reasoning. Nothing is hidden behind
a private dependency: you can reconstruct the whole thing from these documents.

> **That inlining is stale.** The starter was rebuilt after these documents were written — renamed
> `specs/` to `phases/`, cut to four commands and two gates, moved to lefthook and commitlint, and grew
> six skills. `scripts/check-docs.sh` reports which files no longer match; run it with `STARTER=` pointing
> at [`devx-commerce/devx-starter`](https://github.com/devx-commerce/devx-starter) to see the list. Read
> the starter itself for what it does today, and these documents for the reasoning.

`scripts/check-docs.sh` runs seven checks over the set, including that every percentage traces to a cited
source. It skips the starter-inlining check when the starter is not alongside.

## Research conventions

Figures are verified against the primary source, not against the blog quoting the talk. Claims that did
not survive verification are recorded as refuted in `research/findings.md` rather than deleted, because
the refutations are more useful than the acceptances.

`research/` also contains the commercial questions this process has not answered — pricing, margin, what
we owe a client on PCI. They are published open because an unanswered question that everyone can see is
worth more than a confident answer nobody checked.

## Licence

No licence yet, which means default copyright. If you want to use any of it, open an issue and ask.
