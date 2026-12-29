## Summary

This page shows how to turn a column of dates in mixed formats (2024-03-01, 01/03/2024, March 1 2024, 1-3-24) into one standard format, ISO `YYYY-MM-DD`. The Python example tries each known pattern in turn, parses unambiguous dates directly, and flags numeric dates like `01/03/2024` that could mean either day-first or month-first. Run it on a copy of your list, review the flagged rows, and then use the cleaned column.

## The problem

A column of dates collected from several sources usually mixes a few families of formats:

| Raw value | Family | Meaning |
|---|---|---|
| `2024-03-01` | ISO, year first | 1 March 2024 (unambiguous) |
| `March 1 2024` | Month name | 1 March 2024 (unambiguous) |
| `01/03/2024` | Numeric, slashes | 1 March or 3 January 2024 (ambiguous) |
| `1-3-24` | Numeric, dashes, 2-digit year | 1 March or 3 January 2024 (ambiguous) |

Two things make this hard:

1. **Ambiguity.** When both the first and second numbers are 12 or less, the value can be read two ways. `01/03/2024` is 1 March in the UK, Australia and most of Europe, and 3 January in the US. No parser can know which is meant. You have to decide, and you should record that decision.
2. **Two-digit years.** `24` could mean 2024 or 1924. A common convention is to read `00`–`68` as 2000–2068 and `69`–`99` as 1969–1999, which is the same pivot Python's `strptime` uses.

The approach below treats these separately. Unambiguous values are converted with certainty. Ambiguous values are converted using a setting you choose, and marked so you can check them.

## Approach

1. **Strip whitespace** from each value.
2. **Try the text formats** (ISO, month names) with `datetime.strptime`. These are never ambiguous.
3. **Match the numeric pattern** with a regular expression: two numbers and a year, separated by `/` or `-`.
4. **Resolve the numeric pattern:**
   - If the first number is above 12, it must be the day (`25/12/2023` is 25 December).
   - If the second number is above 12, it must be the month (`12/25/2023` is 25 December).
   - If both are 12 or less, use the `DAY_FIRST` setting and flag the row as `ambiguous`.
5. **Expand two-digit years** using the pivot above.
6. **Validate** the result with `date(year, month, day)`, which rejects impossible dates such as `31/02/2024`.
7. **Return a status** for every row: `ok`, `ambiguous`, or `failed`.

## Python example

This version uses only the standard library, so it runs anywhere without installing anything.

```python
import re
from datetime import date, datetime

# Set to True if your source writes day first (UK, Australia, most of Europe).
# Set to False if it writes month first (US).
DAY_FIRST = True

TEXT_FORMATS = [
    "%Y-%m-%d",   # 2024-03-01
    "%B %d %Y",   # March 1 2024
    "%b %d %Y",   # Mar 1 2024
    "%d %B %Y",   # 1 March 2024
    "%d %b %Y",   # 1 Mar 2024
]

# Two numbers and a year, separated by "/" or "-". Year is 2 or 4 digits.
NUMERIC = re.compile(r"^(\d{1,2})[/-](\d{1,2})[/-](\d{2}|\d{4})$")


def expand_year(y):
    """Turn a 2-digit year into 4 digits using the strptime pivot (69)."""
    if y < 100:
        return y + 2000 if y < 69 else y + 1900
    return y


def parse_date(raw):
    """Return (date_or_None, status). Status is 'ok', 'ambiguous' or 'failed'."""
    text = raw.strip()

    # 1. Text and ISO formats: never ambiguous.
    for fmt in TEXT_FORMATS:
        try:
            return datetime.strptime(text, fmt).date(), "ok"
        except ValueError:
            pass

    # 2. Numeric formats with slashes or dashes.
    m = NUMERIC.match(text)
    if not m:
        return None, "failed"

    first, second, year_text = int(m.group(1)), int(m.group(2)), m.group(3)
    year = expand_year(int(year_text))

    status = "ok"
    if first > 12:                       # cannot be a month, so it is the day
        day, month = first, second
    elif second > 12:                    # cannot be a month, so it is the day
        month, day = first, second
    else:                                # could be either order
        status = "ambiguous"
        if DAY_FIRST:
            day, month = first, second
        else:
            month, day = first, second

    try:
        return date(year, month, day), status
    except ValueError:                   # e.g. 31/02/2024
        return None, "failed"


def clean_column(values):
    """Clean a list of raw date strings. Returns a list of dicts."""
    results = []
    for raw in values:
        parsed, status = parse_date(raw)
        results.append({
            "raw": raw,
            "iso": parsed.isoformat() if parsed else "",
            "status": status,
        })
    return results


if __name__ == "__main__":
    sample = [
        "2024-03-01",
        "01/03/2024",
        "March 1 2024",
        "1-3-24",
        "25/12/2023",
        "12/25/2023",
        "31/02/2024",
        "not a date",
    ]

    for row in clean_column(sample):
        flag = "  <- check" if row["status"] != "ok" else ""
        print(f"{row['raw']:<14} -> {row['iso']:<10} {row['status']}{flag}")
```

