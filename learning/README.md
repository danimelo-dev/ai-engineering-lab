# Production RAG & Advanced Retrieval — Handbook

[Home](../README.md) · [Chapter 1](chapter-01-project-scope-service-boundaries-and-rag-orchestration/README.md) · [Project](../projects/README.md) · [Study records](chapter-01-project-scope-service-boundaries-and-rag-orchestration/README.md#study-records)

**Start with a question:** What would a developer need to see before trusting a webhook assistant? Follow that question through the chapters below. For a quick lookup, use the [topic index](#quick-reference).

## Choose a path

**First visit:** [What is RAG?](chapter-01-project-scope-service-boundaries-and-rag-orchestration/01-rag-fundamentals.md) → [Scope](chapter-01-project-scope-service-boundaries-and-rag-orchestration/02-project-scope.md) → [Service boundaries](chapter-01-project-scope-service-boundaries-and-rag-orchestration/03-rag-orchestration.md) → [Evaluation](chapter-01-project-scope-service-boundaries-and-rag-orchestration/04-evaluation-fundamentals.md) → [Success criteria](chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md).

**Study history:** [RAG and scope](journal/chapter-01/01-rag-and-scope.md) · [Evaluation and retrieval](journal/chapter-01/02-evaluation-and-retrieval.md) · [Abstention and latency](journal/chapter-01/03-abstention-and-latency.md) · [Assessment record](journal/chapter-01/assessments.md).

**Engineering review:** [Project catalog](../projects/README.md) · [Current specification](../projects/stripe-webhook-assistant/project-spec.md) · [Experiment requirements](../experiments/README.md).

## Reading path

The sequence follows the [Career Forge roadmap](../roadmap/roadmap.md). The questions explain how each chapter contributes to this project. Links appear as chapters become available.

| Chapter | Engineering question | Reading status |
| --- | --- | --- |
| [01 · Scope, service boundaries and RAG orchestration](chapter-01-project-scope-service-boundaries-and-rag-orchestration/README.md) | Who needs the assistant, and what counts as a useful answer? | In progress |
| 02 · Parsing and chunking | Where should we split a page so its conditions stay with its rules? | Planned |
| 03 · Embeddings and indexes | How will a passage be represented and traced back to its source? | Planned |
| 04 · Baseline retrieval | What evidence can a simple search find? | Planned |
| 05 · Hybrid search | When do exact terms and semantic matches help each other? | Planned |
| 06 · Reranking | Which candidates deserve space in the prompt? | Planned |
| 07 · Generation and citations | When should the assistant cite a passage or abstain? | Planned |
| 08 · Evaluation | Which change improved the answer, and how can we tell? | Planned |
| 09 · Latency and cost | How much time and money does the improvement cost? | Planned |
| 10 · Production controls | How will we detect stale evidence and failures? | Planned |

## Quick reference

Open a topic for the full explanation. Use the last column to check the reading, example or project rule. See the [Chapter 1 sources](chapter-01-project-scope-service-boundaries-and-rag-orchestration/README.md#reading-sources) for the reading list and study records.

| Topic | What to remember | Apply or review | Source or origin |
| --- | --- | --- | --- |
| [RAG definition](journal/chapter-01/01-rag-and-scope.md#rag-definition) | Retrieval-augmented generation (RAG) uses information found by search to help write an answer. | [Trace the pipeline](chapter-01-project-scope-service-boundaries-and-rag-orchestration/03-rag-orchestration.md) | [Classic RAG](https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview#classic-rag-pattern-for-foundry-iq) |
| [First RAG request](chapter-01-project-scope-service-boundaries-and-rag-orchestration/01-rag-fundamentals.md#classic-rag-pattern) | Search finds passages. The app adds them to the question so the model can use them. | [Practice with a policy](chapter-01-project-scope-service-boundaries-and-rag-orchestration/01-rag-fundamentals.md#try-it-on-paper) | [Microsoft Learn](https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview#classic-rag-pattern-for-foundry-iq) |
| [Project boundaries and corpus](chapter-01-project-scope-service-boundaries-and-rag-orchestration/02-project-scope.md#choose-a-corpus) | For each in-scope question, find a passage that supports the answer. | [Scope and five question categories](../projects/stripe-webhook-assistant/project-spec.md#user-question-categories) | [Stripe retries](https://docs.stripe.com/webhooks#automatic-retries) |
| [Service boundaries](chapter-01-project-scope-service-boundaries-and-rag-orchestration/03-rag-orchestration.md#trace-the-request) | Identify who searches, who prepares the evidence and who writes the answer. | [Handoff checks](chapter-01-project-scope-service-boundaries-and-rag-orchestration/03-rag-orchestration.md#check-one-handoff-at-a-time) | [Notebook 3](https://github.com/Azure-Samples/azure-search-classic-rag/blob/main/3-search-and-generate-answers.ipynb) |
| [Find a failure](chapter-01-project-scope-service-boundaries-and-rag-orchestration/04-evaluation-fundamentals.md#find-the-failure) | Trace a missing fact from search through the prompt to the answer. | [Check a procedure](chapter-01-project-scope-service-boundaries-and-rag-orchestration/04-evaluation-fundamentals.md#check-an-answer) | [Microsoft evaluators](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/rag-evaluators) |
| [Groundedness, relevance and completeness](chapter-01-project-scope-service-boundaries-and-rag-orchestration/04-evaluation-fundamentals.md#process-evaluation) | Does the evidence support the answer? Does it address the question and include every required fact? | [Independent checks](journal/chapter-01/assessments.md#step-1--rag-evaluation-fundamentals) | [Microsoft evaluators](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/rag-evaluators) |
| [Fact-level Recall@K](journal/chapter-01/02-evaluation-and-retrieval.md#my-ranked-example--simulated) | Count each required fact once in the first K passages. Divide by all required facts. | [Repeatable procedure](../projects/stripe-webhook-assistant/project-spec.md#repeatable-evaluation-procedure) | [Retry example](journal/chapter-01/02-evaluation-and-retrieval.md#my-stripe-reference-question) |
| [Mean fact-level Recall@K](journal/chapter-01/02-evaluation-and-retrieval.md#mean-fact-level-recallk) | Average the question scores, giving each question equal weight. | [Practice with a different dataset](chapter-01-project-scope-service-boundaries-and-rag-orchestration/04-evaluation-fundamentals.md#practice-the-mean) | [Project metric](../projects/stripe-webhook-assistant/project-spec.md#initial-success-criteria) |
| [Citation correctness](journal/chapter-01/02-evaluation-and-retrieval.md#2026-12-26--step-3d-measuring-citation-correctness) | Check each claim against the exact passage it cites. | [Risk and acceptance rules](../projects/stripe-webhook-assistant/project-spec.md#citation-correctness) | [Citation exercise](journal/chapter-01/02-evaluation-and-retrieval.md#evidence-review) |
| [Set an acceptance rule](chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#answer-only-what-the-evidence-supports) | Choose a metric and a limit before scoring the answers. | [Project criteria](../projects/stripe-webhook-assistant/project-spec.md#initial-success-criteria) | [OpenAI guide](https://developers.openai.com/api/docs/guides/evaluation-best-practices/#design-your-eval-process) |
| [Missing context and abstention](journal/chapter-01/assessments.md#independent-check-1--missing-sandbox-retry-passage) | Check which passages reached the model before judging its refusal. | [Insufficient evidence](journal/chapter-01/01-rag-and-scope.md#what-if-search-only-finds-registration-instructions) | [Notebook 3](https://github.com/Azure-Samples/azure-search-classic-rag/blob/main/3-search-and-generate-answers.ipynb) |
| [Correct abstention rate](journal/chapter-01/03-abstention-and-latency.md#my-proposed-limit) | When evidence supports none of the requested facts, how often did the assistant explain the gap and avoid guessing? | [Decision rules](../projects/stripe-webhook-assistant/project-spec.md#abstention) | [Decision table](journal/chapter-01/03-abstention-and-latency.md#my-decision-rule) |
| [Unnecessary refusal rate](journal/chapter-01/03-abstention-and-latency.md#my-answer--two-test-groups) | Of all fully answerable questions, what share did the assistant refuse? | [Complete evidence](../projects/stripe-webhook-assistant/project-spec.md#complete-evidence--unnecessary-refusals) | [Proposed limit](journal/chapter-01/03-abstention-and-latency.md#my-initial-refusal-limit) |
| [Partial evidence](journal/chapter-01/03-abstention-and-latency.md#my-answer--two-retry-questions) | Answer the supported parts and name what is missing. | [Scoring rule](../projects/stripe-webhook-assistant/project-spec.md#partial-evidence) | [Stripe example](https://docs.stripe.com/webhooks#automatic-retries) |
| [Correct partial answer rate](journal/chapter-01/03-abstention-and-latency.md#my-comparison-of-evidence-coverage-metrics) | Of all partly answerable questions, what share passed every check? | [Acceptance criteria](../projects/stripe-webhook-assistant/project-spec.md#partial-evidence) | [Target rationale](journal/chapter-01/03-abstention-and-latency.md#my-partial-answer-target) |
| [Response latency](chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#types-of-latency) | Time the request until the full answer and citations are visible. | [Practice timing](chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#practice-timing) · [Measurement rule](../projects/stripe-webhook-assistant/project-spec.md#response-latency) | [Token timing](https://docs.nvidia.com/nim/benchmarking/llm/latest/metrics.html#time-to-first-token) · [Elapsed time](https://www.w3.org/TR/hr-time-3/#sec-monotonic-clock) |
| [Technical English](journal/chapter-01/01-rag-and-scope.md#words-and-expressions-i-want-to-remember) | Top K means the first K ranked results. Retrieved context is the evidence search returned. | [Retrieval vocabulary](journal/chapter-01/01-rag-and-scope.md#technical-vocabulary) | [Microsoft evaluators](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/rag-evaluators) |

## How to read the evidence

- **Reference:** Open the cited section to check a technical claim. The [chapter source guide](chapter-01-project-scope-service-boundaries-and-rag-orchestration/README.md#reading-sources) explains what each reading supports.
- **Learner work:** The journal preserves explanations, original attempts, and later corrections. Assessment records describe assistance and independent checks.
- **Proposal:** A design choice or threshold to test. **Simulation:** A hand-scored illustration. **Measured result:** A recorded run with reproducible inputs and outputs. Look for the run before treating a number as system performance.

[Start Chapter 1 →](chapter-01-project-scope-service-boundaries-and-rag-orchestration/README.md)
