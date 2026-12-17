# 🧾 Webhook Order to Branded Tax Invoice PDF & Email Delivery

> 🧾 [Invoice Processing](../)

## Description

Turns incoming Stripe, Shopify, or custom webhook order payloads into print-ready A4 PDF tax invoices via the [Onyxcine PDF API](https://onyxcine.com/pdf) (or self-hosted/native [n8n-nodes-onyxcine-pdf](https://github.com/THANGHYPER/n8n-nodes-onyxcine-pdf)), validates every line item before consuming render credits, and emails the attached PDF invoice cleanly without running headless Chromium or Gotenberg containers.

## Node by Node

### 1) Order Paid Webhook (`n8n-nodes-base.webhook`)
- Accepts JSON order payloads (`customerEmail`, `customerName`, `items[]`, optional `brandName`, `invoiceNumber`, `taxRate`, `discount`, `currency`).

### 2) Normalize & Validate Order (`n8n-nodes-base.code`)
- Validates `customerEmail`, line item quantities/unit prices, sets UTC `issueDate` and `+14`-day `dueDate`, and formats the JSON template payload.

### 3) Order Payload Valid? (`n8n-nodes-base.if`)
- Routes malformed payloads to `Respond 400 Invalid Order` before making any API call.

### 4) Render Tax Invoice PDF (`n8n-nodes-base.httpRequest`)
- Calls `https://onyxcine.com/api/v1/pdf` using native n8n **Generic Bearer Auth** (`httpBearerAuth`) credentials (safe for n8n `2.x` `N8N_BLOCK_ENV_ACCESS_IN_NODE` and n8n Cloud) and outputs binary `invoicePdf`.

### 5) Email Invoice PDF to Customer (`n8n-nodes-base.emailSend`)
- Attaches `invoicePdf` directly via SMTP (swap anytime for Gmail, Google Drive archive, or Slack alerts) and returns an HTTP `200` JSON receipt.
