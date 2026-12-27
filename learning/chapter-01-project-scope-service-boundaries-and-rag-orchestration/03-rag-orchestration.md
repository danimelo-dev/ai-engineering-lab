# 03 · From search to answer

[← Lesson 2](02-project-scope.md) · [Handbook](../README.md) · [Chapter 1](README.md) · [Lesson 4 →](04-evaluation-fundamentals.md)

**9 minutes · After lesson 2.** Trace a passage through a request. Identify which stage to inspect if the passage disappears.

A live webhook delivery failed. Search returns both the retry rules and an unrelated page on registration. Who chooses what the model sees? **Orchestration** is the application logic that coordinates the stages. A **service boundary** tells us who is responsible for an input or output.

Here **LLM** means large language model. **Top-K** means the first K results in search order. The diagram shows logical responsibilities. The same application can handle more than one of them.

## Trace the request

```mermaid
flowchart TD
    A["<b>User Question</b><br/>Receive the user's question"]
    B["<b>Retrieval — Top-K</b><br/>Return up to K<br/>ranked results"]
    C["<b>Retrieved Context</b><br/>Passages returned by search"]
    D["<b>Context Formatting</b><br/>Format passages<br/>and source details"]
    P["<b>Grounded Prompt</b><br/>Set rules for<br/>using evidence"]
    E["<b>Augmentation</b><br/>Combine question,<br/>passages, and instructions"]
    F["<b>Generation — LLM</b><br/>Use the assembled input<br/>to write the answer"]
    G["<b>Final Answer</b><br/>Cite the evidence or<br/>say it is insufficient"]

    A --> B
    B --> C
    C --> D
    A --> E
    D --> E
    P --> E
    E --> F
    F --> G

    classDef pipeline fill:#f1f5f9,stroke:#64748b,color:#0f172a
    classDef retrieval fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef prompt fill:#dcfce7,stroke:#16a34a,color:#14532d

    class A,C,E,F,G pipeline
    class B,D retrieval
    class P prompt
```

The original question goes to both search and prompt assembly. The prompt box shows the instructions in the prompt template. Augmentation fills the template with the question and the formatted sources. The last box shows the intended behavior. We still need to check the answer and its citations.

[Microsoft Notebook 3 — Example script for prompt and query](https://github.com/Azure-Samples/azure-search-classic-rag/blob/main/3-search-and-generate-answers.ipynb)

**Walkthrough:** Start with the developer's question about a failed delivery. Suppose one result contains the [retry rule](https://docs.stripe.com/webhooks#automatic-retries) with the live-mode condition. Keep that condition in the formatted passage along with the document title and section. A model can now tie the claim to the environment and cite the section. A safe copy of the trace should contain only public text and synthetic request identifiers.

## Check one handoff at a time

| Stage | Input → output | What to inspect |
| --- | --- | --- |
| Search | Query → ranked passages | Which result contains the retry rule and its environment? |
| Context preparation | Ranked passages → formatted evidence | Did the application keep the text and source together? |
| Prompt assembly | Question, instructions and evidence → model input | Is the relevant passage still there? |
| Generation | Model input → answer with citations or an explanation of missing evidence | Does the source support the stated conditions? |

These are teaching examples. The project still needs its engineering contracts in Practice Task 3. In [Microsoft Notebook 3](https://github.com/Azure-Samples/azure-search-classic-rag/blob/main/3-search-and-generate-answers.ipynb), follow the result limit and formatted sources into the prompt.

## Try it on paper

A trace shows two retrieved passages, `P1` about registration and `P2` about retries. The formatted context contains only `P1`. The final model request also contains only `P1`. In three minutes, name the first handoff to inspect and the artifacts you would compare. Explain whether the model has enough evidence to describe retries.

<details>
<summary>Check the trace</summary>

Compare the ranked list with the formatted context. P2 disappears between those stages. The trace locates the loss but cannot tell you whether a filter or a size limit caused it. The registration passage alone cannot establish the retry policy.

</details>

## Reusable Knowledge

**Concept:** A pipeline contract states the inputs and outputs of a stage.

**Why:** Clear boundaries make it possible to locate lost evidence during debugging.

**How:** For each stage, name its inputs, output, and one observable check. Use a small saved case to trace the handoff.

**Example:** If search returns a policy passage but it never appears in the prompt, inspect assembly first.

**Key Takeaway:** Verify what the next stage received.

**Physical notebook:** Add “input → output → check” under the diagram you already have.

## Apply it to the project

Compare the [Stripe case](../journal/chapter-01/01-rag-and-scope.md#stripe-example--failed-deliveries) with the [evaluation procedure](../../projects/stripe-webhook-assistant/project-spec.md#repeatable-evaluation-procedure). A saved ranking shows what search found. Inspect the model input to see which passages survived.

[Original entry](../journal/chapter-01/01-rag-and-scope.md#how-the-model-gets-its-evidence) · [Assessment evidence](../journal/chapter-01/assessments.md#step-2--follow-the-evidence-from-search-to-answer) · [Reading sources](README.md#reading-sources)

[← Lesson 2](02-project-scope.md) · [Handbook](../README.md) · [Chapter 1](README.md) · [Lesson 4 →](04-evaluation-fundamentals.md)
