# 01 · What does RAG add to an answer?

[Handbook](../README.md) · [Chapter 1](README.md) · [Lesson 2 →](02-project-scope.md)

**6 minutes · Start here.** By the end you can explain the three letters using one question and one passage.

## A question with a condition

A developer asks, “Will the service try again after my endpoint returns an error?” Imagine a manual with one retry policy for live accounts and another for test accounts. A useful answer needs the rule for the right environment.

**Retrieval-augmented generation (RAG)** gives a language model evidence to use when answering. A *passage* is a short piece of a document. The following classic pattern uses one search.

A **query** is the text you send to search. A **prompt** is what the model receives, including the instructions and the question. A **citation** points to the passage a reader can check.

## Classic RAG pattern

```mermaid
flowchart LR
    Q["User question"] -->|"Query"| R["R · Retrieval<br/>Search the documentation"]
    R -->|"Matching passages"| A["A · Augmentation<br/>Build the model input"]
    Q -->|"Original question"| A
    A -->|"Question + retrieved passages"| G["G · Generation<br/>Write the answer"]
    G --> O["Answer to the user"]
```

1. **Retrieval:** Search for passages that match the question.
2. **Augmentation:** Combine the original question, passages and instructions into the input the model will read.
3. **Generation:** The language model uses that input to write the answer. A reader still needs to verify its claims.

The question reaches the model even if search returns nothing. A fluent response alone tells you very little about which evidence the model saw.

**Reading:** [Microsoft Learn — Classic RAG pattern](https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview#classic-rag-pattern-for-foundry-iq). Follow the handoff from search to the application and model.

## Try it on paper

A fictional library manual says “Visitors may borrow two books.” A student asks how many books a staff member can borrow. In two minutes, name the evidence you have and the condition you still need to check.

<details>
<summary>Check your reasoning</summary>

The rule describes visitors. To answer about staff, look for a rule covering staff or a statement that both groups share a limit. The number alone is insufficient.

</details>

## Reusable Knowledge

**Concept:** Retrieval brings supporting text into a request.

**Why:** The system needs evidence for the conditions in the question.

**How:** Compare the user, environment and time period with the passage before relying on it.

**Example:** A trial plan and a paid plan may have different storage limits.

**Key Takeaway:** Keep each rule with its conditions.

**Physical notebook:** Sketch search → add evidence → write an answer. Write one condition worth checking.

## Apply it to the project

The Stripe assistant needs to distinguish live and sandbox events. Look at the [failed-delivery question](../../projects/stripe-webhook-assistant/project-spec.md#user-question-categories) and underline the words you would ask the developer to clarify.

[Study record](../journal/chapter-01/01-rag-and-scope.md#rag-definition) · [Related evaluation check](../journal/chapter-01/assessments.md#step-1--rag-evaluation-fundamentals) · [Project draft](../../projects/stripe-webhook-assistant/project-spec.md) · [Reading sources](README.md#reading-sources)

[Handbook](../README.md) · [Chapter 1](README.md) · [Lesson 2 →](02-project-scope.md)
