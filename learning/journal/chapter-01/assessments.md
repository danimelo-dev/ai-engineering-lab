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
- [Timing recall](#timing-recall)
- [Step 4 · p95 latency](#p95-latency)
- [Stage 3 · Reading a latency target](#latency-target-reading)
- [Stage 3 · Understanding the timer](#understanding-the-timer)
- [Stage 3 · Comparing latency targets](#comparing-latency-targets)
- [Stage 3 · Drafting a latency target](#drafting-a-latency-target)
- [Stage 3 · Choose a test sample](#choosing-a-test-sample)
- [Stage 3 · Choose the question mix](#choosing-the-question-mix)
- [Stage 3 · Test conditions](#reviewing-test-conditions)
- [Stage 3 · Score one run · Local pass](#latency-run-review)
- [Stage 3 · Final specification review · Pending](#final-specification-review)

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

## Timing recall

**2026-12-28 · Step 4 · Local review**

**Explain and apply: Pass.** In the [six-second simulation](03-abstention-and-latency.md#simulated-timeline), the learner correctly chose submission and visible completion with citations, calculated 6 − 0 = 6 s and explained the 5 s still hidden at first display. The answer distinguishes progress from completion.

**Assistance:** The mentor supplied the timeline and had previously explained the rule. The learner gave both answers without a calculation hint. The mentor prepared the Mermaid diagram after the response.

**Implementation and live testing: Not demonstrated.** This was a paper exercise. [Next review](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#reading-p95) on the next response will check the rank, units, coverage and interpretation of a slow request.

### Reusable Knowledge

**Concept:** Each completed request has one duration for a given pair of events.

**Why:** Treating intermediate milestones as separate requests changes the distribution.

**How:** Label the timestamps for one request and keep only the chosen interval for that metric.

**Example:** A progress bar shows several updates during one upload. Record one upload duration.

**Key Takeaway:** Count the requests before calculating a percentile.

**Physical notebook:** Use the [existing timeline](03-abstention-and-latency.md#simulated-timeline) and label the whole interval once.

## p95 latency

**2026-12-28 · Chapter 1 · Step 4 · Stage 2 · Local review**

**Recognition and explanation: Pass.** The learner distinguished a position from a time and explained why the mean can hide a long wait. The [third answer](03-abstention-and-latency.md#my-p95-answers) explains why the percentile rule can pass even when an individual request exceeds the limit.

**Application by hand: Pass.** The learner selected rank 19 from 20, read 4.5 s, counted 19/20 at or below that value and identified the 9 s maximum. The [submitted comparison](03-abstention-and-latency.md#mean-p95-and-maximum) also gives the correct mean of 52.4 s ÷ 20 = 2.62 s. The simulated group passes the practice rule. One request misses the individual limit.

**Assistance and limits:** The mentor taught percentiles with another example and provided the ranked data, questions and practice limit. The learner supplied all three answers, comparisons and diagrams. The mentor checked the values after submission. The observations describe requests. Claims about distinct developers require a mapping between users and requests.

**Implementation and live measurement: Not demonstrated.** The simulated exercise validates interpretation only. The project target, workload, sample size, test conditions and failure policy remain open. Official validation belongs to Career Forge.

**Next review:** On the next response, ask the learner to [justify a target](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#choosing-a-latency-target) for one developer task and explain what could happen to the slowest requests. Review again on 2026-12-29 with a different sample and a fractional rank.

### Reusable Knowledge

**Concept:** A percentile rule and a limit on every request answer different questions.

**Why:** A passing group can still contain an unacceptable delay.

**How:** Compare the chosen percentile with its limit. Check the maximum separately when the slowest case matters.

**Example:** A team can deliver 99% of alerts on time while one urgent alert arrives late.

**Key Takeaway:** State exactly which requests a timing promise covers.

**Physical notebook:** Use the [simulation](03-abstention-and-latency.md#stripe-latency-simulation) to label the p95 and maximum on the same line.

## Latency target reading

**2026-12-28 · Chapter 1 · Step 4 · Stage 3 · Activity 1 · Local review**

**Recognition and explanation: Pass.** In the [reading response](03-abstention-and-latency.md#my-reading-response), the learner identified the one-minute window and all backend servers. They explained how shared defaults let another engineer interpret the shorter rule consistently.

**Assistance:** The mentor assigned the two [Google SRE examples](https://sre.google/sre-book/service-level-objectives/#defining-objectives-q8sGIbuV) and asked which was easier to test independently. The learner supplied the comparison. The mentor later clarified the difference between counting requests under a limit and reading a percentile from a sorted sample.

**Application and implementation: Not demonstrated in this reading.** The project target remains open. On the next response, review the [two observers](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#check-a-timing-rule). Check both individual decisions, the limits of one observation and a clear stop rule before asking for a numerical proposal.

### Reusable Knowledge

**Concept:** A shared default can supply part of a measurement rule.

**Why:** Missing context makes the same sentence mean different things to different teams.

**How:** Ask a second reader which requests, clock and window they would use.

**Example:** A team measuring file delivery defines when a file becomes available to the recipient.

**Key Takeaway:** A reader who has the defaults should reach the same decision as a reader of the full rule.

**Physical notebook:** Reuse the [reading note](03-abstention-and-latency.md#my-reading-response). Add one assumption a second reader would need.

## Understanding the timer

**2026-12-28 · Chapter 1 · Step 4 · Stage 3 · Activity 2 · Local review**

**Recognition and explanation: Pass.** The [learner’s answers](03-abstention-and-latency.md#my-search-answers) distinguish one elapsed time from a measurement window. The learner explained why the sample gives too little information to judge the whole group.

**Application: Pass.** The learner correctly compared 1.8 s with the strict 2 s limit. Their [diagram](03-abstention-and-latency.md#simulated-search-timeline) explicitly shows the 2.3 s miss. They chose submission through visible results and justified that choice from the user's experience.

**Assistance:** The mentor provided the scenario, limits, events and questions. The learner supplied the reasoning and Mermaid source. The mentor corrected the code fence after submission and added the distinction between a sample and a complete one-request window.

**Implementation and live measurement: Not demonstrated.** This review covers simulated reasoning. The [project target](../../../projects/stripe-webhook-assistant/project-spec.md#success-criteria-to-define) remains undecided.

**Next review:** At the next answer, check the [comparison exercise](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#compare-two-latency-targets) for the observed share, allowed misses and both decisions. Revisit the timer on 2026-12-29 using a different user task.

### Reusable Knowledge

**Concept:** An individual result contributes one observation to a group decision.

**Why:** A slow request can occur in a group that passes.

**How:** Apply one timer consistently and count the qualifying outcomes in the window.

**Example:** One late train tells us about that trip. The daily punctuality rate needs the day's eligible trips.

**Key Takeaway:** Name the group before interpreting its success rate.

**Physical notebook:** Use the [existing search sketch](03-abstention-and-latency.md#simulated-search-timeline) and add one label for the group decision that remains unknown.

## Comparing latency targets

**2026-12-28 · Chapter 1 · Step 4 · Stage 3 · Activity 3 · Local review**

**Recognition and explanation: Pass.** The learner [explained the difference](03-abstention-and-latency.md#my-exercise-answers) between an observed share and a required share. They held the sample and time limit fixed and identified the stricter percentage as the reason for the different decisions.

**Application by hand: Pass.** The learner calculated 98% and correctly compared two slow previews with allowances of five and one. The [decision diagram](03-abstention-and-latency.md#preview-decision-flow) gives the correct comparisons, pass and fail. Both submitted [formulas](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#reusable-knowledge-for-comparing-targets) are correct for a nonempty eligible set and an inclusive minimum share.

**Assistance:** The mentor set the scenario and rules and taught share calculation. The learner supplied the formulas, answers, explanation and flowchart. After submission the mentor checked the arithmetic, changed the code fence and added the fractional example. Independent rounding on a new sample remains to be checked.

**Implementation and live measurement: Not demonstrated.** The exercise used simulated previews. The [assistant’s target](../../../projects/stripe-webhook-assistant/project-spec.md#success-criteria-to-define) remains open.

**Next review:** Evaluate the [first proposal](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#draft-a-target) on the next response. Check the developer task, timing boundary, share, limit and justification. On 2026-12-29, revisit a fractional allowance and a duration exactly on the boundary.

### Reusable Knowledge

**Concept:** A group target has a minimum count of timely requests and a maximum count of misses.

**Why:** A rounded display can conceal a small shortfall.

**How:** Verify the pass decision using the exact counts in the [lesson](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#reusable-knowledge-for-comparing-targets).

**Example:** A shipping team can compare late parcels against two service tiers using the same delivery log.

**Key Takeaway:** Change one rule at a time to explain a different decision.

**Physical notebook:** Reuse [the two rows](03-abstention-and-latency.md#my-exercise-answers) and circle the column that changed the decision.

## Drafting a latency target

**2026-12-28 · Chapter 1 · Step 4 · Stage 3 · Activity 4 · Local review**

**Recognition and explanation: Pass.** The [learner's reasoning](03-abstention-and-latency.md#my-justification) links the cost of a longer wait to the time budget and occasional delays on complex questions to the required share. The learner recognized that user feedback and real measurements could change both choices.

**Application to a design task: Pass.** The [draft](03-abstention-and-latency.md#failed-delivery-latency-proposal) names one developer task and gives an inclusive minimum share with a strict upper time limit. The learner chose submission through answer and citation availability. The mentor clarified that the client must display the complete result. Approval covers the reasoning exercise only.

**Assistance:** The mentor supplied a sentence frame, the [timer](../../../projects/stripe-webhook-assistant/project-spec.md#response-latency) and earlier practice cases. The learner chose the category, numbers and rationale. After receiving the draft, the mentor drew the diagram and clarified the strict boundary and the lack of a separate maximum for the slowest requests.

**Implementation and validation: Not demonstrated.** No live data or user feedback supports the proposed numbers yet. The [project decisions](../../../projects/stripe-webhook-assistant/project-spec.md#success-criteria-to-define) remain open, including scope across categories, sample size, window, workload, test conditions, error handling and acceptance rules.

**Next review:** Check the learner's [sample size](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#choose-a-test-sample), reasoning, allowance and first failing count on the next response. On 2026-12-29, revisit the strict boundary and ask what evidence could change the proposal.

### Reusable Knowledge

**Concept:** A target is a hypothesis about an acceptable wait.

**Why:** A plausible time budget still needs evidence from the task.

**How:** Describe the user's next action and name what would make the team reconsider its assumptions.

**Example:** A driver may leave a pickup point before the app finishes displaying the collection code.

**Key Takeaway:** Separate the quality of a proposal from evidence that the service meets it.

**Physical notebook:** Use the [existing proposal](03-abstention-and-latency.md#failed-delivery-latency-proposal) and add only the action a delay would interrupt.

## Choosing a test sample

**2026-12-28 · Chapter 1 · Step 4 · Stage 3 · Activity 5 · Local technical review**

**Recognition and explanation: Pass.** The learner [justified the proposed count](03-abstention-and-latency.md#why-i-chose-100-requests) in terms of resolution, cost and the opportunity to observe occasional delays. They distinguished repetitions from distinct questions and recognized that the selected workload affects what readers can conclude. The learner correctly limited the [200-point reference](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#sample-size-references) to a CloudWatch alarm setting.

**Application by hand: Pass.** For 100 completed requests, one changed outcome moves the timely share by one percentage point. The [learner's calculation](03-abstention-and-latency.md#my-calculations) correctly gives 95 timely requests and five allowed misses. Changing a sixth request to a miss gives 94%, which fails the proposed share rule. All four rows in the [boundary table](03-abstention-and-latency.md#acceptance-boundary) agree with the [decision flow](03-abstention-and-latency.md#sample-evaluation-flow). The submission correctly counts 5,000 ms as a miss.

**Validation and assistance:** The learner chose the initial count, drafted the tables and charts, supplied the references and applied the formulas after instruction on rounding. The mentor assigned the category and completion assumption, checked all six comparison rows and four decisions using exact counts, and checked the floor and ceiling identities on 5,000 sample and share combinations. The mentor clarified units, notation and the difference between a time-limit miss and a failed request.

**Implementation and production reliability: Not demonstrated.** No requests were sent to the assistant. The [initial run size](../../../projects/stripe-webhook-assistant/project-spec.md#proposed-latency-sample) is a proposal. The final time and share, sample composition, measurement conditions, error policy, handling of incomplete responses, timeouts and full acceptance criteria are pending.

**Next review:** Check the learner’s [workload mix](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#define-the-workload) on the next response. Verify distinct questions, runs per question, total count, rationale and limitations. On 2026-12-29, ask for a fresh fractional allowance and strict time boundary. Revisit on 2026-12-31 with a repeated-question scenario.

### Reusable Knowledge

**Concept:** A result can be precise about a narrow sample and tell us little about broader usage.

**Why:** Repetitions can increase the count while leaving important tasks untested.

**How:** Report sample count, task mix and repetitions alongside each measured share.

**Example:** Reprinting the same shipping label tests one template. Other label formats can take longer.

**Key Takeaway:** Size and coverage answer different questions.

**Physical notebook:** Use [the earlier table](03-abstention-and-latency.md#my-exercise-answer) and add only the difference between a request and a distinct question.

## Choosing the question mix

**2026-12-28 · Chapter 1 · Step 4 · Stage 3 · Activity 6A · Local review**

**Recognition and explanation: Pass.** The learner [explained their choice of tasks and repetitions](03-abstention-and-latency.md#my-justification-and-limitation). They identified a scope limitation in the submitted fragment. The attachment ends mid-sentence. The complete material already states that the workload covers only failed-delivery troubleshooting and that the documentation must be checked against the future index.

**Application to test design: Pass.** The [distribution](03-abstention-and-latency.md#proposed-workload-distribution) allocates 40, 30 and 30 assistant requests. [FD-01 through FD-20](03-abstention-and-latency.md#candidate-evaluation-questions) cover diagnosis, retry behavior and outage recovery. FD-20 requires reasoning about several pieces of evidence. The learner explained why repeating prompts can reveal variation and distinguished these runs from webhook retries.

**Evidence and assistance:** The mentor supplied the category constraint, sample exercise and prior formula guidance. The learner supplied the question bank, counts, scenarios, references and three diagrams. The mentor checked 20 unique IDs and question texts, scenario totals, five runs per question, eight links across three listed pages and agreement with the table and diagrams. The mentor clarified that separate submissions can share state. The weights express a synthetic mix.

**Implementation and live measurement: Not demonstrated.** The [proposed workload](../../../projects/stripe-webhook-assistant/project-spec.md#proposed-latency-sample) awaits a corpus snapshot, passage checks, controlled conditions and failure rules. The design review gives no measured performance or production traffic estimate.

**Next review:** At the next answer, evaluate [Activity 6B](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#set-the-test-conditions) for repeatability, the timer and window rule, environment, concurrency, cache, order and one residual bias. On 2026-12-29, ask how five repetitions could affect each other. On 2026-12-31, revisit a different prompt mix with the same total.

### Reusable Knowledge

**Concept:** Coverage and frequency describe different properties of a workload.

**Why:** An overall result can hide slow cases in one group.

**How:** Check question IDs, runs and scenario totals. Report results for each group as well as the whole test.

**Example:** A document search benchmark can include both exact titles and questions that need multiple sources.

**Key Takeaway:** A test can cover relevant tasks while their real-world frequency remains unknown.

**Physical notebook:** Reuse the [learner’s table](03-abstention-and-latency.md#proposed-workload-distribution) and mark which scenario needs multiple sources.

## Reviewing test conditions

**2026-12-28 · Chapter 1 · Step 4 · Stage 3 · Activity 6B · Local review completed after the continuation**

**Recognition and explanation: Pass.** The learner’s [five decisions](03-abstention-and-latency.md#my-five-test-conditions) include a window that retains slow cases, a versioned environment, concurrency one, cache controls and seeded rounds. They distinguish local execution from remote inference and recognize the limited scope of a single-user baseline.

**Application to test planning: Pass for the schedule and timer.** The [submission](03-abstention-and-latency.md#measurement-boundaries) separates 20 preliminary requests from five measured rounds of 20. It defines a strict 5,000 ms boundary for the exercise and uses a client-side monotonic timer through visible completion. In the original diagram, take the timestamp at submission. Waiting until after dispatch loses part of the user wait. See the [review](03-abstention-and-latency.md#mentor-review-of-the-test-conditions).

**Assistance:** The mentor provided the previous mix, timer and exercise questions. The learner proposed five conditions, provided four diagrams and supplied the [bias analysis](03-abstention-and-latency.md#my-bias-analysis) in the second attachment. The first file stopped mid-table. The mentor annotated the timing events, explained the limits of replaying a seed and checked both new diagrams against the draft.

**Design application and bias analysis: Pass.** The learner explains how omitting initialization can make a first visit look faster and how a local, sequential run can understate the waits of remote or concurrent users. They limit the claim to a warmed single-user baseline. They separate initialized infrastructure from result reuse, describe five shuffled rounds and save the order for comparisons. Their explanation satisfies the remaining design criterion.

**Implementation and benchmark results: Not demonstrated.** No assistant test ran. Cache state, replay artifacts, model availability and the client timer still need implementation evidence. The [numerical objective and error policy](../../../projects/stripe-webhook-assistant/project-spec.md#success-criteria-to-define) remain open.

**Follow-up:** [Activity 7](#latency-run-review) applies the timer to the six cases. Revisit the cache comparison on 2026-12-29 as planned.

### Reusable Knowledge

**Concept:** A reproducible schedule specifies the inputs and their order.

**Why:** It helps a reviewer tell which waits belong to the same phase and task.

**How:** Compare the saved IDs, round numbers, measurement events and configuration across runs.

**Example:** An image resize service can reuse open files even when it recomputes thumbnails.

**Key Takeaway:** Record both the planned conditions and the observed state.

**Physical notebook:** Reuse the [existing five rows](03-abstention-and-latency.md#my-five-test-conditions). Add only one condition that could change how you interpret a measured time.

## Latency run review

**2026-12-28 · Chapter 1 · Step 4 · Stage 3 · Activity 7 · Local review · Pass for simulated reasoning**

**Recognition and explanation: Pass.** The learner defined the eligible event and both counts, distinguished a strict objective from an operational deadline, and kept citation presence separate from citation support. Their [written explanation](03-abstention-and-latency.md#my-completion-rule-and-final-explanation) connects the result to the developer's wait.

**Application by hand: Pass.** I checked all six groups in the [submitted table](03-abstention-and-latency.md#my-completed-evaluation-table). All 100 measured questions remain eligible. The two results at the exact limit, two fast errors, one timeout and one incomplete response together contribute six misses. The single recovered request retains its submission ID and original clock. The first failed attempt and the retry bring the measured attempt count to 101. The clock stops at 4.8 s for the complete recovered answer. The 20 preliminary questions are outside the measured window.

**Calculation and decision: Pass.** The learner correctly counts 93 direct successes and one recovered success. The unrounded 94/100 misses the proposed objective by one percentage point. The [five-miss allowance](03-abstention-and-latency.md#my-error-budget) is exceeded by one. Consumption is 120%. The exercise verdict is **FAIL**. The learner explicitly separated the 8 s exercise deadline and the alternatives in the time illustration from the [project decisions](../../../projects/stripe-webhook-assistant/project-spec.md#success-criteria-to-define).

**Assistance and limitations:** The mentor supplied the hypothetical cases, existing draft and counting prompts. The learner supplied the first complete table, reasoning, vocabulary, calculations, diagrams and budget interpretation. The mentor independently checked the arithmetic and boundary cases, adapted the generic flow for Lesson 5, reconciled the extra internal attempt and adjusted timeline labels and layout. The exercise did not assign a production window or client timeout.

**Implementation and live performance: Not demonstrated.** The application has no measured result here. This paper exercise supports a local pass for Activity 7 only. The [draft scoring rule](../../../projects/stripe-webhook-assistant/project-spec.md#proposed-run-scoring) remains provisional pending final validation.

**Next review:** Check the [final explanation](#final-specification-review) on receipt. On 2026-12-29, revisit one extra on-time answer. On 2026-12-31, ask for a fresh retry example with a different timeout.

### Reusable Knowledge

**Concept:** A user-facing metric counts user operations under one clock per operation.

**Why:** An internal failure can be invisible to the user while still adding delay.

**How:** Check the event ID, eligibility, visible outcome and original elapsed time. Keep attempt details for diagnostics.

**Example:** A search can reconnect to a replica and still deliver one result to one reader.

**Key Takeaway:** Use the right unit for the decision and compare exact counts.

**Physical notebook:** Beside the [simulation](03-abstention-and-latency.md#my-completed-evaluation-table), add only “one user submission → one outcome” and the reason for retaining the original clock.

## Final specification review

**2026-12-28 · Chapter 1 · Step 4 · Stage 3 · Activity 8 · In progress**

**Mentor pre-check:** I found 30 distinct documentation page URLs, five example categories and all four target areas in the [specification checklist](../../../projects/stripe-webhook-assistant/project-spec.md#practice-task-1-review). The [draft timing rule](../../../projects/stripe-webhook-assistant/project-spec.md#proposed-run-scoring) covers failed-delivery questions and requires a complete cited answer in the practice cases. The learner still needs to justify that scope, reconcile required abstentions and define how to handle missing outcomes. Indexing and service behavior need separate implementation evidence.

**Learner explanation: Pending.** Use [one final review](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#final-specification-review). Compare the learner’s rationale with each checklist entry. Check population coverage, risk overrides, incomplete run handling and what can be claimed from the design. Keep unresolved choices visible and record mentor support after receiving the [original response](03-abstention-and-latency.md#final-specification-review-preparation). No official submission or completion has been recorded.

**Reusable Knowledge and physical notebook:** Use the [review framework](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#reusable-knowledge-for-specification-review). Ask for one scope decision and a rationale. The numerical target remains a draft.

[Chapter guide](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/README.md) · [Specification](../../../projects/stripe-webhook-assistant/project-spec.md)
