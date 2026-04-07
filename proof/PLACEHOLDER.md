# Proof Screenshots

This directory holds the two required proof screenshots for the Cloud9 Canine 15-Day Audit Alert workflow.

## Required Files

| File                        | Description                                                        |
|-----------------------------|--------------------------------------------------------------------|
| `execution-success.png`     | n8n canvas showing all nodes green after a successful test run     |
| `discord-notification.png`  | Discord HR channel displaying the 15-Day Audit alert message      |

## How to Capture

1. Open the workflow in n8n and click **Test Workflow** (or trigger it manually).
2. Wait for execution to complete -- all five nodes should show green check marks.
3. Screenshot the full n8n canvas and save as `execution-success.png` in this directory.
4. Switch to the Discord channel linked to the webhook.
5. Locate the notification message that was just posted.
6. Screenshot the Discord message and save as `discord-notification.png` in this directory.

> Both screenshots should clearly show timestamps so reviewers can verify the test date.
