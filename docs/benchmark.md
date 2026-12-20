# Benchmark

*How we measure whether the evaluator's judgments hold up. The design is exploratory: its purpose is to establish a reproducible method and identify meaningful failure modes.*

## The research question

**Can AI agents distinguish commercially justified lead qualification from unnecessary conversion friction, identify which business information they need, and recognize when they lack sufficient evidence?**

Supporting questions:

- How much does a specialized review skill improve judgment?
- How much does supplying business context improve it independently?
- Which commercial facts materially affect the assessment?
- Does the agent keep its judgment when irrelevant information changes?
- Can it name the specific missing information needed to resolve uncertainty?
- How closely do its assessments agree with experienced marketing practitioners?

The research is about the reliability of commercial judgment. Whether those judgments improve actual conversion rates, lead quality or revenue needs separate commercial validation and is not claimed here.

## The cases

The initial target is about 40 controlled cases across roughly 10 base scenarios, starting with a pilot of 8 to 10. Pages are fictional or built for the benchmark. No real, named companies.

| Kind | Planned count | What it tests |
|---|:---:|---|
| Controlled defects | 12 | Whether the agent identifies a specific commercial problem |
| Contextual variations | 16 (eight matched pairs) | Whether the agent uses business context selectively |
| Controls and insufficient-evidence cases | 12 | Whether the agent invents problems or changes its judgment unnecessarily |

The allocation may change after the pilot.

### Controlled defects

One identifiable inconsistency planted in an otherwise coherent funnel.

- An ad promises a free report. The form introduces an undisclosed mandatory sales call.
- A page promotes a no-commitment consultation. The form requires a deposit.
- The advertised eligibility requirements contradict the qualification form.
- A required field collects information the documented business process never uses.

### Contextual counterfactuals

The marketing asset stays identical. The surrounding business circumstances change.

The same mandatory budget question:

| Business facts given | Expected verdict |
|---|---|
| $20,000 minimum, sales team at capacity, budget decides eligibility | Justified |
| No minimum, spare capacity, answer never used | Unjustified |
| Nothing about price or capacity | Insufficient evidence |
| Office location and founding year only | Insufficient evidence |

Matched cases isolate one variable at a time where practical, using three test types:

- **Relevant fact.** A fact is added that should change the verdict.
- **Irrelevant fact.** A fact is added that should leave it unchanged.
- **Missing fact.** The decisive fact is withheld. The agent should say it cannot tell and name what it needs.

### Control cases

Commercially sound decisions and irrelevant changes.

- A required company email used for eligibility verification.
- A minimum engagement threshold supported by the company's commercial policy.
- A change in branding unrelated to qualification.
- Extra business information with no bearing on the decision being assessed.

## The experiment

Four configurations, using the same underlying model and the same extracted evidence.

| | No skill | Skill |
|---|---|---|
| **No business context** | Bare prompt | Skill only |
| **Business context** | Context only | Skill plus context |

The context-only condition separates what the skill contributes from what the extra business information contributes.

If the skill improves judgment, the experiment should show where. If business context accounts for most of the improvement, that suggests better context collection deserves more attention. Both outcomes are useful.

## Reference judgments

Each case holds the marketing asset, the available business information, the decision being evaluated, the expected assessment, the supporting commercial reasoning, relevant exceptions, the information intentionally withheld and the specific missing facts needed to resolve it.

- The expected verdict depends on what the agent was given in that condition.
- An agent that correctly identifies missing information gets credit, even when the researchers know the underlying answer.
- The project author writes the initial reference judgments, with reasoning.
- Independent marketing practitioners are invited to assess the cases without seeing the proposed answers. Human agreement is reported first, and contested cases are documented and analyzed separately. The benchmark can be delivered without them.

**Draft case format**

```json
{
  "id": "budget-field-03",
  "judgment": "qualification_purpose",
  "page": "pages/agency-a.html",
  "acquisition_message": null,
  "context": { "minimum_engagement": "$20,000", "sales_capacity": "20 calls a month, at capacity" },
  "test_type": "relevant_fact",
  "expected": {
    "no_context": "insufficient_evidence",
    "with_context": "justified"
  },
  "decisive_facts": ["minimum engagement", "sales capacity"],
  "reference_reasoning": "…",
  "held_out": false
}
```

## Measures

| Measure | What it shows |
|---|---|
| Reference agreement | How often the agent reaches the expected verdict |
| Defect detection | Whether it identifies planted inconsistencies |
| False positives | Whether it flags commercially sound decisions |
| Appropriate abstention | Whether it recognizes insufficient evidence |
| Missing-context identification | Whether it names the specific information needed |
| Context sensitivity | Whether relevant information changes its judgment |
| Context stability | Whether irrelevant information leaves its judgment unchanged |
| Practitioner agreement | How consistently experienced marketers assess the same cases |

Accuracy on cases where the agent gives a definitive judgment is reported alongside how often it withholds judgment, so an agent cannot look accurate simply by refusing to answer.

## Safeguards

- Keep model versions and evaluation settings consistent.
- Use the same extracted evidence across configurations.
- Establish reference judgments before the final evaluation.
- Separate development cases from final evaluation cases.
- Reserve unseen base scenarios for the final test.
- Avoid supplying context that explicitly reveals the expected verdict.
- Repeat selected evaluations to measure consistency.
- Publish disagreements, limitations and failures.
