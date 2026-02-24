# Google Ads Manager

AI-powered Google Ads management using Claude + n8n.

---

## Architecture

```
You ──── Claude Code (this chat)
              │
              ├── Google Ads MCP Server  ──── Google Ads API (READ)
              │         └── Live reports, analysis, optimization advice
              │
              └── n8n Webhooks  ──────────── Google Ads API (WRITE)
                        ├── Pause/Enable campaigns
                        ├── Change budgets & bids
                        ├── Build new campaigns
                        ├── Weekly auto-reports → Google Sheets
                        └── Daily anomaly alerts → Telegram
```

---

## Setup Order

1. [SETUP-01: Google Ads API](../SETUP-GUIDES/SETUP-01-Google-Ads-API.md) — Developer Token + OAuth2 credentials
2. [SETUP-02: MCP Server](../SETUP-GUIDES/SETUP-02-MCP-Server.md) — Connect Claude to your account
3. [SETUP-03: Google Sheets](../SETUP-GUIDES/SETUP-03-Google-Sheets.md) — Report storage
4. [SETUP-04: Telegram Bot](../SETUP-GUIDES/SETUP-04-Telegram-Bot.md) — Alerts + notifications
5. [SETUP-05: Install Workflows](../SETUP-GUIDES/SETUP-05-Install-Workflows.md) — Import n8n workflows

---

## Workflows

| File | Trigger | What it does |
|------|---------|-------------|
| WORKFLOW-01-Execute-Mutation.json | Webhook | Pause/enable campaigns, change budgets |
| WORKFLOW-02-Campaign-Builder.json | Webhook | Build new campaigns with Claude-generated structure |
| WORKFLOW-03-Scheduled-Weekly-Report.json | Monday 8AM | Pull 7-day data → Google Sheets + Telegram summary |
| WORKFLOW-04-Performance-Monitor.json | Weekdays 6PM | Check for budget/CPC/CTR anomalies → Telegram alert |

---

## Credentials Needed

| Credential | Used by |
|-----------|---------|
| Google Ads Developer Token | MCP server + all workflows |
| Google Cloud credentials.json | MCP server |
| Google Ads OAuth2 (n8n) | All 4 workflows |
| Google Sheets OAuth2 (n8n) | WORKFLOW-03 |
| Telegram Bot Token | WORKFLOW-01, 02, 03, 04 |
| Anthropic API Key | WORKFLOW-02, 03 |

---

## Environment Variables (n8n)

```
GOOGLE_ADS_CUSTOMER_ID   = 10-digit customer ID (no dashes)
GOOGLE_SHEETS_ID         = Sheet ID from URL
TELEGRAM_CHAT_ID         = Your personal Telegram chat ID
```

---

## How to Use

### Asking Claude for reports (via MCP, no n8n):
Just ask in this chat:
- "Show me campaign performance this week"
- "Which keywords have quality score below 5?"
- "Compare this week vs last week spend"
- "Where am I wasting money?"

### Making changes (via n8n webhooks):
Tell Claude what you want done and provide the webhook URLs — Claude will call n8n to execute:
- "Pause the Retargeting campaign" → Claude calls WORKFLOW-01
- "Build a new campaign for [product]" → Claude calls WORKFLOW-02

### Webhook URLs (fill in after SETUP-05):
```
Mutation URL:       _______________________________________________
Campaign Build URL: _______________________________________________
```

---

## File Structure

```
Google-Ads-Manager/
├── MCP-CONFIG/
│   ├── mcp-setup.json          ← MCP config snippet for Claude settings
│   └── credentials.json        ← OAuth2 file (generated in SETUP-01, not committed to git)
├── WORKFLOWS/
│   ├── WORKFLOW-01-Execute-Mutation.json
│   ├── WORKFLOW-02-Campaign-Builder.json
│   ├── WORKFLOW-03-Scheduled-Weekly-Report.json
│   └── WORKFLOW-04-Performance-Monitor.json
├── SETUP-GUIDES/
│   ├── SETUP-01-Google-Ads-API.md
│   ├── SETUP-02-MCP-Server.md
│   ├── SETUP-03-Google-Sheets.md
│   ├── SETUP-04-Telegram-Bot.md
│   └── SETUP-05-Install-Workflows.md
└── DOCUMENTATION/
    ├── GOOGLE-ADS-MANAGER-README.md  ← this file
    └── CLAUDE-COMMANDS-GUIDE.md
```

---

## References

- [Google Ads MCP Server GitHub](https://github.com/googleads/google-ads-mcp)
- [Google Ads API Docs](https://developers.google.com/google-ads/api/docs/start)
- [GAQL Query Builder](https://developers.google.com/google-ads/api/fields/v17/overview_query_builder)
- [n8n Google Ads Node Docs](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.googleads/)
