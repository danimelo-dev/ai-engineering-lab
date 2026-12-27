# 02 · Which questions belong in this project?

[← Lesson 1](01-rag-fundamentals.md) · [Handbook](../README.md) · [Chapter 1](README.md) · [Lesson 3 →](03-rag-orchestration.md)

**8 minutes · After lesson 1.** Decide which requests belong in a documentation assistant and identify a source that can support a specific claim.

A developer debugging a missed event wants to know whether another delivery is likely. A designer choosing a checkout layout has a different task. Both work with payments, but only one task belongs in this assistant.

## Draw the boundary

Read the [user and problem](../../projects/stripe-webhook-assistant/project-spec.md#user-and-problem). A webhook endpoint is a URL on the developer's server that receives events. Our assistant can explain delivery rules. To establish whether one specific event arrived, a developer would need delivery records or application logs.

| Request | Evidence needed | Decision |
| --- | --- | --- |
| Explain the retry policy | Published delivery rules | Answer from the relevant passage. |
| Confirm receipt of my event yesterday | An event record | Explain the evidence gap. |
| Design my checkout page | A different user task | Outside the project's scope. |

## Choose a corpus

A **corpus** is the collection available to search. The reading list teaches us how to build the application. The corpus contains material the application can use to answer users.

1. Pick one [question category](../../projects/stripe-webhook-assistant/project-spec.md#user-question-categories). Write down the facts a developer needs to act.
2. Find a candidate in the [30-page catalog](../../projects/stripe-webhook-assistant/corpus-sources.md). One page counts once, even when it has several sections. Later, search may return multiple passages from that page.
3. Check the exact passage and its conditions. Read [Stripe — Automatic retries](https://docs.stripe.com/webhooks#automatic-retries). Compare the live and sandbox rules. Record any missing evidence.

## Try it on paper

In three minutes, classify “How do retries work?” and “Which retry reached my server?” Write the evidence needed for each and state one system boundary.

<details>
<summary>Review the boundary</summary>

The first question calls for documentation and may need an environment. The second requires a record of a particular delivery. Only the first can be answered from this corpus alone.

</details>

## Reusable Knowledge

**Concept:** Scope defines the promises a system can make with its available evidence.

**Why:** A specific outcome needs evidence of what happened.

**How:** Pair each user task with an evidence source and an excluded request.

**Example:** A shipping policy gives delivery estimates. A tracking scan shows where a parcel went.

**Key Takeaway:** Check whether the system can observe the fact the user wants.

**Physical notebook:** Write “policy or event record?” next to the user → evidence sketch.

## Apply it to the project

Check the [proposed corpus](../../projects/stripe-webhook-assistant/project-spec.md#corpus) against the five question categories. Verify a passage yourself before marking a question covered. The catalog is a proposal awaiting ingestion.

[Study record](../journal/chapter-01/01-rag-and-scope.md#rag-project-scope) · [Scope check](../../projects/stripe-webhook-assistant/project-spec.md#user-question-categories) · [Assessment history](../journal/chapter-01/assessments.md) · [Project draft](../../projects/stripe-webhook-assistant/project-spec.md) · [Reading sources](README.md#reading-sources)

[← Lesson 1](01-rag-fundamentals.md) · [Handbook](../README.md) · [Chapter 1](README.md) · [Lesson 3 →](03-rag-orchestration.md)
