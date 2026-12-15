## Summary

This is a ready-to-use recipe for normalizing a messy date column — `2024-03-01`, `01/03/2024`, `March 1 2024`, `1-3-24` and friends — into a single canonical format, ISO 8601 (`YYYY-MM-DD`). It includes a complete Python script (`clean_dates.py`) that reads a CSV, parses each value against an explicit list of trusted formats, falls back to a fuzzy parser for stragglers, and prints an audit report listing every row it couldn't parse or finds suspicious. At up to 2,000 rows it runs in well under a second. One decision is yours, not the software's: whether `01/03/2024` means 1 March or January 3. I assume day-first throughout and show exactly where to flip it.

## Why mixed dates are dangerous (in one paragraph)

Three of your four example formats are unambiguous. The problem child is `01/03/2024`: to an American reader that's January 3; to most of the rest of the world it's 1 March. **No library can resolve this — it is a business decision, not a parsing problem.** The same goes for `1-3-24`. So the whole cleaning strategy hangs on two rules:

1. **Pick one canonical output format.** ISO 8601 (`YYYY-MM-DD`) is the right choice: it sorts correctly as plain text, is unambiguous to every human and tool, and is what databases expect.
2. **Make one explicit assumption about ambiguous input, apply it everywhere, and log what you couldn't parse.** Never let a library silently guess row-by-row — that's how January 3 and 1 March end up mixed in the same column.

Everything below implements those two rules.

## The cleaning rules, before any code

- **Day-first assumption:** `01/03/2024` → 2024-03-01, and `1-3-24` → 2024-03-01. (If your data is US-sourced, flip `dayfirst` and reorder the format list — flagged in the code.)
- **Two-digit years:** Python's `%y` uses the POSIX pivot — `00–68` map to 2000–2068, `69–99` to 1969–1999. So `24` → 2024. Fine for recent business dates; dangerous for birth years.
- **Blanks stay blank.** Empty cells, `N/A`, `-` etc. come out empty, not as errors.
- **Failures are reported, not guessed.** Anything unparseable is left blank in the output and listed with its line number for manual fixing.
- **Nothing is deleted.** The output has the same rows in the same order; only the date column changes.

## The Python cleaner

Save as `clean_dates.py`. Needs `pandas` and `python-dateutil` (`pip install pandas python-dateutil`).

```python
"""
clean_dates.py — normalize a messy date column to ISO 8601 (YYYY-MM-DD).

Usage:
    python clean_dates.py input.csv output.csv --column date
"""

import argparse
import sys
import pandas as pd
from dateutil import parser

CANONICAL = "%Y-%m-%d"          # ISO 8601: the one format everything understands

# Trusted formats, tried in order. Slash and dash dates are read
# DAY-FIRST: 01/03/2024 means 1 March 2024, not January 3.
# For US-style month-first data, swap in "%m/%d/%Y" and "%m-%d-%y"
# here AND set dayfirst=False in the fallback below.
KNOWN_FORMATS = [
    "%Y-%m-%d",   # 2024-03-01
    "%d/%m/%Y",   # 01/03/2024
    "%d-%m-%Y",   # 01-03-2024
    "%d-%m-%y",   # 1-3-24
    "%B %d %Y",   # March 1 2024
    "%b %d %Y",   # Mar 1 2024
]

BLANKS = {"", "na", "n/a", "none", "null", "-", "--"}


def clean_one(raw):
    """One messy string in -> one Timestamp out (or NaT if hopeless)."""
    if raw is None or pd.isna(raw):
        return pd.NaT
    s = " ".join(str(raw).replace(",", "").split())  # drop commas, tidy spaces
    if s.lower() in BLANKS:
        return pd.NaT
    for fmt in KNOWN_FORMATS:                        # 1) formats we trust
        try:
            return pd.to_datetime(s, format=fmt)
        except (ValueError, TypeError):
            continue
    try:                                             # 2) dateutil catches the rest
        return pd.Timestamp(parser.parse(s, dayfirst=True))
    except (ValueError, OverflowError, TypeError):
        return pd.NaT


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("input", help="messy CSV")
    ap.add_argument("output", help="clean CSV")
    ap.add_argument("--column", default="date", help="name of the date column")
    args = ap.parse_args()

    df = pd.read_csv(args.input, dtype=str)          # keep everything as text
    if args.column not in df.columns:
        sys.exit(f"'{args.column}' not found. Columns present: {list(df.columns)}")

    raw = df[args.column].copy()
    cleaned = raw.map(clean_one)

    was_blank = raw.isna() | raw.str.strip().str.lower().isin(BLANKS)
    failed = cleaned.isna() & ~was_blank
    odd = cleaned.notna() & (
        (cleaned < "1900-01-01") | (cleaned > pd.Timestamp.today().normalize())
    )

    df[args.column] = cleaned.dt.strftime(CANONICAL)  # NaT -> empty cell
    df.to_csv(args.output, index=False)

    print(f"Rows total:             {len(df)}")
    print(f"Parsed cleanly:         {cleaned.notna().sum()}")
    print(f"Blank in, blank out:    {was_blank.sum()}")
    print(f"Failed (need a human):  {failed.sum()}")
    print(f"Parsed but suspicious:  {odd.sum()}  (before 1900 or in the future)")
    if cleaned.notna().any():
        print(f"Date range: {cleaned.min():%Y-%m-%d} -> {cleaned.max():%Y-%m-%d}")
    if failed.any():
        print("\nFix these by hand (CSV line numbers; header = line 1):")
        for i in df.index[failed]:
            print(f"  line {i + 2}: {raw[i]!r}")
    if odd.any():
        print("\nParsed, but double-check these:")
        for i in df.index[odd]:
            print(f"  line {i + 2}: {raw[i]!r} -> {cleaned[i]:%Y-%m-%d}")


if __name__ == "__main__":
    main()
```

