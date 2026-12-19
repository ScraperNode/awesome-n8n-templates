# Daily High-Salary Tech & AI Job Alerts from 125+ Direct ATS Boards (Greenhouse, Ashby, Lever, SmartRecruiters)

> [HR & Recruiting](../)

## Description

Skip stale job aggregators and login walls. This scheduled workflow queries official public company ATS JSON APIs (**Greenhouse, Ashby, Lever, and SmartRecruiters**) across **125+ live-verified tech, AI, fintech, and cloud companies (22,400+ open roles)** — or any custom company list — every morning at 8 AM, filters by sector, keywords, remote flag, minimum USD salary, and recency, and formats a ready-to-send Markdown digest with direct `applyUrl` links for Slack, Telegram, Email, or Notion.

Uses only built-in core n8n nodes (**Schedule Trigger**, **HTTP Request**, **Code**) so it runs seamlessly on both **n8n Cloud** and **self-hosted n8n** with zero community node installs.

## How It Works

1. **Daily 8 AM Schedule**: Triggers automatically every morning (or run manually via Test Workflow).
2. **Fetch Direct ATS Jobs (HTTP Request)**: Calls the pure-HTTP [ATS Career Site Jobs API](https://apify.com/dreamy_dobsonfly/apify-ats-jobs-api) Actor (`run-sync-get-dataset-items`) with configurable `sectors`, `keywords`, `remoteOnly`, `minSalaryUsd`, `postedWithinDays`, or specific `companies` (`$1.50 / 1,000 matched jobs`, `$0` startup fee, `$0` empty searches; Apify's free `$5/mo` tier covers ~3,300 jobs/month).
3. **Build Daily Digest (Code)**: Formats matched roles with company, ATS source, title, parsed salary range, location/workplace type, and direct company `applyUrl` into a clean `markdownDigest` field ready for Slack, Telegram, Notion, or Google Sheets.

## Setup (1 Minute)

1. Import `workflow.json` into n8n.
2. Open **Fetch Direct ATS Jobs (Apify)** and replace `YOUR_APIFY_TOKEN` in the `Authorization` header with your Apify Personal API Token.
3. Attach your preferred Slack, Telegram, Email, or Notion node after **Build Daily Digest**.

## Resources

- Live Actor on Apify Store: https://apify.com/dreamy_dobsonfly/apify-ats-jobs-api
- Full 125-Company Public ATS Directory: https://github.com/sanfeng666/apify-ats-jobs-api/blob/main/DIRECTORY.md
- Live 1-click Example (Remote $180k+): https://apify.com/dreamy_dobsonfly/apify-ats-jobs-api/examples/remote-180k-tech-jobs-across-125-companies
- Open-Source Repo & MCP Config: https://github.com/sanfeng666/apify-ats-jobs-api
