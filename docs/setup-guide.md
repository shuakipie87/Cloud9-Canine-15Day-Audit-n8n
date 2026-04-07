# Setup Guide

End-to-end instructions for deploying the Cloud9 Canine 15-Day Audit alert.

## Prerequisites

- A running n8n instance (self-hosted or cloud) with permission to import workflows
- A Google account with access to Google Sheets
- A Discord server where you have permission to manage Integrations and create webhooks

## Step 1: Create the Google Sheet

1. Open [Google Sheets](https://sheets.google.com) and create a new blank spreadsheet.
2. Open `data/google-sheet-template.csv` from this project and paste its contents into row 1 of the new sheet (the header row plus all sample groomer rows).
3. Click **Share** in the top right.
4. Under **General access**, change the dropdown to **Anyone with the link** and confirm the role is **Viewer**.
5. Click **Copy link**.
6. Paste the copied URL into `data/sheet-link.txt` so the project records the live sheet location.

> Note: The workflow only reads the sheet. Viewer access is sufficient and is the most secure option.

## Step 2: Create the Discord webhook

1. Open Discord and navigate to the HR Manager channel.
2. Open **Server Settings** > **Integrations** > **Webhooks**.
3. Click **New Webhook**.
4. Name the webhook `Cloud9 HR Alerts` and confirm the channel is the HR Manager channel.
5. Click **Copy Webhook URL**. Keep this URL private — anyone with it can post to the channel.

## Step 3: Import the workflow

1. Open your n8n instance.
2. Go to **Workflows** > **Import from File**.
3. Select `workflow/cloud9-15day-audit.json` from this project.
4. Confirm the import. The workflow appears in your workflow list.

## Step 4: Configure credentials

1. Open the imported workflow.
2. Click the **Google Sheets** node and paste the URL from `data/sheet-link.txt` into the sheet/document field.
3. Click the **Discord** node and paste the webhook URL from Step 2 into the webhook URL field.
4. Save the workflow.

## Step 5: Test it

1. With the workflow open, click **Execute Workflow**.
2. Confirm the execution completes successfully (all nodes turn green).
3. Open the HR Manager Discord channel and confirm a notification arrived for **Alex Rivera** (the seeded test row whose `Start Date` is exactly 15 days before the anchor date `2026-04-07`).

> If you are testing on a different date than `2026-04-07`, edit one row in the sheet so its `Start Date` is exactly 15 days before today, then re-run.

## Step 6: Activate

1. In the workflow editor, toggle the **Active** switch in the top right to **on**.
2. The Schedule Trigger now fires daily at 9:00 AM America/New_York. No further action is needed.

## Troubleshooting

**Workflow ran but no message sent**
No groomer in the sheet has a `Start Date` exactly 15 days before today. This is correct, intended behavior — the workflow stays silent on no match.

**Date filter matched the wrong row**
Check the timezone setting in the Code node. It must be pinned to `America/New_York`. If the n8n server is in a different timezone and the timezone is not pinned, "today" can drift by one calendar day.

**Google Sheets node fails**
Re-check the sharing permissions on the sheet. It must be set to **Anyone with the link — Viewer**. If the sheet is restricted, the unauthenticated read will fail.
