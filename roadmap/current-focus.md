# Current focus

[Chapter 1 reading guide](../learning/chapter-01-project-scope-service-boundaries-and-rag-orchestration/README.md) · [Handbook](../learning/README.md)

Chapter 1 — Project Scope, Service Boundaries, and RAG Orchestration.

The [scope draft](../projects/stripe-webhook-assistant/project-spec.md) defines the Stripe Webhook Assistant, a proposed corpus of 30 public documentation pages, and five user question categories.

## Resume here — Step 4: Set measurable targets

The learner justified the [insufficient-evidence target](../projects/stripe-webhook-assistant/project-spec.md#abstention), including the impact of a single unclear refusal. The [assessment](../learning/journal/chapter-01/assessments.md#step-4--correct-abstention-rate) records a local pass for this decision.

The learner [passed the unnecessary refusal limit review](../learning/journal/chapter-01/03-abstention-and-latency.md#my-initial-refusal-limit). The proposed limit is one refusal per 20 fully answerable questions (5%).

The learner [passed the partial-evidence scenario](../learning/journal/chapter-01/assessments.md#step-4--partial-evidence). The [scoring rule](../projects/stripe-webhook-assistant/project-spec.md#partial-evidence) counts each response once.

The learner [justified the partial-answer target](../learning/journal/chapter-01/assessments.md#step-4--correct-partial-answer-rate). The [scope draft](../projects/stripe-webhook-assistant/project-spec.md#abstention) now covers all three evidence groups.

The learner [justified the latency boundaries](../learning/journal/chapter-01/assessments.md#step-4--response-latency). The [specification](../projects/stripe-webhook-assistant/project-spec.md#response-latency) measures from submission to the complete visible answer with required citations. The illustrated times are hypothetical.

The learner [passed the timing recall exercise](../learning/journal/chapter-01/assessments.md#timing-recall) using a second simulated request.

The learner [passed Stage 2 locally](../learning/journal/chapter-01/assessments.md#p95-latency). The [20 simulated durations](../learning/journal/chapter-01/03-abstention-and-latency.md#stripe-latency-simulation) gave p95 of 4.5 s and a maximum of 9 s. The 5 s limit was a practice example.

The learner [passed Stage 3 reading](../learning/journal/chapter-01/assessments.md#latency-target-reading). They [explained](../learning/journal/chapter-01/03-abstention-and-latency.md#my-reading-response) why the shorter Google example depends on shared defaults.

The learner [passed Activity 2 locally](../learning/journal/chapter-01/assessments.md#understanding-the-timer). Their [search timeline](../learning/journal/chapter-01/03-abstention-and-latency.md#simulated-search-timeline) distinguishes server delivery from visible completion and separates a single observation from a group decision.

The learner [passed Activity 3 locally](../learning/journal/chapter-01/assessments.md#comparing-latency-targets). Their [document viewer simulation](../learning/journal/chapter-01/03-abstention-and-latency.md#document-viewer-simulation) shows why the same 98% meets one practice rule and misses another.

The learner [passed the Activity 4 drafting exercise locally](../learning/journal/chapter-01/assessments.md#drafting-a-latency-target). The [first proposal](../learning/journal/chapter-01/03-abstention-and-latency.md#failed-delivery-latency-proposal) covers failed deliveries only. The numerical project target remains open until review of test conditions and acceptance rules. Actual performance and user tolerance remain unmeasured.

The learner [passed Activity 5 locally](../learning/journal/chapter-01/assessments.md#choosing-a-test-sample). Their [paper exercise](../learning/journal/chapter-01/03-abstention-and-latency.md#sample-size-exercise) assumes all requests finish. The [draft run](../projects/stripe-webhook-assistant/project-spec.md#proposed-latency-sample) uses 100 failed-delivery requests. The project target remains open.

The learner [passed Activity 6A locally](../learning/journal/chapter-01/assessments.md#choosing-the-question-mix). The [proposed workload](../projects/stripe-webhook-assistant/project-spec.md#proposed-latency-sample) uses 20 candidate questions × 5 submissions across three failed-delivery scenarios. The [original limitation](../learning/journal/chapter-01/03-abstention-and-latency.md#my-justification-and-limitation) ends mid-sentence. Preserve it and append any continuation with attribution.

The learner [passed Activity 6B locally](../learning/journal/chapter-01/assessments.md#reviewing-test-conditions) after [explaining the residual bias](../learning/journal/chapter-01/03-abstention-and-latency.md#my-bias-analysis). The [proposed conditions](../projects/stripe-webhook-assistant/project-spec.md#proposed-test-conditions) describe a warmed single-user baseline. No run has verified cache state or measured live performance.

The learner [passed the Activity 7 reasoning check](../learning/journal/chapter-01/assessments.md#latency-run-review). The [paper simulation](../learning/journal/chapter-01/03-abstention-and-latency.md#simulated-benchmark-run) failed under the proposed rule. No service was measured. Keep this local result separate from official validation.

**Next action:** Chapter 1 · Step 4 · Stage 3 · [Activity 8 · Final project specification review](../learning/chapter-01-project-scope-service-boundaries-and-rag-orchestration/05-success-criteria.md#final-specification-review) · 10 minutes. The mentor has checked [the draft evidence](../projects/stripe-webhook-assistant/project-spec.md#practice-task-1-review). Ask for one cumulative explanation of scope, the four checks and a defense or revision of the latency rule. Include how to treat an incomplete run and required abstentions. Preserve the first response and review the rationale before approving a design.

**After review:** Compare the first response with the [assessment criteria](../learning/journal/chapter-01/assessments.md#final-specification-review). Record evidence and unresolved gaps. Keep the [initial latency proposal](../projects/stripe-webhook-assistant/project-spec.md#proposed-run-scoring) provisional until the learner validates the specification. Official changes require authorization.

Practice Task 1 remains open. No live system results have been recorded.
