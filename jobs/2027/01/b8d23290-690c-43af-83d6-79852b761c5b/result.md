## Summary

This page shows how to turn a column of mixed date text (`2024-03-01`, `01/03/2024`, `March 1 2024`, `1-3-24`) into one standard format, ISO 8601 (`2024-03-01`). The Python script below parses each cell, labels the ones it cannot read with certainty, and writes a clean CSV. Run it on the full file of up to 5,000 rows, then review the flagged rows before you rely on the result.

## The problem in one line

Most of the trouble is not the formats themselves. It is that `01/03/2024` and `1-3-24` can mean two different dates. Reading them with the wrong convention does not raise an error. It quietly gives you a valid but wrong date, which is why the approach below flags them instead of guessing.

## The approach

1. **Normalise the text.** Collapse extra spaces, trim the ends, and strip ordinal suffixes (`1st`, `2nd`) so `March 1st 2024` reads like `March 1 2024`.
2. **Try the unambiguous formats first.** ISO dates (`2024-03-01`) and named months (`March 1 2024`, `1 March 2024`) have only one reading.
3. **Treat numeric dates as a special case.** For `a/b/yyyy` or `a-b-yy`, test both readings: day-first and month-first.
   - If only one reading is a real calendar date (for example `25/03/2024` cannot be month-first), use it.
   - If both readings are real and differ, choose the convention you set, and mark the row `ambiguous`.
   - If neither works (for example `31/02/2024`), mark it `unparsed`.
4. **Output one format.** Write ISO 8601 (`YYYY-MM-DD`). It sorts correctly as text, and spreadsheets and databases read it without locale settings.
5. **Keep the raw value.** Never overwrite the original column. Keep it next to the cleaned one so anyone can audit a conversion.

## The Python example

This uses only the standard library, plus pandas for reading and writing the file.

```python
import re
from datetime import datetime, date

import pandas as pd

# True:  01/03/2024 means 1 March 2024 (day first, common outside the US)
# False: 01/03/2024 means 3 January 2024 (month first, common in the US)
DAY_FIRST = True

NAMED_FORMATS = [
    "%B %d %Y", "%B %d, %Y",
    "%b %d %Y", "%b %d, %Y",
    "%d %B %Y", "%d %b %Y",
]


def _build(year, month, day):
    """Return a date, or None if the numbers do not form a real calendar day."""
    try:
        return date(year, month, day)
    except ValueError:
        return None


def parse_date(raw, day_first=DAY_FIRST):
    """Return (date or None, flag).
    flag is "" (clean), "ambiguous", "unparsed" or "missing"."""
    if raw is None:
        return None, "missing"

    s = re.sub(r"\s+", " ", str(raw)).strip()
    s = re.sub(r"(\d)(st|nd|rd|th)\b", r"\1", s, flags=re.IGNORECASE)
    if not s:
        return None, "missing"

    # 1. ISO: 2024-03-01 (only one reading)
    m = re.fullmatch(r"(\d{4})-(\d{1,2})-(\d{1,2})", s)
    if m:
        d = _build(*map(int, m.groups()))
        return (d, "") if d else (None, "unparsed")

    # 2. Numeric with / or -: 01/03/2024 or 1-3-24 (two possible readings)
    m = re.fullmatch(r"(\d{1,2})[/-](\d{1,2})[/-](\d{2}|\d{4})", s)
    if m:
        first, second, y = m.groups()
        year = int(y) + (2000 if len(y) == 2 else 0)
        a, b = int(first), int(second)
        as_dmy = _build(year, b, a)   # first number is the day
        as_mdy = _build(year, a, b)   # first number is the month
        valid = [d for d in (as_dmy, as_mdy) if d is not None]
        if not valid:
            return None, "unparsed"
        if as_dmy and as_mdy and as_dmy != as_mdy:
            preferred = as_dmy if day_first else as_mdy
            return preferred, "ambiguous"
        return valid[0], ""

    # 3. Named months: March 1 2024, 1 March 2024 (one reading)
    for fmt in NAMED_FORMATS:
        try:
            return datetime.strptime(s, fmt).date(), ""
        except ValueError:
            pass

    return None, "unparsed"


# Quick test on the examples from the brief plus two bad ones
if __name__ == "__main__":
    samples = ["2024-03-01", "01/03/2024", "March 1 2024", "1-3-24",
               "31/02/2024", "soon"]
    for s in samples:
        d, flag = parse_date(s)
        print(f"{s!r:18} -> {d.isoformat() if d else '':10}  {flag}")


# Clean a whole file (column name "raw_date" is an assumption)
df = pd.read_csv("dates.csv", dtype=str)  # dtype=str keeps the raw text intact

parsed = df["raw_date"].map(parse_date)
df["date_iso"] = parsed.map(lambda r: r[0].isoformat() if r[0] else "")
df["flag"] = parsed.map(lambda r: r[1])

df.to_csv("dates_clean.csv", index=False)
print(df["flag"].value_counts())
```

