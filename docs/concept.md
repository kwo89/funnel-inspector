# Concept

*How business context affects the assessment of B2B marketing funnels.*

## The problem

AI agents are taking on more of the marketing workflow. They research customers, produce campaigns, write copy, build landing pages, configure forms and analyze performance.

As production gets faster, businesses generate more marketing than their teams have time to review properly. The bottleneck shifts toward judgment.

An agent reviewing a landing page may need to understand the company's pricing, target customer, acquisition strategy, qualification criteria and sales capacity. Much of that already exists inside the business, spread across advertising accounts, documents, CRM systems and conversations. An agent with access to those systems still has to work out which information is relevant to the decision in front of it.

This project investigates how reliably it can do that.

## The commercial insight

Effective marketing means understanding both sides of the transaction.

| The prospective customer wants to know | The business needs to establish |
|---|---|
| Is this relevant to me? | Is this the customer we want? |
| Does this company understand my problem? | Can we serve them profitably? |
| Can I trust its claims? | Are they likely to qualify? |
| Is the potential outcome worth my time? | What do we need to know before speaking to them? |
| What am I committing to? | How much capacity do we have for new inquiries? |

Many marketing decisions are trade-offs between these two columns.

- A shorter form can increase submissions. A longer form can improve qualification.
- Publishing prices can discourage inquiries. It can also help suitable customers decide faster.
- A qualification questionnaire adds friction. It can also keep unsuitable prospects from consuming limited sales capacity.

Even deliberate qualification can go too far. A business may have a good reason to establish a prospect's budget without needing detailed financial information before an introductory call.

The right judgment depends on the commercial purpose, the information requested and the stage at which it is collected. The evaluator makes those circumstances part of the assessment.

## Existing work

Open-source marketing skills already capture a lot of domain expertise. Corey Haines' [Marketing Skills](https://github.com/coreyhaines31/marketingskills), for example, includes instructions for reviewing landing pages, evaluating conversion friction, improving copy and applying marketing psychology.

These are a useful starting point. The open question is how reliably agents apply that knowledge when the right decision depends on commercial circumstances outside the page.

Initial research has not identified a public benchmark focused specifically on contextual commercial judgment in B2B lead generation and qualification.

This project combines three components and publishes all of them, so developers and marketing practitioners can inspect the reasoning, challenge the assumptions, contribute cases and compare agent configurations:

1. **The methodology.** Evaluation criteria derived from marketing research, existing skills and practitioner experience.
2. **The skill.** How agents apply those criteria to connected marketing assets and business information.
3. **The benchmark.** How we measure whether the resulting judgments hold up.

## First segment

Sales-led B2B businesses whose marketing objective is generating qualified leads for a sales team:

- B2B software companies
- Marketing and performance agencies
- Web development agencies
- Consulting firms
- Professional service providers
- IT and technology companies

They sell different things, but their funnels share an objective. They need to convince suitable prospects that speaking with the company is worth their time, and to establish whether those prospects meet their commercial requirements.

Why this segment first:

- **A clearly defined objective.** The funnel exists to generate a qualified inquiry or meeting request.
- **Meaningful trade-offs.** Lead volume, qualification quality, customer expectations and sales capacity pull in different directions.
- **Immediate application.** QualifySites follows the same lead generation model, so the evaluator can be used on a real business from day one.

## Funnel scope

| Stage | First release | Later |
|---|:---:|:---:|
| 1. Acquisition message | Yes | |
| 2. Landing page | Yes | |
| 3. Offer and supporting evidence | Yes | |
| 4. Call to action | Yes | |
| 5. Qualification form or quiz | Yes | |
| 6. Booking or submission experience | | Yes |
| 7. Marketing qualification | | Yes |
| 8. Sales handoff | | Yes |

The acquisition message can come from advertising, cold email, LinkedIn, organic search or another channel. It is an optional input, and no advertising platform integration is required.

A marketing-qualified lead is defined by the company's own criteria. Some businesses qualify through forms; others use enrichment, behavioral scoring or manual review. The evaluator assesses whether the marketing experience supports those criteria.

Human sales engagement, sales qualification, discovery calls, proposals, negotiation and closing are outside the project's scope.

## Buyer decision framework

The broader methodology is organized around eight questions a prospective customer needs to resolve.

| Dimension | The buyer's question |
|---|---|
| Relevance | Is this for someone like me? |
| Problem recognition | Do they understand my situation? |
| Value | Is the potential outcome worth pursuing? |
| Differentiation | Why choose this company over alternatives? |
| Credibility | Why should I believe their claims? |
| Compatibility | Will this work within my constraints? |
| Risk | What could go wrong? |
| Commitment | What am I agreeing to? |

Each dimension is evaluated against the business's commercial objectives.

The first release concentrates on three decisions that can be investigated through controlled examples:

1. Whether the original marketing promise is maintained.
2. Whether the requested commitment is proportionate to the offer.
3. Whether qualification requirements serve a documented commercial purpose.

## Evaluation modules

The longer-term methodology has three modules.

| Module | What it evaluates | Examples of criteria |
|---|---|---|
| **Copy and messaging** | How effectively the business communicates its offer | Customer relevance, value proposition clarity, specificity, claim substantiation, consistency between acquisition message and landing page |
| **Conversion and buyer psychology** | How the experience supports the decision to engage | Trust, risk reduction, objection handling, commitment expectations, conversion friction, lead qualification |
| **Design and presentation** | How visual execution supports communication | Information hierarchy, evidence placement, call-to-action visibility, form usability |

The first release covers selected criteria from the first two modules. Qualification, commitment and message continuity form the primary benchmark. Design evaluation follows later.
