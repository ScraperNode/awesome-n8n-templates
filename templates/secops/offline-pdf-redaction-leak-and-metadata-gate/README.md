# 🔒 Offline PDF Redaction Leak & Metadata Gate

> 🔒 [SecOps & Security Automation](../)

## Description

Audit local PDFs offline in self-hosted n8n before RAG indexing or external distribution to block fake black-box redactions (where a black rectangle hides sensitive text without deleting the underlying text stream), residual `/Info` & XMP metadata, and multiple `%%EOF` incremental-save revisions.

### Key Features

- **Built-in n8n nodes only**: Uses Webhook, Code (`spawnSync` with strict `PDF_AUDIT_ROOT` path boundary validation and no shell interpolation), IF, and Respond to Webhook.
- **Zero credentials & zero file uploads**: Runs the MIT-licensed, zero-dependency [`@sophon-llc/sophon-mcp`](https://github.com/Sophon-LLC/sophon-mcp) CLI (`sophon-pdf-audit`) locally on Node.js 20+.
- **Deterministic HTTP 200 / 422 gate**: Returns `200 passed` or `422 blocked` with structured JSON findings so downstream RAG pipelines or alerting nodes can quarantine risky files.

### Quick Setup

1. Import `workflow.json` into your self-hosted n8n instance (Node.js `>= 20`).
2. Set the `PDF_AUDIT_ROOT` environment variable (default `/data/incoming`) to the directory containing PDFs allowed for inspection.
3. Send a `POST` request to `/webhook/pdf-redaction-audit` with `{ "path": "contract-redacted.pdf", "fail_on": "high" }`.

### Scope & Limitations

Read-only static byte and single-stage `/FlateDecode` audit only. Does not perform OCR or modify PDFs; pair with [`mat2`](https://0xacab.org/jvoisin/mat2), [`qpdf`](https://github.com/qpdf/qpdf), or [`Dangerzone`](https://dangerzone.rocks/) to remediate flagged files.
