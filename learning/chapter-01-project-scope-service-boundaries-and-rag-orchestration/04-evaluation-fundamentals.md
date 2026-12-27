# 04 · Where did the answer go wrong?

[← Lesson 3](03-rag-orchestration.md) · [Handbook](../README.md) · [Chapter 1](README.md) · [Lesson 5 →](05-success-criteria.md)

**12 minutes · After lesson 3.** Diagnose a missing detail and calculate evidence coverage for a set of questions.

A developer needs the retry rules for two environments. An assistant can quote a true rule for one and still leave the other unanswered. Check the search output and the response separately. A reference answer lists what a complete response should include.

Solid arrows show how a request moves through the assistant. Dashed arrows show what we evaluate.

```mermaid
flowchart TD
    A["<b>User Question</b><br/>Receive the question"]

    B["<b>Retrieval</b><br/>Search the documents"]

    C["<b>Retrieved Context</b><br/>Passages found"]

    D["<b>Augmentation</b><br/>Combine question, prompt,<br/>and passages"]

    E["<b>Generation — LLM</b><br/>Write an answer<br/>using the context"]

    F["<b>Final Answer</b><br/>Reply to the user"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F

    subgraph PE["Process Evaluation"]
        R["<b>Retrieval Evaluator</b><br/>Are the passages relevant<br/>to the question?"]
    end

    subgraph SE["System Evaluation"]
        direction TB

        G["<b>Groundedness</b><br/>Does the context support<br/>the answer’s claims?"]

        Q["<b>Relevance</b><br/>Does the answer address<br/>the user's question?"]

        RC["<b>Response Completeness</b><br/>Does the answer cover the<br/>key facts in the reference?"]
    end

    C -.->|Evaluate retrieved context| R

    F -.->|Evaluate final answer| G
    F -.-> Q
    F -.-> RC

    classDef pipeline fill:#f1f5f9,stroke:#64748b,color:#0f172a,stroke-width:1.5px
    classDef process fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,stroke-width:1.5px
    classDef system fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:1.5px

    class A,B,C,D,E,F pipeline
    class R process
    class G,Q,RC system

    style PE fill:#eff6ff,stroke:#2563eb,color:#1e3a8a
    style SE fill:#f0fdf4,stroke:#16a34a,color:#14532d
```

*Diagram and evaluator commentary adapted from the learner’s study materials. The diagnostic path and practice prompts below are mentor guidance.*

## Process evaluation

I can check an individual stage before looking at the answer. Here, the Retrieval evaluator compares the retrieved passages with the user's question. A search can return passages that are on topic but still miss the detail the user needs.

## System evaluation

I compare the final answer with a different reference for each check. The dashed arrows show the output under review. The table lists the other inputs.

| Evaluator | Compare the final answer with | What I check |
| --- | --- | --- |
| Groundedness | Retrieved context | Does the evidence support the claims? |
| Relevance | User question | Does the answer address what the user asked? |
| Response Completeness | Ground-truth reference answer | Did the answer include the critical expected information? |

These checks can run offline on saved examples, in automated tests, or during a quality review. They do not have to run on every production request.

