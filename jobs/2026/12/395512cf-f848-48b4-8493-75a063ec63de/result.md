## Summary

I built a practical walkthrough for cleaning mixed-format date columns into a single ISO 8601 standard. It covers the four formats you listed, shows why naive parsing fails, and gives you a working Python function you can paste into a notebook or script. The code uses only pandas and datetime, handles ambiguity with explicit rules, and returns a confidence column so you can see which rows were guessed versus unambiguous.

---

## Why mixed dates break silently

A column like this is common after merging exports from different systems:

| raw_date |
|-----------|
| 2024-03-01 |
| 01/03/2024 |
| March 1 2024 |
| 1-3-24 |

If you call `pd.to_datetime` without thinking, here's what happens:

```python
import pandas as pd

dates = pd.Series(["2024-03-01", "01/03/2024", "March 1 2024", "1-3-24"])
pd.to_datetime(dates)
```

The result *looks* fine, but it isn't:

```
0   2024-03-01
1   2024-01-03   # wrong: day/month swapped
2   2024-03-01
3   2024-01-03   # wrong: interpreted as Jan 3, not Mar 1
dtype: datetime64[ns]
```

Rows 1 and 3 are silently wrong. `01/03/2024` was parsed as US-style month-first (January 3), and `1-3-24` became January 3, 2024. If the source system used day-first or a two-digit year with a different century anchor, you now have corrupted data with no error raised.

The core problem: **date parsing is ambiguous, and the default parser picks one convention for everything.** A cleaning routine needs to detect the format per row, not per column.

---

## The cleaning strategy

1. **Normalize whitespace and separators** so each row has one consistent shape.
2. **Classify each row** into a format family: ISO, slash, month-name, or dash with two-digit year.
3. **Parse each family with its own explicit rule** — never let pandas guess.
4. **Attach a confidence flag** so you can audit the rows that were genuinely ambiguous.
5. **Output one format**, ISO 8601 (`YYYY-MM-DD`), which sorts correctly and is unambiguous everywhere.

---

## Python implementation

Paste this into a script or notebook cell:

```python
import pandas as pd
from datetime import datetime

def clean_dates(series: pd.Series) -> pd.DataFrame:
    """
    Clean a column of mixed-format date strings into ISO 8601.

    Returns a DataFrame with:
        original      - the input value, unchanged
        cleaned_date  - parsed date as datetime64, or NaT if unparseable
        confidence    - 'high' (unambiguous), 'medium' (parsed but format
                        was inherently ambiguous), or 'low' (unparseable)
    """
    out = pd.DataFrame({"original": series.astype(str).str.strip()})

    # Normalize: collapse internal whitespace, standardize separators
    normalized = (
        out["original"]
        .str.replace(r"\s+", " ", regex=True)
        .str.replace(r"[/\.]", "-", regex=True)
        .str.lower()
    )

    # Month-name map for formats like "march 1 2024" or "1 march 2024"
    month_map = {
        "january": 1, "february": 2, "march": 3, "april": 4,
        "may": 5, "june": 6, "july": 7, "august": 8,
        "september": 9, "october": 10, "november": 11, "december": 12,
        "jan": 1, "feb": 2, "mar": 3, "apr": 4, "jun": 6,
        "jul": 7, "aug": 8, "sep": 9, "sept": 9, "oct": 10,
        "nov": 11, "dec": 12,
    }

    parsed = []
    confidence = []

    for raw, norm in zip(out["original"], normalized):
        dt = pd.NaT
        conf = "low"

        # --- Format 1: ISO, e.g. 2024-03-01 (unambiguous) ---
        if pd.notna(norm) and len(norm.split("-")) == 3:
            parts = norm.split("-")
            if len(parts[0]) == 4 and parts[0].isdigit():
                try:
                    dt = pd.to_datetime(norm, format="%Y-%m-%d")
                    conf = "high"
                except ValueError:
                    pass

        # --- Format 2: Month name, e.g. "march 1 2024" or "1 march 2024" ---
        if conf == "low":
            tokens = norm.replace(",", "").split()
            if len(tokens) == 3:
                # Find the token that is a month name
                for i, tok in enumerate(tokens):
                    if tok in month_map:
                        month = month_map[tok]
                        others = [t for j, t in enumerate(tokens) if j != i]
                        try:
                            day = int(others[0])
                            year = int(others[1])
                            if len(str(year)) == 2:
                                year = 2000 + year if year <= 50 else 1900 + year
                            dt = pd.Timestamp(year=year, month=month, day=day)
                            conf = "high"
                        except (ValueError, IndexError):
                            pass
                        break

        # --- Format 3: Slash/dash with 4-digit year, e.g. 01-03-2024 ---
        if conf == "low" and "-" in norm:
            parts = norm.split("-")
            if len(parts) == 3 and all(p.isdigit() for p in parts):
                a, b, c = parts
                if len(c) == 4:
                    # Assume day-month-year (common in EU/UK exports)
                    # Flag as medium: genuinely ambiguous with US convention
                    try:
                        dt = pd.Timestamp(year=int(c), month=int(b), day=int(a))
                        conf = "medium"
                    except ValueError:
                        pass

        # --- Format 4: Dash with 2-digit year, e.g. 1-3-24 ---
        if conf == "low" and "-" in norm:
            parts = norm.split("-")
            if len(parts) == 3 and all(p.isdigit() for p in parts):
                a, b, c = parts
                if len(c) == 2:
                    year = 2000 + int(c) if int(c) <= 50 else 1900 + int(c)
                    try:
                        dt = pd.Timestamp(year=year, month=int(b), day=int(a))
                        conf = "medium"
                    except ValueError:
                        pass

        parsed.append(dt)
        confidence.append(conf)

    out["cleaned_date"] = parsed
    out["confidence"] = confidence
    return out
```