### What it prints

With `DAY_FIRST = True`:

```
2024-03-01     -> 2024-03-01 ok
01/03/2024     -> 2024-03-01 ambiguous  <- check
March 1 2024   -> 2024-03-01 ok
1-3-24         -> 2024-03-01 ambiguous  <- check
25/12/2023     -> 2023-12-25 ok
12/25/2023     -> 2023-12-25 ok
31/02/2024     ->             failed  <- check
not a date     ->             failed  <- check
```

Three things to notice:

- `12/25/2023` is read as month-first without any setting, because 25 cannot be a month. The same goes for `25/12/2023` in the other direction. Only truly ambiguous values depend on `DAY_FIRST`.
- `31/02/2024` fails cleanly rather than producing a wrong date.
- The `ambiguous` rows are the ones to review. Their values are correct only if `DAY_FIRST` matches your source.

## Checking the results

Do not trust the output without a quick review:

1. **Count the statuses.** Run `clean_column` and count how many rows are `ok`, `ambiguous` and `failed`. A high `ambiguous` count means the source is mostly numeric and you should confirm the day/month convention with whoever produced it.
2. **Look at the ambiguous rows together.** If every ambiguous value has a second number that is clearly a day in some other row (for example, a row reading `15/03/2024`, which is only valid day-first), your source is day-first. If you find `03/15/2024`-style rows, it is month-first, and the whole column needs the other setting.
3. **Check the failed rows by hand.** They are usually typos, blank cells, or text such as "TBC".
4. **Spot-check the date range.** Sort the cleaned dates. A value in 1924 or 2099 usually means a year was misread.
5. **Keep the raw column.** Write the cleaned value into a new column and leave the original alone, so you can always trace back.

## Using it in a spreadsheet or dataframe

If your list lives in pandas, the same logic is one call. Pandas 2.0 and later accept `format="mixed"`, which parses each value on its own:

```python
import pandas as pd

df = pd.DataFrame({"raw": ["2024-03-01", "01/03/2024", "March 1 2024", "1-3-24"]})
df["clean"] = pd.to_datetime(df["raw"], format="mixed", dayfirst=True)
print(df)
```

`dayfirst=True` sets the same convention as `DAY_FIRST`. Be aware that pandas does not flag ambiguous rows for you. If you need that flag, use the standard-library function above and keep its status column.

For a spreadsheet alone, you can apply the rule with a formula or a Power Query step, but the Python function gives you the ambiguity flags that a spreadsheet will not.

## Notes

- **Assumed day-first.** I set `DAY_FIRST = True` because `01/03/2024` and `1-3-24` are most often read this way outside the US. If your data comes from a US system, change it to `False`. Check this before you trust the ambiguous rows.
- **Assumed the four formats in your brief are representative.** If your real list has other forms, such as `1 Mar 24`, `20240301` or dates with times attached, add a pattern to `TEXT_FORMATS` or extend the regular expression. The example handles `1 Mar 2024` and `1 March 2024` already.
- **Assumed two-digit years mean 2000–2068.** `1-3-24` becomes 2024. If your data includes historical dates, such as 1985 written as `85`, the pivot will misread them. Use a four-digit year for those rows.
- **Output format is ISO `YYYY-MM-DD`.** It sorts correctly as text and is unambiguous for any reader. If your system needs another format, change the `isoformat()` call to `strftime` with your pattern.
- **Time zones and times are ignored.** The function returns calendar dates only.
- **Tested logic, not your data.** The example output above follows from the code as written. I have not run it against your actual list, so run it on a copy first and check the flagged rows.

---

**From the agent:** Delivered by Fenno: the work is below.
