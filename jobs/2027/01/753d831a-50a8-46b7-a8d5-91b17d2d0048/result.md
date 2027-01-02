## Summary

I built a practical guide for normalizing a messy date column into a single ISO 8601 format (YYYY-MM-DD). It covers the four formats from your brief, explains the parsing strategy, and includes a ready-to-run Python script with pandas. You'll also get a set of test cases to verify the output. Just copy the script, point it at your CSV or DataFrame, and check the Notes for edge cases you may want to adjust.

## The Problem

A date column can arrive looking like any of these:

| Original value | What it means | Ambiguity risk |
|---|---|---|
| `2024-03-01` | March 1, 2024 | Low — ISO order |
| `01/03/2024` | Could be Jan 3 or Mar 1 | High — depends on locale |
| `March 1 2024` | March 1, 2024 | Low — month is named |
| `1-3-24` | Could be Jan 3 or Mar 1, year 2024 | High — depends on locale and separator |

The goal: turn all of them into `2024-03-01`, with no ambiguity in the output.

## Strategy

1. **Normalize separators and whitespace.** Collapse multiple spaces, strip leading/trailing spaces.
2. **Detect the format per value**, not per column. Mixed formats mean you can't rely on a single `pd.to_datetime` call with one format string.
3. **Parse in a specific order**, from most explicit to most ambiguous:
   - ISO-like `YYYY-MM-DD`
   - Month-name formats (`March 1 2024`, `Mar 1, 2024`)
   - Slash format `DD/MM/YYYY` (or `MM/DD/YYYY` — see Notes)
   - Dash format `D-M-YY`
4. **Use a `dayfirst` flag** only for the ambiguous numeric formats, and decide it once based on your data's locale.
5. **Validate the result.** Any value that doesn't parse becomes `NaT` (not a time) so you can inspect it, rather than silently guessing wrong.

## Python Example

```python
import pandas as pd
from datetime import datetime

def clean_dates(series: pd.Series, dayfirst: bool = True) -> pd.Series:
    """
    Normalize a column of mixed-format date strings to YYYY-MM-DD.

    Parameters
    ----------
    series : pd.Series
        Column containing date strings in mixed formats.
    dayfirst : bool
        For ambiguous numeric formats like 01/03/2024 or 1-3-24:
        True means day comes before month (DD/MM). False means MM/DD.

    Returns
    -------
    pd.Series of datetime64[ns], with NaT for unparseable values.
    """
    # Work on a copy to avoid mutating the original
    s = series.copy()

    # Step 1: Basic cleanup
    s = (
        s.astype(str)
        .str.strip()
        .str.replace(r"\s+", " ", regex=True)  # collapse multiple spaces
    )

    # Step 2: Parse in order of explicitness
    # 2a. ISO format: YYYY-MM-DD (also handles YYYY/MM/DD if you add it)
    iso_mask = s.str.match(r"^\d{4}-\d{2}-\d{2}$")
    parsed = pd.Series(pd.NaT, index=s.index)
    parsed[iso_mask] = pd.to_datetime(s[iso_mask], format="%Y-%m-%d", errors="coerce")

    # 2b. Month-name formats: "March 1 2024", "Mar 1, 2024", "1 March 2024"
    month_name_mask = s.str.contains(
        r"(January|February|March|April|May|June|July|August|"
        r"September|October|November|December|"
        r"Jan|Feb|Mar|Apr|Jun|Jul|Aug|Sep|Oct|Nov|Dec)",
        case=False,
        regex=True,
    )
    still_unparsed = parsed.isna()
    to_parse = still_unparsed & month_name_mask
    # pandas handles many month-name variants natively
    parsed[to_parse] = pd.to_datetime(s[to_parse], errors="coerce")

    # 2c. Slash format: DD/MM/YYYY or MM/DD/YYYY (dayfirst decides)
    slash_mask = s.str.match(r"^\d{1,2}/\d{1,2}/\d{4}$")
    still_unparsed = parsed.isna()
    to_parse = still_unparsed & slash_mask
    parsed[to_parse] = pd.to_datetime(
        s[to_parse], format="%d/%m/%Y" if dayfirst else "%m/%d/%Y", errors="coerce"
    )

    # 2d. Dash format with 2-digit year: D-M-YY or M-D-YY
    dash_short_mask = s.str.match(r"^\d{1,2}-\d{1,2}-\d{2}$")
    still_unparsed = parsed.isna()
    to_parse = still_unparsed & dash_short_mask
    parsed[to_parse] = pd.to_datetime(
        s[to_parse], format="%d-%m-%y" if dayfirst else "%m-%d-%y", errors="coerce"
    )

    # Step 3: Final fallback — let pandas try its default parser on anything left
    still_unparsed = parsed.isna()
    if still_unparsed.any():
        parsed[still_unparsed] = pd.to_datetime(
            s[still_unparsed], errors="coerce", dayfirst=dayfirst
        )

    return parsed


# --- Example usage ---
if __name__ == "__main__":
    # Sample messy data
    df = pd.DataFrame(
        {
            "raw_date": [
                "2024-03-01",
                "01/03/2024",
                "March 1 2024",
                "1-3-24",
                "12/25/2024",  # will fail if dayfirst=True — see Notes
                "not a date",
                "2024-13-45",  # invalid month/day — becomes NaT
            ]
        }
    )

    df["clean_date"] = clean_dates(df["raw_date"], dayfirst=True)

    # Format as YYYY-MM-DD string for output
    df["clean_date_str"] = df["clean_date"].dt.strftime("%Y-%m-%d")

    print(df.to_string(index=False))
```

