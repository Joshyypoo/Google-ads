# SETUP-01: Google Ads API Credentials

**Estimated time:** 30-45 minutes
**You'll get:** Developer Token + credentials.json (OAuth2)
**Unlocks:** MCP server + all n8n workflows

---

## What You Need

| Item | Where to get it |
|------|----------------|
| Google Ads Developer Token | Google Ads account → Tools → API Center |
| Google Cloud Project | console.cloud.google.com |
| OAuth2 credentials.json | Google Cloud → APIs & Services → Credentials |

---

## Step 1: Get Your Developer Token

1. Sign in to [Google Ads](https://ads.google.com)
2. Click **Tools & Settings** (wrench icon, top right)
3. Under "Setup", click **API Center**
4. Your Developer Token is shown here (22-character string)
5. If you don't see it, click **Apply for access** and select "Basic access"

> **Note:** New accounts start with test token access. Basic access (needed for live data) requires a quick approval form. Apply immediately as it can take a few days.

---

## Step 2: Create a Google Cloud Project

1. Go to [console.cloud.google.com](https://console.cloud.google.com)
2. Click the project dropdown (top bar) → **New Project**
3. Name it something like `google-ads-manager`
4. Click **Create** and wait for it to initialize
5. Note your **Project ID** (shown in the project selector)

---

## Step 3: Enable the Google Ads API

1. In Google Cloud Console, go to **APIs & Services → Library**
2. Search for `Google Ads API`
3. Click it → **Enable**
4. Wait for it to enable (usually 30 seconds)

---

## Step 4: Create OAuth2 Credentials

1. Go to **APIs & Services → Credentials**
2. Click **+ Create Credentials → OAuth client ID**
3. If prompted to configure consent screen:
   - User Type: **External**
   - App name: `Google Ads Manager`
   - Add your email as test user
   - Scopes: add `https://www.googleapis.com/auth/adwords`
4. Back in Credentials → Create OAuth client ID:
   - Application type: **Desktop app**
   - Name: `google-ads-mcp`
5. Click **Create** → **Download JSON**
6. Rename the downloaded file to `credentials.json`
7. Move it to: `j:/Coding Projects/Google-Ads-Manager/MCP-CONFIG/credentials.json`

---

## Step 5: Get Your Customer ID

1. In Google Ads, look at the top right — your account number (format: XXX-XXX-XXXX)
2. Remove the dashes — this is your `customer_id` (10 digits)
3. If you have a Manager (MCC) account, note BOTH:
   - The MCC account ID → `LOGIN_CUSTOMER_ID`
   - The sub-account ID you want to manage → `customer_id`

---

## Step 6: Save Your Values

Fill these in for later steps:

```
GOOGLE_ADS_DEVELOPER_TOKEN = _______________________ (22 chars)
GOOGLE_PROJECT_ID          = _______________________ (e.g. google-ads-manager-123456)
GOOGLE_ADS_CUSTOMER_ID     = _______________________ (10 digits, no dashes)
LOGIN_CUSTOMER_ID          = _______________________ (MCC only, else leave blank)
```

---

## Troubleshooting

**"Access denied" errors:** Your Developer Token may still be in test mode. Check API Center in Google Ads.

**"OAuth2 consent screen" error:** Make sure you added your Google account as a test user in the consent screen configuration.

**"Customer not found":** Double-check your Customer ID has no dashes and is the correct sub-account (not the MCC if you have one).

---

**Next:** [SETUP-02-MCP-Server.md](SETUP-02-MCP-Server.md)
