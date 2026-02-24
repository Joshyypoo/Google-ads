# SETUP-03: Google Sheets

**Estimated time:** 15 minutes
**Result:** Spreadsheet to store weekly reports and optimization logs

---

## Step 1: Create the Spreadsheet

1. Go to [sheets.google.com](https://sheets.google.com)
2. Click **+ Blank spreadsheet**
3. Name it: `Google Ads Manager — Reports`
4. Note the **Sheet ID** from the URL:
   `https://docs.google.com/spreadsheets/d/THIS_IS_YOUR_SHEET_ID/edit`

---

## Step 2: Create These Tabs

Right-click the default "Sheet1" tab and rename it, then add the rest:

| Tab Name | Purpose |
|----------|---------|
| `Weekly Reports` | Weekly performance summaries (written by WORKFLOW-03) |
| `Campaign Performance` | Per-campaign metrics over time |
| `Keyword Performance` | Keyword-level data |
| `Optimization Log` | Record of changes made (for reference) |

---

## Step 3: Set Up the Weekly Reports Tab

Add these column headers in row 1 of the `Weekly Reports` tab:

```
report_date | campaign | status | impressions | clicks | cost_usd | conversions | avg_cpc | ctr
```

Leave the rest blank — n8n will fill it in automatically.

---

## Step 4: Set Up the Optimization Log Tab

Add these column headers in row 1 of the `Optimization Log` tab:

```
date | action | campaign | detail | before_value | after_value | triggered_by
```

Manually log changes here when you execute mutations via Claude/n8n.

---

## Step 5: Connect Google Sheets to n8n

### Option A: OAuth2 (Recommended)

1. In n8n, go to **Settings → Credentials → + Add Credential**
2. Search for `Google Sheets OAuth2 API`
3. Follow the OAuth flow — sign in with the Google account that owns the sheet
4. Name the credential: `Google Sheets - Ads Manager`

### Option B: Service Account

1. In Google Cloud Console → **IAM & Admin → Service Accounts**
2. Create a new service account: `n8n-sheets-writer`
3. Grant role: **Editor** on the project
4. Create a JSON key and download it
5. Share your Google Sheet with the service account email (find it in Service Accounts list)
6. In n8n, create a `Google Sheets Service Account` credential using the JSON file

---

## Step 6: Set the Environment Variable

In your n8n instance, add this environment variable:

```
GOOGLE_SHEETS_ID = [your sheet ID from Step 1]
```

Or update it directly in the `Write to Google Sheets` node in WORKFLOW-03.

---

## Troubleshooting

**"Unable to find sheet":** Make sure the tab name in n8n matches exactly (case-sensitive): `Weekly Reports`

**"Permission denied":** The OAuth account or service account must have edit access to the sheet.

**Data going to wrong columns:** The n8n Google Sheets node maps columns by header name. Make sure row 1 headers match exactly.

---

**Next:** [SETUP-04-Telegram-Bot.md](SETUP-04-Telegram-Bot.md)
