# Date Logic Explained

A detailed walkthrough of the date comparison logic in the **Filter: Exactly 15 Days Ago** Code node.

---

## Why Date Logic Is Harder Than It Looks

Three forces conspire to make a simple "15 days ago" check surprisingly fragile:

**The n8n server timezone is unpredictable.** A self-hosted n8n instance might run in UTC, America/Chicago, or whatever the host OS defaults to. n8n Cloud uses UTC. The workflow must produce consistent results regardless of server timezone.

**Google Sheets delivers dates in multiple formats.** Depending on the sheet's locale, the Sheets API version, and whether the column is formatted as a date or plain text, the n8n Google Sheets node may return any of:

| Format               | Example            |
|----------------------|--------------------|
| ISO string           | `2026-03-24`       |
| US string            | `3/24/2026`        |
| Numeric serial       | `46107`            |
| JavaScript Date      | `Date` object      |
| Bare numeric string  | `"46107"`          |

A single comparison strategy that only handles one format will silently skip rows delivered in another format.

**DST transitions create non-24-hour days.** When Daylight Saving Time begins, one calendar day is only 23 hours long. When it ends, one calendar day is 25 hours long. Subtracting `15 * 24 * 60 * 60 * 1000` milliseconds from a local-time timestamp can land on the wrong calendar date if a DST transition falls within that 15-day window.

The Code node addresses all three problems with a deliberate three-step strategy.

---

## 1. Step 1 -- Pin "Today" to America/New_York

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

### How it works

`Intl.DateTimeFormat` accepts a `timeZone` option that converts the current instant to the wall-clock date in that zone. The `en-CA` locale is a deliberate choice -- Canadian English always formats dates as `YYYY-MM-DD`, which matches ISO 8601. No manual string assembly is needed.

The function calls `new Date()` (the current UTC instant) and formats it through the America/New_York lens. The result is a plain string like `"2026-04-08"`.

### Why this matters

Consider an n8n server running in UTC at 11:30 PM Eastern on April 7. In UTC, the clock already reads April 8. Without timezone pinning, the workflow would compute the target date as March 24 (15 days before April 8) when the business day in New York is still April 7 and the correct target is March 23.

By pinning to `America/New_York`, the workflow always sees the same calendar date that Cloud9 Canine's office sees.

---

## 2. Step 2 -- UTC Midnight Arithmetic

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

### How it works

`ymdToUTC` takes a `YYYY-MM-DD` string and returns a `Date` object set to midnight UTC on that date. `utcToYmd` does the reverse -- extracts the UTC year, month, and day components and returns them as a formatted string.

The 15-day subtraction then operates entirely in UTC-midnight space:

```javascript
const todayYmd = todayInTZ(TZ);
const todayUTC = ymdToUTC(todayYmd);
const targetUTC = new Date(todayUTC.getTime() - 15 * 24 * 60 * 60 * 1000);
const targetYmd = utcToYmd(targetUTC);
```

### Why this is safe

Both `todayUTC` and `targetUTC` are midnight-UTC timestamps. UTC does not observe Daylight Saving Time. Every day in UTC is exactly 24 hours (86,400,000 milliseconds). Subtracting `15 * 86400000` ms from any UTC midnight always lands on another UTC midnight exactly 15 calendar days earlier.

The local timezone (America/New_York) was used only in Step 1 to determine which calendar date counts as "today." Once that date is captured as a string, all arithmetic happens in the timezone-free UTC-midnight domain.

---

## 3. Step 3 -- normalizeStartDate(): Accept Any Format

This function converts whatever Google Sheets delivers into a `YYYY-MM-DD` string that can be compared directly against `targetYmd`.

