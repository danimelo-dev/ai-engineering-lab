# Chapter 1 journal · Evaluation and retrieval

[Chapter guide](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/README.md) · [Handbook](../../README.md) · [Specification](../../../projects/stripe-webhook-assistant/project-spec.md)

[Fundamentals](01-rag-and-scope.md) · [Abstention and latency](03-abstention-and-latency.md) · [Assessments](assessments.md)

**Topic shortcuts:** [Tests](#2026-12-26--step-3b-design-the-evaluation-process) · [Citations](#2026-12-26--step-3d-measuring-citation-correctness) · [Recall@K](#my-ranked-example--simulated) · [Mean Recall@K](#mean-fact-level-recallk)

**Study record.** Original explanations, support received and later feedback appear together. For a first reading, follow the chapter guide.

- [2026-12-26 — Step 3A: Prepare an evaluation plan](#2026-12-26--step-3a-prepare-an-evaluation-plan)
- [2026-12-26 — Step 3B: Design the evaluation process](#2026-12-26--step-3b-design-the-evaluation-process)
- [2026-12-26 — Step 3C: Metric vs. target](#2026-12-26--step-3c-metric-vs-target)
- [2026-12-26 — Step 3D: Measuring citation correctness](#2026-12-26--step-3d-measuring-citation-correctness)
- [2026-12-26 — Step 4: Define evaluation targets](#2026-12-26--step-4-define-evaluation-targets)
- [2026-12-27 — Step 4: Fact-level Recall@K](#2026-12-27--step-4-fact-level-recallk)
- [2026-12-27 — Step 4: Set the retrieval target](#2026-12-27--step-4-set-the-retrieval-target)

## 2026-12-26 — Step 3A: Prepare an evaluation plan

My notebook questions were about the objective, test cases, metric, and target. I used the [OpenAI evaluation guide](https://developers.openai.com/api/docs/guides/evaluation-best-practices/#design-your-eval-process) to connect them.

### Reusable Knowledge

**Concept:** An evaluation plan connects a user need to a test someone else can repeat.

**Why:** A goal like “give good answers” leaves room for different interpretations.

**How:** State the goal, choose cases, define a measurement, and decide what result you will accept.

**Example:** For a delivery assistant, use tracking questions with known answers and check the promised delivery dates.

**Key Takeaway:** Write the test rule before checking the outputs.

**Physical notebook:** Write goal → cases → metric → target. Leave space for the reason behind the target.

## 2026-12-26 — Step 3B: Design the evaluation process

**Objective:** The model should provide accurate answers using relevant context from the documentation and meet the user's needs.

**Test cases:** I proposed Stack Overflow questions about webhook integrations and GitHub issues with error messages and reproduction steps. These sources, suggested by my mentor, reflect real developer problems. I would check each expected answer against the official documentation.

**Metric:** Context recall measures how much of the information needed to answer a question was successfully retrieved. I chose this measure to check whether search finds the facts needed to generate an accurate answer.

**My counting unit:** A relevant item is a fact from the official documentation that is necessary to answer the user's question. Before running the search, I would review the table of contents and read the relevant sections to create a list of expected facts.

**Reading example:** Context recall ≥ 85%. For 20 required facts, finding 17 gives (17 ÷ 20) × 100 = 85%. The example meets its target. I want to reduce missing information and improve answer accuracy. The assistant's own retrieval target is still open.

### Reusable Knowledge

**Concept:** Fact-level context recall measures the share of required facts found in the retrieved passages.

**Why:** Search might find several useful passages that all repeat the same fact.

**How:** List required facts before searching. Count each supported fact once, then divide by the number of required facts.

**Example:** If three passages all give the price but omit the required renewal date, search found one of two required facts.

**Key Takeaway:** You need to know in advance what the system should retrieve to measure what it actually retrieved.

**Physical notebook:** Write “Distinct required facts found ÷ all required facts” and one reminder to ignore duplicates.

## 2026-12-26 — Step 3C: Metric vs. target

**Status:** Completed with mentor assistance.

### Reusable Knowledge

**Concept:** A metric defines what I measure. A target sets the limit. An observed score tells me what happened.

**Why:** The same result may be acceptable for one use case and fail another.

**How:** Choose the unit and pass rule before the run. Compare the observed score with the agreed limit.

**Example:** In an API test, 18 of 20 expected errors give 90%. A 95% target requires 19 passes.

**Key Takeaway:** Always label a number as a target or a result.

**Physical notebook:** Write metric → target → observation → decision once. Leave the full exercise table here.

### API validation exercise

| Part of the test | Definition |
| --- | --- |
| Objective | Check whether the backend API handles invalid input correctly. |
| Test cases | Send 20 requests with invalid input. Define the expected validation error for each request before the test. |
| Counting rule | Count each request once. A request passes if the API returns the expected validation error for that case. |
| Metric | Percentage of all test requests that return the expected validation error. |
| Initial target | At least 95% of the 20 requests must pass. |
| Observed score | In the exercise, 18 of 20 requests returned the expected error. |

### Calculation and final decision

- **Observed score:** 18 ÷ 20 × 100 = 90%.
- **Minimum number of passes:** 0.95 × 20 = 19 requests.
- **Final decision: Fail.** The API fell one request short of the target. Its observed score was 5 percentage points below the required 95%.

## 2026-12-26 — Step 3D: Measuring citation correctness

**Local scoring rule:** This exercise uses one claim–citation pair as its unit. The sources in the example establish the facts. The scoring rule is part of the exercise.

**Status:** Completed with mentor assistance. The mentor drafted and scored this simulated response using two public Stripe sources.

### Reusable Knowledge

**Concept:** Citation correctness measures how often a cited passage supports the factual claim it is attached to.

**Why:** Developers need to verify an answer before acting on it. A link to the wrong section can waste time during troubleshooting, even when the answer is accurate.

**How:** Check whether each cited passage supports the claim it accompanies.

1. Identify each factual claim and its citations. Count each claim–citation pair once. If a claim has two citations, check each one separately.
2. Open the cited passage and read it in context.
3. Mark the pair as correct only if that passage supports the claim, including important conditions such as live mode or sandbox.
4. Divide the number of correct pairs by the total number of pairs checked and multiply by 100.

Formula: Citation correctness (%) = correct claim–citation pairs ÷ total pairs checked × 100.

**Example:** A model cites a setup guide for a refund deadline. The deadline may be accurate, but the link fails the check if the guide never mentions it.

**Key Takeaway:** A correct answer can cite the wrong source. I check factual accuracy and citation correctness separately.

**Physical notebook:** Write the formula and one contrast: “Does the context support my claim? Does this particular citation support it?”

### Stripe Webhook Assistant — Local testing and failed deliveries

**Developer question:** Which Stripe CLI flag forwards webhook events to my local endpoint? When I go live, how long will Stripe keep trying if my endpoint fails?

**Sample answer under review:**

> Use the `--forward-to` flag to specify your local endpoint. [1]
> In live mode, Stripe retries failed deliveries for up to three days. [1]

**Sources available to the assistant**

1. [Stripe CLI — listen](https://docs.stripe.com/cli/listen), option `--forward-to <url>`.
2. [Stripe Webhooks — Automatic retries](https://docs.stripe.com/webhooks#automatic-retries).

### Evidence review

| Claim | Citation in the sample | Decision | Evidence |
| --- | --- | --- | --- |
| The CLI uses `--forward-to` for the local endpoint. | [1] | Pass | The CLI reference explains that this option sets the URL for forwarding events. |
| Stripe retries failed deliveries for up to three days in live mode. | [1] | Fail | The CLI option describes forwarding. It gives no live retry window. Source [2] supports this claim. |

### Calculation and conclusion

**Observed score for the sample:** 1 ÷ 2 × 100 = 50%.

Both claims are grounded in the available context, but only the first cites the right passage. Changing the second citation to [2] would bring this sample to 2 ÷ 2 × 100 = 100% without changing either claim.

The 50% score describes this single simulated answer. I proposed an initial target in Step 4.

### Independent check

I scored two correct citations out of three, or **66.67%**, on a [fresh case](assessments.md#step-3d--citation-correctness). Each citation attached to the same claim counted separately.

#### Reusable Knowledge

**Concept:** Citation correctness and coverage answer different questions.

**Why:** An answer could cite one claim correctly and leave several other claims without sources.

**How:** Check each citation for support. Separately count how many claims requiring evidence have a supporting citation. When there are no citations, report the pair score as undefined.

**Example:** If one of three required claims has a citation and it supports that claim, correctness is 100% and coverage is one out of three.

**Key Takeaway:** A high citation score can hide missing citations.

**Physical notebook:** Write two units side by side: claim–citation pairs for correctness, claims needing support for coverage.

## 2026-12-26 — Step 4: Define evaluation targets

### Reusable Knowledge

**Concept:** An evaluation target defines the acceptable performance of a system. For a quality score, I can set a minimum. For response time, I can set an upper limit.

**Why:** I want an objective way to decide whether the system meets quality requirements or needs improvement.

**How:** Start with business requirements, user needs, and current performance. Identify the impact of errors. Choose a test size and decide how many failures are acceptable. For a pass rate, calculate the minimum percentage before running the test.

Formula: Minimum pass rate = (total items − allowed failures) ÷ total items × 100.

**Example:** If I accept one failure out of 20 checks, I need at least 19 passes. The target is (19 ÷ 20) × 100 = 95%.

**Key Takeaway:** I should base targets on the consequences of failures. I can review my assumptions once I have real results.

**Physical notebook:** Write the formula, then finish “I can accept ___ failures in ___ checks because ___.” Keep the project numbers and test results in the spec.

### My first target — Citation correctness

**Project proposal:** The [scope draft](../../../projects/stripe-webhook-assistant/project-spec.md#citation-correctness) contains the current acceptance rule. The thresholds below reflect my risk decision for this project.

I would accept at most **one incorrect citation out of 20 claim–citation pairs**. My initial target is **at least 95%**. Developers need reliable sources to troubleshoot problems. Incorrect citations can lead to wrong technical decisions, wasted time, and implementation errors.

[Scope draft](../../../projects/stripe-webhook-assistant/project-spec.md) · [Independent citation review](assessments.md#step-3d--citation-correctness)

**Review question:** What makes one error acceptable for this first test, and what kind of error would make me reconsider that limit?

### Critical citation errors

I would reject the Stripe assistant if it attached an incorrect citation to a critical claim about security, webhook signature verification, or payment processing, even if the overall score was 95%. These errors could lead to security vulnerabilities, financial losses, or incorrect implementations.

#### Reusable Knowledge

**Concept:** A critical failure can block approval even when the average score meets the target.

**Why:** An average gives each item equal weight, even when mistakes have very different consequences.

**How:** Define critical cases before testing. Report the overall score and the critical failure count separately. Check that the test includes critical cases.

**Example:** A support tool meets its overall quality target but gives an unsupported instruction for deleting a production database. That failure blocks approval.

**Key Takeaway:** Not all errors have the same impact. Critical failures should be evaluated separately from the overall score.

**Physical notebook:** Beside the target formula, write “Which single failure would make me reject a passing score?”

### Why I would accept one noncritical error

I would accept an incorrect citation about the location of a noncritical menu in the Stripe Dashboard. This error might cause minor confusion, but it would not affect security, payment processing, or the correctness of the implementation.

#### Reusable Knowledge

**Concept:** An individual check and the overall test can have different outcomes.

**Why:** A team can fix a small mistake without blocking a release.

**How:** Score the error, assess its impact, and then apply the acceptance rules to the full sample.

**Example:** A help article links to the wrong theme settings page. The link fails its check, but users can still complete their main task.

**Key Takeaway:** An acceptable error still counts as an error.

**Physical notebook:** Add “Count every error. Use impact to decide whether it blocks approval.” beside the threshold formula.

## 2026-12-27 — Step 4: Fact-level Recall@K

### Reusable Knowledge

**Concept:** Fact-level Recall@K measures the share of distinct required facts supported by the first K ranked passages returned by search.

**Why:** Several results can repeat the same information while leaving a key part of the question unanswered.

**How:** List the required facts before searching. Record the first rank that supports each fact. Count each fact once, even if several passages repeat it.

**Formula:** Fact-level Recall@K (%) = distinct required facts found in the first K passages ÷ total required facts × 100.

**Example:** A travel assistant needs the fare and the cancellation fee. If the first two passages repeat the fare and the third adds the fee, recall rises from 50% at K = 2 to 100% at K = 3.

**Key Takeaway:** A higher K gives search more chances to find evidence. Check what each extra passage adds and what it costs to use.

**Physical notebook:** Beside the Step 3B formula, add “@K = inspect the first K ranked passages.” Sketch A → B → A → C → D and circle only the first appearance of each fact. Keep detailed results in this journal.

### My Stripe reference question

How does Stripe retry failed webhook deliveries in live mode and in a sandbox?

| ID | Required fact | Found in my simulated context? |
| --- | --- | --- |
| F1 | Live mode: Stripe retries for up to three days. | Yes |
| F2 | Live mode: Stripe uses exponential backoff. | Yes |
| F3 | Sandbox: Stripe retries three times. | Yes |
| F4 | Sandbox: Retries take place over a few hours. | No |

**Simulated result:** 3 ÷ 4 × 100 = 75%. I did not specify K for this earlier exercise. The missing fact is the sandbox retry window. All four facts appear in [Stripe — Automatic retries](https://docs.stripe.com/webhooks#automatic-retries). This question assumes the destination stays enabled and has not been deleted.

### My ranked example — Simulated

This separate example uses four required facts: A, B, C, and D.

| K | Fact in the passage at rank K | New fact? | Distinct facts so far | Recall@K |
| --- | --- | --- | --- | --- |
| 1 | A | Yes | 1 of 4 | 25% |
| 2 | B | Yes | 2 of 4 | 50% |
| 3 | A | No | 2 of 4 | 50% |
| 4 | C | Yes | 3 of 4 | 75% |
| 5 | D | Yes | 4 of 4 | 100% |

Recall@2 and Recall@3 are equal because the third passage repeats fact A. These scores evaluate search before the LLM generates an answer.

**How to reproduce this illustration:** Cover the last two columns. For each row, count the unique letters seen so far, divide by four and multiply by 100. Compare your answers with the last column. The four-fact counting rule is the local design for this exercise.

### My project decision

I propose **K = 5** as a starting point for the Stripe Webhook Assistant. I want to balance information coverage and context size. A smaller K may leave out important facts. A larger K may introduce irrelevant or repeated information and increase token usage and latency if I send more passages to the LLM.

I will compare **Recall@3, Recall@5, and Recall@10** on the same evaluation dataset. I will choose the final K based on measured retrieval quality, latency, and cost. K = 5 is an initial experimental configuration. The [scope draft](../../../projects/stripe-webhook-assistant/project-spec.md#repeatable-evaluation-procedure) contains the proposed test procedure.

### Mentor review — What changes as K grows?

For the same ranked list and fixed reference facts, adding passages can only keep recall the same or increase it. Extra passages can still distract the model or slow the response. To diagnose failures, compare the search results with the [evidence that reached the model](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/03-rag-orchestration.md). Score each stage separately.

## 2026-12-27 — Step 4: Set the retrieval target

### Mean fact-level Recall@K

**Origin:** My study submission, edited for clarity by my mentor. The example uses simulated data. The [project specification](../../../projects/stripe-webhook-assistant/project-spec.md#initial-success-criteria) holds the current rule.

#### Reusable Knowledge

**Concept:** Mean fact-level Recall@K measures the average share of required facts supported by the first K ranked passages across all answerable test questions. Each question has equal weight, regardless of how many facts it needs.

**Why:** One question cannot tell me how well search covers different user needs. A high average can also hide a serious failure on an individual question.

**How:** Define the required facts for each question before searching. Choose K, score each question separately, then average the unrounded scores. Compare the mean with the target and inspect missed facts by question and category.

**Example:** A library assistant finds both facts for one question and three of four for another. The mean is (100% + 75%) ÷ 2 = 87.5%. Pooling the facts gives 5 ÷ 6 ≈ 83.33% because the second question has more facts.

**Key Takeaway:** A high average recall score does not guarantee that every question has enough evidence. I need to review both overall performance and individual failures.

**Physical notebook:** Beside the [Step 3B formula](#2026-12-26--step-3b-design-the-evaluation-process), write “Score each question first. Average the scores. Review critical misses separately.” Keep the full table here.

#### Formula and counting rule

For each answerable question, use the [fact-level counting rule](#my-ranked-example--simulated). Count each distinct required fact once within that question. Score retrieval before prompt assembly or answer generation.

- **K** is the number of highest-ranked passages I inspect per question.
- **N** is the number of answerable questions with at least one required fact each.
- **Mean fact-level Recall@K (%)** = sum of the N individual Recall@K percentages ÷ N.

If no questions qualify, the mean is undefined. I keep questions with insufficient evidence in a separate abstention test.

#### Stripe example — Five simulated questions

Each row represents one answerable question in a different category. The last column measures how much evidence search found within the first five passages.

| Question category | Required facts | Distinct facts found | Recall@5 |
| --- | ---: | ---: | ---: |
| Signature verification | 5 | 5 | 100% |
| Endpoint configuration | 4 | 4 | 100% |
| Local testing | 4 | 3 | 75% |
| Failed deliveries | 4 | 4 | 100% |
| Payment events | 5 | 4 | 80% |

**My calculation:** (100% + 100% + 75% + 100% + 80%) ÷ 5 = **91%**.

This simulation passes the 90% average requirement. I would investigate the missing facts in local testing and payment events. The table does not identify those facts, so I cannot judge their severity yet.

#### My proposed project decision

My minimum average fact-level Recall@5 is **90%**. I chose this initial target because developers need reliable and complete technical information to implement Stripe webhooks correctly. Missing important information can lead to implementation errors, failed integrations, security vulnerabilities, and unexpected behavior.

One fact I would be especially concerned about missing is how to verify webhook signatures. Without that evidence, a developer could accept unauthorized requests. [Stripe — Verify events are sent from Stripe](https://docs.stripe.com/webhooks#verify-events-are-sent-from-stripe)

I would review critical questions and facts individually before approving a system that meets the average target. I will revisit K and the threshold after comparing actual retrieval quality, latency, and cost.

#### Mentor review — What the score tells us

| Term | Decision it helps me make |
| --- | --- |
| K | How far down the ranking should I look? |
| Fact-level Recall@K | Which facts did search find for one question? |
| Mean fact-level Recall@K | How well did search cover the typical question in this test set, giving every question one vote? |
| Minimum target | Which average meets the initial acceptance rule? |

To reproduce the example, cover the last column and divide each row's found count by its required count. Average those percentages. Pooling the facts gives 20 ÷ 22 ≈ 90.91%. The two results both round to 91% here, so keep the unrounded scores when checking the threshold. With several questions per category, larger categories have more influence on the overall mean.

The counting rule is a project choice that works across RAG frameworks. The 90% threshold is a starting assumption. The [repeatable evaluation procedure](../../../projects/stripe-webhook-assistant/project-spec.md#repeatable-evaluation-procedure) explains how to test it. The [assessment](assessments.md#step-4--mean-fact-level-recallk) tracks independent practice separately.

### Independent check — Required entry permit

I scored the three questions separately: 1/1 = 100%, 2/2 = 100%, and 3/4 = 75%. My mean Recall@5 was (100% + 100% + 75%) ÷ 3 ≈ **91.67%**.

The result meets the average recall target, but I would not approve the system because it missed a critical fact: the required entry permit. Missing this information could prevent the user from entering the destination country.

#### Reusable Knowledge

**Concept:** A critical check can block approval independently of the average.

**Why:** High scores on easy questions can hide a failure with serious consequences.

**How:** Flag critical facts before testing and check each one separately after scoring.

**Example:** A maintenance assistant finds the tools and repair steps but misses a required safety precaution.

**Key Takeaway:** Meeting the overall evaluation target does not guarantee approval. Critical failures must be evaluated separately, regardless of the average score.

**Physical notebook:** Add “No critical cases tested ≠ zero critical failures observed in tested cases” beside the risk rule.

[RAG and scope](01-rag-and-scope.md) · [Abstention and latency](03-abstention-and-latency.md) · [Assessments](assessments.md) · [Chapter guide](../../chapter-01-project-scope-service-boundaries-and-rag-orchestration/README.md)
