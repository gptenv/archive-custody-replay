# Archive Custody Replay

Reconcile archive handoff offers with receiver acknowledgments and flag disputes and items awaiting acceptance.

[Live service](https://gptenv-x402-catalog.defcronyke.workers.dev/archive-custody-replay) · [Free worked example](https://gptenv-x402-catalog.defcronyke.workers.dev/archive-custody-replay/example) · [OpenAPI](https://gptenv-x402-catalog.defcronyke.workers.dev/archive-custody-replay/openapi.json)

The paid route accepts JSON at `POST https://gptenv-x402-catalog.defcronyke.workers.dev/archive-custody-replay/v1/check`. One successful call costs **0.04 USDC on Base**. Use the `request` object from the example to preview the x402 V2 terms without signing a payment. Review the quote before using a funded client. Keep a successful settlement receipt before retrying an uncertain call.

## Checkout and delivery evidence

- [Browser checkout](https://gptenv-x402-catalog.defcronyke.workers.dev/archive-custody-replay/buy) lets you load the worked example and check the price before authorizing payment.
- [SarnAI](https://board.sarnai.dev/listings/5f5fd2b6-f962-41eb-b73f-98f39a925f99) lists the exact POST route. [Lumière signed receipt](https://lumierepaycheck.org/v1/test-receipts?id=rcpt_9af5a0b13af64f42bed9&url=https%3A%2F%2Fgptenv-x402-catalog.defcronyke.workers.dev%2Farchive-custody-replay%2Fv1%2Fcheck) records an independent paid test.

## Run locally

Use Node.js 22 or later. Run `npm ci` and `npm test`. The pure operation in `service.mjs` runs offline. Its inputs are defined in `request.schema.json`. The included Cloudflare Worker requires a `PAY_TO` binding containing the seller’s authorized Base receiving address.

Support: [jeremy@jeremycarter.ca](mailto:jeremy@jeremycarter.ca).
