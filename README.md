# Automated GovCon & SEC EDGAR Alert Workflows (n8n)

Free, copy-pasteable **n8n** workflow templates for tracking deduplicated federal contract amendments (SAM.gov) and decoded SEC EDGAR material events (8-K / restatements) without paying $100–$500/month for intelligence portals.

Powered by Pay-Per-Event [Epsilon Knot Systems](https://apify.com/epsilon_knot) Actors on Apify (works on the Apify free tier for pennies per run; no SAM.gov or SEC API key required).

## Included Templates

| Workflow | File | What It Does |
| :--- | :--- | :--- |
| **Daily SAM.gov NAICS → Slack** | [`workflows/sam-gov-daily-naics-slack.json`](workflows/sam-gov-daily-naics-slack.json) | Runs every morning at 8 AM, pulls deduplicated solicitations and line-level amendment diffs (`latest_revision_delta`) for your NAICS prefix, and posts to Slack. |
| **SEC EDGAR 8-K & Restatements → Discord** | [`workflows/sec-edgar-8k-discord.json`](workflows/sec-edgar-8k-discord.json) | Runs every 4 hours for your ticker watchlist, decodes raw 8-K Item codes into plain English, and alerts Discord on new filings or `/A` amendments. |

## 2-Minute Setup

1. Open n8n → **Workflows** → **Import from File** (or paste the raw JSON directly onto the canvas).
2. In the **Fetch** node, replace `YOUR_APIFY_API_TOKEN` with your Apify API token (Settings → Integrations in Apify Console).
3. In the **Alert** node, paste your Slack or Discord incoming webhook URL.
4. Customize `naicsPrefix` (e.g., `"541512"`) or `tickersOrCiks` (e.g., `"NVDA, AMD, PLTR"`) and toggle **Active**.

## Companion Diff-First Data Feeds (Apify & MCP)

- **SAM.gov Deduplicated Changelog:** `epsilon_knot/sam-gov-deduped-changelog`
- **Grants.gov Deduplicated Changelog:** `epsilon_knot/grants-gov-deduped-changelog`
- **Federal Register Rule Diffs:** `epsilon_knot/federal-register-rule-diffs`
- **SEC EDGAR Event Changelog:** `epsilon_knot/sec-edgar-event-changelog`
