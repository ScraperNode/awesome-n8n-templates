# Webhook Replay Dead-Letter Queue (DLQ) & HMAC-SHA256 Verifier

Free MIT-licensed n8n workflow template for verifying incoming webhook signatures (Stripe, GitHub, Shopify, or generic HMAC-SHA256), validating timestamps to prevent replay attacks, routing failed deliveries to a Dead-Letter Queue (DLQ), and replaying failed payloads with exponential backoff.

- **Source & CLI Validator:** [mheci/n8n-webhook-dlq-starter](https://github.com/mheci/n8n-webhook-dlq-starter)
- **License:** MIT
