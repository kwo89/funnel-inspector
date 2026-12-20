# Architecture

*The three parts, what goes in, what comes out. Formats shown here are drafts and will change during the build.*

## Overview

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

The evaluator works in four steps: collect the evidence, establish the business context, evaluate each marketing decision, return the findings.

## Design constraints

- **Assessment only.** Never rewrite copy, redesign pages or apply fixes.
- **No backend, no accounts, no recurring costs** for the maintainer.
- **Inference runs on the user's own agent or model.**
- **No conversion rate prediction. No AI authorship detection.**
- **Works on any marketing asset**, whoever or whatever made it.

## Inputs

| Input | Required | Notes |
|---|---|---|
| Landing page URL or HTML | Yes | One page |
| Acquisition message | No | Ad, email or search query text |
| Business context | No | Structured facts, see below |

**Business context fields.** All optional.

- Offer and price level
- Minimum engagement
- Target customer
- Qualification criteria
- Sales capacity
- Lead routing policy
- How form answers are used

## Part 1: Extraction script

Deterministic, with no model calls. The same page always produces the same evidence, which keeps benchmark runs comparable.

It extracts:

- Visible text, headlines and calls to action.
- Form fields: label, type, required or optional.
- Whether pricing or minimums appear on the page.
- Proof elements: testimonials, case studies, logos, numbers.
- The sequence of requested actions.

Output: one JSON document per page.

## Part 2: Evaluation skill

A standard agent skill folder: a `SKILL.md` with the instructions, `references/` with the criteria, rubric and examples, and `scripts/` with the extraction script.

The skill applies three judgments.

| Judgment | The question | Example |
|---|---|---|
| **Promise kept** | Does the page deliver what the acquisition message offered? | The ad offers a free assessment. The page delivers a sales call. |
| **Ask proportionate** | Is the requested commitment reasonable for the offer? | A 25-question form before a 15-minute intro call. |
| **Qualification purpose** | Does the business have a use for what it asks? | A budget question matters if there is a minimum and the answer is used. |

Each judgment gets one verdict: `justified`, `unjustified` or `insufficient_evidence`.

**Rules for the skill**

- When the decisive fact is missing, return `insufficient_evidence` and name what is needed.
- Ignore supplied facts that do not bear on the judgment.
- Keep observed facts separate from hypotheses about buyer behavior.
- Keep three sources distinguishable in everything reported: supplied by the user, observed on the page, inferred by the agent.

**Draft finding format**

```json
{
  "judgment": "qualification_purpose",
  "element": "Budget range (required select)",
  "location": "form, field 4",
  "verdict": "insufficient_evidence",
  "observed": "Mandatory budget field with four ranges.",
  "supplied_context_used": [],
  "inferred": [],
  "missing_information": ["minimum engagement", "lead routing policy"],
  "buyer_concern": "May deter prospects unsure of budget.",
  "commercial_consequence": "Unknown without the facts above.",
  "confidence": "high for the observation, none for the verdict"
}
```

**Outputs.** The JSON findings, plus a readable report generated from them. People and agents receive the same findings in different forms.

## A worked example

An agency advertises a free acquisition audit. It accepts engagements above $10,000 and uses budget responses to decide lead eligibility. Its form requires a budget range, annual revenue and agreement to attend a 45-minute sales consultation.

| Finding | Verdict | Why |
|---|---|---|
| The advertised commitment changes | Unjustified | The ad and the page promise a free audit. The sales consultation appears for the first time on the form. |
| The budget requirement supports qualification | Justified | There is a documented $10,000 minimum and budget responses decide eligibility. |
| The purpose of the revenue question is unclear | Insufficient evidence | The qualification policy does not say how revenue affects eligibility. Missing: whether revenue determines suitability, eligibility or routing. |

These three findings show the three capabilities the benchmark tests: identifying a problem, recognizing a sound decision, and knowing when more information is needed.

## Part 3: Benchmark

Cases with expected verdicts, a runner that executes the four conditions, and a scorer that computes the measures. See [benchmark.md](benchmark.md).

## Planned repository layout

```
funnel-inspector/
├── skill/
│   ├── SKILL.md
│   ├── references/        criteria, rubric, examples
│   └── scripts/extract    extraction script
├── benchmark/
│   ├── cases/             one JSON per case
│   ├── pages/             fictional landing pages
│   ├── run                runs the four conditions
│   └── score              computes the measures
├── results/               outputs and write-up
├── docs/                  method, limitations
└── README.md
```

Only `docs/` and the placeholder notes in `skill/` and `benchmark/` exist today.

## Out of scope for the first release

- Booking experience, marketing qualification, sales handoff.
- Design evaluation.
- Multi-page crawling.
- Browser extension, MCP server, API.
- Other buying journeys and segments.
- Comparison with real commercial outcomes.
