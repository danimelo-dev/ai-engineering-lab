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

| Look up | Read | Apply or verify |
| --- | --- | --- |
| First RAG request | [Three stages](chapter-01-project-scope-service-boundaries-and-rag-orchestration/01-rag-fundamentals.md#classic-rag-pattern) | [Practice with a policy](chapter-01-project-scope-service-boundaries-and-rag-orchestration/01-rag-fundamentals.md#try-it-on-paper) |
| Scope and service boundaries | [Corpus selection](chapter-01-project-scope-service-boundaries-and-rag-orchestration/02-project-scope.md#choose-a-corpus) | [Handoff checks](chapter-01-project-scope-service-boundaries-and-rag-orchestration/03-rag-orchestration.md#check-one-handoff-at-a-time) |
| Find a failure | [Debugging path](chapter-01-project-scope-service-boundaries-and-rag-orchestration/04-evaluation-fundamentals.md#find-the-failure) | [Check a procedure](chapter-01-project-scope-service-boundaries-and-rag-orchestration/04-evaluation-fundamentals.md#check-an-answer) |
| Set an acceptance rule | [Evidence groups](chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#answer-only-what-the-evidence-supports) | [Project criteria](../projects/stripe-webhook-assistant/project-spec.md#initial-success-criteria) |

| Original RAG notes | [RAG definition](chapter-01-project-scope-service-boundaries-and-rag-orchestration/01-rag-fundamentals.md#classic-rag-pattern) | [Trace the pipeline](chapter-01-project-scope-service-boundaries-and-rag-orchestration/03-rag-orchestration.md) |
| Project boundaries and corpus | [Choosing sources](chapter-01-project-scope-service-boundaries-and-rag-orchestration/02-project-scope.md#choose-a-corpus) | [Scope and five question categories](../projects/stripe-webhook-assistant/project-spec.md#user-question-categories) |
| Response latency | [Timing diagrams](chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#types-of-latency) | [Practice timing](chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#practice-timing) · [Measurement rule](../projects/stripe-webhook-assistant/project-spec.md#response-latency) |
| Correct partial answer rate | [Compare the three groups](journal/chapter-01/03-abstention-and-latency.md#my-comparison-of-evidence-coverage-metrics) | [Acceptance criteria](../projects/stripe-webhook-assistant/project-spec.md#partial-evidence) |
| Partial evidence | [Two retry questions](journal/chapter-01/03-abstention-and-latency.md#my-answer--two-retry-questions) | [Scoring rule](../projects/stripe-webhook-assistant/project-spec.md#partial-evidence) |
| Unnecessary refusal rate | [Compare both test groups](journal/chapter-01/03-abstention-and-latency.md#my-answer--two-test-groups) | [Complete evidence](../projects/stripe-webhook-assistant/project-spec.md#complete-evidence--unnecessary-refusals) |
| Correct abstention rate | [Formula and example](journal/chapter-01/03-abstention-and-latency.md#my-proposed-limit) | [Decision rules](../projects/stripe-webhook-assistant/project-spec.md#abstention) |
| Missing context and abstention | [Evidence lost before generation](journal/chapter-01/assessments.md#independent-check-1--missing-sandbox-retry-passage) | [Insufficient evidence](journal/chapter-01/01-rag-and-scope.md#what-if-search-only-finds-registration-instructions) |
| Groundedness, relevance, completeness | [Evaluation diagram](chapter-01-project-scope-service-boundaries-and-rag-orchestration/04-evaluation-fundamentals.md#process-evaluation) | [Independent checks](journal/chapter-01/assessments.md#step-1--rag-evaluation-fundamentals) |
| Citation correctness | [Counting rule](journal/chapter-01/02-evaluation-and-retrieval.md#2026-12-26--step-3d-measuring-citation-correctness) | [Risk and acceptance rules](../projects/stripe-webhook-assistant/project-spec.md#citation-correctness) |
| Mean fact-level Recall@K | [Formula and five questions](journal/chapter-01/02-evaluation-and-retrieval.md#mean-fact-level-recallk) | [Practice with a different dataset](chapter-01-project-scope-service-boundaries-and-rag-orchestration/04-evaluation-fundamentals.md#practice-the-mean) |
| Fact-level Recall@K | [Simulated ranking](journal/chapter-01/02-evaluation-and-retrieval.md#my-ranked-example--simulated) | [Repeatable procedure](../projects/stripe-webhook-assistant/project-spec.md#repeatable-evaluation-procedure) |
| Technical English | [Evaluation terms](journal/chapter-01/01-rag-and-scope.md#words-and-expressions-i-want-to-remember) | [Retrieval vocabulary](journal/chapter-01/01-rag-and-scope.md#technical-vocabulary) |

## How to read the evidence

- **Reference:** Open the cited section to check a technical claim. The [chapter source guide](chapter-01-project-scope-service-boundaries-and-rag-orchestration/README.md#reading-sources) explains what each reading supports.
- **Learner work:** The journal preserves explanations, original attempts, and later corrections. Assessment records describe assistance and independent checks.
- **Proposal:** A design choice or threshold to test. **Simulation:** A hand-scored illustration. **Measured result:** A recorded run with reproducible inputs and outputs. Look for the run before treating a number as system performance.

[Start Chapter 1 →](chapter-01-project-scope-service-boundaries-and-rag-orchestration/README.md)