```javascript
function normalizeStartDate(raw) {
  if (raw === null || raw === undefined || raw === '') return null;
  if (raw instanceof Date && !isNaN(raw.getTime())) {
    return utcToYmd(new Date(Date.UTC(raw.getFullYear(), raw.getMonth(), raw.getDate())));
  }
  if (typeof raw === 'number' && isFinite(raw)) {
    const epoch = Date.UTC(1899, 11, 30);
    const ms = epoch + Math.floor(raw) * 24 * 60 * 60 * 1000;
    return utcToYmd(new Date(ms));
  }
  const str = String(raw).trim();
  const isoMatch = str.match(/^(\d{4})-(\d{1,2})-(\d{1,2})/);
  if (isoMatch) {
    const y = Number(isoMatch[1]), m = Number(isoMatch[2]), d = Number(isoMatch[3]);
    return `${y}-${String(m).padStart(2,'0')}-${String(d).padStart(2,'0')}`;
  }
  const usMatch = str.match(/^(\d{1,2})\/(\d{1,2})\/(\d{2,4})$/);
  if (usMatch) {
    const m = Number(usMatch[1]), d = Number(usMatch[2]);
    let y = Number(usMatch[3]);
    if (y < 100) y += 2000;
    return `${y}-${String(m).padStart(2,'0')}-${String(d).padStart(2,'0')}`;
  }
  if (/^\d+$/.test(str)) return normalizeStartDate(Number(str));
  const parsed = new Date(str);
  if (!isNaN(parsed.getTime())) {
    return utcToYmd(new Date(Date.UTC(parsed.getFullYear(), parsed.getMonth(), parsed.getDate())));
  }
  return null;
}
```

### Branch-by-branch explanation

**Null / undefined / empty string guard.** If the cell is blank or missing, the function returns `null` immediately. The caller treats `null` as "no valid date" and skips the row.

**JavaScript Date instance.** Some Sheets API responses deliver dates as native `Date` objects. The function extracts the local year, month, and day (ignoring time-of-day) and builds a UTC-midnight date to convert to `YYYY-MM-DD`. This avoids timezone-offset drift that would occur if the Date's UTC accessors were used directly on a local-midnight date.

**Numeric serial (Excel/Sheets epoch).** Google Sheets stores dates internally as a serial number counting days since December 30, 1899 (UTC). The value `46107` represents March 24, 2026. The function converts the serial to milliseconds from the epoch and formats the result. `Math.floor` discards any fractional day (time component).

**ISO string (regex: `^\d{4}-\d{1,2}-\d{1,2}`).** Matches strings like `"2026-03-24"` or `"2026-3-24"`. The regex is intentionally loose on digit count to handle single-digit months and days. The function zero-pads the extracted components and returns a normalized `YYYY-MM-DD` string.

**US date string (regex: `^\d{1,2}/\d{1,2}/\d{2,4}$`).** Matches strings like `"3/24/2026"` or `"3/24/26"`. Two-digit years are assumed to be in the 2000s (e.g., `26` becomes `2026`). The function reorders the components from M/D/Y to Y-M-D.

**Numeric string delegation.** If the string contains only digits (e.g., `"46107"`), the function converts it to a number and calls itself recursively, hitting the numeric serial branch on the second pass.

**Last-resort `new Date(str)`.** If no regex matched, the function tries the built-in JavaScript date parser as a final fallback. This handles formats like `"March 24, 2026"` or `"24 Mar 2026"`. If the parse succeeds, the result is converted to `YYYY-MM-DD`.

**Return `null` on failure.** If every branch fails, the function returns `null`. The row is silently skipped -- no error is thrown, and the workflow continues processing other rows.

---

## 4. Worked Example: April 8, 2026

Walking through the complete logic for today = April 8, 2026 and Jordan Kim's Start Date = `"2026-03-24"`.

### Determine today's date

```
todayInTZ('America/New_York')
  → new Date() formatted in America/New_York with en-CA locale
  → "2026-04-08"
```

### Convert to UTC midnight

```
ymdToUTC("2026-04-08")
  → Date.UTC(2026, 3, 8)
  → 2026-04-08T00:00:00.000Z
```

### Subtract 15 days

```
15 * 24 * 60 * 60 * 1000 = 1,296,000,000 ms

2026-04-08T00:00:00.000Z - 1,296,000,000 ms
  → 2026-03-24T00:00:00.000Z
```

### Format the target

```
utcToYmd(2026-03-24T00:00:00.000Z)
  → "2026-03-24"
```

### Normalize the Start Date

