# Learning Journal — RAG Fundamentals

## Career Forge Chapter

Chapter 1 — Project Scope, Service Boundaries, and RAG Orchestration

## Today I Learned

### RAG definition

RAG stands for **Retrieval-Augmented Generation**. Its main goal is to help a model answer a question using evidence from sources such as technical documentation.

- **R — Retrieval.** Search the available documents for passages that match the query.
- **A — Augmentation.** Add the retrieved passages to the model's input alongside the original question.
- **G — Generation.** Use the question and the added context to write an answer supported by the sources.

### Classic RAG pattern

```mermaid
flowchart LR
    Q["User question"] -->|"Query"| R["R · Retrieval<br/>Search the documentation"]
    R -->|"Matching passages"| A["A · Augmentation<br/>Build the model input"]
    Q -->|"Original question"| A
    A -->|"Question + retrieved passages"| G["G · Generation<br/>Write the answer"]
    G --> O["Answer to the user"]
```

In the classic pattern I studied, the application sends a single search query and then passes the results to the model. Skipping a separate LLM call for query planning keeps the flow simpler and can reduce response time. [Microsoft Learn — Classic RAG pattern](https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview#classic-rag-pattern-for-foundry-iq)

- **What does search receive?** A query. In a simple system, it can be the user's exact question.
- **What does search return?** Matching passages from the documentation. Each passage can include its source, such as the page title and link.
- **How does the model use the results?** The model uses the retrieved documents or chunks as additional context to generate a relevant and grounded answer to the user's query.

For example, the model uses retrieved API documentation to explain why an HTTP `429` error occurs and how to handle it. If the passages do not explain the error, the assistant should say it does not have enough evidence to answer.

### RAG project scope

| Item | Stripe Webhook Assistant |
| --- | --- |
| User | A backend developer integrating Stripe payment webhooks for the first time. |
| Problem | They need to set up a webhook endpoint and troubleshoot events their app fails to receive or process. |
| Example question | “How do I verify that a webhook event came from Stripe?” |
| Outside the scope | “How do I design my checkout page?” |

### How to choose a RAG corpus

1. **What will users ask?** Start with a few realistic questions.
2. **Which sources can answer them?** Open sample pages and look for passages that support an answer. A page can have a related title and still lack the evidence you need.
3. **What counts as one document?** Pick a clear rule, count each source once, and save the links so you can find the same material later.

For this project, I count one documentation page as one document. The proposed corpus has 30 public Stripe documentation pages. [Corpus sources](corpus-sources.md)

### User question categories

Question categories show what users need the assistant to help them do. Matching each example question to a source helps me check whether the corpus covers that need. I can later use these questions to test whether retrieval finds useful evidence and whether the answer is grounded in it.

| Category | Example question | Stripe documentation |
| --- | --- | --- |
| Signature verification | How do I verify that a webhook event came from Stripe? | [Resolve signature verification errors](https://docs.stripe.com/events/manage-webhook-endpoints#signature-errors) |

The [scope draft](scope-draft.md) lists all five categories.

## One Thing I Still Want to Understand

I want to get better at scoping and designing RAG systems. How do I go from defining the user, the problem, and the corpus to deciding what each part of the system should do? I expect to revisit this in later lessons.
