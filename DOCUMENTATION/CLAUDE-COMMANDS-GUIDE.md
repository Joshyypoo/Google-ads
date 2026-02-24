# Claude Commands Guide

How to talk to Claude to manage your Google Ads account.

---

## Two Modes of Operation

### Mode 1: Ask Claude directly (MCP — read-only, instant)
No n8n needed. Claude queries the API live and responds in the chat.

### Mode 2: Tell Claude to take action (Claude calls n8n webhook — writes to account)
Claude formats the action and calls your n8n webhook to execute it.

---

## Mode 1: Reports & Analysis (MCP)

Just ask naturally. Claude will run the GAQL query and analyze the results.

### Performance Reports

| What to ask | What Claude does |
|------------|-----------------|
| "Show me campaign performance this week" | Queries all campaigns, last 7 days metrics |
| "What's my total spend this month?" | Aggregates cost across all campaigns |
| "Compare this week vs last week" | Pulls both periods, shows delta |
| "Which campaigns are burning the most money?" | Sorts by cost_micros descending |
| "What's my overall CTR trend?" | Pulls daily CTR data, looks for trend |
| "Show me today's numbers" | Queries TODAY segment |

### Keyword Analysis

| What to ask | What Claude does |
|------------|-----------------|
| "Which keywords have low Quality Score?" | Filters QS < 5 |
| "Find keywords with high CPC and no conversions" | Cross-filters spend vs. conversions |
| "Show me search terms that triggered broad match keywords" | Search term report |
| "Which keywords should I add as negatives?" | Analyzes search terms for irrelevant queries |
| "Find duplicate keywords across ad groups" | Compares keyword lists |

### Optimization Analysis

| What to ask | What Claude does |
|------------|-----------------|
| "Where am I wasting budget?" | Low CTR + no conversions analysis |
| "Give me a weekly optimization checklist" | Full account audit with recommendations |
| "Which ad groups have no impressions?" | Finds dead ad groups |
| "What's my best performing ad copy?" | Compares headline/description performance |
| "Should I increase budget on any campaigns?" | Analyzes budget limited campaigns + ROI |
| "Run a full account health check" | Comprehensive audit across all dimensions |

---

## Mode 2: Making Changes (Claude → n8n webhook)

> Before using these, tell Claude your webhook URLs. Say:
> "My mutation webhook is [URL] and my campaign builder webhook is [URL]"

### Campaign Status Changes

| What to say | What happens |
|------------|-------------|
| "Pause the [campaign name] campaign" | Claude calls WORKFLOW-01 with pause action |
| "Enable the [campaign name] campaign" | Claude calls WORKFLOW-01 with enable action |
| "Pause all campaigns except Brand" | Claude calls WORKFLOW-01 for each |

### Budget Changes

| What to say | What happens |
|------------|-------------|
| "Change [campaign] budget to $X per day" | Claude calls WORKFLOW-01 with budget update |
| "Increase [campaign] budget by 20%" | Claude fetches current budget, calculates new amount, calls webhook |
| "Cut the budget on [campaign] in half" | Same — Claude does the math first |

### Campaign Creation

| What to say | What happens |
|------------|-------------|
| "Build me a new campaign for [product/service]" | Claude calls WORKFLOW-02 with your details |
| "Create a brand keyword campaign for [company]" | Claude generates structure, webhook creates it |
| "Build a competitor conquesting campaign" | Claude designs strategy + structure, webhook executes |

> All campaigns created via WORKFLOW-02 are created **PAUSED**. Always review in Google Ads UI before enabling.

---

## Weekly Workflow (Suggested Routine)

**Monday morning — automatic:**
WORKFLOW-03 runs at 8 AM and sends a Telegram report to your phone.

**Monday review in Claude:**
```
"I just got my weekly report. Here's what it said: [paste or just ask Claude to pull it]
Give me your top 5 optimization recommendations for this week."
```

**After Claude recommends changes:**
```
"Ok let's do it — pause [campaign X] and increase [campaign Y] budget to $75"
```

**Friday check (weekdays — automatic):**
WORKFLOW-04 alerts you to any anomalies at 6 PM.

---

## Tips

- **Be specific with campaign names:** Use the exact name from Google Ads to avoid ambiguity
- **Confirm before mutations:** Claude will show you what it's about to do before calling n8n
- **Check the Optimization Log:** After making changes, log them in Google Sheets → `Optimization Log` tab
- **Use the GAQL Query Builder:** If you want to explore data Claude hasn't asked for, tell it to run a custom GAQL query
