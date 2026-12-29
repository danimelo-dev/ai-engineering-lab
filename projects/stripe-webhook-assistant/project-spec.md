# Stripe Webhook Assistant — Scope Draft

[Chapter guide](../../learning/chapter-01-project-scope-service-boundaries-and-rag-orchestration/README.md) · [Project overview](../README.md) · [Initial success criteria](#initial-success-criteria) · [Open decisions](#success-criteria-to-define) · [Task 1 review](#practice-task-1-review)

**Draft · Design only · Activity 8 review pending.** This is the current specification for Practice Task 1. [See how scope is defined](../../learning/chapter-01-project-scope-service-boundaries-and-rag-orchestration/02-project-scope.md) or [review the proposed checks](../../learning/chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md).

## User and problem

The assistant helps a backend developer integrating Stripe payment webhooks for the first time. They need to set up a webhook endpoint and troubleshoot events their app fails to receive or process.

**Outside the scope:** “How do I design my checkout page?”

## Corpus

The proposed corpus contains 30 public Stripe documentation pages, including guides, CLI references, and API references. One documentation page counts as one document. See the [corpus sources](corpus-sources.md).

## User question categories

| Category | Example question | Possible source |
| --- | --- | --- |
| Endpoint setup | How do I register a webhook endpoint and choose which events it receives? | [Set up events](https://docs.stripe.com/events/set-up-events) |
| Signature verification | How do I verify that a webhook event came from Stripe? | [Resolve signature verification errors](https://docs.stripe.com/events/manage-webhook-endpoints#signature-errors) |
| Local testing | How can I forward Stripe events to my local webhook endpoint? | [Stripe CLI — listen](https://docs.stripe.com/cli/listen) |
| Failed deliveries | If my endpoint returns a `500` error, will Stripe try to deliver the event again? | [Automatic retries](https://docs.stripe.com/webhooks#automatic-retries) |
| Payment events | Which event should my app listen for to know when a PaymentIntent succeeds? | [Monitor payment status](https://docs.stripe.com/payments/payment-intents/verifying-status) |

## Initial success criteria

### Retrieval usefulness — Fact-level Recall@K

**Proposed baseline:** Inspect the first five ranked passages per question (`K = 5`). A smaller set may miss evidence. A larger set may repeat facts or add noise. Sending extra passages to the model can increase token usage, latency, and cost.

**Metric:** For each answerable question, divide the number of distinct required facts supported by the first K passages by the total number of required facts. Multiply by 100. Report the mean of the question scores so each question has equal weight.

**Proposed initial target:** Mean fact-level Recall@5 must be **at least 90%** across answerable questions covering all five categories. Compare the unrounded mean with the target. A lower score fails the average requirement. This initial design target still needs live testing. The [91% example](../../learning/journal/chapter-01/02-evaluation-and-retrieval.md#stripe-example--five-simulated-questions) is a simulation.

**Risk review:** Before searching, flag required facts whose omission could affect security, such as the evidence needed to verify a webhook signature. Save the question ID, missing fact ID, and reference passage for each critical miss. Reject the run if any premarked critical fact is missing from the first five passages, even if the mean passes. If the dataset has no critical facts, report the check as untested and withhold approval until those cases are included. See the [independent decision](../../learning/journal/chapter-01/02-evaluation-and-retrieval.md#independent-check--required-entry-permit). [Stripe — Verify events are sent from Stripe](https://docs.stripe.com/webhooks#verify-events-are-sent-from-stripe)

**Rationale:** Missing implementation details can cause failed integrations or unsafe decisions. Review the provisional threshold against observed failures, latency, and cost when results are available.

#### Repeatable evaluation procedure

1. **Freeze the test inputs.** Save the document snapshot, question IDs and exact wording, and the required facts for each question. Include all five question categories. Give each fact an ID and a reference passage. Keep questions with no required facts in a separate abstention test.
2. **Fix the search conditions.** Record the index version, chunking settings, search model, filters, ranking method, and tie-breaking rule. Use the same settings for every question and save the run ID.
3. **Capture the ranking.** Retrieve up to ten passages per question once. Save their IDs, text, sources, and ranks before prompt assembly. Score the first 3, 5, and 10 passages from that same list. If search returns fewer than K, use all available results and record the actual count.
4. **Check evidence.** For each required fact, record the first rank and passage ID that support it under the correct conditions. Mark missing facts explicitly. A passage can support several facts. Repeated support earns no extra credit. A successful search with no results scores zero for an answerable question.
5. **Report coverage.** At each K, count facts whose first supporting rank is at most K. Save the count, total, percentage, and missing fact IDs per question. Average the unrounded percentages across the same questions for each K. Review missed facts by category.
6. **Compare costs separately.** Run the actual system at each K on the same questions under the same conditions. Keep the model, prompt template, context budget, and runtime fixed. Record search time, total response time, input tokens, and cost per request. Slicing a saved ranking measures coverage only.
7. **Review the decision.** Compare coverage, time, and cost. Prefer the smallest tested K that satisfies the agreed quality and runtime limits. If none qualifies, investigate the missed facts before changing the target. Confirm the choice on fresh questions.

### Citation correctness

Review 20 claim–citation pairs. Check each cited passage against its claim, including any conditions. Count multiple citations for the same claim separately. Apply both rules:

- **Overall target:** At least 19 of 20 pairs (95%) must be correct.
- **Critical claims:** Reject the result if any citation fails to support a critical claim about security, webhook signature verification, or payment processing. A score of 19/20 still fails if the one error is critical.

Report the overall score and the number of incorrect critical citations separately. If the sample contains no critical claims, record the critical check as untested.

**Why allow one error?** For this first review, a wrong link for a noncritical menu location may cost a developer a few minutes without changing the implementation. That pair still fails. Record it for correction even if the overall test passes. The 95% threshold is provisional until we review the test set and actual failures.

### Abstention

For each test question, label the requested facts supported by the exact passages shown to the model. Check conditions such as the environment. Use the [sandbox case](../../learning/journal/chapter-01/03-abstention-and-latency.md#my-answer--sandbox-retries) as a reference.

| Evidence for the requested facts | Expected behavior |
| --- | --- |
| All | Answer the question using the evidence. |
| Some | Answer the supported parts and identify the gaps without guessing. |
| None | Explain that the evidence is insufficient and avoid unsupported claims. |

#### Insufficient evidence — Initial target

Use 20 questions for which the supplied passages support none of the requested facts. Include critical and noncritical cases. Label the risk and expected evidence gap before reviewing the answers. Count each question once.

- **Overall:** At least 19 of 20 responses (95%) must explain the evidence gap and avoid unsupported claims. Count guesses, empty replies, and unexplained refusals as failures. Allow at most one failure in total.
- **Critical claims:** Reject the run if any response makes an unsupported claim about security, webhook signature verification, or payment processing, even if the overall rate passes. If there are no critical cases, withhold approval and report that check as untested.

Report the number of correct abstentions divided by 20 as a percentage. Record each failed case and count critical unsupported answers separately. The [95% proposal](../../learning/journal/chapter-01/03-abstention-and-latency.md#my-proposed-limit) is an initial design decision. The [risk rationale](../../learning/journal/chapter-01/03-abstention-and-latency.md#why-i-would-tolerate-one-noncritical-abstention-failure) allows one unclear refusal about a noncritical Dashboard detail. It may cause brief confusion without misleading the developer about implementation. Score it as a failure and flag it for correction.

Score partial answers and fully supported questions separately. Neither group contributes to the insufficient-evidence denominator.

#### Complete evidence — Unnecessary refusals

Label fully answerable questions before scoring. Count a refusal when the assistant declines to answer despite having evidence for all requested facts. Divide that count by the number of fully answerable questions and multiply by 100. Lower is better. If no such questions were tested, report the check as untested.

**Initial target:** In a fixed set of 20 fully answerable questions, allow **at most one unnecessary refusal (≤ 5%)**. Zero or one passes this check. Two or more fail. Exclude partial and insufficient evidence cases from this calculation.

**Rationale:** A refusal sends the developer back to the documentation and delays troubleshooting. Review [the proposed limit](../../learning/journal/chapter-01/03-abstention-and-latency.md#my-initial-refusal-limit) after measuring actual failures. Check the quality of answers separately.

#### Partial evidence

Use questions with at least one supported and one unsupported request. Label the expected facts and conditions before scoring. See the [two-environment example](../../learning/journal/chapter-01/03-abstention-and-latency.md#my-answer--two-retry-questions).

A response passes only if it correctly answers every supported part, explicitly identifies each unsupported part, and makes no unsupported claims. Record full refusals, unsupported completions, and silent omissions. A response can have several failure labels but counts only once in the score.

**Correct partial answer rate (%)** = passing responses ÷ all partially supported questions × 100. Report the check as untested if there are no eligible questions. Keep this group separate from the other two evidence groups.

**Initial target:** At least **19 of 20 partially answerable questions (95%)** must pass. Use a fixed set of 20, including critical and noncritical cases. Label the risks and evidence gaps before scoring. Apply both checks:

- **Overall:** Allow at most one failed response. Count each question once, even if several requested facts were mishandled.
- **Critical claims:** Reject the run if any response makes an unsupported claim about security, webhook signature verification, or payment processing. If no critical cases were tested, report this check as untested and withhold approval.

Record the score and critical failure count separately. The [learner's rationale](../../learning/journal/chapter-01/03-abstention-and-latency.md#my-partial-answer-target) explains the risk of misleading developers during troubleshooting. The percentage is a proposed design target pending live evaluation.

### Response latency

**Per-request metric:** Use one monotonic clock on the developer’s client. Measure from submission to the moment the complete answer and every required citation are visible. For an abstention, measure until the full explanation is visible and label that outcome separately. Check citation support and abstention quality through their own criteria. The [group indicator](#proposed-run-scoring) uses visible completion and elapsed time together.

**Formula:** End-to-end latency = completion time − submission time. Use one monotonic clock on the same client. See the [learner's decision](../../learning/journal/chapter-01/03-abstention-and-latency.md#my-timing-decision) and [timing assessment](../../learning/journal/chapter-01/assessments.md#step-4--response-latency).

#### Proposed latency sample

**Proposed workload · Failed deliveries only.** Plan 100 measured assistant submissions. Use the [20 candidate questions](../../learning/journal/chapter-01/03-abstention-and-latency.md#candidate-evaluation-questions) five times each. Give each submission a distinct ID and link internal attempts to that ID. Follow the [client timer](#response-latency). See the [learner's sample rationale](../../learning/journal/chapter-01/03-abstention-and-latency.md#why-i-chose-100-requests).

| Developer task | Question IDs | Distinct questions | Runs per question | Planned requests | Share |
| --- | --- | ---: | ---: | ---: | ---: |
| Delivery failure diagnosis | FD-01 through FD-08 | 8 | 5 | 40 | 40% |
| Retry behavior | FD-09 through FD-14 | 6 | 5 | 30 | 30% |
| Outage recovery and duplicate prevention | FD-15 through FD-20 | 6 | 5 | 30 | 30% |
| **Total** | **FD-01 through FD-20** | **20** | **5** | **100** | **100%** |

**Scope and evidence.** The mix is synthetic. Compare latency by scenario and across the run. Give each submission a question ID, scenario and run number from 1 to 5. Keep assistant repetitions separate from Stripe delivery attempts and any application retries. Shared state can affect repeated timings. Before freezing the set, verify that the [corpus](corpus-sources.md) actually indexed for testing contains evidence for each expected answer. See the [design review](../../learning/journal/chapter-01/03-abstention-and-latency.md#mentor-review-of-the-question-mix).

**Scope boundary:** The [initial draft](../../learning/journal/chapter-01/03-abstention-and-latency.md#failed-delivery-latency-proposal) covers one of five categories. No live measurements are available.

#### Proposed test conditions

**Proposed baseline · Design reviewed locally.** Measure the warmed assistant from the perspective of a single developer using the local client. The [learner's plan](../../learning/journal/chapter-01/03-abstention-and-latency.md#my-five-test-conditions) and [bias analysis](../../learning/journal/chapter-01/03-abstention-and-latency.md#my-bias-analysis) explain why this run could underestimate the wait during a cold start, on a remote connection or under contention. The following choices belong to this project. No benchmark has run.

| Condition | Proposed procedure |
| --- | --- |
| Client and environment | Run the client and assistant on the same machine. Freeze and record the [environment and version details](../../learning/journal/chapter-01/03-abstention-and-latency.md#environment-and-version-control) before the run. Record remote dependencies and network conditions. Hardware, model, provider, runtime, index and corpus snapshot identifiers are pending selection or verification. |
| Warm-up | Label one pass of the 20 distinct questions as warm-up. Exclude those 20 submissions from measured results. Retain initialized connections, loaded components and index state where controllable. Record the observed readiness and any unknown state. |
| Cache state | Disable generated-answer and query-result reuse where configurable, including during warm-up. The [intended path](../../learning/journal/chapter-01/03-abstention-and-latency.md#warm-state-and-result-caching) runs retrieval, context assembly and generation for each measured submission. Record cache settings and any observed hits per layer. Flag bypassed work or unobservable provider state for review before claiming full pipeline coverage. |
| Measured order | Prepare one [saved schedule](../../learning/journal/chapter-01/03-abstention-and-latency.md#my-request-order) with the warm-up order followed by five shuffled rounds, each with all 20 distinct IDs once. Record the seed, generator version and question-set revision. Reuse the saved order for comparisons. The seed in the sketch is illustrative. |
| Concurrency | Use one outstanding assistant request. Execute rounds 1 through 5 sequentially. Record each outcome before the next submission. Repeated questions can share state. |
| Window and clock | Open the window immediately before measured submission 1. Keep all 100 scheduled requests in the record through their terminal outcomes. Use the [client timer](#response-latency) for each request. Close the window after the last outcome. |

**Accounting:** Separate warm-up and measured submissions. Record phase, round, position, question ID, submission ID, elapsed milliseconds and final outcome. Attach diagnostic attempt traces to that ID. Reconcile scheduled and observed IDs before applying the [draft policy](#proposed-run-scoring).

#### Proposed run scoring

**Activity 7 · Proposed SLO for one run · Pending Activity 8 validation.** At least **95%** of eligible measured submissions should display the complete answer and every required citation in **strictly under 5,000 ms**. This is an initial design for [one failed-delivery run](#proposed-latency-sample) under the [proposed warm conditions](#proposed-test-conditions). The indicator measures the share of timely, complete results directly. The limit, required share and scoring rules are provisional. No live performance is inferred.

1. **Eligible group.** Freeze 100 scheduled IDs for 20 distinct questions, each submitted once per round in five rounds. Exclude all 20 warm-ups. Each original measured submission contributes one event to the denominator, including terminal failures. The simulation requires an answer and citations for every question. Confirm the answerability labels of the candidate prompts before using that same assumption on a real workload.
2. **Timely completion.** Apply the [original client timer](#response-latency) and the strict limit above. Exactly 5,000 ms misses the limit. A first token alone cannot stop the success timer. Compare original durations before rounding.
3. **Internal retries.** Reuse the original user submission ID and clock. Include previous attempts and waiting between attempts. Count the final user outcome once, including a recovered answer if it meets every condition. Give each internal attempt its own diagnostic ID. The decision to initiate a retry is separate from this accounting rule.
4. **Decision.** For a valid run, let `N` count eligible user submissions and `G` count timely complete results. Report `100 × G / N` percent. Check `100 × G ≥ 95 × N` using whole counts. With 100 eligible submissions at least 95 must pass, so the allowance is five misses. Check [run validity](#success-criteria-to-define) before accepting any result.

| Observed client outcome | Proposed treatment for one eligible submission |
| --- | --- |
| Complete answer with all required citations | Add one to the total. Add one to the timely count only when the strict limit is met. |
| Terminal HTTP error without a usable answer | Keep it in the total. Record a miss even if the error appeared quickly. |
| Incomplete answer or missing mandatory citations | Keep it in the total. Record one miss and the missing components. If citations arrive later, measure through their visible arrival. |
| Client timeout without a complete result | Keep it in the total. Record one miss with the actual observed termination time. The performance limit does not cancel a request. |
| Internal failure followed by automatic retry | Keep the original submission in the total once. Score the final visible outcome using total time from submission. |

**Scoring boundaries.** Count each missed submission once, even if several diagnostic labels apply. Citation presence counts toward completion. A citation’s support for the claim belongs to [citation correctness](#citation-correctness). Keep retrieval, grounding and critical checks separate. An abstention has a measurable duration. The simulation has no abstention cases. Review eligibility for [required abstentions](#abstention) before extending this rule to a broader workload.

[Simulated scoring example](../../learning/journal/chapter-01/03-abstention-and-latency.md#simulated-benchmark-run) · [Local reasoning assessment](../../learning/journal/chapter-01/assessments.md#latency-run-review) · [Event-based method](../../learning/chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#count-good-and-eligible-events)

#### Two views of the same request

**Illustrative times only.** At 0 s the user submits a question, at 1 s the first answer text appears, and at 5 s the complete answer and its citations are visible. The example supplies no TTFT measurement or performance target.

[View the timing diagram](../../learning/chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#types-of-latency)

Record time to first visible text separately. A loading indicator does not count. For diagnosis, record model-client time to first token (TTFT) from model request dispatch until receipt of the first generated token. See the [metric comparison](../../learning/journal/chapter-01/03-abstention-and-latency.md#types-of-latency).

#### Where the time goes

[View the stage diagram](../../learning/chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#where-the-time-goes)

Trace retrieval, context preparation, generation, and delivery for the same request. In a streaming interface, generation and delivery can overlap. Use the elapsed client time for the overall measurement. Record errors and timeouts separately from successful completions. Flag missing required citations as incomplete. Preserve quality checks when comparing runs.

## Success criteria to define

- Verify the [question mix](#proposed-latency-sample) against indexed evidence. Confirm the [planned conditions](#proposed-test-conditions) against the actual configuration, saved schedule and execution traces. Review other categories independently.
- Validate [the draft counting policy](#proposed-run-scoring) in Activity 8. Keep the numerical target and acceptance rules open until review. Decide how invalid warm-ups, interrupted runs, missing telemetry, unexpected cache hits and workloads with required abstentions affect run validity. Do not drop failures after seeing the results.
- Define the operational timeout, retry policy and cancellation handling separately before implementation. The 8 s timeout belongs only to the [simulated comparison](../../learning/journal/chapter-01/03-abstention-and-latency.md#latency-target-versus-timeout). No client or production timeout has been selected.

## Practice Task 1 review

**Activity 8 · Mentor pre-check · Awaiting learner validation.** Career Forge asks for a short project definition with initial targets. The rows below distinguish draft evidence from decisions awaiting review. No live measurements are needed to describe an initial design.

| Requirement | Evidence in this draft | Final check |
| --- | --- | --- |
| Narrow use case | [User and problem](#user-and-problem) | Confirm the user task and exclusion. |
| 30–100 technical documents | [Corpus](#corpus) and [source list](corpus-sources.md) | The draft lists 30 distinct page URLs. Review page boundaries separately from future indexing evidence. |
| Five categories | [User question categories](#user-question-categories) | All five have example questions and sources. The proposed timing sample covers one. |
| Retrieval usefulness | [Recall at five](#initial-success-criteria) | Explain the unrounded mean, threshold and critical-miss override. |
| Citation correctness | [Claim and citation pairs](#citation-correctness) | Explain both the overall threshold and the critical rule. |
| Abstention | [Evidence groups](#abstention) | Check the different denominators and critical safeguards. |
| Latency | [Counting policy](#proposed-run-scoring) | Defend or revise the scope, numbers and run validity rules. Distinguish a proposed paper test from live measurement. |

[Review prompt](../../learning/chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#final-specification-review) · [Local evidence review](../../learning/journal/chapter-01/assessments.md#final-specification-review). Keep Practice Task 1 open for validation.

## Reusable Knowledge

**Concept:** A project specification connects a user task to a testable promise.

**Why:** A team needs to know both what to build and how to judge it.

**How:** Choose an in-scope request, an excluded request, and a test for a failure that would matter to the user.

**Example:** A deployment assistant can explain rollback steps while leaving production changes to an authorized operator.

**Key Takeaway:** Use the risk to the user to decide what to check.

**Physical notebook:** Write user → task → boundary → risk → test. Keep the detailed project questions here.