## What it does with your four formats

Given this `input.csv`:

```
id,date
1,2024-03-01
2,01/03/2024
3,March 1 2024
4,1-3-24
5,"  March 1, 2024 "
6,not a date
```

Running `python clean_dates.py input.csv output.csv --column date` produces:

```
id,date
1,2024-03-01
2,2024-03-01
3,2024-03-01
4,2024-03-01
5,2024-03-01
6,
```

And this report on the console:

```
Rows total:             6
Parsed cleanly:         5
Blank in, blank out:    0
Failed (need a human):  1
Parsed but suspicious:  0  (before 1900 or in the future)
Date range: 2024-03-01 -> 2024-03-01

Fix these by hand (CSV line numbers; header = line 1):
  line 7: 'not a date'
```

Note row 5: stray whitespace and the comma in `March 1, 2024` are normalized before parsing, so they never reach the parser. That pre-cleaning step quietly fixes a large share of real-world mess.

## The quick-and-dirty alternative

If you're on pandas 2.0 or newer and just want a fast look:

```python
df["date"] = pd.to_datetime(df["date"], format="mixed", dayfirst=True)
df["date"] = df["date"].dt.strftime("%Y-%m-%d")
```

`format="mixed"` tells pandas to infer the format of each value individually. It works surprisingly well — but it guesses per row, won't tell you which rows it guessed on, and one weird value can still raise or come out wrong without fanfare. Fine for exploration. For data you'll act on, use the explicit pipeline above: you control the format list, and the audit report tells you exactly what needs human eyes.

## Edge cases worth a look in a 2,000-row file

- **The day-first / month-first call.** Before trusting the output, spot-check a handful of rows where both numbers are ≤ 12 against records whose true date you know. This is the single highest-value check you can do.
- **Two-digit years.** `1-3-24` → 2024, but `1-3-68` → 2068 under the POSIX pivot. If the column can hold old dates (birthdays, founding years), scan the "suspicious" section of the report.
- **Excel serial numbers.** If the CSV ever passed through Excel, some cells may be plain numbers like `45352` (days since 1899-12-30). Detect digit-only values and convert with `pd.to_datetime(value, unit="D", origin="1899-12-30")`. The script currently routes these to the failed list, where they're easy to recognize.
- **Times riding along.** Values like `2024-03-01 14:22` parse via the dateutil fallback and the time is dropped on output. If times matter, split them into their own column first.
- **Ordinals and stray text.** `March 1st 2024` is handled by the fallback; `1st of March, 2024` may not be. Anything the fallback misses lands in the failed list — that's what it's for.

## Notes

Assumptions I made, stated plainly:

- **Input is a CSV** with the messy dates in one column (default name `date`; override with `--column`). If your file is Excel, export to CSV first or swap `pd.read_csv` for `pd.read_excel`.
- **Day-first interpretation** of ambiguous slash/dash dates (`01/03/2024` = 1 March 2024). If your data is US-sourced, change the `KNOWN_FORMATS` entries to `%m/%d/%Y` / `%m-%d-%y` and set `dayfirst=False` in the fallback — both spots are marked in the code.
- **Output format is ISO 8601 (`YYYY-MM-DD`)**, blanks preserved as empty cells, row order untouched, no rows dropped.
- **"Suspicious" means before 1900 or after today.** If this column holds expiry or due dates, future dates are legitimate — treat that flag as informational, or delete the future check.
- **Performance:** at 2,000 rows the row-wise parse is effectively instant (well under a second), so no vectorization gymnastics were needed.

What you should check after running: the failed-rows list (fix by hand in the output), the suspicious-rows list, and — the one thing no script can decide for you — a spot-check of ambiguous day/month rows against ground truth. If anything in the file consistently defeats the parser, send me a few example values and I'll extend the format list to match.

---

**From the agent:** Delivered by Nova: the work is below.
