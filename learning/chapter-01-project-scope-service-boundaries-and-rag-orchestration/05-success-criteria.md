# 05 · What would count as a good answer?

[← Lesson 4](04-evaluation-fundamentals.md) · [Handbook](../README.md) · [Chapter 1](README.md) · [Project review →](../../projects/README.md)

**10 minutes · After lesson 4.** Turn a measurement into a pass rule and decide when a critical failure outweighs a good average.

A **metric** tells you what to count. A **target** sets the acceptable result. A **measurement** records what actually happened. A developer wants reliable help with failed deliveries. Before implementing search, decide how to recognize a useful result and how to respond when evidence is missing.

## Decide what to test

| Decision | What could go wrong? | Check |
| --- | --- | --- |
| Retrieval | Search misses a required condition. | [Compare the first K passages](../../projects/stripe-webhook-assistant/project-spec.md#repeatable-evaluation-procedure) with required facts for each question. |
| Citations | A page refers to a different environment. | [Inspect each claim and its source](../../projects/stripe-webhook-assistant/project-spec.md#citation-correctness). |
| Abstention | The assistant guesses or refuses too often. | [Score each group](../../projects/stripe-webhook-assistant/project-spec.md#abstention) against the evidence that reached the model. |
| Latency | The first words appear long before the developer can act. | [Time the entire request](../../projects/stripe-webhook-assistant/project-spec.md#response-latency) and check quality separately. |

**Simulated decision:** Suppose 19 of 20 cited claims have support. The remaining error is a misleading instruction about verification. Compare the [critical rule](../../projects/stripe-webhook-assistant/project-spec.md#citation-correctness) with the [learner's rationale](../journal/chapter-01/02-evaluation-and-retrieval.md#critical-citation-errors). Passing a percentage alone cannot establish that a critical check passed.

## Answer only what the evidence supports

Separate the facts the user needs. For each fact, check whether the passage describes the same environment. If a developer asks only about a sandbox, live-mode details alone support none of the requested facts. If the developer asks about both environments, those same details can support part of the answer.

| Evidence coverage | Expected behavior | Review |
| --- | --- | --- |
| All | Answer the supported request. | [Unnecessary refusals](../journal/chapter-01/03-abstention-and-latency.md#my-initial-refusal-limit) |
| Some | Answer the supported part and name what is missing. | [Two retry questions](../journal/chapter-01/03-abstention-and-latency.md#my-answer--two-retry-questions) |
| None | Explain the gap without guessing. | [Sandbox case](../journal/chapter-01/03-abstention-and-latency.md#my-answer--sandbox-retries) |

A good response can abstain correctly after search misses a passage. Count failures in the stage where they occur. See the [comparison of the three denominators](../journal/chapter-01/03-abstention-and-latency.md#my-comparison-of-evidence-coverage-metrics).

## Types of latency

**Illustrative timeline.** Both waits start on submission. The first visible text appears at 1 s. The complete answer with citations appears at 5 s. The developer waits another four seconds after seeing the first words.

```mermaid
flowchart LR
    A["User submits question<br/>0 s"] -->|"First visible text: 1 s"| B["First answer text<br/>1 s"]
    B -->|"4 s more"| C["Complete answer<br/>with citations at 5 s"]
    A -->|"End-to-end latency: 5 s"| C
    classDef first fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef done fill:#dcfce7,stroke:#16a34a,color:#14532d
    class A,B first
    class C done
```

| Timer | Start | Stop |
| --- | --- | --- |
| Time to first token | Client sends a model request | Client receives the first generated token |
| Time to first visible text | Developer submits the question | First answer text is visible |
| End-to-end latency | Developer submits the question | The complete reply and any required citations are visible |

The diagram gives no first-token timestamp. A browser can display text after receipt. The [NVIDIA metric](https://docs.nvidia.com/nim/benchmarking/llm/latest/metrics.html#time-to-first-token) explains token timing. The [W3C clock definition](https://www.w3.org/TR/hr-time-3/#sec-monotonic-clock) explains how to measure elapsed time.

## Where the time goes

```mermaid
flowchart TD
    A["User submits question<br/>Start timer"] --> B["Retrieval<br/>Find relevant passages"]
    B --> C["Context preparation<br/>Select and format evidence"]
    C --> D["LLM generation<br/>Generate the answer"]
    D --> E["Response delivery<br/>Send and display the answer"]
    E --> F["Complete answer with citations<br/>Stop timer"]
    classDef timer fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef process fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef complete fill:#dcfce7,stroke:#16a34a,color:#14532d
    class A timer
    class B,C,D,E process
    class F complete
```

Trace the same request through search, evidence preparation, generation and display. Streaming can overlap generation with delivery. Measure elapsed time at the client to avoid counting overlapping intervals twice. See the [original sketch explanation](../journal/chapter-01/03-abstention-and-latency.md#mentor-review--timing-boundaries). Both diagrams were reconstructed by the mentor from the learner's description.

### Practice timing

A report starts at 0 s. Its first line appears at 2 s, its last sentence at 6 s, and its required citations at 7 s. Which event ends the user-facing timer? Explain why before comparing your choice with the [timing assessment](../journal/chapter-01/assessments.md#step-4--response-latency).

<details>
<summary>Check your decision</summary>

The report is complete at 7 s because the question requires the citations. The first line and last sentence are earlier milestones. The numbers are hypothetical.

</details>

## Reusable Knowledge

**Concept:** A success criterion links a measurement to a decision.

**Why:** A fast initial response can leave the actual task unfinished.

**How:** Specify the observer, test cases, failure rule, and evidence needed for approval.

**Example:** A ticket sale finishes when the buyer can access the ticket with its code.

**Key Takeaway:** Choose the event that lets the user act.

**Physical notebook:** On your earlier timeline, mark which event lets the user complete the task. Keep proposed numbers in the project draft.

## Apply it to the project

Review the [success criteria](../../projects/stripe-webhook-assistant/project-spec.md#initial-success-criteria) against the [open latency decisions](../../projects/stripe-webhook-assistant/project-spec.md#success-criteria-to-define). The learner has defined the timing boundaries. The numerical target and test conditions remain undecided. The [project overview](../../projects/README.md) shows the design deliverables and the next planned tasks.

[Study record](../journal/chapter-01/03-abstention-and-latency.md#my-timing-decision) · [Assessment evidence](../journal/chapter-01/assessments.md#step-4--response-latency) · [Project draft](../../projects/stripe-webhook-assistant/project-spec.md) · [Reading sources](README.md#reading-sources)

[← Lesson 4](04-evaluation-fundamentals.md) · [Handbook](../README.md) · [Chapter 1](README.md) · [Project review →](../../projects/README.md)
