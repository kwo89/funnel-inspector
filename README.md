# Funnel Inspector

*Working name. An open-source evaluator and benchmark for commercial judgment in AI agents.*

> **Status: concept and architecture.** This repository describes what is being built and why. There is no working code yet. The [open decisions](#what-is-decided-and-what-is-still-open) are listed below.

## The idea in one minute

AI has made marketing assets cheap to produce. One person can generate a landing page, write the copy, build a qualification form and launch a campaign in an afternoon.

Judging whether that work is any good still takes someone who understands the customer, the offer and the economics of the business.

Funnel Inspector reviews a B2B lead generation funnel, from the first marketing message to the qualification form, against what the business says about itself. It answers three questions:

1. **Is the promise kept?** Does the page deliver what the ad or email offered?
2. **Is the ask proportionate?** Is the commitment requested reasonable for what is on offer?
3. **Does each qualification step have a purpose?** Can the business explain what it does with the information it asks for?

People get a report with the supporting evidence. Agents get the same findings as structured data. A public benchmark measures how reliably the evaluator makes these judgments, and how much business context improves them.

## Why the same page can deserve two different verdicts

Two marketing agencies use identical contact forms. Both require a budget range.

| | Agency A | Agency B |
|---|---|---|
| Demand against capacity | 200 inquiries a month, room for 20 sales calls | Spare capacity |
| Minimum project | $20,000 | None |
| Use of the budget answer | Decides who gets a call | Never used |
| **Verdict on the budget question** | **Justified** | **Unjustified** |

Remove the budget question from Agency A's form and submissions go up, cost per lead goes down, and the sales team spends its time on prospects it cannot serve. The marketing metrics improve while the business gets less efficient.

The page is identical. The commercial judgment changes.

And if nothing is known about the business, the right answer is neither: it is *insufficient evidence*, together with the specific facts needed to decide.

## What it does

For each marketing decision it reviews, the evaluator returns one of three verdicts:

- **Justified.** The evidence supports the requirement and its proportionality.
- **Unjustified.** The requirement is unnecessary, inconsistent or out of proportion to its purpose.
- **Insufficient evidence.** A reliable judgment needs more information, and the finding names what is missing.

Every finding keeps three sources apart: what the business **supplied**, what was **observed** on the page, and what the agent **inferred**.

What it deliberately does not do:

- It never rewrites copy, redesigns pages or applies fixes. Assessment only.
- It does not predict conversion rates.
- It does not try to detect whether AI wrote something. It reviews any asset, whoever or whatever made it.
- It has no backend and no accounts. It runs on the user's own agent or model.

## How it fits together

Three parts in one repository.

```mermaid
flowchart LR
    P["Landing page<br/>(URL or HTML)"] --> X["Extraction script<br/>deterministic, no AI"]
    X --> E["Page evidence<br/>(JSON)"]
    E --> S["Evaluation skill<br/>runs on the user's agent"]
    M["Acquisition message<br/>(optional)"] --> S
    C["Business context<br/>(optional)"] --> S
    S --> F["Findings<br/>(JSON)"]
    F --> R["Readable report"]
    F --> B["Benchmark<br/>runner and scorer"]
```

| Part | What it is | Folder |
|---|---|---|
| **Extraction script** | Pulls the reviewable content out of a page: text, headlines, calls to action, form fields, pricing, proof. No model calls, so the same page always gives the same evidence. | [`skill/`](skill/) |
| **Evaluation skill** | Instructions and criteria an AI agent follows to apply the three judgments and return findings. | [`skill/`](skill/) |
| **Benchmark** | Controlled cases with expected verdicts, a runner and a scorer. | [`benchmark/`](benchmark/) |

More detail: [docs/architecture.md](docs/architecture.md).

## The benchmark

About 40 controlled cases built on roughly 10 fictional base scenarios. Three kinds:

- **Controlled defects.** A coherent funnel with one planted inconsistency. Does the agent find it?
- **Contextual counterfactuals.** The same page under different business circumstances. Does the verdict change when it should, and only then?
- **Controls.** Sound decisions and irrelevant changes. Does the agent invent problems?

Each case runs under four conditions, so the effect of the skill can be separated from the effect of simply knowing more about the business:

| | No skill | Skill |
|---|---|---|
| **No business context** | Bare prompt | Skill only |
| **Business context** | Context only | Skill plus context |

Correctly withholding judgment counts as a correct answer. More detail: [docs/benchmark.md](docs/benchmark.md).

## What is decided and what is still open

**Decided**

- Assessment only, with three verdicts.
- First segment: sales-led B2B businesses generating qualified leads for a sales team.
- First scope: acquisition message, landing page, offer and evidence, call to action, qualification form.
- Three judgments for the first release: promise kept, ask proportionate, qualification purpose.
- Benchmark shape: about 40 cases, four conditions, fictional pages only.
- Everything is published: the method, the skill, the cases, the results and the failures.

**Still open**

- The project name. "Funnel Inspector" is a working name.
- The license. None has been chosen yet, so until one is added the content is not licensed for reuse.
- Which agents and models to include in the comparison.
- Who the independent marketing practitioners reviewing the cases will be.
- The detailed rubric behind each of the three judgments.
- The exact format of business context, findings and benchmark cases. The drafts in the docs are a starting point.

## Where to read more

| Document | What it covers |
|---|---|
| [docs/concept.md](docs/concept.md) | The problem, the commercial insight, the segment and the scope |
| [docs/architecture.md](docs/architecture.md) | The three parts, their inputs and outputs, and the planned layout |
| [docs/benchmark.md](docs/benchmark.md) | The research question, the cases, the experiment and the measures |
| [docs/roadmap.md](docs/roadmap.md) | The build phases and what "done" means |

## Status

Early. The concept and the architecture are written down; implementation has not started. Feedback on the reasoning is welcome through [issues](../../issues).

Built by Konrad Wozniak at [QualifySites](https://qualifysites.com).
