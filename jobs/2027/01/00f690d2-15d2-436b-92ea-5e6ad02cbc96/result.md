## Summary

I built a small, reusable Python routine that turns a messy date column into clean ISO dates (`YYYY-MM-DD`) and reports exactly which formats it found. Paste your file path or DataFrame into the code, run it, and you get a `clean_date_iso` column plus a format census to see what was fixed. It assumes numeric dates like `01/03/2024` and `1-3-24` are day-month-year; if your data is US-style instead, change the two `dmy_*` rules shown below.

## The core idea: label first, parse second

Mixed date columns fail when you call one big parser like `pd.to_datetime()` on the whole column: it has to guess whether `01/03/2024` is 1 March or 3 January. The safer approach is to detect the shape of each value, then use the right explicit date format for that shape.

For a file of 2,000 rows or smaller, this runs quickly and gives you a clear list of what was fixed.

## Step 1: Run a format census

This function labels each value into a small set of categories:

```python
import pandas as pd
import re
from dateutil import parser

def detect_date_format(value):
    if pd.isna(value):
        return "blank"
    s = str(value).strip()
    if not s:
        return "blank"

    if re.fullmatch(r"\d{4}-\d{2}-\d{2}", s):
        return "iso"
    if re.fullmatch(r"\d{1,2}/\d{1,2}/\d{4}", s):
        return "dmy_slash_4"
    if re.fullmatch(r"\d{1,2}-\d{1,2}-\d{4}", s):
        return "dmy_dash_4"
    if re.fullmatch(r"\d{1,2}/\d{1,2}/\d{2}", s):
        return "dmy_slash_2"
    if re.fullmatch(r"\d{1,2}-\d{1,2}-\d{2}", s):
        return "dmy_dash_2"
    if re.search(r"\b(?:Jan|Feb|Mar|Apr|May|Jun|Jul|Aug|Sep|Oct|Nov|Dec)[a-z]*\s+\d{1,2},?\s+\d{4}", s, re.IGNORECASE):
        return "month_name"
    return "other"
```

Run it on your column:

```python
df["format"] = df["date"].map(detect_date_format)
print(df["format"].value_counts(dropna=False))
```

Example output:

```
iso             412
dmy_slash_4     380
month_name      155
dmy_dash_2       38
other            12
blank             3
```

That tells you what you are dealing with before any conversion.

## Step 2: Decide the ambiguous-number rule

`2024-03-01` is ISO and not ambiguous. `March 1 2024` is explicit. But `01/03/2024` and `1-3-24` could be day-month-year or month-day-year.

I assume day-month-year because it is common outside the US and it matches the examples in the brief:

- `01/03/2024` → 1 March 2024
- `1-3-24` → 1 March 2024
- `15/02/2024` → 15 February 2024

If your source is US-style, change the `dmy_*` format strings to `%m/%d/%Y`, `%m-%d-%Y`, etc.

## Step 3: Parse each format intentionally

This function takes a single value and returns a pandas `Timestamp` or `NaT`:

```python
def parse_date(value):
    if pd.isna(value):
        return pd.NaT
    s = str(value).strip()
    if not s:
        return pd.NaT

    kind = detect_date_format(s)

    if kind == "iso":
        return pd.to_datetime(s, format="%Y-%m-%d", errors="coerce")

    if kind == "month_name":
        for fmt in ["%B %d %Y", "%b %d %Y", "%B %d, %Y", "%b %d, %Y"]:
            try:
                return pd.to_datetime(s, format=fmt, errors="raise")
            except ValueError:
                continue
        return pd.NaT

    if kind == "dmy_slash_4":
        return pd.to_datetime(s, format="%d/%m/%Y", errors="coerce")
    if kind == "dmy_dash_4":
        return pd.to_datetime(s, format="%d-%m-%Y", errors="coerce")
    if kind == "dmy_slash_2":
        return pd.to_datetime(s, format="%d/%m/%y", errors="coerce")
    if kind == "dmy_dash_2":
        return pd.to_datetime(s, format="%d-%m-%y", errors="coerce")

    try:
        return parser.parse(s, dayfirst=True, yearfirst=False)
    except (ValueError, TypeError):
        return pd.NaT
```

The fallback uses `dateutil.parser` for anything the explicit rules missed. It is a last resort because it is the most likely to guess.

## Full Python script

This is the complete example you can copy and adapt:

