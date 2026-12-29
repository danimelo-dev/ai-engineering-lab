# 05 · What would count as a good answer?

[← Lesson 4](04-evaluation-fundamentals.md) · [Handbook](../README.md) · [Chapter 1](README.md) · [Project review →](../../projects/README.md)

**95 minutes · After lesson 4.** Turn a measurement into a pass rule and decide when a critical failure outweighs a good average.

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

## Reading p95

**10 minutes · Mentor guide based on the learner’s Stage 2 notes.** A [single request](../journal/chapter-01/03-abstention-and-latency.md#simulated-timeline) tells you how long one answer took. To describe a group, measure each request with the same start and stop events. Decide which requests count before you collect data. Read [Google SRE · Aggregation](https://sre.google/sre-book/service-level-objectives/#aggregation-1Ls9hQin) from the paragraph above Figure 4-1 through the paragraph below it.

### Reusable Knowledge for p95

**Concept:** A percentile describes a position in an ordered group. With nearest rank, p95 latency is the smallest observed time by which at least 95% of the included requests finished.

**Why:** The average spreads the cost of a long wait across every request. The slowest requests form the upper end of the distribution, called the **tail**. A slow tail can be easy to miss when you track only the average.

**How:** Choose a percentile, sort the durations and find the value at the calculated position. Report the method, sample size, units and test conditions. Count requests at or below that value to check coverage. Tied times can push coverage above 95%.

**Example:** A service finishes 95 exports in 3 s each and five in 12 s each. The mean is 3.45 s, p95 is 3 s and the maximum is 12 s. The five slow exports still count in the sample.

**Key Takeaway:** The rank tells you where to look. The value tells you how long the request took. A target sets the limit you will test.

**Physical notebook:** Beside the earlier timeline, draw a sorted line and mark p50, p95 and the maximum. Explain the difference between a position and a time in your own words.

### Choosing a percentile

| Percentile | Meaning |
|---|---|
| p50 | At least 50% of requests finish within this time. |
| p90 | At least 90% of requests finish within this time. |
| p95 | At least 95% of requests finish within this time. |
| p99 | At least 99% of requests finish within this time. |

Use p50 for the middle of the sample. Compare it with p90, p95 or p99 to explore longer waits. With 20 observations, nearest-rank p99 equals the maximum. A small sample gives little detail about rare delays.

One developer can send multiple requests. Report the share of requests unless you also measured each person's experience.

### Nearest rank and mean

Let $N$ be the number of durations, $P$ the desired percentage from 0 (exclusive) to 100 (inclusive), and $t_1 \leq \dots \leq t_N$ the sorted times. Count positions from 1. The ceiling function rounds a fraction up and keeps a whole number unchanged.

$$
r = \left\lceil \frac{P}{100} \times N \right\rceil
$$

$$
p_P = t_r
$$

For comparison, add all durations and divide by their count to get the arithmetic mean. Read the last value for the maximum.

$$
\text{Mean} = \frac{1}{N}\sum_{i=1}^{N} t_i
\qquad
\text{Maximum} = t_N
$$

### Percentile calculation flow

The learner’s chart shows the steps in order. For p95, multiply the count by 0.95. For other percentiles, use the corresponding fraction.

```mermaid
flowchart TD
    A["Collect Response Times<br/>Measure individual request latency"]
    B["Sort Observations<br/>Shortest to longest"]
    C["Select Percentile<br/>Example: p95"]
    D["Calculate Rank<br/>ceil of 0.95 x N"]
    E["Identify Percentile Value<br/>Read the time at the calculated position"]
    F["Interpret Result<br/>Understand request completion coverage"]
    G["Compare Against Target<br/>Evaluate system performance"]

    A --> B --> C --> D --> E --> F --> G

    classDef process fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef result fill:#DCFCE7,stroke:#16A34A,color:#14532D

    class A,B,C,D process
    class E,F,G result
```

For a quick check, use the same units on both sides of the comparison. If you repeat the calculation in software, record the tool and method. Some tools interpolate between observations or estimate percentiles. For this exercise, use the exact nearest rank.

### Technical vocabulary

| English | Portuguese |
|---|---|
| Percentile | Percentil |
| Nearest Rank Method | Método da posição mais próxima |
| Rank | Posição |
| Average latency | Latência média |
| Tail latency | Latência na cauda da distribuição |
| Maximum latency | Latência máxima |
| Response time distribution | Distribuição dos tempos de resposta |
| Threshold | Limite |
| Observation | Observação |
| Sample size | Tamanho da amostra |
| Ceiling | Arredondamento para cima |
| Outlier | Valor atípico |

### Further reading and original examples

[Original Google chapter link](https://sre.google/sre-book/service-level-objectives/#aggregation) · [Figure 4-1 with caption](https://sre.google/sre-book/service-level-objectives/#fig_sl-star_latency-distribution)

- [Google SRE Book · Service Level Objectives, Aggregation](https://sre.google/sre-book/service-level-objectives/#aggregation-1Ls9hQin) explains how an average can hide changes in the tail. In [Figure 4-1](https://sre.google/img/dynamic/sre-book/192b59c1d4b79e30d160231ab79b2e3d.webp), compare the upper lines with the middle of the distribution. The vertical scale is logarithmic. The chart follows percentiles over time. The practice exercise below sorts individual requests by duration.
- [Microsoft Learn · Nearest-rank percentile](https://learn.microsoft.com/en-us/kusto/query/percentiles-aggregation-function?view=microsoft-fabric#nearest-rank-percentile) defines the position rule. Compare it with the [worked query examples](https://learn.microsoft.com/en-us/kusto/query/percentiles-aggregation-function?view=microsoft-fabric#examples) and the [estimation error section](https://learn.microsoft.com/en-us/kusto/query/percentiles-aggregation-function?view=microsoft-fabric#estimation-error-in-percentiles). The hand calculation uses all observations directly.

### Practice p95

These 20 simulated requests all completed with required citations. Each number is one end-to-end time in seconds. The four lines form one sorted list.

```text
1.0  1.2  1.4  1.5  1.6
1.7  1.8  2.0  2.1  2.2
2.3  2.4  2.5  2.6  2.8
3.0  3.2  3.6  4.5  9.0
```

Find the nearest rank and p95. How many requests finished at or below that time? Explain how long the slowest request took and whether every request met a hypothetical 5 s limit. The [project target and test conditions](../../projects/stripe-webhook-assistant/project-spec.md#success-criteria-to-define) are still open.

After your attempt, compare the [worked simulation](../journal/chapter-01/03-abstention-and-latency.md#stripe-latency-simulation) with the [mentor assessment](../journal/chapter-01/assessments.md#p95-latency). Check that your explanation covers both decisions.

## Reusable Knowledge

**Concept:** A success criterion links a measurement to a decision.

**Why:** A fast initial response can leave the actual task unfinished.

**How:** Specify the observer, test cases, failure rule, and evidence needed for approval.

**Example:** A ticket sale finishes when the buyer can access the ticket with its code.

**Key Takeaway:** Choose the event that lets the user act.

**Physical notebook:** On your earlier timeline, mark which event lets the user complete the task. Keep proposed numbers in the project draft.

## Choosing a latency target

**75 minutes · Mentor guidance for Stage 3.** Read [Google SRE · Defining Objectives](https://sre.google/sre-book/service-level-objectives/#defining-objectives-q8sGIbuV) from the first paragraph through the two request examples. Compare how much you know about the traffic and measurement window in each example.

### What makes a latency target clear?

**Mentor guide · Based on the learner’s [reading response](../journal/chapter-01/03-abstention-and-latency.md#my-reading-response).** A service level objective (SLO) gives a target. A service level indicator (SLI) tells the team what to measure. An engineer should be able to take the same request log and reach the same decision as a colleague.

In [Google SRE · Defining Objectives](https://sre.google/sre-book/service-level-objectives/#defining-objectives-q8sGIbuV), both examples require 99% of `Get` calls to finish in **less than 100 ms**. The longer version specifies a one-minute interval and includes all backend servers. The shorter one uses the team's shared measurement rules. Another engineer can use either version if they can find the same rules.

```mermaid
flowchart TD
    T["Can another engineer<br/>repeat this test?"]
    T --> A["Which requests count?"]
    T --> B["What counts as fast?"]
    T --> C["How do we measure?"]
    A --> D["Request scope<br/>Which operations?"]
    A --> E["Coverage<br/>Which servers or clients?"]
    B --> F["Required share<br/>How many must pass?"]
    B --> G["Time limit<br/>Which unit and rule?"]
    C --> H["Window<br/>Which time interval?"]
    C --> I["Timer<br/>Who starts and stops it?"]
    classDef question fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef detail fill:#DCFCE7,stroke:#15803D,color:#14532D
    class T,A,B,C question
    class D,E,F,G,H,I detail
```

Read the branches from left to right. Choose the requests and machines to include, define the share and time limit, then specify the window and timer.

### Timer, window and target

| Question | What to define | What you get |
| --- | --- | --- |
| How long did one request take? | **Timer.** Choose one observer and the start and stop events. | A duration, such as 800 ms. |
| Which requests belong together? | **Measurement window.** Set the interval and decide which event places a request in it. | A group, such as all eligible searches submitted from 10:00 up to 10:05. |
| Did the group meet the goal? | **Latency target.** Set a time limit, a comparison rule and the required share of requests. | A decision after comparing the observed share with the required share. |

**A request can cross a window boundary.** Suppose a search starts at 10:04:59 and finishes at 10:05:01. Its timer reads 2 s. A team that groups by submission counts it in the earlier window. A team that groups by completion counts it in the next one. Both teams measured the same wait. Document which convention you use and how you handle errors and timeouts.

If the log contains only one request, check whether it represents the whole window. One example from a larger group leaves the other outcomes unknown. If the window truly contains just one eligible request, the observed share is either 0% or 100%. Record the count so readers can judge how much evidence they have.

**A detail that can change the result:** A call that takes exactly 100 ms misses a strict `< 100 ms` limit. It would pass a `≤ 100 ms` limit. To check Google's example, count the eligible calls under the limit and divide by all eligible calls in the window. A percentile calculation such as [nearest rank](#nearest-rank-and-mean) starts with a percentage and returns a time.

### Reusable Knowledge for measurement rules

**Concept:** A testable latency target combines a performance goal with its measurement rules.

**Why:** Two engineers can use the same logs and disagree if they group requests differently.

**How:** Define the traffic, coverage, share, time limit, window and timer. Link any defaults that the reader needs.

**Example:** A delivery team states whether its dispatch target covers all depots together or each depot separately.

**Key Takeaway:** A short rule works when every reader can find the same defaults.

**Physical notebook:** Beside the percentile sketch, label one request and one group of requests. Write what each clock measures.

### Check a timing rule

**3 minutes · Independent reasoning.** A team wants at least 95% of searches to finish in under 2 s. One engineer measures until the server sends the results. Another waits until the browser displays them. For one search the server sends at 1.8 s and the browser displays at 2.3 s. Both start at submission.

Which engineer counts this search as fast? Can you judge the whole group from this one request? Write one sentence that would make both engineers use the same finish event. Explain your choice before you [compare two targets](#compare-two-latency-targets).

### Reusable Knowledge for targets

**Concept:** A target states how often a defined task should finish within a chosen time.

**Why:** A user waiting for an interactive result has a different deadline from someone running a background job.

**How:** Identify the user action that a delay would interrupt. Choose a share of requests and a time budget. Explain the consequence of missing either one. Use the [existing client timer](../../projects/stripe-webhook-assistant/project-spec.md#response-latency).

**Example:** A warehouse worker needs a label before a parcel leaves the scanner. The conveyor speed helps the team decide how much time is available.

**Key Takeaway:** A simulation describes what happened in the example. The reason for a target comes from what the user needs.

**Physical notebook:** Write one line with three blanks. “For ___, at least ___% of requests should finish within ___ because ___.”

### Compare two latency targets

**3 minutes · Stage 3 · Activity 3.** After the [timer exercise](#check-a-timing-rule), compare your reasoning with the [learner’s timeline](../journal/chapter-01/03-abstention-and-latency.md#simulated-search-timeline) and [review](../journal/chapter-01/assessments.md#understanding-the-timer).

Read [Google SRE · Defining Objectives](https://sre.google/sre-book/service-level-objectives/#defining-objectives-q8sGIbuV). Find the three consecutive `Get` targets for 90%, 99% and 99.9%. Notice that each share has its own limit. For this exercise, keep the time limit fixed so you can isolate the effect of changing the share.

**Mentor simulation.** A document viewer measures 100 eligible previews in a single window, from clicking a file to seeing its first page. Of those, 98 finish in under 2 s. The other two take 3 s each.

| Practice rule | Required share | Time limit |
| --- | --- | --- |
| A | At least 95% | Under 2 s |
| B | At least 99% | Under 2 s |

### Reusable Knowledge for comparing targets

**Concept:** The **required share** is the minimum percentage of eligible requests that must meet the time limit. The **observed share** is the percentage that actually met it.

**Why:** With the same timer, window, requests and limit, raising the required share can turn a pass into a fail. In a small sample, two different percentages can still allow the same number of misses.

**How:** Let $N > 0$ be the number of eligible requests, $F$ the count that met the time rule and $P$ the required percentage from 0 to 100. For an “at least” rule, equality passes. Use the unrounded share when deciding.

$$
\text{Observed percentage} = \frac{F}{N} \times 100
$$

$$
\text{Maximum allowed misses} = \left\lfloor N \times \left(1-\frac{P}{100}\right) \right\rfloor
$$

Round the allowance down to a whole request. Compare the observed percentage with $P$ or check that the actual misses ($N-F$) stay within the allowance. Both checks give the same decision.

A request taking exactly 2 s misses an “under 2 s” limit. In this exercise every request finishes, so every miss is a slow request. A real test also needs a rule for errors and timeouts.

**Example:** In a separate mentor example, 21 file downloads have a 95% requirement. The allowance is $21 \times 0.05 = 1.05$, so at most one download can miss. With two misses, only 19 of 21 finish on time (about 90.48%).

**Key Takeaway:** Measurements describe the service. The target determines whether those measurements pass.

**Physical notebook:** Keep the two rows from your first attempt. Add one line explaining why a fractional allowance rounds down.

After solving the exercise, check the [learner’s table and flowchart](../journal/chapter-01/03-abstention-and-latency.md#document-viewer-simulation) and the [local assessment](../journal/chapter-01/assessments.md#comparing-latency-targets). The learner supplied both formulas. The mentor added the boundary and rounding checks. [Google SRE · Defining Objectives](https://sre.google/sre-book/service-level-objectives/#defining-objectives-q8sGIbuV) gives the original examples of request shares and time limits.

### From a user task to a time budget

**Mentor guide based on the [learner’s draft](../journal/chapter-01/03-abstention-and-latency.md#failed-delivery-latency-proposal).** Ask what the user needs to do immediately after the answer appears. Work backward from that action. [Google SRE · Choosing Targets](https://sre.google/sre-book/service-level-objectives/) explains why choosing an objective involves product decisions. The decision process below is a teaching example.

| Decision | Question to ask | What to record |
| --- | --- | --- |
| Identify the need | Who is waiting, and what do they need to do next? | One task and the event that makes the result usable. |
| Describe the impact | What happens if the user waits longer? | An interruption, a missed opportunity or a switch to another tool. |
| Choose a time limit | When would that consequence become likely? | A proposed duration, unit and comparison rule. |
| Choose a required share | How often could the user tolerate that delay? | A percentage and the consequences for requests outside it. |
| Plan the review | What evidence would change either number? | A test under defined conditions and feedback from people doing the task. |

**Keep the two reasons separate.** A deadline helps explain the number of seconds. The impact and frequency of delays help explain the required share. A share alone places no upper bound on any single wait. Think about whether users would need a separate safeguard for extreme delays.

Use the [measurement rule](#timer-window-and-target) to turn “available” into an observable event. Keep a draft separate from a measured result. A repeatable test checks whether the service meets the proposal. User feedback helps decide whether the proposal serves its purpose.

### Draft a target

**Stage 3 · Activity 4 · Independent proposal · 8 minutes.** Read the [client timing rule](../../projects/stripe-webhook-assistant/project-spec.md#response-latency) and choose one [developer task](../../projects/stripe-webhook-assistant/project-spec.md#user-question-categories). Use the [target guidance](#reusable-knowledge-for-targets) to explain what the developer is waiting to do.

**Physical notebook:** Fill in the earlier sentence with a task, a required share, a time limit and a reason. Specify whether equality counts at the time limit.

Write your first proposal in two or three sentences. Explain why you chose both numbers and what the rule permits for the slowest requests. Keep it in the journal for review. The simulated numbers stay in the exercises. Sample size, workload, test conditions and failure handling belong in the [test plan](../../projects/stripe-webhook-assistant/project-spec.md#success-criteria-to-define).

After your first attempt, compare the [proposal and reasoning](../journal/chapter-01/03-abstention-and-latency.md#failed-delivery-latency-proposal) with the [decision diagram](../journal/chapter-01/03-abstention-and-latency.md#how-the-proposal-follows-from-the-task) and [assessment](../journal/chapter-01/assessments.md#drafting-a-latency-target).

### Choose a test sample

**Stage 3 · Activity 5 · 8 minutes.** Read the [time rule](#reusable-knowledge-for-comparing-targets) and the [proposed scope](../journal/chapter-01/03-abstention-and-latency.md#failed-delivery-latency-proposal). Decide how many requests you can afford to test and how much one slow request should change the result.

#### Reusable Knowledge

**Concept:** Sample size ($N$) is the number of eligible observations in an evaluation run. For the latency share in this exercise, each request contributes one observation.

**Why:** With a fixed sample size, changing one request from timely to slow reduces the observed share by exactly $100/N$ percentage points. More requests make the steps smaller. They can also increase run time, infrastructure use and model cost.

**How:** Use $p$ for the required share as a decimal, so 95% becomes 0.95. The [earlier comparison](#reusable-knowledge-for-comparing-targets) uses $P$ on a 0–100 scale. Convert once with $p=P/100$. For $N>0$ and an “at least” rule, use whole requests.

$$
\text{Impact in percentage points} = \frac{100}{N}
$$

$$
\text{Minimum timely requests} = \lceil Np \rceil
$$

$$
\text{Maximum misses} = N-\lceil Np \rceil = \lfloor N(1-p) \rfloor
$$

Round the timely count up and the allowance down. Check that they add up to $N$. Use exact counts for the decision. With a 95% requirement, compare $100F$ with $95N$, where $F$ is the timely count. This avoids a rounding error when a calculation falls close to a whole number.

**Example:** One delayed export changes the observed share by 10 percentage points in a batch of ten and by one point in a batch of 100. Moving from 96% to 95% is a drop of one percentage point.

**Key Takeaway:** Sample size controls the smallest change you can see in a share. The choice of requests determines which user tasks the test represents.

**Physical notebook:** Add only “one changed outcome = 100/N percentage points” to the previous comparison. Explain what stays the same when you repeat a single question.

#### Sample size comparison

**Learner calculation · Fixed 95% requirement.** Each row assumes all eligible requests complete. The chart uses equally spaced categories. The table gives the exact values, including the two shortest bars.

| Sample size | Impact of one request | Maximum misses at 95% |
|---:|---:|---:|
| 10 | 10 percentage points | 0 |
| 20 | 5 percentage points | 1 |
| 50 | 2 percentage points | 2 |
| 100 | 1 percentage point | 5 |
| 200 | 0.5 percentage points | 10 |
| 1,000 | 0.1 percentage points | 50 |

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#1D4ED8"
---
xychart-beta
    title "Impact of One Request by Sample Size"
    x-axis "Sample Size" [10, 20, 50, 100, 200, 1000]
    y-axis "Percentage Points" 0 --> 10
    bar [10, 5, 2, 1, 0.5, 0.1]
```

#### Granularity and representativeness

**Granularity** describes the smallest change in the observed share. **Representativeness** describes how well the selected tasks and conditions reflect the workload you want to understand. Repeating a single question can reveal timing variation for that question. It gives little evidence about other tasks. Track distinct questions and repetitions separately. Repeated requests may share a cache or system state.

A first run can expose slow cases. Its pass decision alone cannot establish a production success rate, the cost of future runs or how often real users ask each question.

#### Sample size vocabulary

| English | Portuguese |
|---|---|
| Sample size | Tamanho da amostra |
| Sample count | Quantidade de observações |
| Measurement granularity | Granularidade da medição |
| Percentage point | Ponto percentual |
| Allowed misses | Requisições fora da meta permitidas |
| Acceptance boundary | Limite de aceitação |
| Synthetic traffic | Tráfego sintético |
| Representative workload | Carga de trabalho representativa |
| Statistical significance | Significância estatística |
| Evaluation run | Execução de avaliação |

A percentage point measures the difference between two percentages. A sample count can describe a single metric or interval. Report its unit, especially when a request generates several stage timings. A formal claim about statistical significance requires a specified statistical test and assumptions.

#### Sample size references

- [Google SRE Workbook · Low-Traffic Services and Error Budget Alerting](https://sre.google/workbook/alerting-on-slos/#low-traffic-services-and-error-budget-alerting) illustrates how a single failure affects a low-volume service. Read the ten-requests-per-hour example and [Generating Artificial Traffic](https://sre.google/workbook/alerting-on-slos/#generating-artificial-traffic). Synthetic requests can add observations while missing behaviors that real users encounter.
- [Amazon CloudWatch · Percentile-based alarms and low data samples](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/percentiles-with-low-samples.html) describes a monitoring setting. For $0.5 \leq p < 1$, the low-sample setting applies when the alarm has fewer than $10/(1-p)$ data points in its evaluation period. For p95, $10/(1-0.95)=200$. The setting applies below 200 points and lets the alarm evaluate or ignore the low-sample period. This rule belongs to CloudWatch percentile alarms. A RAG test can count requests under a fixed limit directly. Its sample design depends on the question being tested.

**Independent practice:** Choose an initial count for one category. Justify the cost and resolution, calculate the minimum timely count and maximum misses, then check one extra miss. Review the [learner's calculations](../journal/chapter-01/03-abstention-and-latency.md#sample-size-exercise), [decision diagram](../journal/chapter-01/03-abstention-and-latency.md#sample-evaluation-flow) and [assessment](../journal/chapter-01/assessments.md#choosing-a-test-sample) after your attempt.

### Define the workload

**Stage 3 · Activity 6 · Part A · 8 minutes.** Start with the [proposed sample](../../projects/stripe-webhook-assistant/project-spec.md#proposed-latency-sample) and the [failed-delivery question](../../projects/stripe-webhook-assistant/project-spec.md#user-question-categories). Read [granularity and representativeness](#granularity-and-representativeness) and the [Google SRE · Generating Artificial Traffic](https://sre.google/workbook/alerting-on-slos/#generating-artificial-traffic). Stop after the first paragraph on the limitations of artificial traffic.

#### Reusable Knowledge for workload design

**Concept:** A workload mix describes which tasks appear in the test and how often each appears.

**Why:** Repeating a common short question many times can hide slow answers to harder questions.

**How:** Group questions by the work users need to do. Record distinct prompts and runs per prompt. Multiply each pair and check the total. Explain what motivates the distribution.

**Example:** A report service can spend the same number of test calls on a single repeated report or on reports with different filters and date ranges.

**Key Takeaway:** Reporting both unique questions and total requests makes a run easier to reproduce and interpret.

**Physical notebook:** Draw a table with four columns. Use scenario, distinct questions, runs per question and total requests. Add one sentence explaining the mix. Count the first run in the runs column.

**First attempt:** Choose two or three scenarios for a single question category. Include one harder case. Show the count for each group, explain why you repeat questions and identify a limitation. Compare your attempt with the [learner’s question bank](../journal/chapter-01/03-abstention-and-latency.md#candidate-evaluation-questions) and [assessment](../journal/chapter-01/assessments.md#choosing-the-question-mix) only after deciding your own mix.

#### Counting requests by scenario

**Learner notes reviewed by the mentor.** A scenario groups questions by the task the user wants to complete. For example, diagnosing a failure and recovering after a failure call for different evidence. If the assistant needs several passages, label the expected sources before testing. Check the actual retrieval trace to see whether that extra work affected the wait.

| Concept | Definition |
|---|---|
| Sample Size | Total number of requests executed during an evaluation run. |
| Distinct Questions | Number of different questions included in the dataset. |
| Runs per Question | Number of times each individual question is executed, including the first attempt. |
| Workload Mix | Distribution of requests across different user tasks and scenarios. |
| Workload Coverage | Extent to which the evaluation includes relevant user tasks. |
| Representativeness | How closely the test workload reflects actual user behavior. |
| Synthetic Traffic | Artificially generated requests intended to simulate user activity. |

For scenario $i$, let $Q_i$ count distinct questions and $R_i$ count planned runs of each question, including its first run. With $S$ scenarios, assign each question ID to one primary scenario so each submission counts once.

$$
N_i = Q_i \times R_i
$$

$$
N = \sum_{i=1}^{S} Q_i R_i
$$

These formulas assume a fixed repetition count within each row. If different questions in a scenario have different counts, split the row or add their counts individually. The observed count comes from the run log.

**Why equal repetition matters.** When every question gets the same number of runs, each question has the same weight in the planned mix. A scenario with more questions gets a larger share. A change in repeat counts can change the overall result even if the questions stay the same. Report the counts and the results for each scenario alongside the total.

**How to read the evidence.** Five runs of a question give five timing observations. A warmed cache, shared model load or nearby runs can affect more than one observation. Repeats can help reveal variation, while a [representative mix](#granularity-and-representativeness) needs evidence about real users. [Google SRE · Generating Artificial Traffic](https://sre.google/workbook/alerting-on-slos/#generating-artificial-traffic) explains how synthetic requests can miss real usage patterns.

Review the [editable design flow](../journal/chapter-01/03-abstention-and-latency.md#workload-design-flow), [original distribution](../journal/chapter-01/03-abstention-and-latency.md#proposed-workload-distribution) and [scenario visuals](../journal/chapter-01/03-abstention-and-latency.md#visual-workload-distribution). Check the [project design](../../projects/stripe-webhook-assistant/project-spec.md#proposed-latency-sample) for the current proposal.

### Set the test conditions

**Stage 3 · Activity 6B · 18 minutes including review.** Read the [timer and window definitions](#timer-window-and-target), the [repetition caveat](#counting-requests-by-scenario) and the [project timer](../../projects/stripe-webhook-assistant/project-spec.md#response-latency). Compare the conditions under which the first and last requests would run.

#### Reusable Knowledge for test conditions

**Concept:** Test conditions specify how the workload runs and what stays fixed across comparisons.

**Why:** A cached result can arrive sooner than a fresh one. Concurrent requests can compete for resources. A change in execution conditions can look like a change in retrieval quality or speed.

**How:** Choose an observation window and a rule for requests crossing its boundary. Record the client, environment, index and model versions, cache state, run order and number of requests in flight. Concurrency counts how many requests can be waiting for a result at once. Explain how another engineer can repeat the run.

**Example:** A report service can reuse previously generated reports. A test that opens the same file repeatedly measures a different user experience from opening a file for the first time.

**Key Takeaway:** Write down enough conditions to explain which user experience the run measures.

**Physical notebook:** Beneath the mix table, add five rows: window, environment, concurrency, cache and order. For each, write your choice and the reason for it.

**Independent deliverable:** Use the [chosen mix](../journal/chapter-01/03-abstention-and-latency.md#proposed-workload-distribution). Propose one initial run in five rows. Explain when the measurement window opens and closes, what runs where, how many questions can be in flight, which caches may be reused and how you will order repeats. Explain one bias that could remain. Wait for feedback before working out failures and timeouts in Activity 7.

#### Test condition vocabulary

**Learner definitions from the [first baseline plan](../journal/chapter-01/03-abstention-and-latency.md#test-conditions-for-the-first-run).** Read “consistent” as following the same procedure. Response times can still vary.

| Concept | Definition |
|---|---|
| Baseline | An initial reference measurement used for future performance comparisons. |
| Reproducibility | The ability to repeat an evaluation using documented conditions. |
| Measurement Window | The interval during which eligible requests are collected for evaluation. |
| Concurrency | The number of requests being processed or awaiting responses simultaneously. |
| Cold Start | Initialization overhead when a system or component is not ready to serve requests. |
| Warm-up | Preliminary operations performed before collecting benchmark measurements. |
| Cache Hit | When a previously stored result or computation can be reused. |
| Cache Miss | When the requested result is unavailable in the cache and must be computed or retrieved. |
| Random Seed | A fixed value used to reproduce a pseudorandom execution order. |
| Benchmark Bias | A testing condition that systematically influences the observed results. |

#### Replaying a benchmark

**Mentor review of the [learner’s design](../journal/chapter-01/03-abstention-and-latency.md#my-five-test-conditions).** The same run plan can produce different durations. Fix the inputs and conditions you control. Record what you cannot control so another engineer can interpret a difference between runs.

| Check | What to keep with each run | What to verify before comparing results |
| --- | --- | --- |
| Window and clock | A phase label, request ID, submission time, finish event and duration. | Separate warm-up from measured observations. Use [one monotonic clock](https://www.w3.org/TR/hr-time-3/#sec-monotonic-clock) on the client. |
| Environment | Hardware, software versions, index snapshot and model configuration. | Identify which calls cross the network. Label unavailable provider details as unknown. |
| Concurrency | The limit on simultaneous requests and the start and finish order. | For one request in flight, wait for the previous outcome before the next submission. |
| Cache and initialization | Which layers can reuse results, which settings are observable and what warm-up touched. | Record the actual state of each layer. A ready model and a cached answer serve different purposes. |
| Order | A saved sequence of question IDs by phase and round, the shuffle algorithm, version and seed. | Check every expected ID appears once per round. Replay the saved sequence for comparisons. |

**A practical check:** A report opens on screen after the server sends the last byte. If a test stops at network receipt, it omits the time to display the report. Trace the submission and visible completion on the same client. See [Google SRE · Collecting Indicators](https://sre.google/sre-book/service-level-objectives/) for the choice of observer.

**What the seed gives you:** Given the same software and initial list, a fixed seed helps reproduce the shuffles. Keep the generated order for comparisons. Resetting the seed before every round may repeat the same order. See [Python · Notes on Reproducibility](https://docs.python.org/3/library/random.html#notes-on-reproducibility) for a concrete example of version dependence. The principle applies whichever language you choose.

**Review after your own attempt:** Compare the learner’s [window diagram](../journal/chapter-01/03-abstention-and-latency.md#measurement-window-diagram), [sequential execution](../journal/chapter-01/03-abstention-and-latency.md#sequential-execution-diagram) and [local review](../journal/chapter-01/assessments.md#reviewing-test-conditions) with the [proposed baseline](../../projects/stripe-webhook-assistant/project-spec.md#proposed-test-conditions).

**Independent check:** Which experience would this run misrepresent? Explain the cause and the likely direction of the difference. After answering, compare your reasoning with the [learner’s analysis](../journal/chapter-01/03-abstention-and-latency.md#my-bias-analysis).

#### Interpreting a baseline

A **baseline** is a reference measurement collected under stated conditions. Until the first run produces records, you have a baseline design. For a later comparison, replay the saved inputs under the same conditions and identify the change you are investigating. Record unexpected changes in the environment. Repeating the procedure helps explain differences even when timings vary.

Separate three intervals. **Warm-up** prepares the system before the measured group. The **measurement window** defines the group whose outcomes you follow. The **request timer** measures one user wait inside that group. Keep slow observations through their final outcome. Reaching a proposed threshold tells you about the wait so far. A timeout policy determines when the client gives up.

```mermaid
flowchart TD
    A["Record environment and versions"] --> B["Initialize components"]
    B --> C["Warm-up phase<br/>Label separately"]
    C --> D["Open measurement window"]
    D --> E["Start client timer at submission"]
    E --> F["Observe visible completion<br/>or another terminal outcome"]
    F --> G["Record elapsed time and outcome"]
    G --> H{"More planned requests?"}
    H -->|Yes, sequential run| E
    H -->|No| I["Close the window<br/>Reconcile planned and recorded IDs"]
```

For a **sequential** test, the client waits for the current outcome before the next submission. In a **concurrent** test, several requests can overlap and queue behind shared resources. The diagram shows the sequential case. Under concurrency, close the window only after accounting for outstanding requests. The same question list can describe quite different user experiences depending on how submissions overlap.

#### Cold starts and caches

On a cold start a component may need to load resources or open connections. Warm-up can move that work outside the measurement window. Keep a separate cold-start test if the first wait matters. A warm component can still do fresh work.

```mermaid
flowchart TD
    A["Request reaches a ready system"] --> B{"Can the application reuse<br/>a complete answer?"}
    B -->|Hit| C["Return stored answer"]
    B -->|Miss or bypass| D{"Can it reuse query results?"}
    D -->|Hit| E["Reuse retrieved passages"]
    D -->|Miss or bypass| F["Retrieve passages"]
    E --> G["Prepare context and generate"]
    F --> G
    C --> H["Display the full result"]
    G --> H
```

A **hit** reuses an existing result. A **miss** looks for a result and finds none. A **bypass** skips the cache lookup. Record the layer involved. An answer hit can skip both search and generation. A query-result hit can skip search and still require generation. Provider-side reuse of model computations can also change response time. Look for evidence of the stages executed in each trace.

#### Ordering and benchmark bias

Keep the warm-up phase in the saved order so you can reproduce the state leading into the measured rounds. A shuffle can still put the last question of one round first in the next.

**Benchmark bias** is a systematic difference between what the test captures and what you want to know. A warm client with one request at a time can understate the delay a new user sees when connecting remotely during busy periods. A first run that includes initialization in every request can overstate the wait for a returning user. Choose the experience first, then label the baseline accordingly.

**Reading guide:** In [Google SRE · Service Level Objectives](https://sre.google/sre-book/service-level-objectives/), read **Collecting Indicators** for the difference between server and user measurements. In [Google SRE Workbook · Generating Artificial Traffic](https://sre.google/workbook/alerting-on-slos/#generating-artificial-traffic), compare synthetic traffic with the user behavior it may miss. These references motivate the questions. The [project choices](../../projects/stripe-webhook-assistant/project-spec.md#proposed-test-conditions) come from the learner’s design. Review the [cache path](../journal/chapter-01/03-abstention-and-latency.md#warm-state-and-result-caching), [schedule](../journal/chapter-01/03-abstention-and-latency.md#my-request-order) and [assessment](../journal/chapter-01/assessments.md#reviewing-test-conditions).

### Service levels and request outcomes

**Mentor guide based on the learner’s Activity 7 submission.** Start with what a person tried to do. Define a window and an eligible population before you look at outcomes. For a batch test the window can be one specified run. For a running service, choose a period such as a rolling month.

| Concept | Definition |
|---|---|
| Eligible request | A request that belongs to the defined evaluation workload. |
| Good event | An eligible request that satisfies all success conditions. |
| Bad event | An eligible request that fails to satisfy one or more success conditions. |
| Service level indicator (SLI) | A quantitative measure of a service property that matters to its users. |
| Service level objective (SLO) | The target value or range for an SLI over a defined window. |
| Latency target | A requirement for how quickly a result must be available. |
| Timeout | The configured waiting period after which an unfinished operation times out. |
| Retry | Another attempt to complete the same operation after a previous attempt fails. |
| Error budget | The share or count of eligible events that may miss the objective within the window. |

#### Count good and eligible events

For a request-based SLI, let $N$ be the number of eligible events and $G$ the number of those events that meet **every** success condition. The numerator is a subset of the denominator. If $N=0$, report the check as untested. For $N>0$:

$$
\text{SLI (percent)} = \frac{G}{N} \times 100
$$

Write the SLO as a minimum share and a condition. For example, a photo service could require at least 98% of eligible uploads in a week to show a saved photo in under four seconds. The measured share tells you how often that happened. Comparing it with the objective gives a decision for that week.

[Google SRE Workbook · Implementing SLOs](https://sre.google/workbook/implementing-slos/#what-to-measure-using-slis) explains the event-based method in **What to Measure: Using SLIs**. Choose the eligible population, required result and time comparison for your own service.

**What this measures:** The timely-completion SLI asks what share of the workload produced a usable result under a fixed time limit. Calculating a percentile on successful answers alone drops errors and incomplete requests. A service can look fast in that view while many users still leave empty-handed. Keep the completed-only latency distribution as a separate diagnostic view.

#### Classify one request

```mermaid
flowchart TD
    A["Original user submission"] --> B{"In the measured workload?"}
    B -->|No| C["Outside this evaluation"]
    B -->|Yes| D["Add one to the denominator"]
    D --> E{"Complete result visible<br/>with all required parts?"}
    E -->|No| H["Bad event<br/>Add zero to the numerator"]
    E -->|Yes| F{"Elapsed time strictly<br/>below the chosen limit?"}
    F -->|Yes| G["Good event<br/>Add one to the numerator"]
    F -->|No| H
    classDef success fill:#DCFCE7,stroke:#16A34A,color:#14532D
    classDef failure fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D
    class G success
    class H failure
```

*Learner’s decision diagram adapted by the mentor for any service using a strict time limit.* The unit here is one user submission. Decide eligibility before judging speed. Keep eligible errors and timeouts in the count. Several problems on one request can yield several diagnostic labels but only one missed event.

**A complete response depends on the task.** A ticket purchase may require the ticket and its code. A documentation answer may require text and citations. Checking that a citation appears is a separate test from checking that it supports the claim. See [how to test the answer](#answer-only-what-the-evidence-supports).

#### One clock across attempts

This exercise scores the original user action. Keep the original client start time and request ID throughout automatic retries. Record attempt IDs, durations, errors and any wait between attempts for diagnosis. Stop the user timer when the complete result becomes visible or the client reaches a terminal outcome. Compare the elapsed time with the objective only after checking what the user received.

| Boundary | Decision it controls |
| --- | --- |
| Strict time limit | A complete result at exactly the limit misses a strict “under” rule. A later result can still be useful. |
| Client timeout | Tells the client when to stop waiting for unfinished work. A fast error can also end the wait. |
| Internal attempt deadline | Can end an individual operation while the original user request continues. |

Keep the observer and clock fixed. Follow the [retry timeline](../journal/chapter-01/03-abstention-and-latency.md#retry-timeline) and compare the [alternative finish times](../journal/chapter-01/03-abstention-and-latency.md#visual-timeline) after the exercise.

#### Error budget for a measured group

For a minimum objective $p$ expressed as a fraction, the allowed miss fraction is $1-p$. Use the [whole-request formula](#reusable-knowledge-for-comparing-targets) to compute the allowance. Let $B$ be that allowance and $M=N-G$ be actual misses.

$$
B = \lfloor N(1-p) \rfloor
\qquad
M = N-G
$$

For $B>0$, report budget consumption as $100M/B$ percent. Exactly 100% consumes the full allowance. Any higher value exceeds it. If $B=0$, report the miss count directly. Division by zero gives no useful percentage. A small group can have a zero allowance even when $p<1$.

**Transfer example:** Suppose a batch has 50 eligible exports and the target is at least 96%. Two misses are allowed. Three misses use 150% of that batch’s allowance. A live service uses its own objective and reporting period. See [Google SRE Book · Defining Objectives](https://sre.google/sre-book/service-level-objectives/#defining-objectives-q8sGIbuV) for the relationship between an objective, its window and the error budget.

#### Service level vocabulary

**Learner glossary.** The earlier [service indicators table](#service-levels-and-request-outcomes) defines these terms in plain English.

| English | Portuguese |
|---|---|
| Service Level Indicator | Indicador de nível de serviço |
| Service Level Objective | Objetivo de nível de serviço |
| Eligible Event | Evento elegível |
| Good Event | Evento que atende aos critérios |
| Bad Event | Evento que não atende aos critérios |
| Numerator | Numerador |
| Denominator | Denominador |
| Success Conditions | Condições de sucesso |
| Error Budget | Margem de falhas permitidas |
| Timeout | Tempo limite |
| Retry | Nova tentativa |
| Incomplete Response | Resposta incompleta |
| Terminal State | Estado terminal |
| Deadline | Prazo limite |

### Score one run

**Stage 3 · Activity 7 · 20 minutes including review.** Read [Google SRE Workbook · Implementing SLOs](https://sre.google/workbook/implementing-slos/#what-to-measure-using-slis), **What to Measure: Using SLIs**. Read through the first two examples. Compare the events with the [client measurement](../../projects/stripe-webhook-assistant/project-spec.md#response-latency).

#### Reusable Knowledge for request outcomes

**Concept:** A user operation can have several internal attempts. Its final result contributes one event to the user-facing indicator.

**Why:** A reply can arrive quickly while leaving the task unfinished.

**How:** Compare visible completion with the time rule. Count one user event and trace the internal attempts separately.

**Example:** A photo application displays a message in a fraction of a second. A reviewer still needs to know whether the photo was saved.

**Key Takeaway:** Choose the counting unit and the eligible group before you inspect the outcomes.

**Physical notebook:** Add the submission count and the internal attempt count beside your six rows. Explain why they differ.

**Independent exercise · Simulated outcomes.** Use the [draft proposal](../journal/chapter-01/03-abstention-and-latency.md#failed-delivery-latency-proposal) for practice. At least 95% of eligible requests must deliver a usable answer in **strictly under 5 seconds**. The 20 warm-up requests are already excluded. All 100 measured submissions require an answer with citations. Each row is a separate group. Times run from the original submission to the event described.

| Outcome | Submissions | Denominator | Numerator | Reason |
| --- | ---: | ---: | ---: | --- |
| Complete answer and citations visible before 5 s | 93 | — | — | — |
| Complete answer and citations visible at exactly 5 s | 2 | — | — | — |
| HTTP 500 at 800 ms, no answer | 2 | — | — | — |
| Client times out at 8 s with no visible answer | 1 | — | — | — |
| Answer visible at 3 s, required citations never appear | 1 | — | — | — |
| First attempt fails at 1 s. One automatic retry produces the full answer and citations at 4.8 s from original submission | 1 | — | — | — |

**One submission:** Choose a counting unit and explain it. For each row, record the counts entering the denominator and numerator with a short reason. Explain how the retry affects the count and timer. Calculate the unrounded share and justify a pass or fail under your proposed policy. Account for all original submissions and the extra attempt. State whether the 8 s timeout and the 5 s objective serve the same purpose.

After submitting your first attempt, review the [six decisions and original answers](../journal/chapter-01/03-abstention-and-latency.md#simulated-benchmark-run), [retry sequence](../journal/chapter-01/03-abstention-and-latency.md#retry-timeline) and [local assessment](../journal/chapter-01/assessments.md#latency-run-review). Compare the [draft scoring rule](../../projects/stripe-webhook-assistant/project-spec.md#proposed-run-scoring) with the user experience before approving any rule.

### Final specification review

**Chapter 1 · Step 4 · Stage 3 · Activity 8 · 10 minutes.** Review Practice Task 1 as one deliverable. The [specification](../../projects/stripe-webhook-assistant/project-spec.md) is the source for the proposed decisions. The [local evidence review](../journal/chapter-01/assessments.md#final-specification-review) checks the deliverables without claiming official completion.

#### Reusable Knowledge for specification review

**Concept:** A specification is ready for review when another engineer can tell who it serves, what to test and how to decide whether it passed.

**Why:** A result for one workload can be easy to overgeneralize.

**How:** Match each requirement to a document section, check its denominator and scope, and explain what remains uncertain. Separate the initial design from execution evidence.

**Example:** A measured search time for a single region supports a claim about that region. Other regions may need their own baseline.

**Key Takeaway:** Make the promise only as broad as the evidence.

**Physical notebook:** Add one line under the earlier timer. Write which group the proposed latency rule covers, why and one decision still needed before a real run.

**Final check · One submission.** Read [User and problem](../../projects/stripe-webhook-assistant/project-spec.md#user-and-problem), [User question categories](../../projects/stripe-webhook-assistant/project-spec.md#user-question-categories), the [initial success criteria](../../projects/stripe-webhook-assistant/project-spec.md#initial-success-criteria) and the [open decisions](../../projects/stripe-webhook-assistant/project-spec.md#success-criteria-to-define). Then close the notes. In your own words:

1. Name the user, problem, corpus size, five question categories and one request outside the scope.
2. Explain the proposed retrieval, citation, abstention and latency checks. Give one example of a critical failure that overrides an average.
3. Defend or revise the proposed latency rule. What does the chosen workload cover? How should missing records, invalid warm-up, interrupted runs and required abstentions affect the decision? Separate your proposed test policy from the settings that need implementation evidence.

Send one short explanation for review. The mentor will check each decision before recording any validated proposal. Practice Task 1 remains open during this review.

## Apply it to the project

Review the [success criteria](../../projects/stripe-webhook-assistant/project-spec.md#initial-success-criteria) against the [open latency decisions](../../projects/stripe-webhook-assistant/project-spec.md#success-criteria-to-define). The [proposed sample](../../projects/stripe-webhook-assistant/project-spec.md#proposed-latency-sample) covers one question category. The [proposed question mix](../journal/chapter-01/03-abstention-and-latency.md#proposed-workload-distribution) is synthetic. The [test conditions](../../projects/stripe-webhook-assistant/project-spec.md#proposed-test-conditions) describe a proposed warm baseline. The [numerical proposal and scoring rules](../../projects/stripe-webhook-assistant/project-spec.md#proposed-run-scoring) await [Activity 8](#final-specification-review). The [project overview](../../projects/README.md) shows the design deliverables and the next planned tasks.

[Worked simulation](../journal/chapter-01/03-abstention-and-latency.md#simulated-benchmark-run) · [Local review](../journal/chapter-01/assessments.md#latency-run-review) · [Project draft](../../projects/stripe-webhook-assistant/project-spec.md) · [Reading sources](README.md#reading-sources)

[← Lesson 4](04-evaluation-fundamentals.md) · [Handbook](../README.md) · [Chapter 1](README.md) · [Project review →](../../projects/README.md)
