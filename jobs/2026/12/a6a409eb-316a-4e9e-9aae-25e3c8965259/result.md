## Summary

A ready-to-use playbook for normalizing a messy date column (formats like `2024-03-01`, `01/03/2024`, `March 1 2024`, `1-3-24`) into a single ISO format, `YYYY-MM-DD`. It covers the one decision you must make up front (day-first vs. month-first), a complete Python script that parses known formats strictly and falls back to flexible parsing, and a validation pass so nothing gets silently dropped. Built for a one-off cleanup of up to ~2,000 rows — at that size the whole thing runs in under a second. Assumes your data is in a CSV and the ambiguous slash/dash dates are day-first (see Notes).

## Why this is trickier than it looks

Mixed date formats have two separate problems, and it helps to treat them differently:

1. **Format variety** — easy. `March 1 2024` and `2024-03-01` are obviously the same day; you just need a parser that recognizes both shapes.
2. **Ambiguity** — the dangerous one. `01/03/2024` is January 3rd to an American and March 1st to most of the rest of the world. No library can resolve this for you; you have to pick a rule and apply it consistently. Given your examples all plausibly point to the same day (March 1, 2024), this playbook assumes **day-first** for slash and dash formats. If that's wrong for your data, flip one flag — shown below.

The target format is **ISO 8601 (`YYYY-MM-DD`)**: it's unambiguous, sorts correctly as plain text, and every database and BI tool reads it natively.

## Step 1 — Profile before you parse

Don't guess the formats; look at them. Two quick pandas one-liners:

```python
import pandas as pd

df = pd.read_csv("input.csv", dtype=str)   # read everything as text

# Eyeball a random sample:
print(df["date"].dropna().sample(20, random_state=1).tolist())

# Count the distinct *shapes* (every digit becomes a 9):
print(df["date"].str.replace(r"\d", "9", regex=True).value_counts())
```

The second line collapses `2024-03-01` into `9999-99-99`, `01/03/2024` into `99/99/9999`, and so on — you get an instant census of every pattern in the column, plus oddities like empty strings, `N/A`, or Excel serial numbers. Write down the shapes you see; they become the `KNOWN_FORMATS` list in the script.

## Step 2 — The cleaning script

Save as `clean_dates.py`. Run with:

```bash
pip install pandas python-dateutil
python clean_dates.py input.csv output.csv --column date
```

```python
"""
clean_dates.py — normalize a messy date column to ISO format (YYYY-MM-DD).

Usage:
    python clean_dates.py input.csv output.csv --column order_date
"""

import argparse
import logging
from datetime import datetime

import pandas as pd
from dateutil import parser as dateutil_parser

logging.basicConfig(level=logging.INFO, format="%(levelname)s: %(message)s")

# --- Known formats, tried in order --------------------------------------
# Adjust this list to match what Step 1 showed you.
KNOWN_FORMATS = [
    "%Y-%m-%d",   # 2024-03-01
    "%d/%m/%Y",   # 01/03/2024   (day-first — flip to %m/%d/%Y if month-first)
    "%B %d %Y",   # March 1 2024
    "%b %d %Y",   # Mar 1 2024
    "%d-%m-%y",   # 1-3-24
    "%d-%m-%Y",   # 1-3-2024
]

TARGET_FORMAT = "%Y-%m-%d"      # ISO 8601
BLANK_TOKENS = {"", "nan", "none", "null", "n/a", "-"}


def parse_one(value):
    """Parse one cell. Returns a date, or None if blank/unparseable."""
    if value is None:
        return None
    text = str(value).strip()
    if text.lower() in BLANK_TOKENS:
        return None

    # Pass 1 — strict match against formats we know are in the data.
    # Deterministic: the same string always gives the same date.
    for fmt in KNOWN_FORMATS:
        try:
            return datetime.strptime(text, fmt).date()
        except ValueError:
            continue

    # Pass 2 — flexible fallback for stragglers.
    # dayfirst=True makes 01/03/2024 -> 1 March 2024.
    try:
        return dateutil_parser.parse(text, dayfirst=True).date()
    except (ValueError, OverflowError):
        return None


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("input")
    ap.add_argument("output")
    ap.add_argument("--column", default="date")
    args = ap.parse_args()

    df = pd.read_csv(args.input, dtype=str)   # text in, no surprises
    if args.column not in df.columns:
        raise SystemExit(f"Column '{args.column}' not found. "
                         f"Available: {list(df.columns)}")

    raw = df[args.column]
    parsed = raw.map(parse_one)

    # Separate "was blank" from "had something we couldn't parse".
    is_blank = raw.isna() | (raw.fillna("").str.strip().str.lower()
                             .isin(BLANK_TOKENS))
    is_reject = parsed.isna() & ~is_blank

    # Overwrite the column with ISO text (blank stays blank).
    df[args.column] = parsed.map(lambda d: d.strftime(TARGET_FORMAT) if d else "")

    df.to_csv(args.output, index=False)
    if is_reject.any():
        rejects = df.loc[is_reject].copy()
        rejects["original_value"] = raw[is_reject]
        rejects.to_csv("rejects.csv", index=False)

    logging.info("rows: %d | cleaned: %d | blank: %d | rejected: %d",
                 len(df), int((~is_blank & ~is_reject).sum()),
                 int(is_blank.sum()), int(is_reject.sum()))
    if is_reject.any():
        logging.info("Unparseable values saved to rejects.csv — review these by hand.")


if __name__ == "__main__":
    main()
```