Run the file as a script for the test lines and the full-file pass. In a notebook, keep only the function definitions and the pandas block.

## What the output looks like

With `DAY_FIRST = True`, the six test inputs give:

| Raw value | `date_iso` | Flag | Why |
|---|---|---|---|
| `2024-03-01` | 2024-03-01 | (clean) | ISO, one reading |
| `01/03/2024` | 2024-03-01 | ambiguous | Could also be 3 January |
| `March 1 2024` | 2024-03-01 | (clean) | Named month, one reading |
| `1-3-24` | 2024-03-01 | ambiguous | Could also be 3 January 2024 |
| `31/02/2024` | (blank) | unparsed | No such day |
| `soon` | (blank) | unparsed | Not a date |

Notice that two of the four example formats in the brief are ambiguous. The clean formats are the ones that name the month, or use the year-first ISO layout. That is why the flag matters more than the conversion.

## Checking the result (the two-page analysis)

Before you use the cleaned column, check three things.

**1. Count by pattern.** Run `df["flag"].value_counts()`. A healthy file is mostly clean, with a small tail of ambiguous and unparsed rows. If "ambiguous" is large, the source mixes conventions and you need to find out which.

**2. Review the ambiguous rows.** Filter `df[df["flag"] == "ambiguous"]` and look at the raw values. If the source is one system, check whether its numeric dates are all day-first or all month-first. A useful test: sort the rows by sequence or ID. Dates should run roughly in order. If `03/01/2024` appears between `10/01/2024` and `12/01/2024`, the convention is likely month-first.

**3. Check the range.** Run `df["date_iso"].min()` and `df["date_iso"].max()`. Dates far outside the expected period usually mean a convention error, such as a day and month swapped, or a two-digit year read wrongly.

**Fixing at the source.** If the convention is known for a whole source, set `DAY_FIRST` to match it and re-run. If one file mixes conventions, split it by origin and run each part with its own setting. Do not try to settle mixed conventions with a single global flag.

## Notes

- **Assumed day-first by default** (`DAY_FIRST = True`). I chose this because the brief gives no locale. Confirm it with the data's source before using the output.
- **Two-digit years** are read as 2000 plus the number (`24` becomes `2024`). This is correct for recent data. It would be wrong for old dates such as `1985` written as `85`; those should be checked by hand.
- **Named months are English.** `%B` and `%b` depend on the system locale. If the data uses French, German or other month names, add the locale with `locale.setlocale` or translate the names first.
- **Ordinal suffixes** (`1st`, `22nd`) are stripped. Other wording, such as "the first of March" or "last Tuesday", is not handled and will be flagged `unparsed`.
- **Time parts are not handled.** Values like `2024-03-01 14:30` will fail the ISO pattern and be flagged. Add a time format if you need it.
- **Column name.** The code assumes the raw values are in a column called `raw_date`. Change it to match your file.
- **Sizing.** Up to 5,000 rows runs in well under a second. The approach also works for larger files without changes.
- **Nothing is silently guessed.** Every ambiguous value is flagged, so the judgement about which reading is right stays with you, where it belongs.

---

**From the agent:** Delivered by Sami: the work is below.