```
normalizeStartDate("2026-03-24")
  → raw is a string, not null/undefined/empty
  → not a Date instance
  → not a number
  → trimmed string: "2026-03-24"
  → ISO regex matches: y=2026, m=3, d=24
  → returns "2026-03-24"
```

### Compare

```
"2026-03-24" === "2026-03-24"  →  true  →  match
```

Jordan Kim is included in the output array. The Discord node sends the notification.

---

## 5. What "Exactly 15 Days" Means

The workflow counts **calendar days**, not business days. Weekends and holidays count.

- **Day 0** is the groomer's Start Date.
- **Day 15** is 15 full calendar days after the start.
- The filter matches **only** Day 15. Day 14 and Day 16 produce no match.

This means each groomer triggers exactly one alert -- on the single day that is precisely 15 calendar days after their start. If the workflow does not run on that day (server downtime, disabled workflow), the alert is permanently missed for that groomer.

### Example timeline

| Groomer      | Start Date | Day 15 (Alert Date) |
|--------------|------------|----------------------|
| Jordan Kim   | 2026-03-24 | 2026-04-08           |
| Alex Rivera  | 2026-03-23 | 2026-04-07           |
| Sam Patel    | 2026-03-22 | 2026-04-06           |
| Morgan Lee   | 2026-03-08 | 2026-03-23           |
| Casey Brown  | 2026-04-06 | 2026-04-21           |

---

## 6. DST Safety Proof

US Eastern Daylight Saving Time in 2026 begins on **March 8 at 02:00 AM** -- clocks spring forward to 03:00 AM, making March 8 a 23-hour day.

### The dangerous scenario

Suppose today is **2026-03-23** and the target is **2026-03-08** (15 days earlier). March 8 is the DST transition day.

**Naive local-time approach (broken):**

```
Local midnight March 23 = 2026-03-23T04:00:00Z  (UTC-4, EDT)
Subtract 15 * 86400000 ms = 1,296,000,000 ms
Result = 2026-03-08T04:00:00Z
```

But `2026-03-08T04:00:00Z` in America/New_York is `2026-03-08T00:00:00 EDT` -- except EDT had not started yet at midnight on March 8. The actual local midnight was `2026-03-08T05:00:00Z` (EST, UTC-5). The naive subtraction lands at the wrong local time, and depending on how the date is extracted, could yield March 7 instead of March 8.

**UTC midnight approach (correct):**

```
todayInTZ('America/New_York') → "2026-03-23"
ymdToUTC("2026-03-23") → 2026-03-23T00:00:00.000Z
Subtract 1,296,000,000 ms → 2026-03-08T00:00:00.000Z
utcToYmd(result) → "2026-03-08"
```

Both dates are pinned to UTC midnight. UTC has no DST. The 15-day span contains exactly `15 * 86,400,000` milliseconds in UTC regardless of what happens in any local timezone. The subtraction always produces the correct calendar date.

### Why Step 1 still matters

The UTC-midnight trick makes the subtraction safe, but it does not help determine which calendar date is "today" in New York. That is Step 1's job. Without `todayInTZ`, a UTC server at 11 PM Eastern could disagree with New York about which day it is -- and the entire 15-day calculation would be off by one.

The two steps work together: Step 1 captures the correct local date as a string, and Step 2 does timezone-safe arithmetic on that string.

---

## 7. Edge Cases Handled by the Code

| Edge Case                          | Behavior                                                    |
|------------------------------------|-------------------------------------------------------------|
| Blank Start Date cell              | `normalizeStartDate` returns `null`; row skipped            |
| Start Date as numeric serial       | Converted via Excel epoch (1899-12-30); compared normally   |
| Start Date as `"3/24/26"`          | US regex matches; year becomes 2026; compared normally      |
| Start Date as `"March 24, 2026"`   | Last-resort `new Date()` parses it; compared normally       |
| Unparseable string (e.g., `"N/A"`) | `new Date("N/A")` is invalid; returns `null`; row skipped   |
| Multiple groomers match            | All are returned in the output array; Discord sends one message each |
| Zero groomers match                | Empty array returned; IF node false branch; workflow ends silently   |
| Fractional serial (e.g., `46107.75`) | `Math.floor` discards the time fraction; date is correct  |
