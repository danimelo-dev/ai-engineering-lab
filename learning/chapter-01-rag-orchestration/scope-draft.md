# Stripe Webhook Assistant — Scope Draft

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

## Success criteria to define

- Retrieval usefulness
- Citation correctness
- Behavior when the available evidence is insufficient
- Response latency
