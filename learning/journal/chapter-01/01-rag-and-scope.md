# Learning Journal — RAG Fundamentals

[Chapter guide](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/README.md) · [Handbook](../../README.md) · [Specification](../../../projects/stripe-webhook-assistant/project-spec.md)

[RAG and scope](#today-i-learned) · [Evaluation](02-evaluation-and-retrieval.md) · [Abstention and latency](03-abstention-and-latency.md) · [Assessments](assessments.md)

**Notebook 1 · RAG and scope.** Original explanations, support received and later feedback appear together. For a first reading, follow the chapter guide.

- [Today I Learned](#today-i-learned)
- [2026-12-24 — RAG evaluation fundamentals](#2026-12-24--rag-evaluation-fundamentals)
- [2026-12-24 — Follow the evidence from search to answer](#2026-12-24--follow-the-evidence-from-search-to-answer)
- [Open question](#one-thing-i-still-want-to-understand)

**Topic shortcuts:** [RAG](#rag-definition) · [Scope](#rag-project-scope) · [Evaluation](#what-should-i-check-in-the-final-answer) · [Evidence flow](#how-the-model-gets-its-evidence)

## Career Forge Chapter

Chapter 1 — Project Scope, Service Boundaries, and RAG Orchestration

## Reusable Knowledge

**Concept:** System design starts with the decisions a user needs to make.

**Why:** Each part of the system needs a clear job and a way to check its work.

**How:** Start with one user question. Identify the evidence needed, who should find it, and how to verify the final answer.

**Example:** For a travel policy assistant, search finds the expense limits. The assistant explains which limit applies. A reviewer checks the answer against the policy for the correct year.

**Key Takeaway:** Work backward from a user decision to the responsibilities of each stage.

**Physical notebook:** Draw one line from user decision → required evidence → responsible stage → check. Use the notebook prompts below for ideas you still need to practice.

## Today I Learned

### RAG definition

RAG stands for **Retrieval-Augmented Generation**. Its main goal is to help a model answer a question using evidence from sources such as technical documentation.

- **R — Retrieval.** Search the available documents for passages that match the query.
- **A — Augmentation.** Add the retrieved passages to the model's input alongside the original question.
- **G — Generation.** Use the question and the added context to write an answer supported by the sources.

#### Reusable Knowledge

**Concept:** Retrieval finds evidence. Augmentation adds it to the question. Generation uses both to answer.

**Why:** Each stage can fail independently.

**How:** For one question, trace the query, returned passages, model input, and final claims.

**Example:** A benefits assistant finds the right policy but drops the paragraph about contractors while building the prompt.

**Key Takeaway:** Check what crosses each boundary before changing the model.

**Physical notebook:** Draw the three stages and label the data that passes between them.

### Classic RAG pattern

[Classic RAG diagram](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/01-rag-fundamentals.md#classic-rag-pattern)

In the classic pattern I studied, the application sends a single search query and then passes the results to the model. Skipping a separate LLM call for query planning keeps the flow simpler and can reduce response time. [Microsoft Learn — Classic RAG pattern](https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview#classic-rag-pattern-for-foundry-iq)

- **What does search receive?** A query. In a simple system, it can be the user's exact question.
- **What does search return?** Matching passages from the documentation. Each passage can include its source, such as the page title and link.
- **How does the model use the results?** The model uses the retrieved documents or chunks as additional context to generate a relevant and grounded answer to the user's query.

For example, the model uses retrieved API documentation to explain why an HTTP `429` error occurs and how to handle it. If the passages do not explain the error, the assistant should say it does not have enough evidence to answer.

#### Reusable Knowledge

**Concept:** Classic RAG can start with one search followed by one generation call.

**Why:** A simple baseline makes it easier to tell whether a more complex design helps.

**How:** Save a few test questions. Compare answer quality and response time before and after adding query planning.

**Example:** A search for an exact error code may already find the right manual without rewriting the query.

**Key Takeaway:** Add a stage when it solves a problem you can measure.

**Physical notebook:** Write one reason to keep a simple baseline and one reason to try a second search.

### RAG project scope

| Item | Stripe Webhook Assistant |
| --- | --- |
| User | A backend developer integrating Stripe payment webhooks for the first time. |
| Problem | They need to set up a webhook endpoint and troubleshoot events their app fails to receive or process. |
| Example question | “How do I verify that a webhook event came from Stripe?” |
| Outside the scope | “How do I design my checkout page?” |

#### Reusable Knowledge

**Concept:** A use case defines who needs help, the task, and the boundary of the service.

**Why:** These choices determine which questions the system should handle.

**How:** Name the user, the decision they need to make, and one related request to exclude.

**Example:** A support assistant explains refund rules. Approving a refund needs a separate action and permission.

**Key Takeaway:** Define what the user can expect before choosing tools.

**Physical notebook:** Write a reusable scope sentence with blanks for user, task, and boundary.

### How to choose a RAG corpus

1. **What will users ask?** Start with a few realistic questions.
2. **Which sources can answer them?** Open sample pages and look for passages that support an answer. A page can have a related title and still lack the evidence you need.
3. **What counts as one document?** Pick a clear rule, count each source once, and save the links so you can find the same material later.

For this project, I count one documentation page as one document. The proposed corpus has 30 public Stripe documentation pages. [Corpus sources](../../../projects/stripe-webhook-assistant/corpus-sources.md)

#### Reusable Knowledge

**Concept:** A corpus is the collection of documents available to search.

**Why:** The answer may be missing even when many pages mention the topic.

**How:** Start with questions, verify supporting passages, and define how to count unique documents.

**Example:** Two links to different sections of one manual count once when the unit is a page.

**Key Takeaway:** Check coverage before counting documents.

**Physical notebook:** Write the three checks: user question, supporting passage, counting unit.

### User question categories

Question categories show what users need the assistant to help them do. Matching each example question to a source helps me check whether the corpus covers that need. I can later use these questions to test whether retrieval finds useful evidence and whether the answer is grounded in it.

| Category | Example question | Stripe documentation |
| --- | --- | --- |
| Signature verification | How do I verify that a webhook event came from Stripe? | [Resolve signature verification errors](https://docs.stripe.com/events/manage-webhook-endpoints#signature-errors) |

The [scope draft](../../../projects/stripe-webhook-assistant/project-spec.md#user-question-categories) lists all five categories.

#### Reusable Knowledge

**Concept:** Question categories group requests by the task a user wants to complete.

**Why:** They reveal needs that a list of source titles can hide.

**How:** Pair each category with a real question and a passage that could answer it. Flag gaps.

**Example:** A database guide covers installation but may lack a recovery procedure. Test those tasks separately.

**Key Takeaway:** Use categories to check coverage and later build test cases.

**Physical notebook:** Draw one row: user task → question → supporting passage. Keep the full table in the repo.

## One Thing I Still Want to Understand

I want to get better at scoping and designing RAG systems. How do I go from defining the user, the problem, and the corpus to deciding what each part of the system should do? I expect to revisit this in later lessons.

## 2026-12-24 — RAG evaluation fundamentals

I read the [Microsoft RAG evaluators guide](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/rag-evaluators) and drew the [RAG evaluation flow](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/04-evaluation-fundamentals.md) in my notebook.

### What should I check in the search results?

I check whether the retrieved passages are relevant to the user's question and contain useful information for answering it. This is **process evaluation**. The Retrieval evaluator looks at what search returned.

### What should I check in the final answer?

I use three **system evaluation** checks:

- **Groundedness:** Does the retrieved context support what the assistant says?
- **Relevance:** Does the answer directly address the user's question?
- **Response Completeness:** Does the answer include all critical details from the reference answer?

### Can one stage work while another fails?

Yes. In the worked example, a new employee asks how many vacation days they get. Search finds the policy that says **15 days per year**. The assistant answers **20 days per year**. Retrieval passes because the passage contains the answer. Groundedness fails because the answer contradicts that passage.

This reminds me of debugging a backend application. The final HTTP response alone may not tell me where the failure occurred. Checking the search results and the answer separately helps me decide which component to investigate first.

### Reusable Knowledge

**Concept:** Process checks inspect one stage. System checks judge the final response.

**Why:** A useful search can still lead to a wrong or incomplete answer.

**How:** Compare passages with the query, claims with evidence, relevance with the question, and completeness with the expected facts.

**Example:** A policy states 15 days. A reply of 20 days fails groundedness even though search found the policy.

**Key Takeaway:** Choose the right comparison for each check.

**Physical notebook:** Write the four comparisons above from memory. Add only unfamiliar words from the glossary.

### Words and expressions I want to remember

| English | Brazilian Portuguese |
|---|---|
| Retrieval | Recuperação |
| Retrieved context | Contexto recuperado |
| Groundedness | Fundamentação em evidências |
| Ground truth | Referência considerada correta |
| Relevance | Relevância |
| Completeness | Completude |
| Evidence | Evidência |
| Threshold | Limite de aprovação |
| Assess | Avaliar |
| Supported by | Sustentado por |
| Unsupported answer | Resposta sem sustentação |
| Fabricate information | Inventar informações |
| Addresses the question | Responde à pergunta |
| Failure occurred | A falha ocorreu |
| Needs improvement | Precisa de melhoria |
| Separately | Separadamente |

### Learning support

I used ChatGPT to understand the concepts, organize my notebook answers, create the flowchart, improve my English, and structure these notes. I later applied these concepts in [two independent cases](assessments.md#step-1--rag-evaluation-fundamentals).

## 2026-12-24 — Follow the evidence from search to answer

I studied [Microsoft Notebook 3](https://github.com/Azure-Samples/azure-search-classic-rag/blob/main/3-search-and-generate-answers.ipynb), especially **Example script for prompt and query** and **Review results**. I traced the [flow from search to answer](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/03-rag-orchestration.md).

### How the model gets its evidence

1. **Retrieval.** In this example, `top=5` asks search to return up to five ranked results. Each result represents a chunk. Several chunks can come from one page. This limit is separate from the token budget and from top-k sampling during generation. A small limit can leave out useful evidence. A larger limit can add noise and increase token usage, latency, and cost if I send more text to the model.
2. **Context formatting.** The notebook builds `sources_formatted` by joining each result's title, chunk text, and locations with separators. This prepares the evidence for the model and keeps each passage connected to its source. It does not format the final answer.
3. **Augmentation.** The application fills the question and source placeholders in `GROUNDED_PROMPT`. The resulting message contains the question, the evidence, and the instructions for using it.
4. **Generation.** The prompt tells the model to use only the supplied facts, cite its sources, and say when it lacks enough information. A prompt guides generation. A groundedness check tests whether the answer follows the evidence. I still need to check whether each citation supports its claim.

The variable names belong to this example. I can use the same ideas with other search tools and models.

### Reusable Knowledge

**Concept:** Retrieval depth limits the number of ranked results. Context assembly decides which evidence reaches the model.

**Why:** Increasing the result limit can add cost without fixing a missing passage.

**How:** Compare returned passage IDs with the formatted sources and final input. Track the text size separately.

**Example:** Search returns five chunks, but a size limit removes the fourth during assembly.

**Key Takeaway:** Trace the evidence across stages before tuning retrieval.

**Physical notebook:** Draw search results → formatted sources → model input. Mark where a passage could disappear.

### Stripe example — Failed deliveries

**Question:** If my webhook endpoint returns a `500` error, will Stripe try again?

**Evidence:** In live mode, Stripe retries failed deliveries for up to three days with exponential backoff. In a sandbox, Stripe retries three times over a few hours. If the destination is disabled or deleted when Stripe attempts a retry, future retries for that event stop. [Stripe Webhooks — Automatic retries](https://docs.stripe.com/webhooks#automatic-retries)

**My proposed answer:** Yes. In live mode, Stripe automatically retries failed webhook deliveries for up to three days using exponential backoff. [Stripe — Automatic retries](https://docs.stripe.com/webhooks#automatic-retries)

| Check | My judgment | Why |
| --- | --- | --- |
| Retrieval usefulness | Pass | The passage explains retries after a delivery failure. |
| Groundedness | Pass | The passage supports the live-mode claim. |
| Relevance | Pass | The answer directly addresses whether Stripe tries again. |
| Response completeness | Depends on the reference | The answer covers live mode. If the reference requires both environments, the sandbox policy is missing. |

#### Reusable Knowledge

**Concept:** A grounded prompt gives instructions before generation. Evaluation checks the actual output.

**Why:** A model can follow the evidence in general and still attach the wrong citation.

**How:** Preserve source identifiers during formatting. Compare each claim with the cited passage and check required conditions.

**Example:** A guide describes two environments. An answer about one may need a qualification if the user did not specify which.

**Key Takeaway:** Check the evidence, the citation, and the expected coverage separately.

**Physical notebook:** Write one question to ask before generation and one check to run afterward.

### What if search only finds registration instructions?

For this retry question, retrieval fails to find useful evidence. The assistant can still handle the missing information correctly by saying, “I don't have enough information in the provided context to answer this question.”

This is **abstention**. I need to test whether the assistant actually follows the prompt when the retrieved passages are insufficient. A search failure and a correct decision to abstain can happen in the same request.

#### Reusable Knowledge

**Concept:** Abstention means declining to make a claim when the available evidence is insufficient.

**Why:** A confident guess can lead users to act on unsupported advice.

**How:** Test questions with and without supporting evidence. Track both guesses and unnecessary refusals.

**Example:** A manual explains setup but omits a repair procedure. The assistant should state which detail it cannot verify.

**Key Takeaway:** Score evidence availability and answer behavior separately.

**Physical notebook:** Write the two errors to watch for: guessing and refusing when evidence exists.

### Technical vocabulary

| English | Brazilian Portuguese |
| --- | --- |
| Top-K | Seleção dos K resultados mais bem classificados |
| Highest-ranked results | Resultados mais bem classificados |
| Retrieved context | Contexto recuperado |
| Context Formatting | Formatação do contexto |
| Context Assembly | Montagem do contexto |
| Augmentation | Enriquecimento do contexto |
| Grounded Prompting | Fundamentação das respostas por meio de instruções ao modelo |
| Groundedness | Fundamentação em evidências |
| Trade-offs | Vantagens e desvantagens de uma decisão |
| Abstention | Abstenção |
| Insufficient evidence | Evidências insuficientes |
| Failed delivery | Falha na entrega |
| Automatic retries | Novas tentativas automáticas |
| Exponential backoff | Aumento exponencial do intervalo entre tentativas |
| Token usage | Consumo de tokens |
| Framework-independent | Independente de framework |



[Evaluation and retrieval](02-evaluation-and-retrieval.md) · [Abstention and latency](03-abstention-and-latency.md) · [Assessments](assessments.md) · [Chapter guide](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/README.md)
