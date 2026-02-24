# SETUP-05: Install n8n Workflows

**Prerequisites:** SETUP-01 through SETUP-04 complete
**Estimated time:** 20 minutes
**Result:** All 4 workflows live in n8n, ready to use

---

## Import Order

Import in this order (each depends on credentials being set up first):

| # | File | Trigger | Import First? |
|---|------|---------|---------------|
| 1 | WORKFLOW-04-Performance-Monitor.json | Cron (daily) | Yes — easiest to test |
| 2 | WORKFLOW-03-Scheduled-Weekly-Report.json | Cron (weekly) | Second |
| 3 | WORKFLOW-01-Execute-Mutation.json | Webhook | Third |
| 4 | WORKFLOW-02-Campaign-Builder.json | Webhook | Last |

---

## How to Import

For each workflow file:

1. Open n8n → **Workflows → + New**
2. Click the **...** menu (top right) → **Import from file**
3. Select the `.json` file from `WORKFLOWS/`
4. The workflow will open in the editor

---

## Credential Assignment

After importing each workflow, assign credentials to the nodes that need them:

### WORKFLOW-04 and WORKFLOW-03
| Node | Credential |
|------|-----------|
| Fetch Today's Performance | Google Ads OAuth2 |
| Fetch Campaign Performance | Google Ads OAuth2 |
| Fetch Keyword Performance | Google Ads OAuth2 |
| Write to Google Sheets | Google Sheets OAuth2 |
| Claude: Analyze Performance | Anthropic API |
| Send Telegram Alert / Report | Telegram - Ads Manager Bot |

### WORKFLOW-01 (Execute Mutation)
| Node | Credential |
|------|-----------|
| Pause Campaign | Google Ads OAuth2 |
| Enable Campaign | Google Ads OAuth2 |
| Update Budget | Google Ads OAuth2 |
| Send Telegram Confirmation | Telegram - Ads Manager Bot |

### WORKFLOW-02 (Campaign Builder)
| Node | Credential |
|------|-----------|
| Claude: Generate Campaign Structure | Anthropic API |
| Create Campaign | Google Ads OAuth2 |
| Create Ad Groups | Google Ads OAuth2 |
| Send Telegram Confirmation | Telegram - Ads Manager Bot |

---

## Environment Variables to Set in n8n

Go to **Settings → Variables** in n8n and add:

| Variable | Value |
|---------|-------|
| `GOOGLE_ADS_CUSTOMER_ID` | Your 10-digit customer ID (no dashes) |
| `GOOGLE_SHEETS_ID` | Your Google Sheet ID |
| `TELEGRAM_CHAT_ID` | Your Telegram chat ID |

---

## Google Ads OAuth2 Credential Setup in n8n

> The Google Ads OAuth2 credential type in n8n requires a `Developer Token` field.

1. In n8n → **Credentials → + Add Credential**
2. Search `Google Ads`
3. Fill in:
   - Client ID (from your credentials.json)
   - Client Secret (from your credentials.json)
   - Developer Token (from Google Ads API Center)
4. Click **Connect** and complete the OAuth flow
5. Name it: `Google Ads - Main Account`

---

## Testing Each Workflow

### WORKFLOW-04 (Performance Monitor)
1. Click **Execute Workflow** (manual run)
2. Should see API call → anomaly check → Telegram message
3. Check Telegram for either alert or "all clear" message

### WORKFLOW-03 (Weekly Report)
1. Click **Execute Workflow** manually
2. Should see two parallel API calls → transform → Google Sheets write + Claude analysis → Telegram
3. Check your Google Sheet's `Weekly Reports` tab for new rows
4. Check Telegram for the weekly summary

### WORKFLOW-01 (Execute Mutation)
1. Activate the workflow (toggle top right)
2. Copy the webhook URL from the Webhook Trigger node
3. Test with curl or Postman:
   ```json
   POST [webhook-url]
   {
     "action": "pause_campaign",
     "customer_id": "YOUR_CUSTOMER_ID",
     "campaign_id": "customers/YOUR_CUSTOMER_ID/campaigns/CAMPAIGN_ID",
     "campaign_name": "Test Campaign"
   }
   ```
4. Check Telegram for confirmation

### WORKFLOW-02 (Campaign Builder)
1. Activate the workflow
2. Test with a POST to the webhook URL:
   ```json
   {
     "product": "Test product",
     "goal": "Lead generation",
     "daily_budget_usd": 10,
     "customer_id": "YOUR_CUSTOMER_ID"
   }
   ```
3. Campaign will be created **PAUSED** — review in Google Ads before enabling

---

## Activate for Production

Once testing is complete:
1. Toggle each workflow to **Active**
2. WORKFLOW-04: Runs automatically Mon-Fri at 6 PM
3. WORKFLOW-03: Runs automatically every Monday at 8 AM
4. WORKFLOW-01 and WORKFLOW-02: Always listening on their webhook URLs

---

## Getting Webhook URLs

Once a workflow is active, the Webhook Trigger node shows the live URL.
Save these URLs — you'll provide them to Claude so it can trigger mutations.

```
WORKFLOW-01 Webhook: _______________________________________________
WORKFLOW-02 Webhook: _______________________________________________
```

Tell Claude these URLs so it can call them when you ask for mutations.
