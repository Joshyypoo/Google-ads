# SETUP-02: Google Ads MCP Server

**Prerequisite:** SETUP-01 complete (credentials.json + Developer Token)
**Estimated time:** 15 minutes
**Result:** Ask Claude about your Google Ads account directly in this chat

---

## What This Does

The Google Ads MCP server connects Claude Code directly to the Google Ads API.
Once set up, you can ask Claude things like:

- "Show me this week's campaign performance"
- "Which keywords have the lowest Quality Score?"
- "What's my CTR trend for the Brand campaign?"
- "Identify any wasted spend from broad match keywords"

Claude will query the API live and respond with real data.

> **Important:** This is read-only. Claude can analyze and recommend — use n8n workflows for actual changes.

---

## Step 1: Install pipx

Open a terminal (PowerShell or Command Prompt):

```powershell
pip install pipx
pipx ensurepath
```

Restart your terminal after running `pipx ensurepath`.

Verify: `pipx --version` should return a version number.

---

## Step 2: Test the MCP Server Locally

Run this to make sure it works before connecting to Claude:

```powershell
$env:GOOGLE_APPLICATION_CREDENTIALS="j:/Coding Projects/Google-Ads-Manager/MCP-CONFIG/credentials.json"
$env:GOOGLE_PROJECT_ID="YOUR_PROJECT_ID"
$env:GOOGLE_ADS_DEVELOPER_TOKEN="YOUR_DEVELOPER_TOKEN"
pipx run --spec git+https://github.com/googleads/google-ads-mcp.git google-ads-mcp
```

First run will download packages. It should start a server without errors.
Press `Ctrl+C` to stop it.

---

## Step 3: Add to Claude Code MCP Settings

Open your Claude Code MCP config file. In Claude Code, run:
```
/mcp
```
This shows your current MCP servers. To edit the config file directly:

**Config file location:** `C:/Users/YOUR_USERNAME/.claude/settings.json`

Add the `google-ads-mcp` block inside the `mcpServers` object:

```json
{
  "mcpServers": {
    "google-ads-mcp": {
      "command": "pipx",
      "args": [
        "run",
        "--spec",
        "git+https://github.com/googleads/google-ads-mcp.git",
        "google-ads-mcp"
      ],
      "env": {
        "GOOGLE_APPLICATION_CREDENTIALS": "j:/Coding Projects/Google-Ads-Manager/MCP-CONFIG/credentials.json",
        "GOOGLE_PROJECT_ID": "YOUR_PROJECT_ID",
        "GOOGLE_ADS_DEVELOPER_TOKEN": "YOUR_22_CHAR_DEVELOPER_TOKEN",
        "LOGIN_CUSTOMER_ID": "YOUR_MCC_ID"
      }
    }
  }
}
```

> Remove the `LOGIN_CUSTOMER_ID` line if you don't have a Manager (MCC) account.

The full config snippet is also in `MCP-CONFIG/mcp-setup.json`.

---

## Step 4: Restart Claude Code

Close and reopen Claude Code completely. The MCP server loads at startup.

---

## Step 5: Verify It Works

In a new Claude Code conversation, ask:
```
List my Google Ads accounts
```

Claude should respond with your account names and IDs pulled live from Google Ads.

If it works, try:
```
Show me campaign performance for the last 7 days
```

---

## OAuth First-Time Flow

The first time Claude calls the MCP server, a browser window may open asking you to authorize access. Sign in with the Google account linked to your Ads account and click **Allow**.

The token will be cached locally — you won't need to do this again.

---

## Troubleshooting

**"pipx not found":** Run `pipx ensurepath` and restart your terminal.

**"No module named google":** First run downloads dependencies — may take 30-60 seconds. Wait and retry.

**"The caller does not have permission":** Your Developer Token may be in test mode or the OAuth scope wasn't added during consent screen setup.

**MCP not loading in Claude Code:** Check that the JSON in settings.json is valid (no trailing commas, proper nesting).

---

**Next:** [SETUP-03-Google-Sheets.md](SETUP-03-Google-Sheets.md)
