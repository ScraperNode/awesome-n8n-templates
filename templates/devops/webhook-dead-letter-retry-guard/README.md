# Webhook HMAC Guard & Dead-Letter Alert (Zero-Apify, MIT)

Verifies `X-Webhook-Signature` using timing-safe HMAC-SHA256 (`$env.WEBHOOK_SIGNING_SECRET`), derives deterministic `X-Idempotency-Key`, forwards downstream with `continueOnFail: true`, and fires a Telegram ops alert + `202` response on delivery failure.

- **MIT Repo & CLI Validator (`n8n-vault`):** https://github.com/bugkerb/n8n-ai-ops-vault
- **Interactive Browser Validator:** https://n8n-ai-ops-vault.pages.dev