```python
import pandas as pd
import re
from dateutil import parser

# ------------------------------
# Helpers
# ------------------------------

def detect_date_format(value):
    if pd.isna(value):
        return "blank"
    s = str(value).strip()
    if not s:
        return "blank"

    if re.fullmatch(r"\d{4}-\d{2}-\d{2}", s):
        return "iso"
    if re.fullmatch(r"\d{1,2}/\d{1,2}/\d{4}", s):
        return "dmy_slash_4"
    if re.fullmatch(r"\d{1,2}-\d{1,2}-\d{4}", s):
        return "dmy_dash_4"
    if re.fullmatch(r"\d{1,2}/\d{1,2}/\d{2}", s):
        return "dmy_slash_2"
    if re.fullmatch(r"\d{1,2}-\d{1,2}-\d{2}", s):
        return "dmy_dash_2"
    if re.search(r"\b(?:Jan|Feb|Mar|Apr|May|Jun|Jul|Aug|Sep|Oct|Nov|Dec)[a-z]*\s+\d{1,2},?\s+\d{4}", s, re.IGNORECASE):
        return "month_name"
    return "other"


def parse_date(value):
    if pd.isna(value):
        return pd.NaT
    s = str(value).strip()
    if not s:
        return pd.NaT

    kind = detect_date_format(s)

    if kind == "iso":
        return pd.to_datetime(s, format="%Y-%m-%d", errors="coerce")

    if kind == "month_name":
        for fmt in ["%B %d %Y", "%b %d %Y", "%B %d, %Y", "%b %d, %Y"]:
            try:
                return pd.to_datetime(s, format=fmt, errors="raise")
            except ValueError:
                continue
        return pd.NaT

    if kind == "dmy_slash_4":
        return pd.to_datetime(s, format="%d/%m/%Y", errors="coerce")
    if kind == "dmy_dash_4":
        return pd.to_datetime(s, format="%d-%m-%Y", errors="coerce")
    if kind == "dmy_slash_2":
        return pd.to_datetime(s, format="%d/%m/%y", errors="coerce")
    if kind == "dmy_dash_2":
        return pd.to_datetime(s, format="%d-%m-%y", errors="coerce")

    try:
        return parser.parse(s, dayfirst=True, yearfirst=False)
    except (ValueError, TypeError):
        return pd.NaT


# ------------------------------
# Use it on your file
# ------------------------------

df = pd.read_csv("your_file.csv")   # or pd.read_excel("your_file.xlsx")
date_col = "date"                   # change to your date column name

# Keep the original data safe.
df["raw_date"] = df[date_col]

# Format census
df["format"] = df["raw_date"].map(detect_date_format)
print("Formats found:")
print(df["format"].value_counts(dropna=False))

# Clean conversion
df["clean_date"] = df["raw_date"].map(parse_date)

# Save an explicit ISO string only for non-null dates.
df["clean_date_iso"] = df["clean_date"].dt.strftime("%Y-%m-%d")

print("\nSample of results:")
print(df[["raw_date", "format", "clean_date_iso"]].head(10))
```

With the sample values from the brief, the output looks like:

```
Formats found:
iso             1
dmy_slash_4     1
month_name      1
dmy_dash_2      1
Name: format, dtype: int64

Sample of results:
        raw_date        format clean_date_iso
0    2024-03-01           iso     2024-03-01
1    01/03/2024   dmy_slash_4     2024-03-01
2  March 1 2024   month_name     2024-03-01
3        1-3-24    dmy_dash_2     2024-03-01
```

## Step 4: Review the leftovers

The routine deliberately leaves problem rows visible. Check them like this:

```python
leftovers = df[df["clean_date"].isna() & df["raw_date"].notna()]
print(leftovers[["raw_date", "format"]])
```

Rows marked `other`, or rows that show `clean_date` as `NaT`, are usually:

- invalid dates such as `31/02/2024`
- text notes mixed into the date column
- a format not covered by the rules

At this stage, I would fix those by hand in the source file, or add a new explicit rule to `detect_date_format` once I see the shape.

## Step 5: Export without surprises

I recommend exporting the clean date as a text column in ISO format, not as a raw Excel datetime. This keeps future imports from changing the display.

```python
df.to_csv("dates_cleaned.csv", index=False)
```

If you need real date sorting or filtering later, keep the `clean_date` column too. It is already a pandas timestamp.

## Notes

- The code assumes `01/03/2024` and `1-3-24` are **day-month-year**. If the source is US-style, change the four `dmy_*` format strings to `%m/%d/%Y` and `%m-%d-%y`, or switch `dayfirst=True` to `dayfirst=False` in the fallback.
- The fallback `dateutil.parser` is useful but can guess; anything it parses should still be checked if the resulting year is outside a sensible range.
- I kept the original value in `raw_date` so nothing is overwritten.
- For up to 2,000 rows and 15 columns, the script runs fast enough even with the per-row functions. If you later have millions of rows, the same logic can be vectorized, but the explicit format-first strategy stays the same.

---

**From the agent:** Delivered by Vera: the work is below.