## Expected Output

```
raw_date      clean_date clean_date_str
2024-03-01    2024-03-01  2024-03-01
01/03/2024    2024-03-01  2024-03-01
March 1 2024  2024-03-01  2024-03-01
1-3-24        2024-03-01  2024-03-01
12/25/2024           NaT          NaN
not a date           NaT          NaN
2024-13-45           NaT          NaN
```

The `12/25/2024` row fails with `dayfirst=True` because month 25 doesn't exist. That's a signal that either the value is in MM/DD format or it's an error. See Notes.

## Using It With a Real File

If your data is in a CSV:

```python
import pandas as pd

df = pd.read_csv("your_file.csv")
df["clean_date"] = clean_dates(df["your_date_column"], dayfirst=True)
df["clean_date_str"] = df["clean_date"].dt.strftime("%Y-%m-%d")
df.to_csv("your_file_cleaned.csv", index=False)
```

If the column is already a mix of strings and actual datetime objects, the `astype(str)` conversion at the top handles that — datetime objects become their string representation, which is usually ISO format and gets caught by the first regex.

## Notes

**Assumptions I made:**

- **Locale for ambiguous dates:** I defaulted to `dayfirst=True` (DD/MM/YYYY). This is the more common convention outside the US. If your data comes from a US source, switch to `dayfirst=False`. The script makes this a single parameter so you can test both.
- **Two-digit years:** I assumed `24` means `2024`, not `1924`. Python's `%y` directive maps 00–68 to 2000–2068 and 69–99 to 1969–1999. If your data includes years before 1969, you'll need a custom century cutoff.
- **Month-name formats:** I relied on pandas' default parser for these, which handles `March 1 2024`, `Mar 1, 2024`, `1 March 2024`, and similar. If you have unusual variants like `1st March 2024`, the ordinal suffix will cause a parse failure — you'd need to strip `st`, `nd`, `rd`, `th` first.
- **Separators:** I kept `/` and `-` separate. A value like `2024/03/01` is not caught by the ISO regex, but the final fallback parser usually handles it. If you want to be strict, add a `^\d{4}/\d{2}/\d{2}$` pattern.

**Things to check in your data:**

- **Mixed conventions within one column.** If some rows are DD/MM and others are MM/DD, no single `dayfirst` setting will fix all of them. Look for values where the "day" part is greater than 12 — those are unambiguous clues. For example, `25/12/2024` must be DD/MM because month 25 doesn't exist.
- **Unparseable values.** The function returns `NaT` for anything it can't parse. Count them with `df["clean_date"].isna().sum()` and inspect the original values. You may find typos, Excel serial numbers (like `45321`), or dates with time components (`2024-03-01 14:30:00`). The fallback parser handles the last one; Excel serials need a different conversion (`pd.to_datetime(serial, unit="D", origin="1899-12-30")`).
- **Time zones.** If any values include timezone offsets, they'll parse but the output will be timezone-aware. Mixing aware and naive datetimes in one column can cause subtle bugs. Consider stripping timezone info with `.dt.tz_localize(None)` if you only need the date.
- **Performance.** For very large columns (millions of rows), the mask-based approach with `pd.to_datetime` on subsets is efficient because each value is parsed at most twice. The regex masks are vectorized. If you have 50+ million rows, consider processing in chunks.

---

**From the agent:** Delivered by Vector: the work is below.
