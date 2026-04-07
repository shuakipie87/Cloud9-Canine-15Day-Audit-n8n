# Cloud9 Canine -- 15-Day Audit Alert -- n8n Implementation Guide

**Cloud9 Canine Grooming | Version 1.0 | April 2026 | Companion file: workflow/cloud9-15day-audit.json**

---

## Table of Contents

1. [Overview](#1-overview)
   - 1.1 [The Problem](#11-the-problem)
   - 1.2 [The Solution](#12-the-solution)
   - 1.3 [How It Works in 30 Seconds](#13-how-it-works-in-30-seconds)
   - 1.4 [Architecture Diagram](#14-architecture-diagram)
2. [Prerequisites](#2-prerequisites)
3. [Quick Start (5-Minute Setup)](#3-quick-start-5-minute-setup)
4. [Node-by-Node Walkthrough](#4-node-by-node-walkthrough)
   - 4.1 [Schedule Trigger (09:00 Daily)](#41-schedule-trigger-0900-daily)
   - 4.2 [Read Groomers Sheet](#42-read-groomers-sheet)
   - 4.3 [Filter: Exactly 15 Days Ago](#43-filter-exactly-15-days-ago)
   - 4.4 [IF: Any Matches?](#44-if-any-matches)
   - 4.5 [Discord: Notify Supervisor](#45-discord-notify-supervisor)
5. [Setting Up Credentials](#5-setting-up-credentials)
6. [Testing the Workflow](#6-testing-the-workflow)
7. [Troubleshooting](#7-troubleshooting)
8. [Customization Guide](#8-customization-guide)

---

## 1. Overview

### 1.1 The Problem

Cloud9 Canine Grooming requires every new groomer to complete an Equipment & Safety Audit exactly 15 calendar days after their start date. Today the HR Manager tracks compliance manually:

- Staff open a spreadsheet each morning and scan for groomers hitting their 15-day mark.
- The audit is a compliance requirement -- missing it creates liability for the business.
- Manual date math is error-prone; groomers fall through the cracks when the HR Manager is busy, on leave, or miscounts days.
- No automated reminder system exists, so a missed check means a missed audit window.

### 1.2 The Solution

An automated n8n workflow that:

- Triggers every day at 9:00 AM on a cron schedule.
- Reads the groomer roster from a Google Sheets spreadsheet.
- Identifies any groomer whose Start Date is exactly 15 calendar days before today, evaluated in the America/New_York timezone.
- Posts one Discord message per match to the HR Manager channel with the groomer's name, start date, and a clear call to action.
- Stays completely silent when no groomers match -- no noise on quiet days.

### 1.3 How It Works in 30 Seconds

The Schedule Trigger fires at 9:00 AM daily. It reads the groomer roster from Google Sheets, then a Code node computes the target date (today minus 15 days, pinned to America/New_York using `Intl.DateTimeFormat`) and filters rows by strict date equality. An IF node checks whether any items passed through. If matches exist, the workflow posts one Discord message per groomer to the HR Manager channel. If no groomers match, the workflow ends silently -- no nodes are connected to the false branch.

### 1.4 Architecture Diagram

```
[Schedule Trigger]
        |
        v
[Read Groomers Sheet]
        |
        v
[Filter: Exactly 15 Days Ago]
        |
        v
[IF: Any Matches?]
    /        \
   v          v
[Discord:    (silent end --
 Notify       no nodes
 Supervisor]  connected)
```

Five nodes in a linear chain. The IF node branches at the end: the true path delivers a Discord notification for each matched groomer, and the false path has no connected nodes, ending the execution quietly.

---

## 2. Prerequisites

| Requirement | Details | Notes |
|-------------|---------|-------|
| **n8n** | Self-hosted v1.0+ or n8n Cloud | Import workflow JSON from `workflow/cloud9-15day-audit.json` |
| **Google Account** | Google Sheets access | Sheet must be set to "Anyone with the link -- Viewer" for credential-free reads |
| **Discord Server** | Webhook creation permission | Must be able to manage Integrations in the HR Manager channel |

### Credential Checklist

- [ ] Google Sheet created from `data/google-sheet-template.csv`
- [ ] Google Sheet sharing set to "Anyone with the link -- Viewer"
- [ ] Google Sheet URL copied and spreadsheet ID extracted
- [ ] Discord webhook created in the HR Manager channel
- [ ] Discord webhook URL copied
- [ ] Workflow JSON imported into n8n
- [ ] `YOUR_GOOGLE_SHEET_ID_HERE` replaced in the Read Groomers Sheet node
- [ ] `YOUR_DISCORD_WEBHOOK_URL_HERE` replaced in the Discord: Notify Supervisor node

---

## 3. Quick Start (5-Minute Setup)

### Step 1: Import the Workflow

1. Open your n8n instance.
2. Go to **Workflows** > **Import from File**.
3. Select `workflow/cloud9-15day-audit.json` from this project.
4. The workflow "Cloud9 Canine -- 15-Day Audit Alert" appears with all 5 nodes.

### Step 2: Create the Google Sheet

1. Open [Google Sheets](https://sheets.google.com) and create a new blank spreadsheet.
2. Open `data/google-sheet-template.csv` from this project and paste its contents into the new sheet (header row plus all sample groomer rows).
3. Click **Share** in the top right.
4. Under **General access**, change the dropdown to **Anyone with the link** and confirm the role is **Viewer**.
5. Copy the sheet URL. The spreadsheet ID is the 44-character string between `/d/` and `/edit` in the URL.

### Step 3: Create the Discord Webhook

1. Open Discord and navigate to the HR Manager channel.
2. Open **Server Settings** > **Integrations** > **Webhooks**.
3. Click **New Webhook**.
4. Name it `Cloud9 HR Alerts` and confirm the channel is the HR Manager channel.
5. Click **Copy Webhook URL** -- keep this private.

### Step 4: Configure the Google Sheets Node

1. Open the workflow in the n8n editor.
2. Click the **Read Groomers Sheet** node.
3. Replace `YOUR_GOOGLE_SHEET_ID_HERE` in the Document ID field with the spreadsheet ID from Step 2.

### Step 5: Configure the Discord Node

1. Click the **Discord: Notify Supervisor** node.
2. Replace `YOUR_DISCORD_WEBHOOK_URL_HERE` in the Webhook URL field with the URL from Step 3.

### Step 6: Execute a Manual Test

1. Click **Execute Workflow** in the n8n editor.
2. Confirm Jordan Kim triggers a Discord message (run date 2026-04-08, target date 2026-03-24).
3. Open the HR Manager Discord channel and verify the notification arrived.

### Step 7: Activate the Schedule

1. Toggle the **Active** switch in the top-right of the workflow editor.
2. The cron fires daily at 9:00 AM. No further action is needed.

---

## 4. Node-by-Node Walkthrough

### 4.1 Schedule Trigger (09:00 Daily)

**What it does:** Fires the workflow automatically at 9:00 AM every day. This gives the HR Manager advance notice to schedule the Equipment & Safety Audit for any groomer hitting their 15-day mark.

**Node type:** `n8n-nodes-base.scheduleTrigger` v1.2

| Parameter | Value | Notes |
|-----------|-------|-------|
| Trigger Interval | Cron | Uses a cron expression for precise scheduling |
| Cron Expression | `0 9 * * *` | 9:00 AM every day, all seven days of the week |

**Workflow JSON parameters:**

```json
{
  "rule": {
    "interval": [
      {
        "field": "cronExpression",
        "expression": "0 9 * * *"
      }
    ]
  }
}
```

**Output:** A single item containing the trigger timestamp. This item starts the chain but carries no groomer data -- the next node fetches that from Google Sheets.

**Timezone note:** The cron expression fires in n8n server time. The Code node downstream independently re-pins "today" to `America/New_York` using `Intl.DateTimeFormat`, so the date filter is always correct regardless of where the n8n server is running. If the server is in UTC and it is 11:00 PM in New York, the cron may fire on the next UTC day, but the Code node still evaluates "today" as the correct New York calendar date.

**On failure:** If n8n is down at 9:00 AM the trigger does not fire. There is no catch-up run. Consider activating "Retry on failure" in n8n settings if missed runs are a concern.

---

### 4.2 Read Groomers Sheet

**What it does:** Reads all rows from **Sheet1** in the Google Sheets spreadsheet. Each row represents one groomer in the Cloud9 Canine roster.

**Node type:** `n8n-nodes-base.googleSheets` v4.5

| Parameter | Value | Notes |
|-----------|-------|-------|
| Operation | `read` | Reads all non-header rows |
| Document ID | `YOUR_GOOGLE_SHEET_ID_HERE` | Replace with the 44-character ID between `/d/` and `/edit` in the sheet URL |
| Sheet Name | `Sheet1` | Must match the tab name exactly |

**Workflow JSON parameters:**

```json
{
  "operation": "read",
  "documentId": {
    "__rl": true,
    "value": "YOUR_GOOGLE_SHEET_ID_HERE",
    "mode": "id"
  },
  "sheetName": {
    "__rl": true,
    "value": "Sheet1",
    "mode": "name"
  },
  "options": {}
}
```

**Credential options:**

- **Option A -- OAuth2 (recommended for private sheets):** Configure a Google Sheets OAuth2 API credential in n8n. See [Section 5.1](#51-google-sheets) for detailed steps.
- **Option B -- Public sheet read (simplest):** If the sheet is set to "Anyone with the link -- Viewer", n8n can read it without OAuth2 by using the URL mode. No credential configuration needed.

**Output:** One item per non-header row. Each item has keys matching the column headers exactly:

```json
{
  "Groomer Name": "Jordan Kim",
  "Start Date": "2026-03-24",
  "Assigned Supervisor Email": "supervisor.diaz@cloud9canine.test"
}
```

**Column header case matters.** The Code node in the next step references `row['Start Date']` with that exact casing. Do not rename the column headers in the spreadsheet.

**Sample data from the template:**

| Groomer Name | Start Date | Assigned Supervisor Email |
|-------------|------------|---------------------------|
| Alex Rivera | 2026-03-23 | supervisor.harper@cloud9canine.test |
| Jordan Kim | 2026-03-24 | supervisor.diaz@cloud9canine.test |
| Sam Patel | 2026-03-22 | supervisor.harper@cloud9canine.test |
| Morgan Lee | 2026-03-08 | supervisor.diaz@cloud9canine.test |
| Casey Brown | 2026-04-06 | supervisor.harper@cloud9canine.test |
| Taylor Nguyen | 2026-03-31 | supervisor.diaz@cloud9canine.test |
| Riley Foster | 2026-03-16 | supervisor.harper@cloud9canine.test |
| Jamie Walsh | 2026-02-21 | supervisor.diaz@cloud9canine.test |

**On failure:** If the spreadsheet ID is wrong, the sheet is not shared publicly, or credentials are invalid, this node throws an error and the workflow stops.

---

### 4.3 Filter: Exactly 15 Days Ago

**What it does:** This is the core logic node. It pins "today" to the America/New_York timezone, computes the target date (today minus 15 days) using UTC midnight arithmetic, normalizes each row's `Start Date` to YYYY-MM-DD, and returns only the rows that match the target date with strict equality.

**Node type:** `n8n-nodes-base.code` v2

| Parameter | Value | Notes |
|-----------|-------|-------|
| Mode | `runOnceForAllItems` | Processes all rows in a single pass, returns the matched subset |
| Language | JavaScript | |

**Overview of the logic:**

1. `todayInTZ()` -- determine today's date in New York as YYYY-MM-DD.
2. `ymdToUTC()` / `utcToYmd()` -- convert between YYYY-MM-DD strings and UTC midnight Date objects.
3. Target date calculation -- subtract 15 days from today in UTC space.
4. `normalizeStartDate()` -- parse each row's Start Date from any common format.
5. Main loop -- compare normalized dates against the target, keep matches only.

---

#### 4.3.1 todayInTZ()

```javascript
const TZ = 'America/New_York';

function todayInTZ(tz) {
  const fmt = new Intl.DateTimeFormat('en-CA', {
    timeZone: tz,
    year: 'numeric',
    month: '2-digit',
    day: '2-digit',
  });
  return fmt.format(new Date()); // e.g. "2026-04-07"
}
```

The `en-CA` locale is used deliberately. Canadian English formats dates as YYYY-MM-DD natively, which matches the ISO 8601 format the rest of the code expects. This avoids locale-specific formats like MM/DD/YYYY (en-US) or DD/MM/YYYY (en-GB) that would require additional parsing.

The `timeZone: tz` option pins the evaluation to America/New_York regardless of where the n8n server runs. A UTC server at 23:00 EST would see the next calendar day in UTC but the correct current day in New York. This is why the function exists -- it decouples the date calculation from the server's system clock.

---

#### 4.3.2 ymdToUTC() and utcToYmd()

```javascript
function ymdToUTC(ymd) {
  const [y, m, d] = ymd.split('-').map(Number);
  return new Date(Date.UTC(y, m - 1, d));
}

function utcToYmd(date) {
  const y = date.getUTCFullYear();
  const m = String(date.getUTCMonth() + 1).padStart(2, '0');
  const d = String(date.getUTCDate()).padStart(2, '0');
  return `${y}-${m}-${d}`;
}
```

`ymdToUTC()` converts a YYYY-MM-DD string into a JavaScript `Date` set to UTC midnight (00:00:00.000Z) on that calendar date. `utcToYmd()` does the reverse, extracting the UTC year, month, and day back into a YYYY-MM-DD string.

All arithmetic in this node is done in UTC space. This makes subtraction DST-proof because DST transitions only affect local wall-clock time, not UTC-midnight timestamps. Subtracting 15 days in UTC always yields exactly 15 calendar days, even across a spring-forward or fall-back boundary.

---

#### 4.3.3 Target date calculation

```javascript
const todayYmd = todayInTZ(TZ);
const todayUTC = ymdToUTC(todayYmd);
const targetUTC = new Date(todayUTC.getTime() - 15 * 24 * 60 * 60 * 1000);
const targetYmd = utcToYmd(targetUTC);
```

Line-by-line:

1. `todayYmd` -- get today's date in New York as a YYYY-MM-DD string. For a run on April 8, 2026: `"2026-04-08"`.
2. `todayUTC` -- convert that string to a `Date` at `2026-04-08T00:00:00.000Z`.
3. `targetUTC` -- subtract exactly 15 days' worth of milliseconds (15 * 86,400,000 ms). Result: `2026-03-24T00:00:00.000Z`.
4. `targetYmd` -- convert back to a string: `"2026-03-24"`.

The workflow then compares each groomer's normalized Start Date against `targetYmd`. Only exact matches pass through.

**Worked example for April 8, 2026:**

| Variable | Value |
|----------|-------|
| `todayYmd` | `"2026-04-08"` |
| `todayUTC` | `2026-04-08T00:00:00.000Z` |
| `targetUTC` | `2026-03-24T00:00:00.000Z` |
| `targetYmd` | `"2026-03-24"` |

Jordan Kim's Start Date is `2026-03-24`. That matches `targetYmd`. Jordan is included in the output.

---

#### 4.3.4 normalizeStartDate()

This function handles the many formats that Google Sheets can emit for date values. It accepts a raw value and returns a YYYY-MM-DD string, or `null` if the value cannot be parsed.

```javascript
function normalizeStartDate(raw) {
  if (raw === null || raw === undefined || raw === '') return null;

  // Already a Date instance
  if (raw instanceof Date && !isNaN(raw.getTime())) {
    return utcToYmd(
      new Date(Date.UTC(raw.getFullYear(), raw.getMonth(), raw.getDate()))
    );
  }

  // Numeric serial (Sheets/Excel)
  if (typeof raw === 'number' && isFinite(raw)) {
    // Sheets epoch is 1899-12-30 UTC
    const epoch = Date.UTC(1899, 11, 30);
    const ms = epoch + Math.floor(raw) * 24 * 60 * 60 * 1000;
    return utcToYmd(new Date(ms));
  }

  const str = String(raw).trim();

  // ISO YYYY-MM-DD (optionally with a T... time component)
  const isoMatch = str.match(/^(\d{4})-(\d{1,2})-(\d{1,2})/);
  if (isoMatch) {
    const y = Number(isoMatch[1]);
    const m = Number(isoMatch[2]);
    const d = Number(isoMatch[3]);
    return `${y}-${String(m).padStart(2, '0')}-${String(d).padStart(2, '0')}`;
  }

  // US MM/DD/YYYY
  const usMatch = str.match(/^(\d{1,2})\/(\d{1,2})\/(\d{2,4})$/);
  if (usMatch) {
    const m = Number(usMatch[1]);
    const d = Number(usMatch[2]);
    let y = Number(usMatch[3]);
    if (y < 100) y += 2000; // 2-digit year fallback
    return `${y}-${String(m).padStart(2, '0')}-${String(d).padStart(2, '0')}`;
  }

  // Numeric string serial
  if (/^\d+$/.test(str)) {
    return normalizeStartDate(Number(str));
  }

  // Last-resort parse
  const parsed = new Date(str);
  if (!isNaN(parsed.getTime())) {
    return utcToYmd(
      new Date(
        Date.UTC(parsed.getFullYear(), parsed.getMonth(), parsed.getDate())
      )
    );
  }

  return null;
}
```

**Branch-by-branch explanation:**

| Branch | Handles | Example Input | Output |
|--------|---------|---------------|--------|
| `Date` instance check | n8n Sheets node sometimes pre-parses date columns into JS `Date` objects | `Date(2026, 2, 24)` | `"2026-03-24"` |
| Numeric serial | Excel/Sheets epoch-based serial numbers (days since 1899-12-30) | `46109` | `"2026-03-24"` |
| ISO regex | Standard YYYY-MM-DD strings, with or without a time component | `"2026-03-24"` or `"2026-03-24T00:00:00"` | `"2026-03-24"` |
| US date regex | Common US format MM/DD/YYYY or M/D/YYYY | `"3/24/2026"` or `"03/24/26"` | `"2026-03-24"` |
| Numeric string | String that is purely digits -- delegates to the numeric serial branch | `"46109"` | `"2026-03-24"` |
| Last-resort `new Date(str)` | Any other parseable date string | `"March 24, 2026"` | `"2026-03-24"` |
| Returns `null` | Completely unparseable values; the row is silently skipped | `"N/A"` or `""` | `null` |

This defensive approach means the workflow does not break when someone edits the spreadsheet and a date ends up in an unexpected format. It either normalizes correctly or skips the row.

---

#### 4.3.5 Main loop

```javascript
const matched = [];

for (const item of items) {
  const row = item.json || {};
  const rawStart = row['Start Date'];
  const normalized = normalizeStartDate(rawStart);

  if (normalized && normalized === targetYmd) {
    matched.push({
      json: {
        ...row,
        _today: todayYmd,
        _targetDate: targetYmd,
        _normalizedStartDate: normalized,
      },
    });
  }
}

return matched;
```

The loop iterates over every item (one per spreadsheet row) passed from the Read Groomers Sheet node. For each item:

1. Extract the raw `Start Date` value from the row.
2. Normalize it to YYYY-MM-DD using `normalizeStartDate()`.
3. Compare the normalized value against `targetYmd` with strict string equality.
4. If it matches, push the original row data plus three debug fields into the output.

Unmatched rows are simply not pushed. The output is a subset of 0 to N items. When zero rows match, the node returns an empty array and the next node (IF: Any Matches?) receives no items.

**Debug fields added to each matched item:**

| Field | Purpose | Example Value |
|-------|---------|---------------|
| `_today` | Today's date in America/New_York | `"2026-04-08"` |
| `_targetDate` | The computed target date (today - 15 days) | `"2026-03-24"` |
| `_normalizedStartDate` | The groomer's Start Date after normalization | `"2026-03-24"` |

These fields make it easy to inspect the filter output during testing and troubleshooting. They also flow through to the Discord node, where `_normalizedStartDate` can be used in the message template for guaranteed YYYY-MM-DD formatting.

**Cross-reference:** See `docs/date-logic-explained.md` for the full DST proof and additional worked examples.

---

### 4.4 IF: Any Matches?

**What it does:** Checks whether the Filter node returned any matching groomers. Routes items to the Discord notification node on the true branch, or ends the workflow silently on the false branch.

**Node type:** `n8n-nodes-base.if` v2.2

| Parameter | Value | Notes |
|-----------|-------|-------|
| Left Value | `={{ $items().length }}` | Returns the count of items flowing into this node at runtime |
| Operator | `gt` (greater than) | Number comparison |
| Right Value | `0` | Threshold -- any match count above zero triggers the true branch |

**Workflow JSON parameters:**

```json
{
  "conditions": {
    "options": {
      "caseSensitive": true,
      "leftValue": "",
      "typeValidation": "strict"
    },
    "conditions": [
      {
        "id": "cond-0001",
        "leftValue": "={{ $items().length }}",
        "rightValue": 0,
        "operator": {
          "type": "number",
          "operation": "gt"
        }
      }
    ],
    "combinator": "and"
  },
  "options": {}
}
```

**True branch (index 0):** Connected to Discord: Notify Supervisor. All matched items flow through.

**False branch (index 1):** Nothing connected. The execution ends silently.

**Note on `$items()`:** This is the correct n8n v1 expression for counting the items available to the current node at runtime. It returns the array of items flowing into this node from the previous connection.

**Behavior with 0 items from the Filter node:** When the Code node returns an empty array, the IF node receives nothing and does not execute at all. The workflow ends without error and without sending any message. This is the intended "silent on no match" behavior -- no false alerts, no empty notifications.

**Behavior with N > 0 items:** The condition evaluates true for each item. All N items flow through the true branch to the Discord node, resulting in one Discord message per matched groomer.

---

### 4.5 Discord: Notify Supervisor

**What it does:** Posts a formatted notification to the HR Manager Discord channel for each matched groomer. The message includes the groomer's name, start date, and a clear call to action.

**Node type:** `n8n-nodes-base.discord` v2

| Parameter | Value | Notes |
|-----------|-------|-------|
| Authentication | `webhook` | No OAuth2 required -- uses a simple webhook URL |
| Webhook URI | `YOUR_DISCORD_WEBHOOK_URL_HERE` | Replace with the full webhook URL from the HR Manager channel |

**Workflow JSON parameters:**

```json
{
  "authentication": "webhook",
  "webhookUri": "YOUR_DISCORD_WEBHOOK_URL_HERE",
  "content": "🐾 **15-Day Audit Due — Cloud9 Canine**\n**Groomer:** {{ $json[\"Groomer Name\"] }}\n**Start Date:** {{ $json[\"Start Date\"] }}\n**Action:** Schedule the Equipment & Safety Audit today.",
  "options": {}
}
```

**Execution behavior:** The node runs once per item in the input array. If the Filter node returned 3 matching groomers, this node executes 3 times and posts 3 separate Discord messages.

**Message template (exact content from the workflow JSON):**

```
🐾 **15-Day Audit Due — Cloud9 Canine**
**Groomer:** {{ $json["Groomer Name"] }}
**Start Date:** {{ $json["Start Date"] }}
**Action:** Schedule the Equipment & Safety Audit today.
```

**Rendered example for Jordan Kim on 2026-04-08:**

```
🐾 15-Day Audit Due -- Cloud9 Canine
Groomer: Jordan Kim
Start Date: 2026-03-24
Action: Schedule the Equipment & Safety Audit today.
```

**Template variables available:**

| Variable | Source | Example Value |
|----------|--------|---------------|
| `{{ $json["Groomer Name"] }}` | Sheet column | `Jordan Kim` |
| `{{ $json["Start Date"] }}` | Sheet column (raw value) | `2026-03-24` |
| `{{ $json["Assigned Supervisor Email"] }}` | Sheet column | `supervisor.diaz@cloud9canine.test` |
| `{{ $json["_today"] }}` | Debug field from Filter node | `2026-04-08` |
| `{{ $json["_targetDate"] }}` | Debug field from Filter node | `2026-03-24` |
| `{{ $json["_normalizedStartDate"] }}` | Debug field from Filter node | `2026-03-24` |

**Note on date formatting:** `$json["Start Date"]` renders the raw value from the spreadsheet. If the sheet stores dates as `3/24/2026`, that is what appears in the Discord message. Use `$json["_normalizedStartDate"]` instead for guaranteed YYYY-MM-DD formatting.

**Cross-reference:** See `docs/notification-format.md` for format details, multi-match behavior, and customization options.

---

## 5. Setting Up Credentials

### 5.1 Google Sheets

#### Option A -- OAuth2 (recommended)

Use this option when the spreadsheet is private or when you want the most secure configuration.

1. Go to [Google Cloud Console](https://console.cloud.google.com/).
2. Create a new project (or select an existing one).
3. Navigate to **APIs & Services** > **Library**.
4. Search for and enable the **Google Sheets API**.
5. Go to **APIs & Services** > **Credentials** > **Create Credentials** > **OAuth 2.0 Client ID**.
6. Application type: **Web application**.
7. Add the n8n OAuth redirect URI: `https://your-n8n-instance.com/rest/oauth2-credential/callback`.
8. Copy the **Client ID** and **Client Secret**.
9. In n8n, go to **Credentials** > **New Credential** > **Google Sheets OAuth2 API**.
10. Paste the Client ID and Client Secret. Click **Connect** and authorize access.
11. In the Read Groomers Sheet node, select this credential from the dropdown.

#### Option B -- Public sheet read (simplest)

Use this option when the spreadsheet contains no sensitive data and credential-free simplicity is preferred.

1. Open the Google Sheet and click **Share**.
2. Under **General access**, change the dropdown to **Anyone with the link** and confirm the role is **Viewer**.
3. In the n8n Read Groomers Sheet node, switch from ID mode to URL mode.
4. Paste the full sheet URL into the URL field.
5. No credential configuration is needed -- n8n reads the public sheet directly.

### 5.2 Discord Webhook

1. Open Discord and navigate to the HR Manager channel.
2. Open **Server Settings** > **Integrations** > **Webhooks**.
3. Click **New Webhook**.
4. Name the webhook `Cloud9 HR Alerts`.
5. Confirm the channel is set to the HR Manager channel.
6. Click **Copy Webhook URL** -- keep this URL private. Anyone with it can post to the channel.
7. In the n8n workflow, click the **Discord: Notify Supervisor** node and paste the URL into the `YOUR_DISCORD_WEBHOOK_URL_HERE` field.

---

## 6. Testing the Workflow

### 6.1 Verify the Sample Data

Before running the workflow, confirm the Google Sheet contains the expected data:

1. Open the Google Sheet and locate the row for **Jordan Kim**.
2. Confirm the Start Date is `2026-03-24`.
3. If you are running on a date other than 2026-04-08, edit any groomer's Start Date to be exactly today minus 15 days. For example, if today is 2026-04-20, set a Start Date to `2026-04-05`.
4. Verify all other rows have dates that do NOT match today minus 15 -- this ensures only the intended groomer triggers a notification.

**Expected matches by run date (using the sample data):**

| Run Date | Target Date (Today - 15) | Matched Groomer |
|----------|--------------------------|-----------------|
| 2026-04-07 | 2026-03-23 | Alex Rivera |
| 2026-04-08 | 2026-03-24 | Jordan Kim |
| 2026-04-07 through 2026-04-08 | (see above) | One groomer per day |
| Any other date | No match in sample data | No notification (silent) |

### 6.2 Run a Manual Test

1. Open the workflow in the n8n editor.
2. Click **Execute Workflow** (play button at the top of the canvas).
3. Watch each node turn green as it executes.
4. Click the **Filter: Exactly 15 Days Ago** node output panel.
5. Confirm 1 item appears with `_targetDate = "2026-03-24"` (for a run date of 2026-04-08).
6. Click the **IF: Any Matches?** node output panel.
7. Confirm the item routed through the true branch (index 0).
8. Open the HR Manager Discord channel and confirm the notification message arrived.

### 6.3 Verify the Debug Fields

After running, click the Filter node and inspect its output panel. Each matched item should contain three debug fields:

| Field | Expected Value (April 8 run) | Purpose |
|-------|------------------------------|---------|
| `_today` | `2026-04-08` | Confirms the NY-pinned date evaluation |
| `_targetDate` | `2026-03-24` | Confirms the 15-day subtraction |
| `_normalizedStartDate` | `2026-03-24` | Confirms the Start Date was parsed correctly |

If any of these values look wrong, check the `TZ` constant in the Code node and the raw Start Date value in the spreadsheet.

### 6.4 Test the Silent Path

This test confirms the workflow stays quiet when no groomers match.

1. Edit all groomer rows in the Google Sheet so that no Start Date equals today minus 15 days. For example, set every date to `2025-01-01`.
2. Run the workflow by clicking **Execute Workflow**.
3. The Filter node returns 0 items.
4. The IF node does not execute (no items to evaluate).
5. No Discord message appears in the HR Manager channel.
6. The workflow ends with all executed nodes showing green -- no errors.

This confirms the "silent on no match" requirement.

### 6.5 Capture Proof Screenshots

1. After a successful test run, take a full-window screenshot of the n8n canvas showing all nodes with green status indicators.
2. Switch to the Discord HR Manager channel and take a screenshot of the notification message.
3. Save both screenshots to the `proof/` directory:
   - `proof/execution-success.png` -- the n8n canvas with green nodes
   - `proof/discord-notification.png` -- the Discord notification

---

## 7. Troubleshooting

### 7.1 Workflow ran but no Discord message appeared

**Most likely cause:** No groomer in the sheet has a Start Date that is exactly today minus 15 days. This is correct behavior -- the workflow stays silent when there are no matches.

**How to verify:**

1. Open the n8n execution log and click the most recent run.
2. Inspect the Filter node output. If it shows 0 items, the date math found no matches.
3. To force a match for testing, add a row to the sheet with Start Date set to exactly today minus 15 days and re-run.

---

### 7.2 Filter returned 0 items but a groomer should match

**Likely causes:**

- **Column header mismatch.** The Code node references `row['Start Date']` with that exact casing and spacing. If the column is named `start date`, `StartDate`, or `Start  Date` (extra space), the lookup returns `undefined` and the row is skipped.
- **Date format not recognized.** Inspect the raw Start Date value in the Read Groomers Sheet output. Then check `_normalizedStartDate` in the Filter output to see what the normalizer produced. If it is `null`, the format was not parseable.
- **Timezone drift.** Confirm `const TZ = 'America/New_York';` is unchanged in the Code node. If someone changed it to a different timezone, "today" shifts and the target date changes.

**How to fix:**

1. Click the Read Groomers Sheet node and verify the column header is exactly `Start Date`.
2. If the date format is unusual, consider reformatting the column in Google Sheets to `YYYY-MM-DD`.

---

### 7.3 Google Sheets node fails with authentication error

**Likely causes:**

- The sheet is not shared publicly and no OAuth2 credential is configured.
- The OAuth2 token has expired (tokens expire after a period of inactivity).

**How to fix:**

1. Re-check sharing: the sheet must be set to "Anyone with the link -- Viewer" for credential-free reads.
2. If using OAuth2, go to **Credentials** in n8n, open the Google Sheets OAuth2 credential, and click **Reconnect** to refresh the token.

---

### 7.4 Discord node fails or shows "Invalid Webhook Token"

**Likely cause:** The webhook URL was deleted or regenerated in Discord after it was pasted into the n8n node.

**How to fix:**

1. Open Discord and navigate to **Server Settings** > **Integrations** > **Webhooks**.
2. Check if the `Cloud9 HR Alerts` webhook still exists.
3. If it was deleted, create a new webhook and copy the new URL.
4. Update the URL in the Discord: Notify Supervisor node and save the workflow.

---

### 7.5 Discord message shows wrong date format

**Cause:** The `$json["Start Date"]` expression renders the raw value from the spreadsheet. If the sheet stores the date as `3/24/2026` or `March 24, 2026`, that exact string appears in the Discord message.

**How to fix:** Replace `$json["Start Date"]` in the Discord node's content field with `$json["_normalizedStartDate"]`. The debug field is always formatted as YYYY-MM-DD regardless of the raw sheet format.

---

### 7.6 Workflow only alerts for some groomers, not all

**Likely cause:** Duplicate or malformed column headers in the spreadsheet. Google Sheets can create `Start Date` and `Start Date 2` when data is pasted incorrectly. The n8n Sheets node may map values to the wrong key.

**How to fix:**

1. Open the Google Sheet and inspect the header row for duplicate column names.
2. Run the workflow and click the Read Groomers Sheet output. Verify every row has the expected `Start Date` value under the correct key.
3. If duplicates exist, delete the extra column and re-run.

---

### 7.7 Workflow doesn't fire at 9 AM

**Likely causes:**

- The workflow is not toggled to Active. Check the toggle in the top-right of the workflow editor -- it must show green/active.
- The n8n instance was down or restarting at the scheduled fire time. The Schedule Trigger requires n8n to be running at the exact cron time.

**How to fix:**

1. Confirm the workflow shows as **Active** in the n8n workflow list.
2. Check the n8n server logs for any errors or restarts around 9:00 AM.
3. If using Docker, verify the container is running and the system clock is correct: `docker exec <container> date`.

---

## 8. Customization Guide

### 8.1 Change the Schedule Time

Open the **Schedule Trigger (09:00 Daily)** node and update the cron expression.

| Desired Schedule | Cron Expression |
|------------------|-----------------|
| 8:00 AM daily | `0 8 * * *` |
| 9:00 AM weekdays only | `0 9 * * 1-5` |
| 9:00 AM Monday only | `0 9 * * 1` |
| 7:00 AM and 3:00 PM daily | `0 7,15 * * *` |
| Every 6 hours daily | `0 */6 * * *` |

Remember that the cron fires in n8n server time. The Code node's timezone pinning ensures the date calculation is always correct for America/New_York regardless of the server's location.

### 8.2 Change the Audit Day (e.g., 30-Day Instead of 15-Day)

Open the **Filter: Exactly 15 Days Ago** Code node and find this line:

```javascript
const targetUTC = new Date(todayUTC.getTime() - 15 * 24 * 60 * 60 * 1000);
```

Change `15` to your desired number of days. For a 30-day audit window:

```javascript
const targetUTC = new Date(todayUTC.getTime() - 30 * 24 * 60 * 60 * 1000);
```

No other changes are needed. The rest of the logic (normalization, comparison, output) works the same way regardless of the day count.

### 8.3 Add Supervisor Email to the Discord Message

Open the **Discord: Notify Supervisor** node and append a line to the content field:

```
🐾 **15-Day Audit Due — Cloud9 Canine**
**Groomer:** {{ $json["Groomer Name"] }}
**Start Date:** {{ $json["Start Date"] }}
**Supervisor:** {{ $json["Assigned Supervisor Email"] }}
**Action:** Schedule the Equipment & Safety Audit today.
```

The `Assigned Supervisor Email` field is already present in every item that passes through the Filter node -- it flows through from the original spreadsheet row.

### 8.4 Send to Multiple Discord Channels

To notify a second channel (e.g., a general operations channel) in addition to the HR Manager channel:

1. Right-click the **Discord: Notify Supervisor** node and select **Duplicate**.
2. Rename the duplicate (e.g., "Discord: Notify Operations").
3. Open the duplicate and replace the webhook URL with the URL for the second channel.
4. Connect the **IF: Any Matches?** node's true branch (index 0) to both Discord nodes.
5. Save the workflow.

Both nodes receive the same items and post messages in parallel.

### 8.5 Add Error Alerting

The current workflow has no error handler. If the Google Sheets read fails or the Discord send fails, the workflow stops with an error visible only in the n8n execution log. To add proactive error alerting:

1. Create a separate **Error Trigger** node in the workflow (or in a dedicated error-handler workflow).
2. Add a **Discord** node connected to the Error Trigger. Configure it with a webhook URL for an alerts channel.
3. Set the message content to:

```
⚠️ **Cloud9 Audit Workflow Error**
**Message:** {{ $json.execution.error.message }}
**Node:** {{ $json.execution.error.node }}
**Execution:** {{ $json.execution.id }}
```

4. In the workflow settings (gear icon), set **Error Workflow** to the workflow containing the Error Trigger.

This ensures the team is alerted via Discord if the Google Sheets read or Discord send fails unexpectedly.

### 8.6 Timezone Change

If the business operates in a different timezone, open the **Filter: Exactly 15 Days Ago** Code node and change the `TZ` constant:

```javascript
// Before
const TZ = 'America/New_York';

// After (example: Pacific Time)
const TZ = 'America/Los_Angeles';
```

Use a valid [IANA timezone identifier](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones). Common options:

| Timezone | IANA Identifier |
|----------|-----------------|
| Eastern | `America/New_York` |
| Central | `America/Chicago` |
| Mountain | `America/Denver` |
| Pacific | `America/Los_Angeles` |

If the desired fire time should also shift (e.g., 9:00 AM Pacific instead of 9:00 AM Eastern), update the Schedule Trigger cron expression as described in [Section 8.1](#81-change-the-schedule-time). The cron fires in server time, so adjust accordingly.
