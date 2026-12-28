# Chapter 1 · Project Scope, Service Boundaries, and RAG Orchestration

[Handbook](../README.md) · [Start lesson 1](01-rag-fundamentals.md) · [Stripe project](../../projects/stripe-webhook-assistant/project-spec.md) · [Reading sources](#reading-sources)

**How can I trust a RAG answer?** Imagine your webhook endpoint returns an HTTP 500. A developer asks whether the event will arrive again. To answer, you need to know which rule applies and where to find it. This chapter follows that question from the first search to a testable project decision.

**In progress · Design phase.** Start with a browser and a notebook. No account, API key or coding experience with AI is required. A webhook is a message that one service sends to another over HTTP. A 500 response means the receiving server reported an error.

**A concrete starting point:** Open [Stripe's retry policy](https://docs.stripe.com/webhooks#automatic-retries) and find the condition that changes the rule. When you reach lesson 3, check that this condition survives formatting. In lesson 4, ask whether a retry rule for the wrong environment would still pass an evidence check.

## Reading order

Allow about 45 minutes including practice. Each lesson builds on the previous one. The [journal](#study-records) keeps the original session order.

| Lesson | Time | What to produce |
| --- | --- | --- |
| [01 · RAG fundamentals](01-rag-fundamentals.md) | 6 min | Explain how an answer uses a source. |
| [02 · Project scope](02-project-scope.md) | 8 min | Decide which questions the assistant should handle. |
| [03 · RAG orchestration](03-rag-orchestration.md) | 9 min | Trace a missing passage across a service boundary. |
| [04 · Evaluation fundamentals](04-evaluation-fundamentals.md) | 12 min | Score a ranking and diagnose one answer. |
| [05 · Success criteria](05-success-criteria.md) | 10 min | Explain a test rule and identify an open decision. |

These lessons introduce evaluation so we can define the project before coding. The full evaluation workflow comes in Chapter 8. Reader exercises and navigation were prepared with mentor assistance. Use the [assessment history](../journal/chapter-01/assessments.md) to check what the learner demonstrated independently.

### Reusable Knowledge

**Concept:** A project boundary determines what evidence the system needs.

**Why:** Correct documentation about the wrong environment can lead to a bad decision.

**How:** Check the user task, the source, the service handoff and the acceptance rule in sequence.

**Example:** A help desk guide can explain a password reset but cannot confirm that a particular reset succeeded without an activity record.

**Key Takeaway:** Trace a user question to a test before implementing it.

**Physical notebook:** Draw one line connecting question → supporting passage → decision → test. Add only the missing part if you already have the sketch.

## How the project grows

| Stage | What the reader can inspect |
| --- | --- |
| First attempt | The [original timing decision](../journal/chapter-01/03-abstention-and-latency.md#my-timing-decision) and the help received. |
| Reviewed lesson | The [visible milestones](05-success-criteria.md#types-of-latency) and a [paper exercise](05-success-criteria.md#practice-timing). |
| Project decision | The [timer boundaries](../../projects/stripe-webhook-assistant/project-spec.md#response-latency) and [remaining decisions](../../projects/stripe-webhook-assistant/project-spec.md#success-criteria-to-define). |
| Future test | Once a real run exists, link its inputs, commands and results from the [project catalog](../../projects/README.md). |

This is the first chapter of the [ten-chapter roadmap](../../roadmap/roadmap.md). [Chapter 2 will cover parsing and chunking](../README.md#reading-path).

## Project deliverables

| Career Forge practice task | Where to inspect the work |
| --- | --- |
| 1 · Define the target corpus and success criteria | [Specification draft](../../projects/stripe-webhook-assistant/project-spec.md) and [source list](../../projects/stripe-webhook-assistant/corpus-sources.md). The [abstention rules](../../projects/stripe-webhook-assistant/project-spec.md#abstention) cover all three evidence groups. The [latency boundaries](../../projects/stripe-webhook-assistant/project-spec.md#response-latency) are defined. The numerical target is open. |
| 2 · Choose the stack and runtime | Planned architecture note. |
| 3 · Specify orchestration contracts and measurement | Planned component diagram and stage contracts. The diagrams in the lessons describe concepts. |

## Study records

[1 · RAG and scope](../journal/chapter-01/01-rag-and-scope.md) · [2 · Evaluation and retrieval](../journal/chapter-01/02-evaluation-and-retrieval.md) · [3 · Abstention and latency](../journal/chapter-01/03-abstention-and-latency.md) · [Assessment history](../journal/chapter-01/assessments.md)

The journal preserves first attempts, learning support, and corrections. The project draft records current decisions. Choose the [quick reference](../README.md#quick-reference) to find a formula or the [roadmap](../../roadmap/roadmap.md) to see what comes later.

## Reading sources

Use the roadmap list to find assigned materials and the lesson sources to check individual claims. The [project specification](../../projects/stripe-webhook-assistant/project-spec.md#initial-success-criteria) explains how this assistant counts facts, scores citations and handles missing evidence. The proposed targets come from the project exercises. The hand-scored examples use simulated results.

### Career Forge materials

The [roadmap](../../roadmap/roadmap.md) lists these three resources. The journal records the sections used in the exercises.

| Roadmap resource | What to look for | Related study record |
| --- | --- | --- |
| [Azure AI Search tutorial](https://learn.microsoft.com/en-us/azure/search/tutorial-rag-build-solution-maximize-relevance) | The tutorial now opens the sample repository. In [Notebook 3](https://github.com/Azure-Samples/azure-search-classic-rag/blob/main/3-search-and-generate-answers.ipynb), follow the search results into the prompt. | [Search to answer](../journal/chapter-01/01-rag-and-scope.md#how-the-model-gets-its-evidence) |
| [OpenAI API platform](https://platform.openai.com/overview?country=231) | Use the platform overview to find API documentation. The evaluation exercise used the specific [evaluation guide](https://developers.openai.com/api/docs/guides/evaluation-best-practices/#design-your-eval-process). | [Evaluation design](../journal/chapter-01/02-evaluation-and-retrieval.md#2026-12-26--step-3b-design-the-evaluation-process) |
| [Day 29 · Enterprise RAG and MCP](https://www.youtube.com/watch?v=lWClsIw9gN8) | Roadmap video on system design. | No viewing notes recorded. |

### Sources used in the lessons

| Source and section | What it supports |
| --- | --- |
| [Microsoft Learn — Classic RAG pattern](https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview#classic-rag-pattern-for-foundry-iq) | How an application connects search with generation. |
| [Microsoft Notebook 3](https://github.com/Azure-Samples/azure-search-classic-rag/blob/main/3-search-and-generate-answers.ipynb) · Example script for prompt and query, Review results | How the sample sets the result limit and formats evidence for the model. |
| [Microsoft Learn — RAG evaluators](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/rag-evaluators) · Process and system evaluation | Which inputs to compare when diagnosing a failure. |
| [OpenAI — Design your eval process](https://developers.openai.com/api/docs/guides/evaluation-best-practices/#design-your-eval-process) · Example: Q&A over docs | How to connect a goal, a dataset, and a metric. Our fact-counting rule is a local choice. |
| [Stripe — Automatic retries](https://docs.stripe.com/webhooks#automatic-retries) · [CLI listen](https://docs.stripe.com/cli/listen) | Primary evidence for the retry and citation exercises. |

[Stripe — Verify events are sent from Stripe](https://docs.stripe.com/webhooks#verify-events-are-sent-from-stripe) explains why the [retrieval target](../../projects/stripe-webhook-assistant/project-spec.md#initial-success-criteria) includes a separate review of missed security evidence. The percentage is a project proposal.

[NVIDIA — Time to First Token](https://docs.nvidia.com/nim/benchmarking/llm/latest/metrics.html#time-to-first-token) explains token receipt. [W3C — High Resolution Time](https://www.w3.org/TR/hr-time-3/#sec-monotonic-clock) covers elapsed time. The display boundary is a local design decision.

[← Handbook](../README.md) · [Start lesson 1 →](01-rag-fundamentals.md)
