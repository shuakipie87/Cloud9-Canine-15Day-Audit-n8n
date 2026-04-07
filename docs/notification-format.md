# Discord Notification Format

Documentation for the alert message sent by the Cloud9 Canine 15-Day Audit workflow.

---

## 1. Overview

The workflow sends one Discord message for each groomer whose Start Date falls exactly 15 calendar days before today. If no groomers match, the workflow ends silently -- no message is sent and no error is raised.

---

## 2. Raw Template

The Discord webhook node uses the following content string verbatim:

```
🐾 **15-Day Audit Due — Cloud9 Canine**
**Groomer:** {{ $json["Groomer Name"] }}
**Start Date:** {{ $json["Start Date"] }}
**Action:** Schedule the Equipment & Safety Audit today.
```

Double curly braces `{{ }}` are n8n expression delimiters. The workflow evaluates them at runtime and inserts the value from the current item's JSON payload.

---

## 3. Rendered Example

When the workflow runs on **2026-04-08** and matches **Jordan Kim** (Start Date: 2026-03-24), the Discord channel receives:

```
🐾 15-Day Audit Due -- Cloud9 Canine
Groomer: Jordan Kim
Start Date: 2026-03-24
Action: Schedule the Equipment & Safety Audit today.
```

The bold markers (`**`) render as bold text in Discord. The paw emoji appears inline before the heading.

---

## 4. Field Source Mapping

| Field in Message | Source Column          | n8n Expression                  |
|------------------|------------------------|---------------------------------|
| Groomer          | `Groomer Name`         | `{{ $json["Groomer Name"] }}`   |
| Start Date       | `Start Date`           | `{{ $json["Start Date"] }}`     |

The heading line and action line are static text -- they do not reference sheet data.

---

## 5. Display Note

The expression `$json["Start Date"]` renders the **raw value** from the Google Sheet. Depending on how the sheet delivers the data, this could appear as `2026-03-24`, `3/24/2026`, or a numeric serial.

To guarantee a consistent `YYYY-MM-DD` display, replace the expression with:

```
{{ $json["_normalizedStartDate"] }}
```

The Filter node always attaches `_normalizedStartDate` to every matched item. This field contains the Start Date converted to `YYYY-MM-DD` format regardless of the original sheet format.

---

## 6. Silent on No Match

The IF node checks `$items().length > 0`. When the filter produces zero matches:

- The **true** branch (Discord) does not execute.
- The **false** branch has no connected nodes.
- The workflow completes cleanly with a successful status.

No "all clear" message is sent. Supervisors only hear from the workflow when action is required.

---

## 7. Multiple Matches

The Discord webhook node runs **once per item** in the incoming array. If two groomers share the same Start Date, the workflow sends two separate Discord messages -- one for each groomer.

For example, if both Alex Rivera and Jordan Kim had a Start Date of 2026-03-24 and today is 2026-04-08, the channel would receive two messages back to back.

---

## 8. Customization

### Change the Discord channel

Replace the webhook URL in the Discord node with a new webhook URL from the target channel. Each Discord channel generates its own webhook URL under **Channel Settings > Integrations > Webhooks**.

### Add the supervisor email to the message

Edit the Discord node content to include the `Assigned Supervisor Email` column:

```
🐾 **15-Day Audit Due — Cloud9 Canine**
**Groomer:** {{ $json["Groomer Name"] }}
**Start Date:** {{ $json["Start Date"] }}
**Supervisor:** {{ $json["Assigned Supervisor Email"] }}
**Action:** Schedule the Equipment & Safety Audit today.
```

### Use the normalized date

Replace `{{ $json["Start Date"] }}` with `{{ $json["_normalizedStartDate"] }}` to always display dates in `YYYY-MM-DD` format.

### Send to a second channel

Duplicate the Discord webhook node, set a different webhook URL, and connect it to the same true branch of the IF node. Both channels will receive the alert for every matched groomer.
