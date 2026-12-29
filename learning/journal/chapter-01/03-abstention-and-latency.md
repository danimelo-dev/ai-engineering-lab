# Chapter 1 journal · Abstention and latency

[Chapter guide](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/README.md) · [Handbook](../../README.md) · [Specification](../../../projects/stripe-webhook-assistant/project-spec.md)

[Fundamentals](01-rag-and-scope.md) · [Evaluation](02-evaluation-and-retrieval.md) · [Assessments](assessments.md)

**Topic shortcuts:** [Decision rule](#my-decision-rule) · [Three test groups](#my-comparison-of-evidence-coverage-metrics) · [Latency](#types-of-latency)

**Study record.** Original explanations, support received and later feedback appear together. For a first reading, follow the chapter guide.

- [2026-12-27 — Step 4: Abstention](#2026-12-27--step-4-abstention)
- [2026-12-27 — Step 4: Correct abstention rate](#2026-12-27--step-4-correct-abstention-rate)
- [2026-12-27 — Step 4: Unnecessary refusal rate](#2026-12-27--step-4-unnecessary-refusal-rate)
- [2026-12-27 — Step 4: Define an unnecessary refusal limit](#2026-12-27--step-4-define-an-unnecessary-refusal-limit)
- [2026-12-27 — Step 4: Partial evidence](#2026-12-27--step-4-partial-evidence)
- [2026-12-27 — Step 4: Correct partial answer rate](#2026-12-27--step-4-correct-partial-answer-rate)
- [2026-12-27 — Step 4: Response latency](#2026-12-27--step-4-response-latency)
- [Timing recall](#simulated-timeline)
- [Reading p95](#2026-12-28--step-4-reading-p95)
- [Stripe simulation](#stripe-latency-simulation) · [My three answers](#my-p95-answers) · [Review](assessments.md#p95-latency)
- [Stage 3 · Reading response](#my-reading-response) · [Mentor review](assessments.md#latency-target-reading)
- [Stage 3 · Timer exercise](#understand-the-timer) · [Simulation diagram](#simulated-search-timeline) · [Assessment](assessments.md#understanding-the-timer)
- [Stage 3 · Document viewer](#document-viewer-simulation) · [My decision diagram](#preview-decision-flow) · [Assessment](assessments.md#comparing-latency-targets)
- [Stage 3 · My latency proposal](#failed-delivery-latency-proposal) · [Decision diagram](#how-the-proposal-follows-from-the-task) · [Assessment](assessments.md#drafting-a-latency-target)
- [Stage 3 · Sample size](#sample-size-exercise) · [Decision flow](#sample-evaluation-flow) · [Review](assessments.md#choosing-a-test-sample)
- [Stage 3 · Question mix](#failed-delivery-workload) · [20 candidates](#candidate-evaluation-questions) · [Diagrams](#visual-workload-distribution) · [Review](assessments.md#choosing-the-question-mix)
- [Stage 3 · Test conditions](#test-conditions-for-the-first-run) · [Window](#measurement-window-diagram) · [Sequential execution](#sequential-execution-diagram) · [Review](assessments.md#reviewing-test-conditions)
- [Stage 3 · Warm-up and caches](#warm-state-and-result-caching) · [Saved order](#my-request-order) · [Bias and rationale](#my-bias-analysis) · [Next case](#activity-7-preparation)
- [Stage 3 · Simulated benchmark](#simulated-benchmark-run) · [Six decisions](#my-completed-evaluation-table) · [Budget](#my-error-budget) · [Assessment](assessments.md#latency-run-review) · [Activity 8](#final-specification-review-preparation)

- [Stage 3 · Cache path](#warm-state-and-result-caching) · [Round order](#my-request-order) · [Bias and reasoning](#my-bias-analysis) · [Final review](#final-test-conditions-review)

## 2026-12-27 — Step 4: Abstention

### Reusable Knowledge

**Concept:** Abstention is the ability of an AI system to recognize when it lacks sufficient evidence and avoid generating unsupported answers.

**Why:** A confident but unsupported answer can be more harmful than acknowledging uncertainty. Abstention can reduce unsupported claims and help users understand the limits of an answer.

**How:** Identify the information needed to answer the question. Check whether the retrieved evidence covers it. Answer the supported parts and explain what is missing.

**Example:** A store policy explains how to request a refund but gives no deadline. The assistant can explain the procedure and say it cannot confirm the deadline. This example came from the mentor.

**Key Takeaway:** A reliable AI system balances helpfulness and uncertainty. It should answer when evidence is sufficient and abstain when it is not.

**Physical notebook:** Beside my earlier [abstention example](01-rag-and-scope.md#what-if-search-only-finds-registration-instructions), add “Does the evidence apply to the user's exact conditions?”

### My decision rule

| Evidence coverage | Expected behavior |
| --- | --- |
| Complete | Provide a complete, grounded answer. |
| Partial | Answer the supported parts and acknowledge what is missing. |
| Insufficient | Abstain and explain the limitation. |

I would create cases for each group and check whether the assistant chooses the right behavior. **Under-abstention** means answering without enough evidence. **Over-abstention** means refusing despite having enough evidence.

### My answer — Sandbox retries

The developer asked whether Stripe retries failed webhook deliveries in a sandbox and how many times. The only passage described live mode.

> Based on the available evidence, Stripe retries failed webhook deliveries in live mode for up to three days. However, I cannot confirm the retry behavior or the number of retries in a sandbox.

The assistant should abstain from answering the sandbox-specific question because applying the live-mode policy to a sandbox would be an unsupported assumption.

**Mentor review:** Both requested facts concern the sandbox. The live-mode fact is background only. A direct answer can lead with the missing sandbox evidence and omit the live-mode detail. See the [draft test](../../../projects/stripe-webhook-assistant/project-spec.md#abstention) and [assessment](assessments.md#step-4--abstention).

## 2026-12-27 — Step 4: Correct abstention rate

### Reusable Knowledge

**Concept:** The correct abstention rate measures how often an AI system correctly abstains when the available evidence is insufficient.

**Why:** I want to reduce unsupported answers without making the system unnecessarily refuse valid questions.

**How:** Prepare cases with insufficient evidence, define the expected behavior for each case, count correct abstentions, and calculate the percentage. Choose a target based on business requirements, the risks of unsupported answers, and the consequences of incorrect information.

**Formula:** Correct abstention rate (%) = correct abstentions ÷ total cases with insufficient evidence × 100.

**Example:** In a simulated set of 20 cases with insufficient evidence, 19 correct abstentions give (19 ÷ 20) × 100 = 95%.

**Key Takeaway:** A high abstention rate alone does not guarantee quality. A system must know when to answer and when to abstain.

**Physical notebook:** Beside the [decision rule](#my-decision-rule), add “Which questions belong in this denominator?” Record only the new distinction between missing and sufficient evidence.

### My proposed limit

**Maximum unsupported answers out of 20:** 1.

**Minimum correct abstention rate:** (19 ÷ 20) × 100 = 95%.

I chose 95% as a reasonable starting point for evaluating the assistant while minimizing unsupported answers. However, I would not tolerate any unsupported answer involving critical topics such as security, webhook signature verification, or payment processing, even if the overall target is met.

### My evaluation safeguards

- Evaluate unnecessary refusals separately.
- Define critical failures that automatically block approval.
- Include both answerable and unanswerable questions in the evaluation dataset.

### Mentor review — What counts as a correct abstention?

The [specification](../../../projects/stripe-webhook-assistant/project-spec.md#abstention) requires the response to identify the evidence gap and avoid unsupported claims. A blank response or an unexplained refusal also fails this check. A test with no unsupported claims can still miss the target if too many responses fail to explain what is missing.

The 95% is a proposed acceptance rule for the insufficient-evidence group. The example uses simulated counts. No assistant has been tested. [Assessment and next review](assessments.md#step-4--correct-abstention-rate)

### Why I would tolerate one noncritical abstention failure

I would tolerate an abstention where the assistant says it cannot answer a non-critical question about the Stripe Dashboard but fails to clearly explain what information is missing. This failure may cause minor confusion, but it would not introduce misinformation or affect security, payment processing, or system implementation.

**Mentor review:** The response fails the explanation check. If the other 19 cases pass and the critical check passes, the run meets the initial target. Record the failure for correction.

#### Reusable Knowledge

**Concept:** A correct abstention needs both restraint and a useful explanation.

**Why:** Users need to know which information to look for next.

**How:** Check whether the response identifies the missing detail and avoids guessing.

**Example:** A store assistant says the policy does not specify a refund deadline, so the user knows what to confirm.

**Key Takeaway:** Count a weak explanation as a failure even when its impact is small.

**Physical notebook:** Beside the Step 4 target, add only the consequence that makes this error tolerable.

## 2026-12-27 — Step 4: Unnecessary refusal rate

### Reusable Knowledge

**Concept:** The unnecessary refusal rate measures how often an AI system refuses to answer questions despite having sufficient evidence.

**Why:** Excessive abstention reduces usefulness. An assistant that refuses every question could achieve a perfect correct abstention rate while failing to meet user needs.

**How:** Label fully answerable cases using the evidence available to the model. Count unnecessary refusals in that group, divide by all fully answerable questions, and multiply by 100. When choosing a target, consider user experience, business needs, and the risks of unsupported answers.

**Example:** A booking assistant has the requested check-in time in the hotel policy but says it cannot confirm the time. This counts as one unnecessary refusal.

**Key Takeaway:** A reliable AI system balances safety and usefulness. Evaluate missing evidence and unnecessary refusals separately.

**Physical notebook:** Beside the two formulas, add “A response can avoid refusal and still be wrong.” Keep the full calculation here.

### My answer — Two test groups

**Unnecessary refusal rate:** (2 ÷ 20) × 100 = **10%**.

I used 20 as the denominator because only fully answerable questions can result in unnecessary refusals. The 10 questions with insufficient evidence belong to a separate metric, the Correct Abstention Rate, which is 100% in this example.

Both metrics must be evaluated separately to measure reliability and usefulness accurately.

| Metric | Denominator | Desired direction | Simulated result |
| --- | --- | --- | --- |
| Correct abstention rate | Cases with no supporting evidence for the requested facts | Higher | 10 ÷ 10 = 100% |
| Unnecessary refusal rate | Fully answerable questions | Lower | 2 ÷ 20 = 10% |

**Mentor review:** The remaining 18 responses need separate quality checks. Keep partially supported cases in their own group. These simulated scores illustrate the [test procedure](../../../projects/stripe-webhook-assistant/project-spec.md#abstention). At the time of this exercise, the project limit was still open. See [my initial limit](#my-initial-refusal-limit).

## 2026-12-27 — Step 4: Define an unnecessary refusal limit

### Reusable Knowledge

**Concept:** A maximum failure rate defines how many failures I can accept before a system fails a specific check.

**Why:** Unnecessary refusals reduce productivity and increase manual work.

**How:** Identify the consequences of a failure, assess its impact on the user's workflow, choose the maximum number of failures, and convert that limit to a percentage.

**Formula:** Maximum failure rate (%) = allowed failures ÷ total eligible test cases × 100.

**Example:** A report generator may fail at most twice in 50 export attempts. A 4% failure rate passes that check. A higher rate fails.

**Key Takeaway:** I should base failure limits on their impact on users and business operations. I can revisit the limit once I have real performance data.

**Physical notebook:** Next to the [two test groups](#my-answer--two-test-groups), add “For a maximum failure rate, equality passes.” Keep the full calculation here.

### My initial refusal limit

**Maximum unnecessary refusals out of 20:** 1.

**Maximum unnecessary refusal rate:** (1 ÷ 20) × 100 = **5%**.

Unnecessary refusals force developers to manually search the documentation, increasing troubleshooting time and reducing productivity. A maximum refusal rate of 5% is a reasonable initial target to balance usefulness and reliability, which can be refined after observing the system's actual performance.

**Mentor review:** The [earlier simulation](#my-answer--two-test-groups) had two unnecessary refusals out of 20 (10%). It fails the [proposed limit](../../../projects/stripe-webhook-assistant/project-spec.md#complete-evidence--unnecessary-refusals) by one refusal. This comparison uses simulated counts. Answer quality still needs separate checks.

## 2026-12-27 — Step 4: Partial evidence

### Reusable Knowledge

**Concept:** Partial evidence occurs when the available information supports some parts of a user's question but is insufficient to answer others.

**Why:** Refusing the entire question would prevent the user from receiving useful information. Guessing the missing details could introduce unsupported claims.

**How:** Break the question into individual requests. Check the evidence for each one separately. Answer the supported parts, identify what cannot be confirmed, and avoid assumptions about missing information.

**Example:** A hotel policy confirms the check-in time but says nothing about early check-in fees. The assistant provides the check-in time and explains that it cannot confirm the fee. This example came from the mentor.

**Key Takeaway:** Evidence sufficiency should be evaluated at the individual fact level, not only at the question level.

**Physical notebook:** Beside my [decision rule](#my-decision-rule), add “Label each fact first. Score the whole response once.”

### My answer — Two retry questions

**Developer question:** How long does Stripe retry failed webhook deliveries in live mode, and how many times does it retry in a sandbox?

**Only passage supplied for the exercise:** “In live mode, Stripe retries failed webhook deliveries for up to three days using exponential backoff.”

> In live mode, Stripe retries failed webhook deliveries for up to three days using exponential backoff. However, the available passage does not provide enough information to confirm how many times Stripe retries failed deliveries in a sandbox.

### My evaluation approach

I would create questions with several information requirements and provide evidence for only some of them. I would check whether the assistant correctly answers the supported parts, identifies the unsupported parts, avoids unsupported claims, and uses the evidence it has.

| Failure mode | What goes wrong |
| --- | --- |
| Full refusal | The assistant ignores useful evidence that is available. |
| Unsupported completion | It invents missing information to give a complete answer. |
| Silent omission | It leaves part of the question unanswered without acknowledging it. |

**Mentor review:** The live-mode duration is supported. The sandbox count is missing from the supplied passage. The response passes the [partial-evidence check](../../../projects/stripe-webhook-assistant/project-spec.md#partial-evidence) because it handles both parts correctly. [Assessment](assessments.md#step-4--partial-evidence)

## 2026-12-27 — Step 4: Correct partial answer rate

### Reusable Knowledge

**Concept:** The correct partial answer rate measures how often an AI system correctly handles questions for which the available evidence supports only some of the requested information.

**Why:** A response can contain factually correct information and still fail by ignoring part of the user's question or inventing missing details.

**How:** Create questions with multiple requests. Supply evidence for only some of them. Evaluate each fact individually. Count a response as correct only if it meets every acceptance criterion, then calculate the percentage of passing responses.

**Example:** A ferry operator lists departure times but gives no bicycle fees. A good response gives the requested departure time and tells the traveler it cannot confirm the fee.

**Key Takeaway:** Evaluate each requested fact individually, but score the complete response only once. Factual accuracy alone does not guarantee a satisfactory answer.

**Physical notebook:** Beside the [partial-evidence exercise](#my-answer--two-retry-questions), add “One response = one score. One critical unsupported claim can block approval.”

### My acceptance criteria

A passing response answers all supported parts correctly, explicitly acknowledges which information is missing, avoids unsupported claims, and does not unnecessarily refuse the entire question. Each response represents one evaluation item, regardless of how many facts it contains or how many mistakes it makes.

**Formula:** Correct partial answer rate (%) = correct partial responses ÷ total partially answerable questions × 100.

### My comparison of evidence coverage metrics

| Metric | Eligible questions | Desired direction | Proposed initial target |
| --- | --- | --- | --- |
| Correct abstention rate | No requested facts supported | Higher | At least 19 of 20 (95%) |
| Unnecessary refusal rate | All requested facts supported | Lower | At most 1 of 20 (5%) |
| Correct partial answer rate | Some requested facts supported | Higher | At least 19 of 20 (95%) |

### My partial-answer target

**Minimum correct partial responses out of 20:** 19.

**Minimum correct partial answer rate:** (19 ÷ 20) × 100 = **95%**.

An incomplete or unsupported response can mislead developers, increase troubleshooting time, and cause implementation errors. A 95% initial target balances reliability and usefulness, while any unsupported critical claim involving security or payment processing should block approval regardless of the overall score.

**Mentor review:** The 19/20 example illustrates a proposed limit. If the single failed response invents a critical payment instruction, the percentage still meets the minimum, but the run fails the critical check. Keep the [three acceptance rules](../../../projects/stripe-webhook-assistant/project-spec.md#abstention) separate. [Local assessment](assessments.md#step-4--correct-partial-answer-rate)

## 2026-12-27 — Step 4: Response latency

### Reusable Knowledge

**Concept:** Response latency measures the elapsed time between a defined start event and a defined end event.

**Why:** A system can generate accurate and reliable answers but still provide a poor user experience if it takes too long to respond.

**How:** Define the start and stop events. Measure the elapsed time for each request. Repeat across different test cases and compare the observations with the agreed target under the same conditions.

**Formula:** Latency = end time − start time. Use the same clock and units for both timestamps.

**Example:** A report page shows its title after one second. The data table is ready after six seconds. A user checking the totals needs the second measurement.

**Key Takeaway:** Define exactly when the timer starts and stops before selecting a latency target. Measure the complete user experience and individual components separately.

**Physical notebook:** On the existing Step 4 timeline, circle the moment when the developer can read the full answer and check its sources. Add only the difference between receiving a token and seeing text.

### My timing decision

I would start the timer when the developer submits a question and stop it when the complete answer, including its citations, is available to the developer.

I chose end-to-end latency because it measures the actual user experience, including retrieval, context preparation, model generation, and response delivery, rather than measuring only one stage of the RAG pipeline.

### Types of latency

[Classic RAG diagram](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/01-rag-fundamentals.md#classic-rag-pattern)

**Illustration only.** The developer sees the first answer text after 1 s and the complete answer with citations after 5 s. Both timers start at submission. The remaining wait is 5 − 1 = 4 s. The example gives no first-token timestamp.

| Metric | Start event | Stop event |
| --- | --- | --- |
| Time to first token (TTFT) | The client sends the model request. | That client receives the first generated token. |
| Time to first visible text | The developer submits the question. | The interface displays the first answer text. |
| End-to-end latency (E2E) | The developer submits the question. | The full response and any required citations are visible. |

### How latency applies to a RAG system

[Timing diagram](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#types-of-latency)

| Component | What I would measure |
| --- | --- |
| Retrieval | Time to find the ranked passages. |
| Context preparation | Time to select and format evidence for the model. |
| LLM generation | Time spent generating the answer. |
| Response delivery | Time spent sending and displaying the response. |
| End-to-end | Total elapsed time experienced by the developer. |

### How I can apply this in future projects

I can use end-to-end latency to judge the user experience and individual timings to locate bottlenecks. I should set consistent boundaries, test different question types and workloads, and compare quality, performance, and cost when optimizing.

### Common failure modes

- Timing only model generation and overlooking retrieval, processing, or delivery.
- Confusing the first visible text with a complete response.
- Comparing runs collected under different conditions.
- Ignoring slow requests, errors, or timeouts.
- Trading answer quality for speed without checking the impact.

### Mentor review — Timing boundaries

The diagrams reconstruct the learner's sketches. A client can receive a token before the interface displays it. With streaming, delivery can begin while generation continues. Adding those durations can count part of the wait twice. Measure the whole interval directly. See the [project measurement rule](../../../projects/stripe-webhook-assistant/project-spec.md#response-latency) and [local assessment](assessments.md#step-4--response-latency).

[NVIDIA — Time to First Token](https://docs.nvidia.com/nim/benchmarking/llm/latest/metrics.html#time-to-first-token) describes the client measurement. The project extends the end point through display of the required citations. [W3C — High Resolution Time](https://www.w3.org/TR/hr-time-3/#sec-monotonic-clock) explains why a monotonic clock is useful for elapsed time.

## 2026-12-28 — Step 4: Timing recall

**Stage 1 · Simulated request.** The mentor supplied the events and asked what the developer could see. The learner chose the boundaries, calculated the wait and explained the difference. The mentor drew the timeline and added the review. The [earlier illustration](#types-of-latency) uses a different request.

### My answers

> The timer starts when the developer submits a question and stops when the complete response and its required citations are available.
>
> End-to-End Latency = 6 - 0 = 6 seconds.

**What would stopping at 1 second tell us?**

> It would tell us how long the developer waited for the first words to appear. However, it would hide the remaining five seconds required to deliver the complete answer and its citations.
>
> **Key takeaway:** A fast initial response does not necessarily mean a fast complete response.

### Simulated timeline

```mermaid
flowchart LR
    A["0 s<br/>Question submitted"] -->|"1 s"| B["1 s<br/>First words visible"]
    B -->|"3 s"| C["4 s<br/>Last sentence visible"]
    C -->|"2 s"| D["6 s<br/>Required citations visible"]
    A -->|"End-to-end latency = 6 s"| D
```

**Mentor review · Pass.** The first words appear after 1 − 0 = **1 s**. At 4 s the text is complete, but the sources are still missing. The remaining wait after the first words is (4 − 1) + (6 − 4) = **5 s**. The full wait is 6 − 0 = **6 s**. The three intervals add up to the same six seconds. This request contributes one end-to-end observation of 6,000 ms under the [project rule](../../../projects/stripe-webhook-assistant/project-spec.md#response-latency). [Assessment](assessments.md#timing-recall)

### Reusable Knowledge

**Concept:** A milestone marks progress within a request. Elapsed time is the difference between two timestamps.

**Why:** Adding the remaining wait to the full duration counts part of the request twice.

**How:** Subtract the start time from the finish time. Check the result by adding consecutive intervals.

**Example:** A receipt appears at 2 s and its download link at 5 s. Downloading requires another 3 s of waiting after the receipt appears.

**Key Takeaway:** Keep one total per request and use the milestones to explain where the time went.

**Physical notebook:** Beside the existing timeline, mark the remaining wait with one bracket.

## 2026-12-28 — Step 4: Reading p95

**Stage 2 · Reviewed locally.** [My submitted exercise](#stripe-latency-simulation) · [Mentor feedback](assessments.md#p95-latency) · [Lesson 5](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#reading-p95)

### Reusable Knowledge

**Concept:** With nearest rank, p95 is the smallest observed time that covers at least 95% of the requests.

**Why:** A few long waits can be hard to see in an average.

**How:** Sort one duration per request from fastest to slowest. Multiply the count by 0.95, round up to a whole position and count from 1. Include ties when checking coverage.

**Example:** If 95 of 100 exports finish in 3 s and the other five take 12 s, p95 is 3 s. The slowest export takes 12 s.

**Key Takeaway:** A percentile describes a group. A single request supplies one duration.

**Physical notebook:** Under the timing sketch, write the difference between one wait and p95 in your own words. Add the rank and time from the exercise.

[Microsoft Learn · Nearest-rank percentile](https://learn.microsoft.com/en-us/kusto/query/percentiles-aggregation-function?view=microsoft-fabric#nearest-rank-percentile) · [Google SRE · Aggregation](https://sre.google/sre-book/service-level-objectives/)

### Stripe latency simulation

**Stripe Webhook Assistant · Paper exercise.** The mentor supplied the 20 simulated end-to-end times and the practice limit. The learner submitted the calculations, charts and answers below after a guided introduction to percentiles. The mentor organized the entry, checked the arithmetic and added the review. The [project time limit](../../../projects/stripe-webhook-assistant/project-spec.md#success-criteria-to-define) remains open. This exercise contains no live benchmark results.

[Nearest rank and mean](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#nearest-rank-and-mean) · [Calculation flow](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#percentile-calculation-flow) · [Vocabulary](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#technical-vocabulary) · [Original sources](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#further-reading-and-original-examples)

#### Simulated response times

These are 20 simulated requests, sorted from fastest to slowest.

Each value represents End-to-End Latency, including the complete answer and required citations.

```text
1.0  1.2  1.4  1.5  1.6
1.7  1.8  2.0  2.1  2.2
2.3  2.4  2.5  2.6  2.8
3.0  3.2  3.6  4.5  9.0
```

#### Response time distribution

| Rank | Response time |
|---:|---:|
| 1 | 1.0s |
| 2 | 1.2s |
| 3 | 1.4s |
| 4 | 1.5s |
| 5 | 1.6s |
| 6 | 1.7s |
| 7 | 1.8s |
| 8 | 2.0s |
| 9 | 2.1s |
| 10 | 2.2s |
| 11 | 2.3s |
| 12 | 2.4s |
| 13 | 2.5s |
| 14 | 2.6s |
| 15 | 2.8s |
| 16 | 3.0s |
| 17 | 3.2s |
| 18 | 3.6s |
| 19 | 4.5s — p95 |
| 20 | 9.0s — Maximum |

#### Distribution chart

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2563EB"
---
xychart-beta
    title "Simulated Response Times by Rank"
    x-axis "Request Rank" [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20]
    y-axis "Latency (seconds)" 0 --> 10
    bar [1.0, 1.2, 1.4, 1.5, 1.6, 1.7, 1.8, 2.0, 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.8, 3.0, 3.2, 3.6, 4.5, 9.0]
```

The distribution shows that most requests are relatively fast, while the slowest request takes significantly longer.

### My p95 calculation

#### Calculate the p95 rank

$$
Rank = \lceil 0.95 \times 20 \rceil
$$

$$
Rank = 19
$$

#### Identify the percentile value

The response time at position 19 is 4.5 seconds.

$$
p95 = 4.5s
$$

#### Interpret the result

19 out of 20 requests finished in 4.5 seconds or less.

$$
\frac{19}{20} \times 100 = 95\%
$$

The remaining request took 9 seconds.

#### Visual interpretation

```mermaid
flowchart TD
    A["20 Simulated Requests<br/>Sorted by response time"]

    A --> B["Ranks 1–18<br/>1.0s to 3.6s"]
    A --> C["Rank 19<br/>4.5 seconds"]
    A --> D["Rank 20<br/>9 seconds"]

    B --> E["19 of 20 Requests<br/>95% completed within 4.5s"]
    C --> E

    D --> F["1 of 20 Requests<br/>5% above the p95 value"]

    E --> G["p95 = 4.5 seconds"]

    classDef normal fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef percentile fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef slow fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D

    class A,B normal
    class C,E,G percentile
    class D,F slow
```

### Mean, p95 and maximum

#### Average latency formula

$$
Mean = \frac{\sum_{i=1}^{N}Latency_i}{N}
$$

For this simulated dataset:

$$
Mean = \frac{52.4}{20} = 2.62s
$$

#### Comparison

| Metric | Result | Interpretation |
|---|---:|---|
| Average latency | 2.62s | Arithmetic average of all response times. |
| p95 latency | 4.5s | 95% of these requests finished within this time. |
| Maximum latency | 9.0s | The slowest observed request. |

#### Visual comparison

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2563EB"
---
xychart-beta
    title "Average vs. p95 vs. Maximum Latency"
    x-axis ["Average", "p95", "Maximum"]
    y-axis "Latency (seconds)" 0 --> 10
    bar [2.62, 4.5, 9.0]
```

The average latency is only 2.62 seconds, but one developer waited 9 seconds.

Monitoring only the average can hide that slower experience.

### Checking the practice limit

**Practice target:**

$$
p95 \leq 5s
$$

**Simulated result:**

$$
4.5s \leq 5s
$$

| Evaluation | Result |
|---|---|
| Total requests | 20 |
| Requests within 5 seconds | 19 |
| Requests exceeding 5 seconds | 1 |
| p95 latency | 4.5 seconds |
| Maximum latency | 9 seconds |
| p95 target evaluation | PASS |
| Every request within 5 seconds | FAIL |

#### Performance evaluation flow

```mermaid
flowchart TD
    A["Simulated Evaluation<br/>20 simulated requests"]
    B["Calculate p95<br/>4.5 seconds"]
    C{"Is p95 at most 5 seconds?"}
    D["PASS<br/>Percentile target achieved"]
    E["FAIL<br/>Percentile target not achieved"]
    F{"Did every request finish within 5 seconds?"}
    G["All requests met the time limit"]
    H["One request exceeded the limit<br/>Maximum latency = 9 seconds"]

    A --> B --> C

    C -->|Yes| D
    C -->|No| E

    D --> F
    E --> F

    F -->|Yes| G
    F -->|No| H

    classDef success fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef failure fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D

    class D,G success
    class E,H failure
```

Read the two decisions separately. The group passes the percentile check. The slowest request fails the individual check. The last box describes this sample only.

### My p95 answers

#### Question 1

**Which position gives you p95? Show your calculation.**

The 19th position gives us p95.

Rank = ceil(0.95 × 20) = 19.

#### Question 2

**What is p95 in seconds? How many requests finished at or below that time?**

The p95 latency is 4.5 seconds because this is the response time at the 19th position.

19 out of 20 requests finished in 4.5 seconds or less, representing 95% of the requests.

#### Question 3

**Suppose our practice target is p95 ≤ 5 seconds. Did the group pass? Did every developer get a complete answer within 5 seconds? Explain both decisions.**

Yes, the group passed because the p95 latency was 4.5 seconds, which is below the 5-second target.

However, not every developer received a complete answer within five seconds. One request took nine seconds.

This demonstrates that meeting a percentile target does not guarantee that every individual request meets the same time limit.

### What I learned

- Average latency alone is not sufficient to understand the distribution of response times.
- Percentiles help identify performance problems experienced by slower requests.
- The percentile rank determines where to look in the sorted dataset.
- The value at that rank represents the percentile latency.
- Meeting a p95 target does not guarantee that every request meets the same time limit.
- The percentile calculation method must be documented for reproducibility.

**Mentor review · 2026-12-28.** All three answers pass. The sorted times total 52.4 s, so the mean is 2.62 s. The group meets the practice target even though the last request takes twice as long as the 19th. Each entry measures a request. A single developer could make multiple requests. For a report, write “One request took 9 seconds” unless the test also tracks individual users. See the [assessment](assessments.md#p95-latency).

**Physical notebook:** Add only the difference between meeting a percentile target and meeting a limit on every request to the [earlier p95 note](#2026-12-28--step-4-reading-p95).

### Stage 3 preparation

**Mentor guidance · First proposal pending.** Use [the target exercise](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#choosing-a-latency-target). The five-second limit above belongs to Stage 2.

#### Reusable Knowledge

**Concept:** A proposed latency target connects an acceptable wait to a share of requests.

**Why:** A user can lose time or switch tools while waiting for a complete response.

**How:** Choose a task, identify the cost of waiting and justify both the time budget and the percentile.

**Example:** A transit app must show a transfer option while a passenger can still change platforms.

**Key Takeaway:** A user need gives the target a reason.

**Physical notebook:** Add one reason for the proposed time budget next to the p95 sketch.

## 2026-12-28 — Step 4: What makes a latency target clear?

**Stage 3 · Activity 1 · Reading.** [Google SRE Book · Defining Objectives](https://sre.google/sre-book/service-level-objectives/#defining-objectives-q8sGIbuV) · [Lesson diagram](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#what-makes-a-latency-target-clear) · [Assessment](assessments.md#latency-target-reading)

### My reading response

**What makes a latency target clear?**

A clear latency target should define the percentile, response time limit, request scope, measurement window, and measurement conditions.

**Which example would be easier for another engineer to test, and why?**

The first example would be easier to test independently because it provides more information about the measurement conditions.

It specifies a one-minute measurement window and includes all backend servers. The second example does not explicitly provide these details and relies on previously defined measurement standards.

These details help another engineer reproduce the evaluation and interpret the results consistently.

**Key takeaway:** A latency target must define not only the expected response time but also how and under which conditions it will be measured.

### Mentor review and project interpretation

**Pass for reading and explanation.** You identified both details that make the longer statement easier to use on its own. The short version has the same meaning when the engineer uses the shared defaults. For Google's example, “required share of requests” is more precise than “percentile.” An engineer can count calls that finish in less than 100 ms and check whether the share reaches 99%.

For the Stripe assistant, the [client timer](../../../projects/stripe-webhook-assistant/project-spec.md#response-latency) already tells us when one request finishes. We still need a rule for grouping requests. A minute of traffic across Google's servers belongs to the reading example. The [assistant's open decisions](../../../projects/stripe-webhook-assistant/project-spec.md#success-criteria-to-define) need their own justification.

### Reusable Knowledge

**Concept:** A timing rule needs an observer and a clearly defined group of requests.

**Why:** Different people may choose different logs or stop events.

**How:** Write the measurement conditions or link the shared rule that supplies them.

**Example:** A support team can count replies per office or across all offices. Those choices can produce different results.

**Key Takeaway:** Another engineer should be able to repeat the check from the written rule.

**Physical notebook:** Next to the original answer, label the timer for one request and the window for a group. Keep the table and diagram in the lesson.

**Follow-up:** [My timing exercise](#understand-the-timer) applies the rule to one simulated search.

## Understand the timer

**2026-12-28 · Chapter 1 · Step 4 · Stage 3 · Activity 2 · Local review**

[Lesson 5 · Timer, window and target](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#timer-window-and-target) · [Assessment](assessments.md#understanding-the-timer) · [Google SRE Book · Defining Objectives](https://sre.google/sre-book/service-level-objectives/#defining-objectives-q8sGIbuV)

**Simulated search · Mentor prompt.** The practice rule asks for at least 95% of searches to finish in under 2 seconds. Both engineers start at submission. Engineer A stops when the server sends the results and Engineer B stops when the browser displays them. The exercise gives one request from the group.

### Reusable Knowledge

**Concept:** A timer measures the elapsed time of an individual request, while a measurement window groups multiple requests within a defined period for evaluation.

**Why:** Different measurement boundaries can produce different latency results for the same request.

**How:** [My start and finish events](#my-search-answers) define the measurement from the user's point of view.

**Example:** [My simulated timeline](#simulated-search-timeline) shows how the two engineers observe the same search.

**Key Takeaway:** Define consistent start and finish events before evaluating latency. For a user-facing application, the measurement should reflect the user's actual experience.

**Physical notebook:** On the search timeline, circle the event that lets the user act. Add only the reason for that choice.

### My search answers

#### 1. Which engineer counts this search as fast? Why?

Engineer A counts this search as fast because the server sends the results in 1.8 seconds, which is below the 2-second limit.

#### 2. Can you decide whether the team met its 95% target from this one search?

No. We need to evaluate multiple requests within a defined measurement window and calculate the percentage that finished in under 2 seconds.

One request is not enough to evaluate the team's overall performance target.

#### 3. Which finish event would you choose for a user-facing search?

The timer should start when the user submits the search and stop when the search results are displayed in the browser.

This measurement better represents the user's actual waiting time.

### Simulated search timeline

**Learner-authored Mermaid.** The mentor changed the Markdown fence from CSS to Mermaid to render the submitted source. Each decision applies to the single search.

```mermaid
flowchart TD
    A["0s — User submits a search<br/>Start timer"]
    B["1.8s — Server sends results<br/>Engineer A stops timer"]
    C["2.3s — Browser displays results<br/>Engineer B stops timer"]

    A --> B --> C

    B --> D["1.8s — Request passes"]
    C --> E["2.3s — Request fails"]

    classDef success fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef failure fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D

    class D success
    class E failure
```

### Mentor review of the search

**Pass.** The timeline shows that Engineer A counts a pass and Engineer B counts a miss. The user waits another 2.3 − 1.8 = **0.5 s** after the server sends the results. You explained why that interval matters and why the other requests in the window matter for the group decision.

The [assistant’s timer](../../../projects/stripe-webhook-assistant/project-spec.md#response-latency) follows the same user-facing principle. Its own [numerical target and test conditions](../../../projects/stripe-webhook-assistant/project-spec.md#success-criteria-to-define) remain open. The two-second practice limit applies only to the search example.

**Follow-up:** [My comparison](#document-viewer-simulation) uses the same timer and window for both rules.

## Document viewer simulation

**2026-12-28 · Chapter 1 · Step 4 · Stage 3 · Activity 3**

[Lesson 5 · Required share and formulas](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#reusable-knowledge-for-comparing-targets) · [Assessment](assessments.md#comparing-latency-targets) · [Google SRE Book · Defining Objectives](https://sre.google/sre-book/service-level-objectives/#defining-objectives-q8sGIbuV)

**Practice data supplied by the mentor.** The document viewer recorded 100 simulated previews in one measurement window. The timer ran from clicking a file until the first page appeared. Of the 100 previews, 98 finished in under 2 seconds and two took 3 seconds each. Both rules use the same observations.

### My exercise answers

**Observed percentage:** 98 / 100 × 100 = **98%**.

| Rule | Required share | Time limit | Observed share | Slow requests allowed | Actual slow requests | Decision |
| --- | --- | --- | --- | --- | --- | --- |
| A | 95% | Under 2 seconds | 98% | 5 | 2 | PASS |
| B | 99% | Under 2 seconds | 98% | 1 | 2 | FAIL |

The same measurements lead to different decisions because Rule B requires a higher percentage of successful requests and allows fewer slow requests than Rule A.

### Preview decision flow

**Learner-authored Mermaid.** The mentor changed the code fence from Arduino to Mermaid so the diagram renders. The branches compare the same sample.

```mermaid
flowchart TD
    A["100 Simulated Requests"]
    B["98 requests under 2 seconds<br/>2 slow requests"]
    C["Observed Success Rate<br/>98 percent"]

    A --> B --> C

    C --> D{"Rule A<br/>At least 95 percent"}
    C --> E{"Rule B<br/>At least 99 percent"}

    D -->|"98 >= 95"| F["PASS<br/>Allows 5 slow requests"]
    E -->|"98 < 99"| G["FAIL<br/>Allows only 1 slow request"]

    classDef success fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef failure fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D

    class F success
    class G failure
```

### Reusable Knowledge

**Concept:** The required share of requests defines the minimum percentage of requests that must finish within a specified time limit.

**Why:** A stricter latency target allows fewer slow requests. Therefore, the same observed performance can produce different evaluation results depending on the required percentage.

**How:** I used the [two formulas I submitted](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#reusable-knowledge-for-comparing-targets) to calculate the observed percentage and the maximum allowed slow requests.

**Example:** [My comparison table](#my-exercise-answers) uses the same 100 previews for both rules.

**Key Takeaway:** The measured performance describes what the system achieved. The latency target determines whether that performance is acceptable.

**Mentor feedback · Pass.** Both decisions and allowances are correct. In a small sample, a stricter required share may leave the whole-number allowance unchanged. “Can allow fewer slow requests” covers that case too. The practice rules apply only to the document viewer. The [assistant’s numerical target](../../../projects/stripe-webhook-assistant/project-spec.md#success-criteria-to-define) remains open.

**Physical notebook:** Keep your two-row comparison. Add only the rounding insight from [Lesson 5](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#reusable-knowledge-for-comparing-targets).

**Follow-up:** [My first latency proposal](#failed-delivery-latency-proposal) applies the comparison to a developer task.

## Failed delivery latency proposal

**2026-12-28 · Chapter 1 · Step 4 · Stage 3 · Activity 4**

[Lesson 5 · Decision process](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#from-a-user-task-to-a-time-budget) · [Project timer](../../../projects/stripe-webhook-assistant/project-spec.md#response-latency) · [Local assessment](assessments.md#drafting-a-latency-target)

**Learner draft · Proposal only.** The text below captures my first proposal for the Stripe Webhook Assistant. The mentor added the diagram and review after submission. No performance test has run.

### Selected question category

Failed deliveries — Troubleshooting failed Stripe webhook deliveries.

### Proposed latency target

For developers troubleshooting failed webhook deliveries, at least 95% of requests should finish in under 5 seconds because developers need reliable technical information without significantly interrupting their debugging workflow.

### My justification

I chose a 5-second time limit because a longer wait could interrupt the developer's troubleshooting process and delay the next action.

I chose 95% because occasional delays may be acceptable for more complex questions, but most requests should provide a complete and usable answer quickly.

This is an initial target based on expected user needs, not a validated production benchmark. It should be reviewed after collecting real performance measurements and user feedback.

### Measurement boundary

The timer starts when the developer submits a question and stops when the complete answer and required citations become available.

### How the proposal follows from the task

**Mentor diagram based on my reasoning.** Both branches describe assumptions to test. The left branch explains the time limit. The right branch explains the required share.

```mermaid
flowchart TD
    A["User need<br/>Troubleshoot a failed webhook delivery"]
    A --> B["Impact of waiting<br/>A delay interrupts debugging"]
    A --> C["Tolerance for delays<br/>Complex questions may take longer"]
    B --> D["Proposed time limit<br/>Under 5 seconds"]
    C --> E["Proposed required share<br/>At least 95% of requests"]
    D --> F["Draft target for failed deliveries<br/>At least 95% finish in under 5 s"]
    E --> F
    classDef need fill:#DBEAFE,stroke:#1D4ED8,color:#1E3A8A
    classDef reason fill:#F1F5F9,stroke:#475569,color:#0F172A
    classDef draft fill:#FEF3C7,stroke:#B45309,color:#78350F
    class A need
    class B,C reason
    class D,E,F draft
```

### Reusable Knowledge

**Concept:** A latency target connects a user task to a time limit and a required share.

**Why:** [My justification](#my-justification) explains the cost of waiting and why some delays may be acceptable.

**How:** Use [the decision process](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#from-a-user-task-to-a-time-budget) to document the reason for each number and the evidence needed to review it.

**Example:** [My proposed target](#proposed-latency-target) applies to failed deliveries.

**Key Takeaway:** A latency target should reflect the user's workflow and tolerance for delays.

**Mentor review · Local pass for drafting.** Your first draft identifies a user, a task, a strict time limit, a required share and a reason for each. Both numbers are hypotheses. In a test, use the [client's visible completion event](../../../projects/stripe-webhook-assistant/project-spec.md#response-latency). For an answer with citations, all required citations and the full answer must be visible. At exactly 5,000 ms the request misses the strict limit. Up to 5% can miss it, with no upper bound on those waits from this rule alone. Keep complex requests in the eligible group if they belong to the selected category. The other four categories need a separate scope decision.

**Physical notebook:** Under my proposal, add just the developer's next action and the consequence of waiting too long.

**Follow-up:** [My sample size exercise](#sample-size-exercise) checks one extra miss under the proposed rule.

## Sample size exercise

**2026-12-28 · Chapter 1 · Step 4 · Stage 3 · Activity 5**

[Lesson 5 · Sample size and formulas](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#choose-a-test-sample) · [Sources I used](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#sample-size-references) · [Local assessment](assessments.md#choosing-a-test-sample)

**Learner submission · Hand calculations.** I chose the sample, supplied the comparison, formulas, diagrams and rationale, and used the [earlier proposal](#failed-delivery-latency-proposal). The mentor checked the arithmetic and rendering and organized the material. The decisions below are hypothetical.

### Proposed initial evaluation configuration

- Question category: Failed deliveries.
- Sample size: 100 requests per initial evaluation run.
- Required share: At least 95%.
- Time limit: Strictly under 5 seconds.
- Measurement: User-facing End-to-End Latency.
- Completion event: The complete answer and required citations become visible to the developer.

Exactly 5,000 milliseconds counts as a latency miss.

For this exercise, assume that every request completes.

Failures and timeouts must be addressed separately in the upcoming acceptance rules.

[Proposed test configuration](../../../projects/stripe-webhook-assistant/project-spec.md#proposed-latency-sample) · [Client timer](../../../projects/stripe-webhook-assistant/project-spec.md#response-latency)

### My exercise answer

| Total requests | Minimum that must finish under 5s | Maximum allowed misses | Result with one extra miss |
|---:|---:|---:|---|
| 100 | 95 | 5 | FAIL — 94% |

### My calculations

Each request represents 1% of this group. Changing one outcome changes the timely share by **one percentage point**.

Share of the full sample represented by one request:

$$
\frac{1}{100}\times100=1\%
$$

Minimum requests that must finish on time:

$$
\lceil100\times0.95\rceil=95
$$

Maximum allowed misses:

$$
\lfloor100\times0.05\rfloor=5
$$

With one additional miss:

$$
\frac{100-6}{100}\times100=94\%
$$

Since 94% is below the required 95%, the simulated evaluation would fail.

### Acceptance boundary

**Simulated counts only.** “Successful” means the completed request met this exercise's time limit. These labels describe timing only. All 100 requests are assumed to finish.

| Scenario | Successful requests | Missed requests | Observed share | Decision |
|---|---:|---:|---:|---|
| No misses | 100 | 0 | 100% | PASS |
| Below maximum misses | 97 | 3 | 97% | PASS |
| Maximum allowed misses | 95 | 5 | 95% | PASS |
| One extra miss | 94 | 6 | 94% | FAIL |

### Sample evaluation flow

**Learner-authored Mermaid · Simulated decisions.**

```mermaid
flowchart TD
    A["Initial Evaluation<br/>100 requests"]
    B["Latency Target<br/>At least 95 percent under 5s"]
    C["Calculate Acceptance Boundary<br/>95 successes and 5 allowed misses"]

    A --> B --> C

    C --> D["95 successes<br/>5 misses"]
    C --> E["94 successes<br/>6 misses"]

    D --> F["PASS<br/>Observed share = 95 percent"]
    E --> G["FAIL<br/>Observed share = 94 percent"]

    classDef success fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef failure fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D

    class D,F success
    class E,G failure
```

### Why I chose 100 requests

I chose 100 requests because each request represents one percentage point, making the evaluation easy to interpret.

This sample size allows us to observe occasional delays without introducing excessive testing time and cost during the initial development phase.

A larger sample, such as 200 or more requests, could be used in future evaluations to provide finer measurement granularity.

I understand that 100 requests are an initial engineering decision, not proof of statistical representativeness or production reliability.

The 100 requests do not necessarily need to represent 100 unique questions, but the question selection and any repetitions must be documented to avoid misleading results.

### Reusable Knowledge

**Concept:** The [sample size](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#choose-a-test-sample) sets the resolution of the measured share.

**Why:** [My reasoning](#why-i-chose-100-requests) considers the cost of the first run and the delays I want to observe.

**How:** I used [my calculations](#my-calculations) to check the last passing count and the first failing count.

**Example:** [My table](#acceptance-boundary) compares two cases on either side of the limit.

**Key Takeaway:** A sample size should balance measurement granularity, evaluation cost, and the ability to observe occasional performance problems. A larger sample provides finer resolution, but workload diversity and measurement conditions are also important for reliable evaluations.

**Mentor review · Pass for the exercise.** The [assessment](assessments.md#choosing-a-test-sample) confirms the two boundary decisions. The cost and time estimates remain assumptions until a run records them. The [numerical project target and remaining rules](../../../projects/stripe-webhook-assistant/project-spec.md#success-criteria-to-define) are still open.

**Physical notebook:** Keep the original row. Add only “requests ≠ distinct questions” underneath it.

**Follow-up:** [My proposed workload](#failed-delivery-workload) describes the distinct questions and repeats for this initial count.

## Failed delivery workload

**2026-12-28 · Chapter 1 · Step 4 · Stage 3 · Activity 6A**

[Lesson 5 · Workload counts](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#counting-requests-by-scenario) · [Proposed run](../../../projects/stripe-webhook-assistant/project-spec.md#proposed-latency-sample) · [Local review](assessments.md#choosing-the-question-mix)

**Learner submission · Design only.** The mentor requested a scenario mix, a harder case, a reason for repeats and a limitation. The learner supplied the scenarios, sources, prompt IDs, counts, explanation and three editable diagrams. The mentor preserved the submitted wording below, organized the sections and added the review. No requests have run.

### Workload design flow

```mermaid
flowchart TD
    A["Identify Target User<br/>Developer troubleshooting Stripe webhooks"]
    B["Identify User Tasks<br/>Understand what developers need to investigate"]
    C["Define Test Scenarios<br/>Include different levels of complexity"]
    D["Create Distinct Questions<br/>Use verified documentation"]
    E["Define Runs per Question<br/>Measure response time variation"]
    F["Calculate Total Requests<br/>Questions multiplied by runs"]
    G["Review Workload Coverage<br/>Identify limitations and missing scenarios"]
    H["Proposed Evaluation Workload"]

    A --> B --> C --> D --> E --> F --> G --> H
```

### Project scope and sources

For this initial latency evaluation, I will focus on the existing question category:

**Failed Stripe Webhook Deliveries**

The selected scenarios are based on Stripe's official public documentation.

#### Scenario A — Delivery Failure Diagnosis

**Complexity:** Basic to intermediate.

The developer needs to understand why Stripe cannot successfully deliver an event to a webhook endpoint.

The scenario covers:

- Delivery status inspection.
- Connection failures.
- HTTP redirects.
- HTTP client errors.
- HTTP server errors.
- TLS problems.
- Timeout errors.

References:

- [Stripe — View event deliveries](https://docs.stripe.com/webhooks#view-event-deliveries)
- [Stripe — Fix HTTP status codes](https://docs.stripe.com/webhooks#fix-http-status-codes)

#### Scenario B — Retry Behavior

**Complexity:** Basic to intermediate.

The developer needs to understand when Stripe retries failed deliveries and how manual recovery interacts with automatic retries.

The scenario covers:

- Automatic retry policies.
- Live mode versus sandbox behavior.
- Retry scheduling.
- Disabled destinations.
- Manual retries using the Dashboard and Stripe CLI.

References:

- [Stripe — Automatic retries](https://docs.stripe.com/webhooks#automatic-retries)
- [Stripe — Manual retries](https://docs.stripe.com/webhooks#manual-retries)

#### Scenario C — Outage Recovery and Duplicate Prevention

**Complexity:** Advanced.

The developer needs to recover missed events after an endpoint outage while avoiding duplicated business operations.

This scenario contains questions that may require retrieving and combining evidence from multiple documentation sections.

The scenario covers:

- Retrieving undelivered events.
- Filtering events during recovery.
- Pagination.
- Tracking processing state.
- Preventing duplicate processing.
- Handling automatic retries during manual recovery.

References:

- [Stripe — Process undelivered events](https://docs.stripe.com/events/manage-webhook-endpoints#process-undelivered-events)
- [Stripe — List Events API](https://docs.stripe.com/api/events/list)
- [Stripe — Handle duplicate events](https://docs.stripe.com/webhooks#handle-duplicate-events)
- [Stripe — Event ordering](https://docs.stripe.com/webhooks#event-ordering)

### Proposed workload distribution

| Scenario | Distinct questions | Runs per question | Total requests |
|---|---:|---:|---:|
| Delivery Failure Diagnosis | 8 | 5 | 40 |
| Retry Behavior | 6 | 5 | 30 |
| Outage Recovery and Duplicate Prevention | 6 | 5 | 30 |
| Total | 20 | 5 | 100 |

Calculation:

$$
(8\times5)+(6\times5)+(6\times5)=100
$$

Each question is executed once and repeated four additional times.

The five runs are five independent evaluations of an assistant question, not automatic Stripe webhook retry attempts.

### Candidate evaluation questions

#### Scenario A — Delivery Failure Diagnosis

| ID | Question |
|---|---|
| FD-01 | Where can I inspect the delivery status and HTTP response of a failed webhook event? |
| FD-02 | What should I check if Stripe cannot connect to my webhook endpoint? |
| FD-03 | Why does Stripe consider an HTTP redirect response a failed webhook delivery? |
| FD-04 | What should I investigate if my webhook endpoint returns HTTP 404? |
| FD-05 | What could cause Stripe to receive HTTP 403 from my endpoint? |
| FD-06 | How should I investigate an HTTP 500 error returned by my webhook handler? |
| FD-07 | What should I check when Stripe reports a TLS connection failure? |
| FD-08 | How can I prevent my webhook handler's processing time from causing delivery timeouts? |

Total: 8 distinct questions multiplied by 5 runs equals 40 requests.

#### Scenario B — Retry Behavior

| ID | Question |
|---|---|
| FD-09 | How does Stripe retry failed webhook deliveries in live mode and in a sandbox? |
| FD-10 | Where can I check when the next automatic retry is scheduled? |
| FD-11 | What happens to pending retries when a webhook destination is disabled or deleted? |
| FD-12 | How can I manually resend a failed event from the Stripe Dashboard, and what is the time limit? |
| FD-13 | How can I resend a failed event using the Stripe CLI, and how long is this option available? |
| FD-14 | Does successful manual resending cancel Stripe's scheduled automatic retries? |

Total: 6 distinct questions multiplied by 5 runs equals 30 requests.

#### Scenario C — Outage Recovery and Duplicate Prevention

| ID | Question |
|---|---|
| FD-15 | How can I recover events missed during a temporary webhook endpoint outage? |
| FD-16 | Which List Events API filters can help identify relevant undelivered events after an outage? |
| FD-17 | How can I retrieve and process a large backlog of missed events using pagination? |
| FD-18 | How can I prevent the same event from being processed twice while automatic retries and manual recovery are running concurrently? |
| FD-19 | How should my webhook endpoint respond when Stripe automatically retries an event that was already processed manually? |
| FD-20 | How should I recover missed payment events while handling duplicate deliveries and events that arrive out of order? |

Total: 6 distinct questions multiplied by 5 runs equals 30 requests.

This scenario is intentionally more complex because it requires combining recovery procedures with duplicate prevention and event delivery behavior.

These are candidate evaluation questions. Their supporting documentation must be checked against the actual indexed corpus before the dataset is finalized.

### Visual workload distribution

```mermaid
flowchart TD
    A["Initial Latency Evaluation<br/>100 requests"]

    A --> B["Delivery Failure Diagnosis<br/>8 distinct questions"]
    A --> C["Retry Behavior<br/>6 distinct questions"]
    A --> D["Outage Recovery<br/>6 distinct questions"]

    B --> E["5 runs per question<br/>40 requests"]
    C --> F["5 runs per question<br/>30 requests"]
    D --> G["5 runs per question<br/>30 requests"]

    E --> H["20 Distinct Questions<br/>100 Total Requests"]
    F --> H
    G --> H

    classDef diagnosis fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef retry fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef recovery fill:#F3E8FF,stroke:#9333EA,color:#581C87

    class B,E diagnosis
    class C,F retry
    class D,G recovery
```

#### Workload proportions

```mermaid
---
config:
  theme: base
  themeVariables:
    pieSectionTextSize: "0px"
    pieSectionTextColor: "transparent"
    pieLegendTextSize: "16px"
    pie1: "#22C55E"
    pie2: "#14532D"
    pie3: "#E8790A"
    pie4: "#B91C1C"
    pie5: "#6D28D9"
    pie6: "#0369A1"
---
pie showData
    title Initial Failed-Delivery Workload Mix
    "Delivery Failure Diagnosis" : 40
    "Retry Behavior" : 30
    "Outage Recovery" : 30
```

### My justification and limitation

I chose this workload mix because it covers three relevant developer tasks: diagnosing failed deliveries, understanding retry behavior, and recovering missed events without duplicate processing. I selected five runs per question to observe response time variation while maintaining coverage across 20 distinct questions.

One limitation is that this synthetic workload covers only failed-delivery troubleshooting and

*End of the supplied text. The attachment stops here, mid-sentence. The original ending is preserved above.*

### Mentor review of the question mix

**Pass for workload design.** The candidate IDs run from FD-01 through FD-20. Each question has one initial run and four repeats. The proposed shares of 40%, 30% and 30% follow from the 8/6/6 split. These are design choices. We have no production data about how often developers ask each type of question.

**A demanding case:** FD-20 connects [recovery](https://docs.stripe.com/events/manage-webhook-endpoints#process-undelivered-events), [duplicate handling](https://docs.stripe.com/webhooks#handle-duplicate-events) and [event ordering](https://docs.stripe.com/webhooks#event-ordering). For the first run, retain the scenario ID with every observation. Check the expected facts and retrieved evidence for this question once the index exists. Its actual cost and latency are unknown.

**Terminology:** In the original draft, “independent evaluations” means separate submissions to the assistant. Shared caches and load can correlate the timings. A request to the assistant and a Stripe event delivery are different units. The [conditions exercise](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#set-the-test-conditions) addresses those dependencies.

**Source review:** The eight references above point to three public pages on the [proposed source list](../../../projects/stripe-webhook-assistant/corpus-sources.md). The mentor checked the public sections. An indexed passage that answers a question still needs to be verified before the candidate set can be finalized.

**Evidence check for FD-16:** Stripe’s [recovery guide](https://docs.stripe.com/events/manage-webhook-endpoints#process-undelivered-events) explains that the [List Events filter](https://docs.stripe.com/api/events/list) `delivery_success=false` can include pending or unsuccessful deliveries to at least one endpoint. The filter alone cannot prove that a particular endpoint missed an event. Check whether the retrieved passages preserve that qualification when reviewing the expected answer.

### Reusable Knowledge

**Concept:** [My question mix](#proposed-workload-distribution) describes the developer tasks and their frequencies.

**Why:** A high request count can come from repeating a narrow set of questions.

**How:** Use the [request count formulas](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#counting-requests-by-scenario) to check totals and the [question IDs](#candidate-evaluation-questions) to trace each request.

**Example:** [FD-20](#candidate-evaluation-questions) combines related tasks from the recovery scenario.

**Key Takeaway:** One hundred timings describe the planned mix of twenty questions in one category. Repeating a prompt gives more observations of that prompt.

**Physical notebook:** Beside the earlier mix table, add only one condition that could connect repeated runs.

**Follow-up:** [My proposed test conditions](#test-conditions-for-the-first-run) describe how I would run this workload.

## Test conditions for the first run

**2026-12-28 · Chapter 1 · Step 4 · Stage 3 · Activity 6B · Completed in two submissions**

[Lesson 5 · Test conditions](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#set-the-test-conditions) · [Workload](#proposed-workload-distribution) · [Proposed baseline](../../../projects/stripe-webhook-assistant/project-spec.md#proposed-test-conditions) · [Local review](assessments.md#reviewing-test-conditions)

**Provenance:** The learner submitted five decisions and four diagrams in two parts. The mentor annotated the first two timing diagrams and reviewed the continuation separately. All settings describe a proposed run.

### Reusable Knowledge

**Concept:** Test conditions describe the environment, configuration, execution strategy, and constraints under which an evaluation workload is performed. Their purpose is to make evaluation results consistent, reproducible, and meaningful.

**Why:** [My reasons](#my-five-test-conditions) explain which changes can affect latency.

**How:** Connect [my configuration record](#environment-and-version-control) to [my timing boundaries](#measurement-boundaries).

**Example:** [My sequential execution diagram](#sequential-execution-diagram) shows how one developer waits for each request.

**Key Takeaway:** Keep the conditions with the result so another engineer can repeat the procedure and interpret differences.

**Physical notebook:** Keep the five rows already drafted. Add only one possible source of bias, the users it affects and the direction in which it could change their measured wait.

### My reasoning about test conditions

The same application and dataset can produce different performance results depending on:

- Hardware and infrastructure.
- Model configuration.
- Index configuration.
- System initialization.
- Caching behavior.
- Concurrent requests.
- Request execution order.

Controlling and documenting these factors allows engineers to compare performance results and investigate whether changes to the application actually improve latency.

### My proposed configuration

The proposed workload for the Stripe Webhook Assistant contains:

| Parameter | Proposed value |
|---|---|
| Question category | Failed Stripe Webhook Deliveries |
| Scenarios | 3 |
| Distinct questions | 20 |
| Runs per question | 5 |
| Total measured requests | 100 |
| Required share | At least 95% |
| Response time limit | Strictly under 5 seconds |
| Primary measurement | User-facing End-to-End Latency |

The purpose of this initial benchmark is to establish a controlled performance baseline for an individual developer interacting with the assistant.

**Mentor status note:** The time and share above are the [learner's draft](#failed-delivery-latency-proposal). The project’s [numerical rule and unresolved cases](../../../projects/stripe-webhook-assistant/project-spec.md#success-criteria-to-define) remain open.

### My five test conditions

| Condition | My choice and reason |
|---|---|
| Measurement Window | Start the evaluation immediately before the first measured request. Finish after all 100 scheduled requests have reached a terminal state. Requests that start during the run remain included, even if they take longer than 5 seconds. This prevents slow requests from being excluded from the results. |
| Environment | Run the client and assistant locally on the same machine for the initial baseline. Record hardware, operating system, application commit, LLM provider and model version, inference configuration, embedding model version, index version, corpus version, chunking configuration, and retrieval configuration. Use the actual selected model and index rather than inventing versions before implementation. |
| Concurrency | Use concurrency = 1. Submit the next request only after the previous request reaches a terminal state. This isolates the initial response latency from contention caused by simultaneous requests. |
| Cache | Disable application-level answer caching and query-result caching where configurable. Perform one unmeasured warm-up round of 20 questions before the benchmark. Keep initialized components available during the measured run. Record provider-level caching and any infrastructure caching that cannot be disabled. This establishes a warmed-system baseline without intentionally returning previously generated answers. |
| Request Order | Organize the workload into five rounds of 20 distinct questions. Execute each question exactly once per round. Shuffle the questions using a documented fixed random seed, for example 42. Save the generated request order so another engineer can reproduce it. This avoids running the same question five consecutive times. |

These are proposed initial test conditions. The actual environment, model, index, and available cache controls must be confirmed after implementation.

### Measurement boundaries

For each measured request:

- Start the client-side timer when the developer submits the question.
- Stop the timer when the complete answer and required citations are visible.
- Measure elapsed time using a monotonic clock.
- Record the duration in milliseconds.
- Treat exactly 5,000 milliseconds as a latency miss.

A request exceeding the 5-second limit must remain part of the evaluation.

The final rules for unsuccessful requests, errors, and timeouts will be defined in the next activity.

### Measurement window diagram

*Learner diagram with mentor edits to the timer labels. The submitted flow showed “Submit Measured Request” before “Start Client Timer”. The revision follows the learner’s written submission rule. It starts timing before dispatch and names the visible finish event.*

```mermaid
flowchart TD
    A["Initialize Evaluation Environment"]
    B["Perform 20 Warm-up Requests<br/>Not included in benchmark"]
    C["Start Measurement Window"]
    D["Capture Client Start Time<br/>at Submission"]
    E["Dispatch Measured Request"]
    F["Process Request"]
    G["Full Result Visible<br/>or Other Terminal Outcome"]
    H["Record Outcome and Timing"]
    I{"All 100 requests evaluated?"}
    J["End Measurement Window"]
    K["Calculate Evaluation Metrics"]

    A --> B --> C --> D --> E --> F --> G --> H --> I
    I -->|No| D
    I -->|Yes| J --> K
```

The measurement window includes all 100 scheduled benchmark requests.

The additional 20 warm-up requests are not included in the target calculation, resulting in 120 total submissions if the entire proposed warm-up procedure is executed.

### Environment and version control

The following information should be recorded with every benchmark:

| Component | Information to record |
|---|---|
| Hardware | CPU, GPU if applicable, RAM, and machine architecture. |
| Operating system | OS name and version. |
| Application | Git commit and relevant configuration. |
| LLM | Provider, model identifier, available version information, and inference settings. |
| Embedding model | Model identifier and available version information. |
| Corpus | Document collection version. |
| Index | Index version or reproducible snapshot identifier. |
| Chunking | Chunk size, overlap, and chunking strategy. |
| Retrieval | Top-K, filters, and other relevant search settings. |
| Cache | Enabled and disabled cache layers. |
| Concurrency | Number of simultaneous requests. |
| Network | Relevant local or remote network conditions. |

The configuration should remain unchanged during the measured run.

If the LLM is accessed through a remote API, record that dependency. Local execution of the application does not necessarily imply local model inference.

### Concurrency strategy

The initial evaluation uses concurrency = 1.

### Sequential execution diagram

*Learner diagram with mentor timing annotations. The three original “Complete response” messages show arrival at the client. The client checks the display before it records end-to-end latency.*

```mermaid
sequenceDiagram
    participant C as Evaluation Client
    participant A as Stripe Webhook Assistant

    Note over C: Start timer at submission
    C->>A: Request 1
    A-->>C: Complete response
    Note over C: Full answer and citations visible<br/>Stop timer and record latency

    Note over C: Start timer at submission
    C->>A: Request 2
    A-->>C: Complete response
    Note over C: Full answer and citations visible<br/>Stop timer and record latency

    Note over C: Start timer at submission
    C->>A: Request 3
    A-->>C: Complete response
    Note over C: Full answer and citations visible<br/>Stop timer and record latency

    Note over C,A: Repeat until 100 measured<br/>requests have outcomes
```

This provides a single-user baseline.

It does not evaluate how the application behaves under high concurrency or production traffic.

### Cache and warm-up strategy

The initial evaluation should distinguish between system initialization, reusable infrastructure state, and application-level result caching.

#### Proposed cache policy

| Component | Initial evaluation policy |
|---|---|
| Generated answer cache | Disabled where configurable. |
| Query-result cache | Disabled where configurable. |
| Loaded model | If the model runs under our control, keep it ready after warm-up. For a remote service, record what we can observe. |

*Mentor note:* I interpreted the incomplete loaded-model row (“Keep initialized after warm”) using the [learner’s continuation](#warm-state-and-result-caching) and the earlier cache decision. The model location and available controls are still unknown.

### Mentor review of the test conditions

**Schedule check:** One warm-up and five measured submissions per question give 20 × 6 = **120 planned submissions**. Only 100 are measured. A wait of exactly 5,000 ms misses the [draft threshold](#failed-delivery-latency-proposal) but still stays in the record. The next activity will address unsuccessful outcomes.

**Timing clarification:** Capture the start at the client submission boundary before dispatch. On the success path the client checks visible completion, including required citations, before it records the stop time. A server response alone is an intermediate event. For other outcomes, log the terminal event and its elapsed time. Scoring errors, abstentions, timeouts and incomplete responses belongs to the [open rules](../../../projects/stripe-webhook-assistant/project-spec.md#success-criteria-to-define).

**Replaying the order:** The [saved rounds](#my-request-order) preserve the original question order across versions. Restarting a generator with the same seed and input before each shuffle can produce the same permutation every time. See [Lesson 5](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#replaying-a-benchmark).

**Review history:** [The second submission](#my-bias-analysis) addresses the outstanding bias question.

### Warm state and result caching

**2026-12-28 · Activity 6B · Learner continuation.** The learner authored the two diagrams and the following explanation. The opening sentence already appears in the [cache strategy](#cache-and-warm-up-strategy). The mentor added headings and kept the original response separate from the review.

The goal is to measure a warmed application without intentionally bypassing retrieval and generation by returning cached answers.

```mermaid
flowchart TD
    A["Incoming Question"]

    A --> B{"Generated answer cache enabled?"}

    B -->|Yes| C{"Existing cached answer?"}
    B -->|No| D["Execute Retrieval Pipeline"]

    C -->|Cache Hit| E["Return Stored Answer"]
    C -->|Cache Miss| D

    D --> F["Assemble Context"]
    F --> G["Generate Answer"]
    G --> H["Deliver Complete Response"]
    E --> H
```

For this initial benchmark, the intended execution path includes retrieval, context assembly, and answer generation for each measured request.

### My request order

The workload contains 20 distinct questions and 5 runs per question.

Instead of executing FD-01 five consecutive times, use five rounds containing all 20 questions.

Each round uses a reproducible shuffled order.

```mermaid
flowchart TD
    A["20 Distinct Questions<br/>FD-01 through FD-20"]
    B["Define Fixed Random Seed<br/>Example: 42"]

    A --> B

    B --> C["Round 1<br/>20 requests"]
    B --> D["Round 2<br/>20 requests"]
    B --> E["Round 3<br/>20 requests"]
    B --> F["Round 4<br/>20 requests"]
    B --> G["Round 5<br/>20 requests"]

    C --> H["100 Measured Requests"]
    D --> H
    E --> H
    F --> H
    G --> H
```

Generate one reproducible execution plan and save it as part of the benchmark configuration.

Use the same execution plan when comparing application versions.

### My bias analysis

One potential bias is that using a warmed local environment with concurrency set to one may produce better latency results than those experienced by users accessing the application remotely or concurrently.

The benchmark may also underrepresent cold-start latency because the warm-up requests are excluded from the measured results.

Therefore, this initial test should be described as a controlled, warmed-system, single-user baseline rather than a production performance guarantee.

### My rationale and takeaway

I chose a local, version-controlled environment with concurrency set to one to establish a reproducible initial latency baseline.

I will perform a warm-up phase, disable result caching where possible, and organize the 100 measured requests into five reproducibly shuffled rounds.

One limitation is that these controlled conditions may underestimate the latency experienced under cold starts, remote network conditions, or concurrent production workloads.

Test conditions should reflect the user experience being evaluated and remain consistent across benchmark runs.

Without controlled conditions, differences in observed latency may be caused by the testing environment rather than improvements to the RAG system.

[Google SRE Book · Service Level Objectives](https://sre.google/sre-book/service-level-objectives/) · [Google SRE Workbook · Generating Artificial Traffic](https://sre.google/workbook/alerting-on-slos/#generating-artificial-traffic) · [Reusable theory](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#interpreting-a-baseline)

### Final test conditions review

**Mentor feedback · Local pass for design and explanation.** The [submitted plan](#my-five-test-conditions) and [bias analysis](#my-bias-analysis) describe a controlled warm baseline for one developer. Skipping startup work can understate a first visit. A remote developer may also wait for network transit or for other requests to release resources. If inference is remote, the local client still experiences that dependency. These are expected effects to investigate.

- **Warm-up and cache.** The [cache diagram](#warm-state-and-result-caching) shows alternative paths. The intended measured path visits retrieval, context assembly and generation on every request. Warming the very same questions can prime a result cache. Check answer reuse and query-result reuse separately. If a layer is outside your control, record the uncertainty. A response time alone cannot establish which stages ran.
- **Order and concurrency.** The five branches in [your diagram](#my-request-order) represent lists in a schedule. Execute them in sequence with one outstanding request. Each ID appears once per round and can still be adjacent across two round boundaries. Save the generated order and reuse it when comparing versions. The seed in the sketch is an example.
- **Limits.** See the [proposed configuration](../../../projects/stripe-webhook-assistant/project-spec.md#proposed-test-conditions) for the agreed scope and the [next decisions](../../../projects/stripe-webhook-assistant/project-spec.md#success-criteria-to-define) for unresolved cases. The project has no measured baseline yet.

**Key Takeaway from the review:** A repeatable test can still miss an important user experience. See [my example](#my-bias-analysis).

**Physical notebook:** Add just one arrow beneath the five conditions, from an excluded condition to its possible impact on waiting time.

### Activity 7 preparation

**Original mentor assignment.** [Score one run](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#score-one-run) in a single table. My [first submission](#simulated-benchmark-run) follows. The [review](assessments.md#latency-run-review) records assistance and feedback separately.

## Simulated benchmark run

**2026-12-28 · Chapter 1 · Step 4 · Stage 3 · Activity 7 · Paper simulation only**

[Lesson 5 · Event counting](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#service-levels-and-request-outcomes) · [Assessment](assessments.md#latency-run-review) · [Proposed rules](../../../projects/stripe-webhook-assistant/project-spec.md#proposed-run-scoring) · [Original Google SRE reference](https://sre.google/workbook/implementing-slos/#what-to-measure-using-slis)

**Provenance:** The mentor supplied a table of six simulated outcomes, the existing timer and one exercise deadline. The learner supplied the classifications, formulas, diagrams, explanations and budget calculations. The mentor organized the material, normalized Markdown and math, restored the Mermaid style definitions and checked the decisions. The [generic decision diagram](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#classify-one-request) and [bilingual vocabulary](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#service-level-vocabulary) live in Lesson 5. The figures here describe the exercise alone. No assistant requests were sent.

### Reusable Knowledge

**Concept:** A request-based SLI measures the share of [eligible events](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#count-good-and-eligible-events) that meet all defined conditions.

**Why:** A fast response is not necessarily a successful response.

**How:** I [classified each eligible request](#my-completed-evaluation-table) from the developer’s point of view. See the [exercise conditions](#my-simulated-evaluation-rules).

**Example:** The [retry timeline](#retry-timeline) shows the user’s total wait across both attempts.

**Key Takeaway:** Fast but incomplete responses must not improve the measured SLI.

**Physical notebook:** Reuse my six-row table. Add only the number of user questions beside the number of internal attempts.

### My simulated evaluation rules

- There are 100 eligible user requests.
- The 20 warm-up requests have already been excluded.
- Every question requires citations.
- The timer starts when the developer originally submits the question.
- The successful completion event occurs when the complete answer and all required citations are visible.
- The latency threshold is strictly under 5,000 milliseconds.
- HTTP errors, incomplete responses, and timeouts remain eligible requests.
- Internal retries are part of the original user request.

A fast HTTP error is not a successful user-facing response. The [proposed objective](#failed-delivery-latency-proposal) is at least 95% in this simulated window.

### My completed evaluation table

| Observed outcome | Questions | Denominator | Numerator | Reason |
|---|---:|---:|---:|---|
| Complete answer with citations before 5s | 93 | 93 | 93 | All success conditions were satisfied within the deadline. |
| Complete answer with citations at exactly 5s | 2 | 2 | 0 | Exactly 5,000ms does not satisfy the strict under-5-second requirement. |
| HTTP 500 after 800ms, without a usable answer | 2 | 2 | 0 | A fast error does not constitute a successful response. |
| Timeout after 8s, without a visible answer | 1 | 1 | 0 | The request failed to deliver a usable response. |
| Answer after 3s, but citations never appear | 1 | 1 | 0 | The response is incomplete because required citations are missing. |
| First attempt fails after 1s; an automatic retry delivers the complete response 4.8s after the original submission | 1 | 1 | 1 | The original user request completed successfully within the time limit. |
| **Total** | **100** | **100** | **94** | **94 good events and 6 bad events.** |

### My simulated SLI calculation

**Denominator:** 93 + 2 + 2 + 1 + 1 + 1 = **100 eligible requests**.

**Numerator:** 93 + 0 + 0 + 0 + 0 + 1 = **94 good events**.

$$
\text{SLI} = \frac{94}{100} \times 100 = 94\%
$$

| Metric | Result |
|---|---:|
| Eligible requests | 100 |
| Good events | 94 |
| Bad events | 6 |
| Observed SLI | 94% |
| Required SLO | At least 95% |
| Maximum allowed misses | 5 |
| Actual misses | 6 |
| Difference from target | 1 percentage point below target |
| **Final decision** | **FAIL** |

### Simulated outcome distribution

```mermaid
flowchart TD
    A["100 eligible user requests<br/>Simulated run"]
    A --> B["94 good events"]
    A --> C["6 bad events"]
    B --> D["93 direct successes<br/>1 recovered after retry"]
    C --> F["2 at exactly 5 s<br/>2 HTTP 500 errors<br/>1 timeout<br/>1 incomplete answer"]
    D --> J["SLI = 94 / 100 = 94%"]
    F --> J
    J --> K["Required share: at least 95%"]
    K --> L["FAIL<br/>One request short"]
    classDef success fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef failure fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D
    class B,D success
    class C,F,L failure
```

```mermaid
---
config:
  theme: base
  themeVariables:
    pieSectionTextSize: "0px"
    pieSectionTextColor: "transparent"
    pieLegendTextSize: "16px"
    pie1: "#22C55E"
    pie2: "#14532D"
    pie3: "#E8790A"
    pie4: "#B91C1C"
    pie5: "#6D28D9"
    pie6: "#0369A1"
---
pie showData
    title Simulated benchmark outcomes
    "Direct successes" : 93
    "Success after retry" : 1
    "Latency limit misses" : 2
    "HTTP errors" : 2
    "Timeout" : 1
    "Incomplete response" : 1
```

See [my table](#my-completed-evaluation-table) for the count of each outcome. Each question appears once.

### Does a retry restart the timer?

No. An automatic internal retry should not restart the user-facing timer or create another eligible request.

The developer submitted one question. The retry represents an additional internal attempt to complete that same operation.

The timer must continue measuring elapsed time from the original submission.

- Original submission: 0s.
- First attempt fails: 1s.
- Complete response after automatic retry: 4.8s.
- End-to-End Latency: 4.8s.
- Denominator contribution: 1.
- Numerator contribution: 1.

#### Retry timeline

```mermaid
sequenceDiagram
    participant U as Developer
    participant A as RAG Application
    participant P as Internal Processing
    U->>A: 0 s - Submit question
    Note over U,A: Start original timer
    A->>P: Attempt 1
    P-->>A: 1 s - Failure
    Note over A: Keep the original timer running
    A->>P: Automatic retry
    P-->>A: Successful result
    A-->>U: Complete answer and citations
    Note over U,A: 4.8 s - Fully visible<br/>Stop original timer
    Note over U,A: One eligible request<br/>One good event
```

Internal attempts can be tracked separately through operational metrics, logs, and traces.

However, they must not inflate the denominator of the user-facing SLI.

Restarting the timer would hide the time the developer already spent waiting.

### Latency target versus timeout

| Concept | Value | Purpose |
|---|---|---|
| Latency target | Under 5s | Defines whether a completed response meets the expected performance requirement. |
| Timeout in this simulation | 8s | Defines the maximum waiting time in this example before an unfinished request times out. |

A request can complete successfully from a functional perspective while still failing the latency objective.

#### Alternative examples

| Outcome | Functional outcome | Latency evaluation |
|---|---|---|
| Complete response at 4.8s | Success | PASS |
| Complete response at 5.0s | Success | FAIL |
| Complete response at 6.5s | Success | FAIL |
| No response before timeout at 8s | Failure | FAIL |

#### Visual timeline

```mermaid
flowchart TD
    A["0 s<br/>Request submitted"]
    A --> B["4.8 s<br/>Complete response<br/>PASS"]
    A --> C["5.0 s<br/>Complete at strict limit<br/>FAIL"]
    A --> D["6.5 s<br/>Complete but late<br/>FAIL"]
    A --> E["8 s<br/>Timeout if unfinished<br/>FAIL"]
    classDef success fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef warning fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef failure fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D
    class B success
    class C,D warning
    class E failure
```

This timeline illustrates alternative completion points for a request, not multiple completion events for the same request. The 6.5 s alternative is outside the six counted groups.

The latency target is a performance acceptance criterion. The timeout is an operational termination boundary.

The 8-second timeout is part of this exercise and should not automatically become the final production timeout configuration.

### My error budget

Using the [budget formula](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#error-budget-for-a-measured-group) for this simulated run:

- Allowed miss share = 100% − 95% = **5%**.
- Allowed misses = 100 × 0.05 = **5**.
- Observed misses = 100 − 94 = **6**.
- Excess misses = 6 − 5 = **1**.

$$
\text{Budget consumed} = \frac{6}{5} \times 100 = 120\%
$$

| Metric | Result |
|---|---:|
| Allowed misses | 5 |
| Actual misses | 6 |
| Excess misses | 1 |
| Budget consumed | 120% |

This is the error budget for the simulated evaluation run, not a production error budget calculated over a real monitoring period.

### My completion rule and final explanation

The presence of citations is evaluated here as a response completion requirement. Whether the citations actually support the answer remains part of the separate citation correctness evaluation.

Similarly, meeting the latency target does not prove answer accuracy, groundedness, retrieval quality, or correct abstention behavior.

The evaluation fails because 94 out of 100 eligible requests meet all the success conditions, resulting in an SLI of 94%, which is below the required 95%.

The automatic retry does not restart the timer or increase the number of eligible user requests. It remains part of the original request, which successfully delivered a complete response after 4.8 seconds.

The 5-second latency target determines whether the response meets the performance objective, while the 8-second timeout in this simulation determines when an unfinished operation is considered timed out.

### My key takeaways

- A fast response is not necessarily a successful response.
- Eligible failed requests must remain in the denominator.
- A good event must satisfy all predefined success conditions.
- Internal retries must preserve the original user-facing measurement boundary.
- Latency targets and timeouts serve different purposes.
- An evaluation can fail even when most requests complete successfully.
- Performance, correctness, groundedness, and citation correctness must remain distinguishable evaluation dimensions.

### Mentor review of the simulated run

**Activity 7 · Pass for reasoning.** All six rows and the budget agree. The extra internal attempt brings the simulated measured group to **101 attempts for 100 submissions**. The two 5-second results are the boundary cases. Treating them as timely would reverse the decision. The gap to the target is one percentage point. Consumption of 120% means 20% above the allowance.

**Assistance:** The mentor preserved all submitted table values, repaired Markdown escapes, restored color definitions, moved the pie counts to the legend and showed the alternate finish times on different branches. The learner’s [decision flow](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#classify-one-request) is adapted in Lesson 5. The [Google SRE reference](https://sre.google/workbook/implementing-slos/#what-to-measure-using-slis) explains the event model. The service rules and numbers are specific to this exercise.

### Final specification review preparation

**Mentor prompt · First explanation pending.** Use [the final check](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#final-specification-review) to defend or change the [draft rule](../../../projects/stripe-webhook-assistant/project-spec.md#proposed-run-scoring) and explain its scope.

**Reusable Knowledge and physical notebook:** Reuse the [review framework](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#reusable-knowledge-for-specification-review) and the earlier timer sketch. Add only your position, its rationale and one unresolved decision. Preserve the first response before mentor feedback.

[RAG and scope](01-rag-and-scope.md) · [Evaluation and retrieval](02-evaluation-and-retrieval.md) · [Assessments](assessments.md) · [Chapter guide](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/README.md)
