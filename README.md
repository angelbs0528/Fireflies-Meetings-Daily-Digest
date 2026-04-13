# Fireflies Daily Meeting Digest — n8n Workflow Template

**Automatically pull your team's Fireflies.ai meeting transcripts every day and deliver a clean, formatted digest to Gmail and Telegram.**

No more logging into Fireflies to check what happened. This workflow runs on a schedule, collects every recorded call across multiple Fireflies accounts, and sends a beautifully formatted summary to the people who need it — via email and Telegram.

---

## What It Does

1. **Triggers daily** (Mon-Fri at 7 PM UTC / 9 PM EST — configurable)
2. **Fetches transcripts** from up to 3 Fireflies.ai accounts in parallel
3. **Builds a digest** per account — meeting title, attendees, duration, and AI-generated overview
4. **Sends via Telegram** — chunked to stay within Telegram's 4096-char limit
5. **Sends via Gmail** — clean HTML email with the same digest content

Each Fireflies account gets its own processing branch, so digests stay organized per person. You control exactly who receives which digest.

---

## What's Included

| File | Description |
|------|-------------|
| `Fireflies_Daily_Digest_Template.json` | The n8n workflow — import directly into your n8n instance |
| `README.md` | This setup guide |

---

## Workflow Architecture

```
Schedule Trigger (Daily)
    │
    ├── Set Date Range (auto-calculates today's date window)
    │
    ├── Fireflies User 1 ──► Process ──► Format TG Chunks ──► Telegram (multiple recipients)
    │                                 ──► Format Email     ──► Gmail (multiple recipients)
    │
    ├── Fireflies User 2 ──► Process ──► Format TG Chunks ──► Telegram (multiple recipients)
    │                                 ──► Format Email     ──► Gmail (multiple recipients)
    │
    └── Fireflies User 3 ──► Process ──► Format TG Chunks ──► Telegram (multiple recipients)
                                      ──► Format Email     ──► Gmail (multiple recipients)
```

All three branches run **in parallel** for speed.

---

## Quick Start (5 Minutes)

### Prerequisites

- A running **n8n** instance (self-hosted or n8n Cloud)
- **Fireflies.ai** API key(s) — one per account you want to pull transcripts from
- A **Telegram Bot** token + the chat IDs of your recipients
- A **Gmail** account connected to n8n (OAuth2)

### Step 1: Import the Workflow

1. Open your n8n instance
2. Go to **Workflows** > **Import from File**
3. Select `Fireflies_Daily_Digest_Template.json`

### Step 2: Add Your Fireflies API Keys

Find the nodes named **Fireflies User 1**, **Fireflies User 2**, **Fireflies User 3**.

In each one, replace the `Authorization` header value:

```
Bearer YOUR_FIREFLIES_API_KEY_USER_1
```

with your actual Fireflies API key:

```
Bearer xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

> Get your API key from: **Fireflies.ai > Settings > Developer > API Key**

### Step 3: Set Up Telegram

Find all nodes starting with **TG ...** (e.g., `TG User 1`, `TG Recipient A (User 1)`).

Replace two values in each:

| Placeholder | Replace With |
|-------------|-------------|
| `YOUR_TELEGRAM_BOT_TOKEN` (in the URL) | Your bot token from [@BotFather](https://t.me/BotFather) |
| `YOUR_CHAT_ID_*` | The Telegram chat ID of the recipient |

> **How to get a chat ID:** Message your bot, then visit `https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates` — the chat ID is in the response.

### Step 4: Connect Gmail

Find all nodes starting with **Send Email ...**.

1. Click on any Gmail node
2. Under **Credentials**, click the dropdown and select your Gmail OAuth2 credential (or create one)
3. Replace the `sendTo` email address with the actual recipient's email
4. Repeat for all Gmail nodes

### Step 5: Customize Names (Optional)

The digest headers say things like `FIREFLIES DIGEST — USER_1`. To personalize:

- Open the **Process User 1 Transcripts** code node
- Find `USER_1` in the template string and replace with the person's actual name
- Repeat for User 2 and User 3

### Step 6: Activate

Toggle the workflow to **Active** — it will now run automatically on schedule.

---

## Customization Guide

### Change the Schedule

Edit the **Daily 9pm EST** trigger node. The cron expression `0 19 * * 1-5` means:
- `0 19` = 7:00 PM UTC (9:00 PM EST)
- `1-5` = Monday through Friday

Change this to any cron expression you need.

### Add or Remove Recipients

- **To add a Telegram recipient:** Duplicate any `TG ...` node, update the chat ID, and connect it to the matching `Format Chunks` output.
- **To add an email recipient:** Duplicate any `Send Email ...` node, update the email address and credentials, and connect it to the matching `Format Email` output.
- **To remove a recipient:** Delete the node and its connection.

### Add a 4th Fireflies Account

1. Duplicate the entire User 1 branch (Fireflies node + Process + Format Chunks + Format Email + TG/Gmail nodes)
2. Update the API key, node names, and code references
3. Connect the new Fireflies node to the `Set Date Range` output

### Change Timezone

The workflow uses `America/New_York` (EST) for display and `America/Los_Angeles` (PST) for Fireflies API queries (Fireflies uses PST internally). Edit the **Set Date Range** code node to adjust.

---

## Sample Output

Here's what the digest looks like in Telegram/email:

```
FIREFLIES DIGEST — Alex
Monday, April 14, 2026 — 3 calls
━━━━━━━━━━━━━━━━━━━━━━━━

Meeting title: Weekly Team Standup
Attendees: Alex Smith, Jamie Lee, Morgan Chen
Duration: 32 min

The team discussed Q2 roadmap priorities...

━━━━━━━━━━━━━━━━━━━━━━━━

Meeting title: Client Discovery — Acme Corp
Attendees: Alex Smith, Pat Johnson
Duration: 45 min

Initial discovery call covering product requirements...

━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| No transcripts returned | Check that your Fireflies API key is correct and has recordings for today |
| Telegram message fails | Verify bot token and chat ID — make sure the user has messaged the bot at least once |
| Gmail node errors | Re-authenticate your Gmail OAuth2 credential in n8n |
| Wrong date range | Fireflies uses PST internally — the Set Date Range node handles this automatically |
| Duplicate meetings | The Process node de-duplicates by transcript ID — this is handled automatically |

---

## Requirements

- **n8n** v1.0+ (self-hosted or cloud)
- **Fireflies.ai** account(s) with API access
- **Telegram Bot** (free via @BotFather)
- **Gmail** account with OAuth2 configured in n8n

---

## License

This template is provided as-is for commercial and personal use. You may modify and adapt it to your needs.
