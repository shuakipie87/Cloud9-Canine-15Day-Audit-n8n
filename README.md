# Cloud9 Canine 15-Day Audit Alert

Automated daily Discord alert that notifies the HR Manager when a new groomer reaches their 15-day mark and is due for the Equipment & Safety Audit.

## Screenshots

### n8n Workflow Canvas
![n8n workflow canvas](Cloud9%20Canine%20%E2%80%94%2015-Day%20Audit%20Alert%20-%20High%20Resolution%20n8n%20canvas.jpg)

### Discord Notification
![Discord notification](Cloud9%20Canine%20%E2%80%94%2015-Day%20Audit%20Alert%20-%20Discord.jpg)

## What it does

- Runs every day at 9:00 AM America/New_York on an n8n schedule trigger
- Reads the Cloud9 groomer roster from a public Google Sheet
- Filters for any groomer whose `Start Date` is exactly 15 calendar days before today
- Posts one Discord message per match to the HR Manager channel; stays silent if no rows match

## Deliverables

| Item | Path |
|------|------|
| n8n workflow JSON | `workflow/cloud9-15day-audit.json` |
| Sample roster data | `data/google-sheet-template.csv` |
| Google Sheet link (client-supplied) | `data/sheet-link.txt` |
| Proof: workflow execution | `proof/execution-success.png` |
| Proof: Discord notification | `proof/discord-notification.png` |

## Quick Start

1. Import `workflow/cloud9-15day-audit.json` into your n8n instance.
2. Paste your Google Sheet URL into the **Google Sheets** node.
3. Paste your Discord webhook URL into the **Discord** node, then activate the workflow.

## Folder Layout

```
Cloud9-Canine-15Day-Audit/
├── README.md
├── workflow/
│   └── cloud9-15day-audit.json
├── data/
│   ├── google-sheet-template.csv
│   └── sheet-link.txt
├── docs/
│   ├── setup-guide.md
│   ├── date-logic-explained.md
│   └── notification-format.md
└── proof/
    ├── execution-success.png
    └── discord-notification.png
```

## How the date logic works

The workflow pins "today" to the `America/New_York` timezone, strips the time component from every value, computes a target date of `today − 15 calendar days`, and matches each row's normalized `Start Date` against that target with a strict equality check. This avoids timezone drift, DST off-by-one errors, and ambiguity between ISO strings, US-format strings, and Google Sheets date serial numbers. Full rationale and worked example in [`docs/date-logic-explained.md`](docs/date-logic-explained.md).

## Manual steps the client must complete

1. Replace the sample sheet with your real Cloud9 groomer roster and paste the live sheet URL into `data/sheet-link.txt`.
2. Create a Discord webhook in your HR Manager channel and paste it into the **Discord** node inside the imported workflow.
3. Capture the two proof screenshots after a successful test run and save them to `proof/execution-success.png` and `proof/discord-notification.png`.
