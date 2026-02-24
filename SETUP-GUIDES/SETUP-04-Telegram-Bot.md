# SETUP-04: Telegram Bot

**Estimated time:** 10 minutes
**Result:** A Telegram bot that delivers alerts and weekly reports to your phone

---

## Step 1: Create the Bot

1. Open Telegram and search for `@BotFather`
2. Send: `/newbot`
3. Follow the prompts:
   - **Bot name:** `Google Ads Manager` (or anything you want)
   - **Username:** must end in `bot`, e.g. `YourName_GoogleAds_bot`
4. BotFather will send you a **Bot Token** — save this immediately

```
Bot Token: _________________________________ (looks like 1234567890:ABCdef...)
```

---

## Step 2: Get Your Chat ID

1. Start a conversation with your new bot (search it in Telegram, press Start)
2. Send it any message (e.g., "hello")
3. Open this URL in your browser (replace YOUR_BOT_TOKEN):
   ```
   https://api.telegram.org/botYOUR_BOT_TOKEN/getUpdates
   ```
4. Find `"chat":{"id":` in the response — that number is your Chat ID

```
Chat ID: _________________________________ (looks like 123456789)
```

---

## Step 3: Add Telegram Credential to n8n

1. In n8n → **Settings → Credentials → + Add Credential**
2. Search for `Telegram API`
3. Paste your Bot Token
4. Name it: `Telegram - Ads Manager Bot`

---

## Step 4: Set Environment Variables

In your n8n instance, add:

```
TELEGRAM_CHAT_ID = [your Chat ID from Step 2]
```

---

## Step 5: Test It

In n8n, create a quick test workflow:
- **Telegram node** → Set your credential → Action: `Send Message`
- Chat ID: your Chat ID
- Text: `Test message from n8n ✅`
- Execute manually — you should receive the message in Telegram

---

## Security Note

Anyone who knows your bot token can send messages through your bot. Keep the token private. If exposed, regenerate it immediately via BotFather: `/revoke` then `/token`.

The Chat ID acts as a filter — only your chat receives messages from the workflows.

---

**Next:** [SETUP-05-Install-Workflows.md](SETUP-05-Install-Workflows.md)
