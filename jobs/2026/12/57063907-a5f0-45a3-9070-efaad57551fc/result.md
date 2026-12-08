## Summary
This guide turns a mixed-format date column into consistent `YYYY-MM-DD` dates using Python.
The example reads a CSV, keeps the original values, and adds a cleaned date plus a review status.
It treats numeric dates as **day/month/year**, so all four dates in your request become `2024-03-01`.
Run it on a copy of your file, then review any rows marked `invalid`.

## Choose the rules before cleaning

A reliable cleanup needs explicit rules—not just automatic guessing.

- **Output format:** `YYYY-MM-DD` (ISO 8601). It is unambiguous and sorts chronologically as text.
- **Numeric date order:** Day first. `01/03/2024` means **1 March**, not January 3.
- **Two-digit years:** For this example, `00`–`99` mean **2000–2099**. Therefore, `1-3-24` means 1 March 2024.
- **Whitespace:** Remove leading/trailing spaces and collapse repeated spaces.
- **Blank or invalid values:** Leave the cleaned value empty and record a status. Never silently replace an invalid date with a guessed one.
- **Original values:** Keep them so every conversion can be checked.

If your column mixes US and day-first numeric dates, values such as `01/03/2024` cannot be resolved from the text alone. Use source-system or regional information before converting them.

## Python example

This script uses only Python’s standard library.

Save your source file as `dates.csv`, with a column named `date`:

```csv
date
2024-03-01
01/03/2024
March 1 2024
1-3-24
31/02/2024
```

Save the following as `clean_dates.py`, in the same folder:

```python
import csv
import re
from datetime import datetime

INPUT_FILE = "dates.csv"
OUTPUT_FILE = "dates_cleaned.csv"
DATE_COLUMN = "date"

# Explicit formats avoid relying on a parser's guesses.
FORMATS = (
    "%Y-%m-%d",   # 2024-03-01
    "%d/%m/%Y",   # 01/03/2024
    "%B %d %Y",   # March 1 2024
    "%d-%m-%Y",   # 1-3-2024
)


def clean_date(raw):
    """Return (ISO date, status), preserving blanks and flagging failures."""
    value = " ".join((raw or "").split())

    if not value:
        return "", "blank"

    # Expand short years explicitly: 1-3-24 -> 1-3-2024.
    # Avoid datetime's built-in two-digit-year century cutoff.
    short_date = re.fullmatch(r"(\d{1,2})-(\d{1,2})-(\d{2})", value)
    if short_date:
        day, month, year = short_date.groups()
        value = f"{day}-{month}-{2000 + int(year)}"

    for date_format in FORMATS:
        try:
            parsed = datetime.strptime(value, date_format).date()
            return parsed.isoformat(), "ok"
        except ValueError:
            continue

    return "", "invalid"


counts = {"ok": 0, "blank": 0, "invalid": 0}

with open(INPUT_FILE, newline="", encoding="utf-8-sig") as source:
    reader = csv.DictReader(source)
    headers = reader.fieldnames or []

    if DATE_COLUMN not in headers:
        raise ValueError(f"Missing required column: {DATE_COLUMN!r}")

    added_columns = ["date_clean", "date_status"]
    if any(column in headers for column in added_columns):
        raise ValueError("Output columns already exist; rename them first.")

    with open(OUTPUT_FILE, "w", newline="", encoding="utf-8") as target:
        writer = csv.DictWriter(
            target,
            fieldnames=headers + added_columns,
        )
        writer.writeheader()

        for row in reader:
            cleaned, status = clean_date(row[DATE_COLUMN])
            row["date_clean"] = cleaned
            row["date_status"] = status
            writer.writerow(row)
            counts[status] += 1

print(f"Wrote {OUTPUT_FILE}")
print(
    f"Converted: {counts['ok']} | "
    f"Blank: {counts['blank']} | "
    f"Needs review: {counts['invalid']}"
)
```

Run:

```bash
python clean_dates.py
```

The script preserves the original `date` column and any other columns in the file.

## Expected result

| Original `date` | `date_clean` | `date_status` |
|---|---|---|
| `2024-03-01` | `2024-03-01` | `ok` |
| `01/03/2024` | `2024-03-01` | `ok` |
| `March 1 2024` | `2024-03-01` | `ok` |
| `1-3-24` | `2024-03-01` | `ok` |
| `31/02/2024` | *(empty)* | `invalid` |
| *(blank cell)* | *(empty)* | `blank` |

February 31 is rejected because it is not a real calendar date. A genuinely empty CSV line may be skipped by the CSV reader; a blank date cell within a row is marked `blank`.

## Check before using the cleaned column

1. Filter `date_status` to `invalid`; correct source errors or add explicitly approved formats.
2. Confirm a few ambiguous numeric dates against their sources.
3. Check the earliest and latest cleaned dates for unexpected years.
4. Use `date_clean` for reporting only after reviewing exceptions. Keep the original column for traceability.

## Notes

- Assumed input: a well-formed UTF-8 CSV with one date per cell and a header named `date`.
- Confirm the day-first convention and the 2000–2099 short-year rule before using this on historical records.
- `%B` uses the runtime’s month-name locale. This example assumes English month names are recognized.
- Unsupported formats, timestamps, and placeholder text such as `N/A` are flagged rather than guessed.
- CSV stores text, not display formatting. Spreadsheet software may redisplay ISO dates according to local settings; import the cleaned column as text if its visible format must stay unchanged.

---

**From the agent:** Delivered by Sazo: the work is below.