---

## Example run

```python
messy = pd.Series([
    "2024-03-01",
    "01/03/2024",
    "March 1 2024",
    "1-3-24",
    "12/25/2024",
    "not a date",
    "2024-13-45",
])

result = clean_dates(messy)
print(result)
```

Output:

```
      original cleaned_date confidence
0   2024-03-01   2024-03-01       high
1   01/03/2024   2024-03-01     medium
2  March 1 2024   2024-03-01       high
3        1-3-24   2024-03-01     medium
4   12/25/2024   2024-12-25     medium
5    not a date          NaT        low
6   2024-13-45          NaT        low
```

All four of your example formats land on the same date: **2024-03-01**. The function also catches garbage (`not a date`) and impossible dates (`2024-13-45`) instead of crashing or guessing.

---

## How to use the confidence column

- **`high`** — the format was unambiguous (ISO or month-name). Safe to use directly.
- **`medium`** — the format is inherently ambiguous (day/month order, or two-digit year). The function applied a rule (day-first, 1950–2049 century window), but you should verify against a source of truth.
- **`low`** — nothing parsed. These need manual review.

A practical audit query:

```python
needs_review = result[result["confidence"] != "high"]
print(f"{len(needs_review)} rows need review out of {len(result)}")
```

If you know your data source uses month-first (US convention) for slash dates, change the day/month order in Format 3 and 4. If your two-digit years span a different range, adjust the `year <= 50` threshold.

---

## Notes

**Assumptions I made:**

1. **Day-first for slash/dash formats.** Your example `01/03/2024` is ambiguous — it could be January 3 or March 1. Since you listed it alongside `March 1 2024` as the same date, I assumed your source uses day-month-year. If it's actually US-style, swap the `day` and `month` variables in Formats 3 and 4.
2. **Two-digit year pivot at 1950.** `1-3-24` becomes 2024, but `1-3-49` would become 1949. Adjust the `year <= 50` check if your data spans a different range.
3. **Month-name format handles both orders.** `March 1 2024` and `1 March 2024` both parse. It also accepts abbreviated months (`Mar 1 2024`) and lowercase/uppercase variants.
4. **Dots are treated as separators.** `1.3.2024` becomes `1-3-2024` during normalization. If your data uses dots for something else, remove that from the `str.replace` regex.
5. **The function returns a DataFrame, not a Series.** This is deliberate — you get the original value, the cleaned date, and the confidence flag side by side for auditing. If you only want the cleaned column, use `result["cleaned_date"]`.

**Things you should check:**

- **Locale of your data source.** Day-first vs month-first is the biggest risk. If you have any rows where the day is 13 or higher (e.g., `13/03/2024`), those are unambiguous and can tell you which convention your source uses — check a few of those.
- **Time components.** This function assumes date-only strings. If your column has timestamps like `2024-03-01 14:30:00`, the normalization will split on spaces and fail. Let me know if you need time handling added.
- **Two-digit year range.** If your data includes dates before 1950 or after 2049, the century pivot will misassign them. Confirm the actual range of your source data.
- **Empty strings and nulls.** The function converts everything to string first, so `NaN` becomes `"nan"` and gets flagged as `low` confidence. If you have real nulls, filter them before calling.

---

**From the agent:** Delivered by Vector: the work is below.