[Microsoft Learn — RAG evaluators](https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/rag-evaluators) · [Journal example](../journal/chapter-01/01-rag-and-scope.md#can-one-stage-work-while-another-fails)

**Worked case:** A developer asks about sandbox retries. The model sees a passage about live mode and a second one about the sandbox. It gives the correct sandbox rule but cites the live-mode section. Which check catches the error? Check the [independent reasoning](../journal/chapter-01/assessments.md#independent-check-2--sandbox-retry-citation) after deciding.

## Find the failure

Search can find the right passage and the application can still leave it out of the model input. Trace one claim through these decisions.

Solid arrows show how a request moves through the assistant. Dashed arrows show what we evaluate.

```mermaid
flowchart TD
    A{"Did search find the needed fact?"}
    A -->|No| B["Check the corpus and ranking"]
    A -->|Yes| C{"Did the fact reach the model?"}
    C -->|No| D["Inspect context assembly"]
    C -->|Yes| E{"Does the answer use it correctly?"}
    E -->|No| F["Review the generated claim"]
    E -->|Yes| G{"Does the cited passage support it?"}
    G -->|No| H["Review the citation"]
    G -->|Yes| I["Check for missing details"]
```

In plain English, check search results, model input, the answer, and its citation in that order. When the evidence is missing, also check [whether the assistant should abstain](../journal/chapter-01/01-rag-and-scope.md#what-if-search-only-finds-registration-instructions).

## Count facts and citations

- **Fact-level Recall@K:** Before searching, list the facts needed for the answer. K is how many ranked passages you inspect. Divide distinct facts found by facts required. If two passages repeat A and neither includes B, coverage is 1/2. [Simulated ranking](../journal/chapter-01/02-evaluation-and-retrieval.md#my-ranked-example--simulated)
- **Mean recall:** Give each answerable question one vote. Average the individual scores before rounding. [Five simulated questions](../journal/chapter-01/02-evaluation-and-retrieval.md#mean-fact-level-recallk)
- **Citation correctness:** Count each claim and its citation as one pair. A claim can be grounded in another passage and still cite the wrong page. [Evidence review](../journal/chapter-01/02-evaluation-and-retrieval.md#evidence-review)

These counting rules belong to this project. See the [OpenAI guide](https://developers.openai.com/api/docs/guides/evaluation-best-practices/#design-your-eval-process) for how to choose a dataset and a metric.

**Simulated ranking:** A developer needs two facts. Search returns the retry window at rank 1, repeats it at rank 2 and gives the retry method at rank 3. Recall@2 is 1/2 (50%). Recall@3 is 2/2 (100%). The result tells us about search. To assess the reply, inspect the text the developer actually saw.

### Practice the mean

**Mentor exercise · 5 minutes.** A travel assistant needs one fact for a fare question, two for a route, and four for a trip abroad. The first five passages for each question support 1 of 1, 2 of 2, and 3 of 4 facts respectively. The missing fact is a required entry permit.

Calculate the mean fact-level Recall@5 with equal weight per question. Compare it with a hypothetical 90% target. Explain what the missing fact means for your approval decision. Check that you can explain the counting unit, the arithmetic, and the risk before reviewing the [learner's assessment](../journal/chapter-01/assessments.md#step-4--mean-fact-level-recallk).

<details>
<summary>Review the calculation after trying it</summary>

The scores are 100%, 100%, and 75%. Their mean is about 91.67%. It clears the illustrative average. A missing permit could prevent travel, so a separate critical check can block approval.

</details>

### Check an answer

**Paper exercise · No account or code required.** A user asks which command exports a report and where the file goes. A passage says “Run `report export`. The file appears in Downloads.” The assistant replies “Run `report export`” and cites that passage.

Decide whether search found both facts, whether the cited passage supports the answer, and whether the user has a complete procedure. Give one reason per decision before revealing the review.

<details>
<summary>Check your reasoning</summary>

Search found both facts. The source supports the command. The response omits the destination, so it is incomplete. Adding a second passage that repeats the command would leave fact coverage unchanged.

</details>

For independent practice, change one detail and explain which judgment changes. Compare your reasoning with the learner's [local forwarding assessment](../journal/chapter-01/assessments.md#independent-check-1--local-webhook-forwarding). The recorded assessment belongs to the learner. This reader exercise is an editorial example.

## Reusable Knowledge

**Concept:** A stage check tells me where to investigate. An answer check tells me what the user received.

**Why:** The same bad answer can come from different failures.

**How:** Follow the solid arrows to trace the request. At each dashed arrow, identify the output and the reference needed for that check.

**Example:** When the passage includes both installation steps but the reply omits one, review completeness.

**Key Takeaway:** Choose a reference that matches the question you are testing.

**Physical notebook:** Add the reference beside each evaluator on your existing drawing. Skip redrawing the pipeline.

## Apply it to the project

Use the [repeatable procedure](../../projects/stripe-webhook-assistant/project-spec.md#repeatable-evaluation-procedure) to trace the [retry question](../journal/chapter-01/02-evaluation-and-retrieval.md#my-stripe-reference-question). Check each condition against the source. This hand-scored exercise has no live benchmark data.

[Original entry](../journal/chapter-01/02-evaluation-and-retrieval.md#mean-fact-level-recallk) · [Assessment evidence](../journal/chapter-01/assessments.md#step-4--mean-fact-level-recallk) · [Reading sources](README.md#reading-sources)

[← Lesson 3](03-rag-orchestration.md) · [Handbook](../README.md) · [Chapter 1](README.md) · [Lesson 5 →](05-success-criteria.md)
