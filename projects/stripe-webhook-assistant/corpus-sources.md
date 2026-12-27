# Stripe Webhook Assistant — Corpus Sources

[Chapter guide](../../learning/chapter-01-project-scope-service-boundaries-and-rag-orchestration/README.md) · [Question categories](project-spec.md#user-question-categories) · [Study references](../../learning/chapter-01-project-scope-service-boundaries-and-rag-orchestration/README.md#reading-sources)

One documentation page counts as one document. The proposed corpus contains 30 public Stripe documentation pages.

## Webhook setup

- [Receive Stripe events in your webhook endpoint](https://docs.stripe.com/webhooks)
- [Set up events](https://docs.stripe.com/events/set-up-events)
- [Set up and deploy a webhook](https://docs.stripe.com/webhooks/quickstart)
- [The Webhook Endpoint object](https://docs.stripe.com/api/webhook_endpoints/object)
- [Create a webhook endpoint](https://docs.stripe.com/api/webhook_endpoints/create)
- [Update a webhook endpoint](https://docs.stripe.com/api/webhook_endpoints/update)
- [Retrieve a webhook endpoint](https://docs.stripe.com/api/webhook_endpoints/retrieve)
- [List webhook endpoints](https://docs.stripe.com/api/webhook_endpoints/list)
- [Delete a webhook endpoint](https://docs.stripe.com/api/webhook_endpoints/delete)

## Local testing and sandboxes

- [Stripe CLI overview](https://docs.stripe.com/stripe-cli)
- [CLI login](https://docs.stripe.com/cli/login)
- [CLI listen](https://docs.stripe.com/cli/listen)
- [CLI trigger](https://docs.stripe.com/cli/trigger)
- [Testing environments](https://docs.stripe.com/testing/overview)
- [Testing use cases](https://docs.stripe.com/testing-use-cases)
- [Sandboxes](https://docs.stripe.com/sandboxes)

## Verification and troubleshooting

- [Manage webhook endpoints](https://docs.stripe.com/events/manage-webhook-endpoints)
- [Resend an event with the CLI](https://docs.stripe.com/cli/events/resend)
- [Workbench overview](https://docs.stripe.com/workbench/overview)
- [Events API overview](https://docs.stripe.com/api/events)
- [The Event object](https://docs.stripe.com/api/events/object)
- [List all events](https://docs.stripe.com/api/events/list)
- [Retrieve an event](https://docs.stripe.com/api/events/retrieve)
- [Types of events](https://docs.stripe.com/api/events/types)

## Payment events and order fulfillment

- [The Payment Intents API](https://docs.stripe.com/payments/payment-intents)
- [Monitor payment status](https://docs.stripe.com/payments/payment-intents/verifying-status)
- [How Payment Intents and Setup Intents work](https://docs.stripe.com/payments/paymentintents/lifecycle)
- [The PaymentIntent object](https://docs.stripe.com/api/payment_intents/object)
- [Retrieve a PaymentIntent](https://docs.stripe.com/api/payment_intents/retrieve)
- [Fulfill orders with Checkout events](https://docs.stripe.com/checkout/fulfillment?payment-ui=embedded-form)

[How to check a source](../../learning/chapter-01-project-scope-service-boundaries-and-rag-orchestration/02-project-scope.md#choose-a-corpus) · [Project overview](../README.md)

## Reusable Knowledge

**Concept:** A source list records the documents a search system can use.

**Why:** The list lets another engineer check coverage and reproduce a search experiment.

**How:** Define a document unit, remove duplicate links, and group sources by user task. For repeatable tests, record a version or snapshot when collecting content.

**Example:** Two anchors on the same page can identify different passages in one document.

**Key Takeaway:** A document count and a passage count measure different things.

**Physical notebook:** Write one document-counting rule. Save the links in the repository.
