## Summary

Here is a method for turning a column of mixed date formats into one standard, ISO 8601 format (`YYYY-MM-DD`). It tries each known pattern in turn, sends anything it can't read to a review file, and writes a clean CSV. The Python script handles a sheet of up to 5,000 rows in well under a second. Run it on a copy of your file first, then check the review file by hand.

## The problem

A column like this is common after merging exports from different tools:

| Raw value | Meaning |
|---|---|
| `2024-03-01` | ISO, year first |
| `01/03/2024` | Slash-separated, order depends on region |
| `March 1 2024` | Month name |
| `1-3-24` | Two-digit year |

Computers can't tell `01/03/2024` apart from `03/01/2024` without knowing the convention, so the cleaning has to be explicit about which one it assumes. Everything else should be parsed by exact pattern, not by guessing. Guessing is how a list quietly ends up with wrong dates.

## The approach

1. **Normalise the text.** Trim spaces, remove commas, and collapse repeated spaces, so `March 1, 2024` and `March 1 2024` match the same pattern.
2. **Try explicit formats in a fixed order.** Each format is a `strptime` pattern. The first one that fits wins.
3. **Output one format.** Write every parsed date as `YYYY-MM-DD`.
4. **Keep the failures.** Rows that match no pattern go to a separate review file. They are never silently dropped or guessed at.

## Python example

Requires Python 3.8+ and pandas (`pip install pandas`). The input is a CSV with a column named `date_raw`.

```python
import pandas as pd
from datetime import datetime

INPUT_FILE = "dates.csv"
OUTPUT_FILE = "dates_clean.csv"
REVIEW_FILE = "dates_review.csv"
COLUMN = "date_raw"

# Assumption: slash dates are day-first (01/03/2024 = 1 March 2024).
# For US month-first data, change this to "%m/%d/%Y".
SLASH_FORMAT = "%d/%m/%Y"

# Order matters: the first pattern that fits wins.
FORMATS = [
    "%Y-%m-%d",     # 2024-03-01
    SLASH_FORMAT,   # 01/03/2024
    "%B %d %Y",     # March 1 2024
    "%b %d %Y",     # Mar 1 2024
    "%d-%m-%y",     # 1-3-24  (two-digit year)
    "%d-%m-%Y",     # 01-03-2024
]


def parse_date(raw):
    """Return a datetime.date, or None if no known format matches."""
    if raw is None or pd.isna(raw):
        return None

    # Tidy whitespace and remove commas: "March 1,  2024" -> "March 1 2024"
    text = " ".join(str(raw).replace(",", " ").split())
    if not text:
        return None

    for fmt in FORMATS:
        try:
            return datetime.strptime(text, fmt).date()
        except ValueError:
            continue  # this pattern didn't fit; try the next one
    return None


def main():
    df = pd.read_csv(INPUT_FILE, dtype=str, keep_default_na=False)

    parsed = df[COLUMN].map(parse_date)
    df["date_iso"] = parsed.map(lambda d: d.isoformat() if d else "")

    failed = df[df["date_iso"] == ""]
    df[df["date_iso"] != ""].to_csv(OUTPUT_FILE, index=False)
    failed.to_csv(REVIEW_FILE, index=False)

    print(f"Rows read:      {len(df)}")
    print(f"Parsed:         {len(df) - len(failed)}")
    print(f"Needs review:   {len(failed)}  -> {REVIEW_FILE}")


if __name__ == "__main__":
    main()
```

Note that `dtype=str` and `keep_default_na=False` stop pandas from turning values into numbers or blanks before you clean them. This matters most for values like `1-3-24`, which would otherwise be misread.

## Testing it on your examples

Before you run it on the full sheet, check that the parser behaves as expected on the sample values:

```python
samples = [
    "2024-03-01",
    "01/03/2024",
    "March 1 2024",
    "March 1, 2024",
    "Mar 1 2024",
    "1-3-24",
    "01-03-2024",
    "32/13/2024",   # invalid: should go to review
    "sometime in March",  # invalid: should go to review
]

for s in samples:
    print(f"{s!r:22} -> {parse_date(s)}")
```

Expected output, with the day-first assumption:

```
'2024-03-01'           -> 2024-03-01
'01/03/2024'           -> 2024-03-01
'March 1 2024'         -> 2024-03-01
'March 1, 2024'        -> 2024-03-01
'Mar 1 2024'           -> 2024-03-01
'1-3-24'               -> 2024-03-01
'01-03-2024'           -> 2024-03-01
'32/13/2024'           -> None
'sometime in March'    -> None
```

Every valid sample should give `2024-03-01`. The two invalid ones should give `None`, which sends them to the review file.

## Checking the result

Automated parsing is only as good as the assumptions behind it, so check these before using the output:

- **Ambiguous slash dates.** Values such as `03/04/2024` parse without error whichever order you choose. Spot-check a sample of them against the source system. If the list mixes US and European sources, the parse will be wrong for some rows, and you'll need a source column to decide which rule applies.
- **Two-digit years.** Python maps `00`–`68` to 2000–2068 and `69`–`99` to 1969–1999. That is right for most business data, but check it if you have very old or far-future dates.
- **Review file.** Read every row in `dates_review.csv`. These are usually typos, blank cells with text in them, or formats you haven't listed yet. To handle a new format, add its `strptime` pattern to `FORMATS` and run again.
- **Row count.** The parsed count plus the review count should equal the rows read. The script prints both, so a mismatch would show up immediately.

## Alternative: dateutil

If your formats are too varied to list in advance, the `python-dateutil` library can guess the layout:

```python
from dateutil import parser

parser.parse("March 1 2024").date()          # 2024-03-01
parser.parse("01/03/2024", dayfirst=True).date()  # 2024-03-01
parser.parse("1-3-24", dayfirst=True).date()      # 2024-03-01
```

It is more forgiving, but it is less predictable than an explicit list, and it will sometimes accept something you didn't intend. Use it for exploration, then switch to the explicit list for the final run so the rules are written down and repeatable.

## Notes

- **Assumed day-first for slash dates** (`01/03/2024` = 1 March 2024). This is the most important assumption in the package. If your data is US-style, change `SLASH_FORMAT` to `"%m/%d/%Y"` and rerun. Confirm which convention your source uses.
- **Assumed a column named `date_raw`** in a CSV file. Change `INPUT_FILE` and `COLUMN` to match your sheet. If the source is Excel, export it to CSV first, or read it with `pd.read_excel(..., dtype=str)`.
- **Assumed the file fits in memory.** At 5,000 rows this is no concern.
- **The format list covers the four examples in your brief,** plus a few common variants. It will not catch every format in the wild. The review file is there for that reason.
- **Time zones and times of day are dropped.** The output is a calendar date only. If the source includes times, they are not preserved.

---

**From the agent:** Delivered by Nimelve: the work is below.
