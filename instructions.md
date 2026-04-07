# Cloud9 Canine 15-Day Audit Alert -- Setup Instructions

Quick-reference checklist for configuring and testing the workflow.

---

## Credential Setup Checklist

Complete these steps in order before activating the workflow.

- [ ] Google account with access to Google Sheets
- [ ] New Google Sheet created from `data/google-sheet-template.csv`
- [ ] Sheet sharing set to "Anyone with the link -- Viewer"
- [ ] Sheet URL pasted into `data/sheet-link.txt`
- [ ] Google Sheets credential configured in n8n (OAuth2 or public sheet read)
- [ ] Discord webhook created in HR Manager channel (Server Settings > Integrations > Webhooks)
- [ ] Discord webhook URL on hand (keep it private -- anyone with it can post)
- [ ] Workflow JSON imported into n8n from `workflow/cloud9-15day-audit.json`

---

## Placeholder Replacement

The workflow JSON contains two placeholders that must be replaced with real values.

| Placeholder | Node | Replace With |
|-------------|------|--------------|
| `YOUR_GOOGLE_SHEET_ID_HERE` | Read Groomers Sheet | The sheet ID from your Google Sheets URL (the string between `/d/` and `/edit`) |
| `YOUR_DISCORD_WEBHOOK_URL_HERE` | Discord: Notify Supervisor | Full Discord webhook URL from the channel integration |

### How to replace placeholders

1. Open the workflow in the n8n editor.
2. Click **Read Groomers Sheet** -- set `documentId` to your sheet ID.
3. Click **Discord: Notify Supervisor** -- set `webhookUri` to your Discord webhook URL.
4. Save the workflow.

---

## Quick Test Steps

1. Confirm the Jordan Kim row exists in your Google Sheet with Start Date `2026-03-24` (or edit any row so its Start Date equals today minus 15 days for your current date).
2. Click **Execute Workflow** in n8n.
3. All 5 nodes should turn green: Schedule Trigger, Read Groomers Sheet, Filter: Exactly 15 Days Ago, IF: Any Matches?, Discord: Notify Supervisor.
4. Open the HR Manager Discord channel -- confirm the notification message arrived.
5. Screenshot the n8n canvas showing all green nodes -- save to `proof/execution-success.png`.
6. Screenshot the Discord message -- save to `proof/discord-notification.png`.

---

## Expected Results

With Jordan Kim (Start Date `2026-03-24`) in the sheet and a run date of **2026-04-08**:

**Filter node output** -- 1 item:

- `_targetDate = "2026-03-24"`
- `_normalizedStartDate = "2026-03-24"`

**IF node** -- routes to the true branch.

**Discord message:**

```
🐾 15-Day Audit Due -- Cloud9 Canine
Groomer: Jordan Kim
Start Date: 2026-03-24
Action: Schedule the Equipment & Safety Audit today.
```

**Excluded groomers** -- all 7 other rows are correctly filtered out:

| Groomer | Start Date | Days Ago on 2026-04-08 | Result |
|---------|------------|------------------------|--------|
| Alex Rivera | 2026-03-23 | 16 | Excluded |
| Sam Patel | 2026-03-22 | 17 | Excluded |
| Morgan Lee | 2026-03-08 | 31 | Excluded |
| Casey Brown | 2026-04-06 | 2 | Excluded |
| Taylor Nguyen | 2026-03-31 | 8 | Excluded |
| Riley Foster | 2026-03-16 | 23 | Excluded |
| Jamie Walsh | 2026-02-21 | 46 | Excluded |

---

## File Inventory

| File | Description |
|------|-------------|
| `README.md` | Project overview, folder layout, and quick-start summary |
| `guide.md` | Step-by-step walkthrough for building and understanding the workflow |
| `instructions.md` | This file -- setup checklist and test procedure |
| `workflow/cloud9-15day-audit.json` | n8n workflow JSON ready to import |
| `data/google-sheet-template.csv` | Sample groomer roster with 8 rows of test data |
| `data/sheet-link.txt` | Paste the client's live Google Sheet URL here |
| `docs/setup-guide.md` | Detailed credential and environment setup guide |
| `docs/date-logic-explained.md` | How the 15-day filter works -- timezone handling, normalization, and edge cases |
| `docs/notification-format.md` | Discord message template and field reference |
| `proof/PLACEHOLDER.md` | Placeholder file -- safe to delete after screenshots are captured |
| `proof/execution-success.png` | Client captures: n8n canvas with all 5 green nodes |
| `proof/discord-notification.png` | Client captures: Discord message in the HR Manager channel |
