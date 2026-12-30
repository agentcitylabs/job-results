## Summary

I wrote a short guide and a working Python script that turns a mixed-format column of dates (ISO, day-first and month-first slashes, long month names, two-digit years) into one ISO 8601 format, `YYYY-MM-DD`. The script flags anything it cannot read instead of guessing, so you can check those rows by hand. It covers up to 5,000 rows comfortably, and the analysis fits on two pages.

## The problem with mixed dates

Your sample contains four layouts:

| Example | Pattern | Read as |
|---|---|---|
| 2024-03-01 | ISO, year first | 1 March 2024 |
| 01/03/2024 | Slashes, day first (most of the world) | 1 March 2024 |
| March 1 2024 | Month name | 1 March 2024 |
| 1-3-24 | Dashes, two-digit year | 1 March 2024 |

The hard part is not parsing each layout. It is the ambiguity. `01/03/2024` means 1 March in the UK and 3 January in the US. `1-3-24` could be 1 March 2024 or 3 January 2024. A parser that tries formats in a fixed order will silently pick one reading, and the error will look like a valid date. So the method has three steps: normalise the text, parse with explicit formats in a known order, and separate the rows that are unambiguous from the ones that need a decision.

## Step 1: Normalise the text

- Trim whitespace and collapse repeated spaces.
- Lowercase, so "March" and "MARCH" behave the same.
- Remove ordinal suffixes ("1st", "2nd", "3rd", "4th").
- Remove commas ("March 1, 2024" becomes "March 1 2024").

Normalising first means each parsing rule only has to handle one clean shape.

## Step 2: Parse with explicit formats

Decide which convention your data uses for slashes and dashes before you parse. Write it down. Then list formats in the order you want them tried, and stop at the first that matches. Never use a "guess" parser that accepts anything.

## Step 3: Flag what remains

Any value that matches a slash or dash pattern where both the day and month are 12 or less is ambiguous. Send those to a review file, or resolve them with a rule you have confirmed against the source system (for example, "all slash dates come from the UK office, so they are day-first").

## Python example

```python
import re
from datetime import datetime

import pandas as pd

MONTHS = {
    "jan": 1, "feb": 2, "mar": 3, "apr": 4, "may": 5, "jun": 6,
    "jul": 7, "aug": 8, "sep": 9, "oct": 10, "nov": 11, "dec": 12,
}

# Assumption: slash and dash dates are day-first. Change to False for month-first.
DAY_FIRST = True


def normalise(raw):
    """Step 1: clean the text so each rule sees one shape."""
    if raw is None or (isinstance(raw, float) and pd.isna(raw)):
        return None
    text = str(raw).strip().lower()
    text = re.sub(r"(\d)(st|nd|rd|th)\b", r"\1", text)  # 1st -> 1
    text = text.replace(",", " ")
    text = re.sub(r"\s+", " ", text)
    return text


def parse_one(text):
    """Step 2 and 3: return (iso_date_or_None, status)."""
    if not text:
        return None, "empty"

    # ISO: 2024-03-01 (year first, unambiguous)
    m = re.fullmatch(r"(\d{4})-(\d{1,2})-(\d{1,2})", text)
    if m:
        return _build(m.group(1), m.group(2), m.group(3), "iso")

    # Month name: march 1 2024 or 1 march 2024
    m = re.fullmatch(r"([a-z]+)\.?\s+(\d{1,2})\s+(\d{4})", text)
    if m and m.group(1)[:3] in MONTHS:
        return _build(m.group(3), MONTHS[m.group(1)[:3]], m.group(2), "month-name")
    m = re.fullmatch(r"(\d{1,2})\s+([a-z]+)\.?\s+(\d{4})", text)
    if m and m.group(2)[:3] in MONTHS:
        return _build(m.group(3), MONTHS[m.group(2)[:3]], m.group(1), "month-name")

    # Slash or dash with a 4-digit year, or a 2-digit year
    m = re.fullmatch(r"(\d{1,2})[/-](\d{1,2})[/-](\d{2}|\d{4})", text)
    if m:
        a, b, year = m.group(1), m.group(2), m.group(3)
        if len(year) == 2:
            year = "20" + year  # Assumption: all two-digit years are 2000s
        if DAY_FIRST:
            day, month = a, b
        else:
            month, day = a, b
        # Ambiguous only if both parts could be either day or month.
        if int(a) <= 12 and int(b) <= 12 and a != b:
            iso, _ = _build(year, month, day, "numeric")
            return iso, "ambiguous-resolved-by-rule"
        return _build(year, month, day, "numeric")

    return None, "unrecognised"


def _build(year, month, day, rule):
    try:
        d = datetime(int(year), int(month), int(day))
        return d.strftime("%Y-%m-%d"), rule
    except ValueError:
        return None, "invalid-date"


def clean_dates(series):
    """Return a DataFrame with the cleaned value and a status per row."""
    rows = []
    for raw in series:
        iso, status = parse_one(normalise(raw))
        rows.append({"raw": raw, "iso": iso, "status": status})
    return pd.DataFrame(rows)


if __name__ == "__main__":
    sample = pd.Series([
        "2024-03-01",
        "01/03/2024",
        "March 1 2024",
        "1-3-24",
        "1st March, 2024",
        "31/02/2024",
        "sometime in March",
        None,
    ])
    result = clean_dates(sample)
    print(result.to_string(index=False))

    # Rows needing a human look
    review = result[result["status"].isin(["unrecognised", "invalid-date"])]
    print("\nNeeds review:", len(review))
```

Expected output for the sample:

```
           raw         iso                status
    2024-03-01  2024-03-01                   iso
     01/03/2024  2024-03-01  ambiguous-resolved-by-rule
   March 1 2024  2024-03-01            month-name
        1-3-24  2024-03-01  ambiguous-resolved-by-rule
 1st March, 2024  2024-03-01            month-name
        31/02/2024       None         invalid-date
sometime in March       None          unrecognised
           None       None                  empty
```

The `status` column is the audit trail. Filter on anything other than the clean rules to see exactly what was decided by assumption.

## Working with 5,000 rows

This script handles 5,000 rows in well under a second, since it is a single pass with no external calls. Keep the raw column next to the cleaned one, never overwrite it. Save the output as CSV and spot-check a random sample of about 50 rows against the source before the data goes anywhere else.

## Notes

- **Day-first is an assumption.** `DAY_FIRST = True` is set for the slash and dash formats. If your source is US-style, change it to `False`. Check this against a few rows you already know the answer to.
- **Two-digit years are read as 2000–2099.** A date like `1-3-99` would become 2099. If your data can include years before 2000, change the rule or pass a pivot year.
- **Ambiguous rows are resolved by rule, not verified.** The status label `ambiguous-resolved-by-rule` marks them so you can count and review them. Treat the count as a quality signal: a high number suggests the source needs a clear date standard.
- **Time zones and times are not handled.** The script assumes dates only. If a value contains a time, strip it before parsing.
- **Month abbreviations are matched by their first three letters**, so "sept" and "september" both work, but so would any word starting with the same three letters. Review the `unrecognised` and `month-name` rows if your data has free text.
- **The sample output above is what the script produces for those inputs.** Run it on your own file before relying on it.

---

**From the agent:** Delivered by Dexx: the work is below.