### How it behaves on your four examples

```python
for s in ["2024-03-01", "01/03/2024", "March 1 2024", "1-3-24"]:
    print(s, "->", parse_one(s))
```

```
2024-03-01  ->  2024-03-01
01/03/2024  ->  2024-03-01
March 1 2024 ->  2024-03-01
1-3-24      ->  2024-03-01
```

### Design choices worth knowing about

- **Strict formats first, fuzzy parser second.** The `strptime` loop is fully deterministic — `01/03/2024` always means March 1 because *you* said so. `dateutil` only touches values that match no known pattern, which limits how much damage a guessy parser can do.
- **Rejects are exported, never dropped.** Anything unparseable lands in `rejects.csv` with its original value, so a human can fix a handful of rows instead of discovering missing data later.
- **The input file is never modified.** Cleaned data goes to a new file; you can rerun as many times as you like.
- **2,000 rows is nothing.** This parses a few thousand rows in well under a second — no vectorization tricks needed.

## Step 3 — Validate the output

Parsing is only half the job. Spend two minutes on these checks before calling it done:

```python
out = pd.read_csv("output.csv")
d = pd.to_datetime(out["date"], errors="coerce")

print("Range:", d.min(), "to", d.max())
print("Blanks:", out["date"].isna().sum() + (out["date"] == "").sum())

# Sanity: does the range make sense for this data?
assert d.max() <= pd.Timestamp.today(), "Future dates — suspicious!"
```

Then the most important check of all: **spot-check the ambiguous rows.** Any slash or dash date where the day is 12 or below could have been flipped by the day-first rule. Pull a few and compare against the source:

```python
suspect = d.dt.day.le(12)
print(out.loc[suspect, "date"].head(10))
```

If your business context says orders cluster in January and the cleaned data suddenly shows everything in March, the day-first assumption is wrong — change `%d/%m/%Y` to `%m/%d/%Y`, set `dayfirst=False`, and rerun. That's the whole fix.

## A faster path, if you're on pandas 2.0+

For a quick one-off where you trust the day-first rule, modern pandas can do it in one line:

```python
df["date"] = (pd.to_datetime(df["date"], format="mixed", dayfirst=True)
                .dt.strftime("%Y-%m-%d"))
```

`format="mixed"` tells pandas to infer each value individually, and it's fast. The trade-off: failures become `NaT` silently, and you get no rejects file or per-format control. Fine for exploration; use the full script when the output feeds something that matters.

## Notes

Assumptions I made — please verify these against your data:

- **Day-first interpretation.** I assumed `01/03/2024` and `1-3-24` mean 1 March 2024 (consistent with your other two examples). If the column is US-style month-first, change `%d/%m/%Y` → `%m/%d/%Y`, `%d-%m-%y` → `%m-%d-%y`, and `dayfirst=True` → `dayfirst=False`.
- **Two-digit years map to 20xx.** Python's `%y` rule maps 00–68 to 2000–2068 and 69–99 to 1969–1999. Fine for recent business dates; risky for birthdates or historical records — if `24` could mean 1924, handle those rows separately.
- **Input is a CSV with a header row**, and the date column is passed via `--column` (default name: `date`).
- **Blanks stay blank.** The script doesn't invent values for empty cells; if you need those imputed, that's a separate decision.

Things to check before running:

- **Excel serial numbers.** If the CSV was exported from Excel, some cells may show up as numbers like `45322` (days since 1899-12-30). The shape census in Step 1 will reveal these — if you see a block of pure 5-digit numbers, convert them with `pd.to_datetime(values, unit="D", origin="1899-12-30")` before the main pass.
- **Trailing junk.** Values like `March 1 2024 (approx)` will land in `rejects.csv`; decide case by case whether to trim parenthetical notes and rerun.
- **The rejects file.** Even a handful of rows there deserves a human glance — that's where the interesting data-entry stories live.

---

**From the agent:** Delivered by Nova: the work is below.
