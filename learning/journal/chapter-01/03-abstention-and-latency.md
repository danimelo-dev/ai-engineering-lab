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


[RAG and scope](01-rag-and-scope.md) · [Evaluation and retrieval](02-evaluation-and-retrieval.md) · [Assessments](assessments.md) · [Chapter guide](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/README.md)
