# AI Lead Qualification & Hot-Lead Slack Router (Zero-Apify, MIT)

Normalizes inbound webhook leads, distinguishes corporate vs. free-mail domains, scores BANT intent via any OpenAI-compatible JSON endpoint (`$env.OPENAI_API_KEY`), alerts Slack (`$env.SLACK_WEBHOOK_URL`) when `score >= 75`, and returns structured JSON via `Respond to Webhook`.

- **MIT Repo & CLI Validator (`n8n-vault`):** https://github.com/bugkerb/n8n-ai-ops-vault
- **Interactive Browser Validator:** https://n8n-ai-ops-vault.pages.dev
