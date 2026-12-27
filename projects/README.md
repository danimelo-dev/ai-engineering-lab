# Portfolio projects

[Home](../README.md) · [Chapter 1 guide](../learning/chapter-01-project-scope-service-boundaries-and-rag-orchestration/README.md) · [Experiments](../experiments/README.md)

## Stripe Webhook Assistant

**Stage: design.** A backend developer wants to understand why a payment webhook failed. The planned assistant will search Stripe documentation and explain what the evidence supports. The first design exercise sets the tests we will use to judge it.

| Artifact | Status | How to review |
| --- | --- | --- |
| [Scope draft](stripe-webhook-assistant/project-spec.md) | In progress | Check the end user, excluded requests, and initial success criteria. |
| [Proposed sources](stripe-webhook-assistant/corpus-sources.md) | 30 pages listed | Inspect the pages for coverage before collecting a versioned snapshot. |
| [Evaluation procedure](stripe-webhook-assistant/project-spec.md#repeatable-evaluation-procedure) | Proposed | Trace one question against the [hand-scored case](../learning/journal/chapter-01/02-evaluation-and-retrieval.md#my-stripe-reference-question). |

The next deliverables are an architecture note and pipeline contracts. Both are planned.

## How to follow this project

The [document inventory](stripe-webhook-assistant/corpus-sources.md) stays separate from the [study references](../learning/chapter-01-project-scope-service-boundaries-and-rag-orchestration/README.md#reading-sources). Use [the learner's assessment](../learning/journal/chapter-01/assessments.md) to check the reasoning behind the tests.

The project grows in one directory, `stripe-webhook-assistant/`. When a design decision changes, update its specification and link the journal entry explaining why. Keep experimental results in [experiments](../experiments/README.md). When a feature is runnable, add a local setup, a safe example, test commands, expected output, and links to the source and recorded run here.

## Milestone documentation

For each project milestone or design note, include the following section from the start. Keep the full results beside the exercise.

## Reusable Knowledge

**Concept:** What is the idea in one sentence?

**Why:** What problem does it help solve?

**How:** When would I use it, and what would I do?

**Example:** Where could I apply it in a different project?

**Key Takeaway:** What rule should I remember months from now?

**Physical notebook:** Write one rule in your own words and one short example or sketch. If you already wrote the rule, add only what changed.
