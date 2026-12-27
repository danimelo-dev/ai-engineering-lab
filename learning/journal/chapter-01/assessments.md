# Chapter 1 — Technical assessments

[Chapter guide](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/README.md) · [Journal index](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/README.md#study-records) · [Local progress](../../../roadmap/progress.md)

## Review by activity

Local checks record the learner's work and any assistance. For the teaching sequence, use the [chapter guide](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/README.md). Dates and step numbers below refer to the original sessions.

- [Step 1 — RAG evaluation fundamentals](#step-1--rag-evaluation-fundamentals)
- [Step 2 — Follow the evidence from search to answer](#step-2--follow-the-evidence-from-search-to-answer)
- [Step 3D — Citation correctness](#step-3d--citation-correctness)
- [Step 4 — Propose a citation target](#step-4--propose-a-citation-target)
- [Step 4 — Fact-level Recall@K](#step-4--fact-level-recallk)
- [Step 4 — Mean fact-level Recall@K](#step-4--mean-fact-level-recallk)
- [Step 4 — Abstention](#step-4--abstention)
- [Step 4 — Correct abstention rate](#step-4--correct-abstention-rate)
- [Step 4 — Unnecessary refusal rate](#step-4--unnecessary-refusal-rate)
- [Step 4 — Partial evidence](#step-4--partial-evidence)
- [Step 4 — Correct partial answer rate](#step-4--correct-partial-answer-rate)
- [Step 4 — Response latency](#step-4--response-latency)

## Step 1 — RAG evaluation fundamentals

**Review date:** 2026-12-24 · **Phase:** Independent practice · **Local validation:** Pass

[Journal answers and worked example](01-rag-and-scope.md) · [Evaluation diagram](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/04-evaluation-fundamentals.md)

The learner used ChatGPT for concept explanations, English editing, organization, and the diagram. The vacation policy example was provided during instruction.

| Skill | Result | Evidence |
| --- | --- | --- |
| Recognize | Pass | Correctly classified retrieval as a process check and the three answer checks as system evaluation in the assisted submission. |
| Explain independently | Pass | Distinguished evidence support from completeness and factual accuracy from relevance. |
| Apply independently | Pass | Judged all four checks across two new cases and justified each decision without hints. |
| Implement | Not demonstrated | This study activity did not include a coding exercise. |

### Independent check 1 — Local webhook forwarding

The user asked how to forward events. The passage gave a CLI command and an example endpoint. The answer only confirmed that forwarding was possible.

**Result: Pass.** The learner correctly judged the answer grounded and incomplete, citing the supported claim and the missing command and endpoint. No hints were given for this case. The expected procedure is the basis for judging completeness. The endpoint in the example can vary.

#### Reusable Knowledge

**Concept:** Groundedness asks whether the answer has support. Completeness asks what it omitted.

**Why:** An accurate confirmation may leave the user unable to act.

**How:** Compare the statements with the passages, then compare the steps given with the expected procedure.

**Example:** A guide confirms that export is available but omits where to download the file.

**Key Takeaway:** For a how-to request, check the actionable steps.

**Physical notebook:** Keep one contrast: “Can I?” versus “How do I?”

### Independent check 2 — PaymentIntent events

**Result: Pass.** The learner identified that the passage contained the requested success event (retrieval passed), while the answer described only a failed payment (relevance failed). They explained why a true statement can miss the user's question. No hints were given for this case.

#### Reusable Knowledge

**Concept:** Answer relevance depends on what the user asked.

**Why:** Similar event names can describe opposite outcomes.

**How:** Identify the requested outcome and compare it with the outcome described by the answer.

**Example:** A user asks about enabling alerts and gets instructions for disabling them.

**Key Takeaway:** Check the action and condition in the question.

**Physical notebook:** Add “Which outcome?” beside your relevance check.

No confirmed misconception in either case. Implementation and measurable project targets remain outside this assessment.

**Next review:** 2026-12-25. Revisit the distinction between useful evidence and a relevant answer on a fresh case.

## Step 2 — Follow the evidence from search to answer

**Review date:** 2026-12-24 · **Phase:** Independent practice · **Local validation:** Pass

[Reading and Stripe case](01-rag-and-scope.md) · [Search-to-answer diagram](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/03-rag-orchestration.md)

| Skill | Result | Evidence |
| --- | --- | --- |
| Recognize | Pass | The submission distinguishes the search result limit, context formatting, prompt instructions, and answer evaluation. |
| Explain independently | Pass | Explained how a passage can be retrieved but omitted before generation. |
| Apply independently | Pass | Traced missing evidence and justified abstention in case 1. Distinguished groundedness from citation correctness in case 2. |
| Implement | Not demonstrated | Reading and design only. |

**Feedback and assistance:** The mentor reviewed the notes, clarified result limits versus context size, added the destination status exception, and rendered the learner's diagram.

### Independent check 1 — Missing sandbox retry passage

**Result: Pass, no hints.** The learner located the loss between ranked results and formatted sources, proposed comparing both with the final model input, and justified abstention using the evidence available to the model. The specific reason for the omission is still unknown.

#### Reusable Knowledge

**Concept:** Context assembly can drop useful evidence after a successful search.

**Why:** Changing the ranking may leave the same problem in place.

**How:** Compare the returned passages, formatted context, and final input for the same request.

**Example:** A size limit cuts off the one paragraph containing a deadline.

**Key Takeaway:** Find the first stage where the evidence disappears.

**Physical notebook:** Recall the evidence trace from Step 2. Add a missing boundary only if needed.

### Independent check 2 — Sandbox retry citation

**Result: Pass, no hints.** The learner explained that Source A supported the sandbox retry claim, so groundedness passed. The cited Source B described live mode, so citation correctness failed. The learner identified Source A as the correct citation.

#### Reusable Knowledge

**Concept:** A citation must point to evidence that matches the conditions of the claim.

**Why:** Two passages about the same subject may apply to different users or environments.

**How:** Compare the claim with the cited passage and check the version, environment, and limits.

**Example:** A price for a yearly plan cannot justify a monthly price.

**Key Takeaway:** Match the condition as well as the topic.

**Physical notebook:** Add “Check the conditions” beside your citation rule.

**Next review:** 2026-12-25. Revisit the distinction between retrieved evidence, model input, and the cited source using a fresh case.

## Step 3D — Citation correctness

**Review date:** 2026-12-26 · **Phase:** Independent practice · **Local validation:** Pass

After the [mentor-assisted exercise](02-evaluation-and-retrieval.md), the learner scored a fresh case without hints. One claim had one supporting citation. The second had one supporting citation and one unrelated citation.

**Independent application: Pass.** The learner counted both citations for the second claim separately and calculated 2 ÷ 3 × 100 ≈ 66.67%. The calculation demonstrates the counting rule. No calculation error was observed. Implementation remains unassessed.

**Next review:** 2026-12-27. Ask how to handle an uncited claim when scoring citation correctness and coverage.

### Reusable Knowledge

**Concept:** A claim with multiple citations creates multiple checks.

**Why:** Counting one vote per claim can hide an unrelated source.

**How:** List each claim–citation pair. Score it separately, even if the same source appears twice.

**Example:** In the independent check, one claim had one link and another had two. I checked three pairs.

**Key Takeaway:** Define the counting unit before calculating the percentage.

**Physical notebook:** Use the Step 3D formula already in your notebook. Add “one claim can have several pairs” if missing.

## Step 4 — Propose a citation target

**Review date:** 2026-12-26 · **Phase:** Design review · **Local validation:** In progress

**Calculation: Pass.** The learner independently proposed a limit of one incorrect pair out of 20 and calculated 19 ÷ 20 × 100 = 95%. They explained the risk of wasted time, incorrect decisions, and implementation errors. The mentor organized the [submitted draft](02-evaluation-and-retrieval.md) and recorded the proposal in the [scope](../../../projects/stripe-webhook-assistant/project-spec.md).

**Risk classification: Pass (2026-12-26).** Without hints, the learner identified critical security, signature verification, and payment claims and explained why one bad citation could outweigh a passing average. See the [risk rule and notebook prompt](02-evaluation-and-retrieval.md).

**Risk justification: Pass (2026-12-26).** The learner independently identified a noncritical menu location as a low-impact case. They explained that confusion would be limited and would not affect security, payments, or implementation. This supports the proposed tolerance for an initial test. No system performance has been measured.

**Next review:** 2026-12-27. Revisit how a failed pair affects the overall decision under different risk levels.

### Reusable Knowledge

**Concept:** A threshold is a decision about risk.

**Why:** Two errors can have very different consequences even when they count equally in a score.

**How:** Describe the impact of one failure, choose the limit, and identify cases that need separate review.

**Example:** A search tool might tolerate an outdated screenshot while treating an incorrect emergency procedure as a serious failure.

**Key Takeaway:** Explain the cost of the errors you accept.

**Physical notebook:** Add a reason for the allowed error count to your Step 4 formula.

## Step 4 — Fact-level Recall@K

**Review date:** 2026-12-27 · **Phase:** Evaluation design · **Local validation:** Pass for the proposed cutoff and simulated calculations.

| Skill | Result | Evidence |
| --- | --- | --- |
| Recognize | Pass | Defined K as the number of ranked passages inspected and separated retrieval from generation. |
| Explain | Pass | Explained the repeated fact at rank 3 and the cost of sending more passages to the model. |
| Apply | Pass | Listed four distinct retry facts, scored the simulated missing fact correctly, and calculated all five scores in the [ranking example](02-evaluation-and-retrieval.md). Proposed a comparison at 3, 5, and 10. |
| Implement | Not demonstrated | No live retrieval run or timing data was submitted. |

**Assistance:** The mentor introduced the cutoff and an unrelated example. The learner supplied the ranked facts, calculations, and starting value. The mentor added the repeatable procedure and the distinction between ranking depth and model input.

**Independent check: Pass (2026-12-27).** Without hints, the learner scored the ranking [A and B], [B], [C], [D] at K = 3. They counted both facts at rank 1, ignored the duplicate B, and added C. Their result was three of four required facts (75%). No counting error was observed.

**Next review:** 2026-12-28. Revisit the difference between search coverage and the evidence sent to generation. The minimum acceptable retrieval score is still open.

### Reusable Knowledge

**Concept:** The number of passages reviewed and the number of facts supported can differ.

**Why:** One passage may contain multiple facts. Another may add nothing.

**How:** Mark the first supporting rank for each required fact. Count a fact if its first rank is less than or equal to K.

**Example:** A single product label can give both the size and the weight.

**Key Takeaway:** Count distinct facts, even when several come from one passage.

**Physical notebook:** Beside the Step 4 sketch, add “One passage can support several facts.”

## Step 4 — Mean fact-level Recall@K

**Review date:** 2026-12-27 · **Phase:** Evaluation design · **Local validation:** Pass for independent scoring and risk reasoning

[Submitted reasoning and simulation](02-evaluation-and-retrieval.md#mean-fact-level-recallk) · [Initial retrieval criterion](../../../projects/stripe-webhook-assistant/project-spec.md#initial-success-criteria)

| Skill | Result | Evidence |
| --- | --- | --- |
| Recognize | Pass | Defined K, the answerable question set, and distinct facts per question. |
| Explain | Pass | Explained equal question weights and why a high average can hide missing signature verification evidence. |
| Apply to the submitted case | Pass | Scored five simulated questions and obtained 91%. Correctly limited the decision to the average requirement and identified both rows with missing facts. |
| Apply to a fresh case | Pass | Independently calculated the mean for questions with different fact counts and rejected approval because a required entry permit was missing. |
| Implement | Not demonstrated | No live system results were submitted. |

**Assistance and open decisions:** The mentor introduced equal weighting and asked for a target and its rationale. The learner proposed 90% and supplied the five rows. The mentor clarified the one-question-per-row assumption and compared the two scoring methods after submission. The 90% target remains provisional until live testing.

### Independent check — Required entry permit

**Result: Pass (2026-12-27), no hints.** In the [travel case](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/04-evaluation-fundamentals.md#practice-the-mean), the learner calculated (100% + 100% + 75%) ÷ 3 ≈ 91.67%. They gave each question equal weight, correctly judged the 90% average requirement met, and withheld approval because a missing permit could prevent entry. No scoring gap was observed.

**Next review:** 2026-12-28. Revisit the difference between a critical failure and an untested critical check.

### Reusable Knowledge

**Concept:** The unit I average determines who gets more weight.

**Why:** A long checklist can dominate the result if I pool all items.

**How:** Choose the unit before scoring. Compare the two calculations when items per case vary.

**Example:** For an average per customer, first calculate one score for each customer, even if one customer made many more requests.

**Key Takeaway:** Decide what gets one vote.

**Physical notebook:** Add “What gets one vote?” next to the mean formula in the journal exercise.

## Step 4 — Abstention

**Review date:** 2026-12-27 · **Phase:** Scenario review · **Local validation:** Pass for the sandbox case. Target design remains open.

**Evidence:** The [learner's response](03-abstention-and-latency.md#my-answer--sandbox-retries) separated a live-mode passage from the requested sandbox policy. They recognized that neither sandbox question was answerable and explained why transferring a rule across environments would be unsupported. They identified both under-abstention and over-abstention.

**Assistance:** The mentor introduced abstention and supplied the question and evidence. The learner explained the decision without a case-specific hint. Implementation and live behavior remain unassessed.

**Next review:** 2026-12-28 or the next response. Review the learner's proposed limit for unsupported answers and its rationale. Test partial evidence and unnecessary refusals separately before closing this target.

### Reusable Knowledge

**Concept:** Evidence has conditions.

**Why:** A related rule can apply to the wrong environment.

**How:** Match the subject and conditions of each requested fact to the passage before answering.

**Example:** A weekday timetable cannot confirm a Sunday departure.

**Key Takeaway:** Check the conditions before using a fact.

**Physical notebook:** Use the condition check in the [journal](03-abstention-and-latency.md#my-answer--sandbox-retries) once.

## Step 4 — Correct abstention rate

**Review date:** 2026-12-27 · **Phase:** Design review · **Local validation:** Pass for the insufficient-evidence target

**Explanation and calculation: Pass.** The learner [defined the metric](03-abstention-and-latency.md#my-proposed-limit), identified the insufficient-evidence group, calculated 19 ÷ 20 × 100 = 95%, and proposed a separate rejection rule for unsupported critical claims.

**Risk rationale: Needs improvement.** The learner explained why critical errors matter. The remaining question is why one noncritical failure is acceptable in this sample. No implementation or live results were demonstrated.

**Assistance:** The mentor provided the sample size and formula. The learner chose the tolerance and critical topics. The mentor clarified how to count responses that fail without making unsupported claims.

**Follow-up: Pass (2026-12-27).** The learner independently [justified one low-impact failure](03-abstention-and-latency.md#why-i-would-tolerate-one-noncritical-abstention-failure). An unclear refusal about a noncritical Dashboard detail may confuse a user without introducing false implementation advice. The calculation and risk rationale now pass locally. No live results have been assessed.

**Next review:** 2026-12-28. Check whether the learner can select the denominator for unnecessary refusals. Partial evidence remains open.

### Reusable Knowledge

**Concept:** A rate depends on both the eligible cases and the rule for a pass.

**Why:** Avoiding a guess is only part of the expected behavior.

**How:** Define the eligible questions and the full expected response before scoring.

**Example:** A delivery assistant replies with a blank message when a tracking estimate is unavailable. The user still needs to know what is missing.

**Key Takeaway:** Check that the response fulfills every part of the rule.

**Physical notebook:** Beside the abstention formula, add the two conditions a response must meet.

## Step 4 — Unnecessary refusal rate

**Review date:** 2026-12-27 · **Local validation:** Pass for the calculation and explanation.

**Evidence:** The learner [calculated 2/20 = 10% and 10/10 = 100%](03-abstention-and-latency.md#my-answer--two-test-groups), justified excluding the ten insufficient-evidence cases from the refusal denominator, and explained the risk of excessive refusal.

**Assistance:** The mentor supplied the formula and test counts. The learner explained the two populations and calculated both rates. At the time of the calculation exercise, independent target selection and live measurement were unassessed.

**Follow-up: Pass (2026-12-27).** The learner [proposed one refusal in 20](03-abstention-and-latency.md#my-initial-refusal-limit), calculated 5%, included equality in the pass rule, and explained the impact on developer troubleshooting time. The mentor provided the sample size and the earlier scoring formula. The learner chose and justified the limit. Live performance remains unmeasured.

**Next review:** 2026-12-28. Check the difference between a justified partial answer and a refusal to provide supported information.

### Reusable Knowledge

**Concept:** Each conditional rate uses its own eligible cases.

**Why:** Adding unrelated cases can make a failure rate look smaller.

**How:** Decide which questions could experience the failure before counting errors.

**Example:** To measure failures on file uploads, count upload attempts and exclude download requests.

**Key Takeaway:** Match the denominator to the failure.

**Physical notebook:** Keep the two groups side by side in the [journal comparison](03-abstention-and-latency.md#my-answer--two-test-groups). Add only the new observation about answer quality.

### Reusable Knowledge

**Concept:** A maximum error rate includes the boundary when the rule uses ≤.

**Why:** Reviewers must agree on what happens at the exact limit.

**How:** Check the allowed count and the next higher count before running the test.

**Example:** If a backup job allows two failed transfers, two meets the limit and three exceeds it.

**Key Takeaway:** Test both sides of a threshold.

**Physical notebook:** Use the boundary reminder from [the journal](03-abstention-and-latency.md#my-initial-refusal-limit).

## Step 4 — Partial evidence

**Review date:** 2026-12-27 · **Local validation:** Pass for scenario reasoning.

**Explain and apply: Pass.** The [learner's response](03-abstention-and-latency.md#my-answer--two-retry-questions) gave the supported live-mode duration and backoff method, explicitly identified the missing sandbox count, and avoided extrapolating across environments. The learner also distinguished full refusal, unsupported completion, and silent omission.

**Assistance:** The mentor provided the decision rule, hotel example, and single-passage case. The learner wrote the answer and identified the three failure modes. The mentor translated the checks into a scoring procedure. At the time of this scenario, threshold selection and implementation were unassessed.

**Next review:** 2026-12-28 or the next response. Review the proposed minimum pass count, percentage, and rationale for partial evidence before advancing to latency.

### Reusable Knowledge

**Concept:** A response can contain only true statements and still leave the user unaware of a gap.

**Why:** A user may assume the assistant covered every part of a question.

**How:** List each requested fact and check whether the response provides it or clearly explains the missing evidence.

**Example:** A guide gives an installation command but leaves the supported operating systems unspecified.

**Key Takeaway:** Check for silent omissions alongside unsupported claims.

**Physical notebook:** Add “silent omission” to the partial row of the existing evidence table.

## Step 4 — Correct partial answer rate

**Review date:** 2026-12-27 · **Local validation:** Pass for target design and reasoning.

**Explain and apply: Pass.** The learner [proposed 19 of 20 (95%)](03-abstention-and-latency.md#my-partial-answer-target), counted each response once despite multiple possible errors, and explained how a misleading answer could delay troubleshooting or cause implementation errors. They independently included a blocking rule for unsupported critical security or payment claims.

**Assistance:** The mentor provided the formula, sample size, and scoring conditions. The learner supplied the threshold, calculation, and risk rationale. Implementation and live system performance remain unassessed.

**Next review:** 2026-12-28. Revisit a borderline case with two mistakes in one response and check the difference between the failure count and approval.

### Reusable Knowledge

**Concept:** The unit under review can differ from the unit used for scoring.

**Why:** Multiple errors in one response can distort a response-level failure rate if each counts as a separate response.

**How:** Keep all error labels for diagnosis and assign a single outcome to each response.

**Example:** A form has two invalid fields. It counts as one failed submission in a submission-level test.

**Key Takeaway:** Count failures at the level defined by the metric.

**Physical notebook:** Use the counting reminder beside the [partial-evidence entry](03-abstention-and-latency.md#my-partial-answer-target).

## Step 4 — Response latency

**Review date:** 2026-12-27 · **Local validation:** Pass for the measurement boundaries and rationale.

**Recognize and explain: Pass.** The learner distinguished token receipt, first visible text, and the complete answer. They [selected submission and complete answer availability with citations](03-abstention-and-latency.md#my-timing-decision) and explained why retrieval, context preparation, generation, and delivery all matter to developers.

**Implementation and live testing: Not demonstrated.** The 0 s, 1 s, and 5 s values illustrate one hypothetical request. The learner supplied the notes, events, and diagram descriptions. The mentor reconstructed the Mermaid charts and clarified how streaming can cause overlapping intervals.

**Next review:** 2026-12-28 or the next response. Check the learner's choice of percentile, time budget, sample size, workload, and failure handling before reviewing the full specification.

### Reusable Knowledge

**Concept:** A timing measurement depends on the observer and the chosen events.

**Why:** A backend can finish work before the user can act.

**How:** Measure both boundaries from one observer and use stage timings to investigate long waits.

**Example:** A file export is ready on the server before the download link appears on screen.

**Key Takeaway:** Define what “ready” means for the user.

**Physical notebook:** Use the [existing timeline](03-abstention-and-latency.md#types-of-latency). Add just one label for the final user-visible event.


[Chapter guide](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/README.md) · [Specification](../../../projects/stripe-webhook-assistant/project-spec.md)
