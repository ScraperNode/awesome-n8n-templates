# Enrich B2B Domains with Verified Email, MX/DMARC & Tech Stack (Pure-HTTP Apify)

> [Lead Generation & Enrichment](../)

## Description

Automatically turn any list of company domains or website URLs (from Google Maps Scraper, Apollo exports, Google Sheets, or Airtable) into clean CRM-ready rows with **de-obfuscated contact emails, phone numbers, social links, RFC 7505 / RFC 5321 DNS MX/SPF/DMARC routing intelligence, and 100+ HTML + DNS TXT tech stack detections** in a single pure-HTTP call.

Uses only built-in core n8n nodes (**Manual Trigger**, **Set**, **HTTP Request**, **IF**, **Code**) so it imports cleanly on both **n8n Cloud** and **self-hosted n8n** with zero community node installation.

## How It Works

1. **Sample Domains Input**: Supplies a batch of domains (`apify.com`, `supabase.com`, `allbirds.com`, `posthog.com`) — swap this node for Google Sheets, HubSpot, Airtable, or an upstream Google Maps Scraper run.
2. **Enrich Domains via Apify (HTTP Request)**: Calls the pure-HTTP [Website Contact, Email, Phone & Tech Stack Enricher](https://apify.com/dreamy_dobsonfly/apify-domain-enricher) Actor (`run-sync-get-dataset-items`) to crawl `/contact`, `/about`, `/team`, `/imprint`, and `/careers`, decode Cloudflare `data-cfemail` addresses, run native DNS MX/SPF/DMARC + TXT SaaS lookups, and fingerprint 100+ technologies (`$2.50 / 1,000 enriched domains`, `$0` for unreachable/blocked sites; Apify's free `$5/mo` tier covers ~2,000 domains/month).
3. **Filter Valid MX + Email (IF)**: Keeps only leads where `hasValidMx === true` and `primaryEmail` is populated.
4. **Format CRM / Sheet Row (Code)**: Normalizes `companyName`, `primaryEmail`, `allEmails`, `phones`, `emailProvider` (`Google Workspace`, `Microsoft 365`, etc.), `dmarcPolicy`, `linkedin`, `ecommerce`, `cms`, and `topTechnologies` ready to append into Google Sheets, HubSpot, or Slack.

## Setup (1 Minute)

1. Import `workflow.json` into n8n.
2. Open the **Enrich Domains via Apify** node and replace `YOUR_APIFY_TOKEN` in the `Authorization` header with your Apify Personal API Token.
3. Click **Test workflow** to inspect sample enriched output, then connect your Google Sheets / CRM output node.

## Resources

- Live Actor on Apify Store: https://apify.com/dreamy_dobsonfly/apify-domain-enricher
- Live 1-click Example (B2B SaaS): https://apify.com/dreamy_dobsonfly/apify-domain-enricher/examples/b2b-saas-email-mx-tech-stack-enricher
- Open-Source Repo & MCP Config: https://github.com/sanfeng666/apify-domain-enricher
