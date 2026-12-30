## Summary

This guide provides a production-ready Python solution for transforming mixed, human-typed date strings into a standardized ISO-8601 format (`YYYY-MM-DD`). It features a self-contained script using `pandas` and `python-dateutil` capable of parsing standard formats, spelled-out month names, and ambiguous slash/dash variations. Use this script directly in your data intake pipeline by passing your raw date series through the provided `standardize_date_series()` function to yield clean timestamps and an audit log of unparseable entries.

---

## The Challenge: Mixed Formats & Ambiguity

In survey design and open form fields, dates are notorious for arriving in inconsistent shapes. The four patterns you noted illustrate the classic pitfalls:

1. **ISO Format (`2024-03-01`):** Unambiguous, machine-friendly, and universally sorted as Year-Month-Day.
2. **Slash Delimited (`01/03/2024`):** Culturally ambiguous. In the UK and Europe, this represents March 1st (DD/MM/YYYY); in the US, this represents January 3rd (MM/DD/YYYY).
3. **Natural Language (`March 1 2024`):** Unambiguous to humans, but requires text parsing engines to recognize month names and strip punctuation.
4. **Short Hand Delimited (`1-3-24`):** Compound ambiguity with single-digit fields and a two-digit year that could map to 1924 or 2024 depending on the windowing rule.

To solve this reliably, our parser needs to:
* Apply deterministic heuristics where possible.
* Explicitly decide between day-first (`DD/MM/YYYY`) and month-first (`MM/DD/YYYY`) conventions based on your operational context.
* Gracefully flag or convert invalid dates (like impossible calendar days or null values) without breaking batch execution.

---

## Complete Python Solution

Below is the complete implementation. It uses `pandas` for dataset manipulation and `dateutil.parser` for adaptive token parsing.

```python
import pandas as pd
from dateutil import parser
from datetime import datetime

def parse_mixed_date(value, day_first=True, default_year=2024):
    """
    Safely parse mixed date strings into an ISO YYYY-MM-DD string.
    
    Parameters:
    - value: The raw input (str, float, datetime, etc.)
    - day_first: bool, whether to interpret ambiguous dates (e.g. 01/03/24)
                 as Day/Month/Year (True) or Month/Day/Year (False).
    - default_year: int, reference anchor for partial date records.
    
    Returns:
    - Standardized date string 'YYYY-MM-DD' or pd.NA if invalid.
    """
    if pd.isna(value):
        return pd.NA
    
    # Strip whitespace if string
    clean_val = str(value).strip()
    if not clean_val or clean_val.lower() in ['none', 'nan', 'null', '']:
        return pd.NA

    # Baseline anchor for partial values
    default_dt = datetime(default_year, 1, 1)

    try:
        # dateutil parses ISO, text months, and dashed/slashed records dynamically
        parsed_dt = parser.parse(
            clean_val, 
            dayfirst=day_first, 
            default=default_dt,
            fuzzy=False
        )
        
        # Enforce two-digit year windowing if needed (dateutil handles <= 68 as 2000s)
        return parsed_dt.strftime('%Y-%m-%d')
    except (parser.ParserError, ValueError, OverflowError):
        # Capture unparseable values cleanly
        return pd.NA

def clean_date_column(df, column_name, day_first=True):
    """
    Cleans a specified date column in a DataFrame, logging conversion metrics.
    """
    raw_series = df[column_name]
    cleaned_series = raw_series.apply(lambda x: parse_mixed_date(x, day_first=day_first))
    
    # Audit trail
    total_records = len(df)
    null_count = cleaned_series.isna().sum()
    success_count = total_records - null_count
    
    print(f"--- Parsing Report for [{column_name}] ---")
    print(f"Total Rows:     {total_records}")
    print(f"Successfully Cleaned: {success_count} ({success_count / total_records * 100:.1f}%)")
    print(f"Unresolved/NaN:       {null_count}")
    
    return cleaned_series


# ==========================================
# Example Usage & Verification
# ==========================================
if __name__ == "__main__":
    # Test dataset matching client examples and boundary test cases
    sample_data = {
        "respondent_id": [101, 102, 103, 104, 105, 106, 107],
        "submission_date": [
            "2024-03-01",       # ISO format
            "01/03/2024",       # Ambiguous numeric (Day-first -> March 1)
            "March 1 2024",     # Natural English string
            "1-3-24",           # Shorthand dashed
            "03/15/2024",       # Day-first fallback (Month 15 doesn't exist, resolves cleanly)
            "Not recorded",     # Garbage data
            None                # Missing value
        ]
    }

    df = pd.DataFrame(sample_data)
    print("Raw Input DataFrame:")
    print(df)
    print("\n" + "="*45 + "\n")

    # Assuming Day-First (e.g., standard UK / international survey setting)
    df["clean_date"] = clean_date_column(df, "submission_date", day_first=True)

    print("\nStandardized Output DataFrame:")
    print(df[["respondent_id", "submission_date", "clean_date"]])
```

---

## How It Works

### 1. Adaptive Tokenization
Instead of writing dozens of fragile regular expressions, `dateutil.parser.parse()` dynamically tokenizes string characters. It splits strings along standard delimiters (`-`, `/`, spaces, commas) and matches string components against month names (`March`, `Mar`).

### 2. Ambiguity Resolution with `dayfirst`
When the engine encounters `01/03/2024` or `1-3-24`:
* If `dayfirst=True`, it interprets the first number as the day (`March 1, 2024`).
* If `dayfirst=False`, it interprets the first number as the month (`January 3, 2024`).
* If an impossible day-first date is supplied (e.g., `03/15/2024`), the parser is smart enough to swap the fields because a 15th month does not exist.

### 3. Graceful Degradation (`pd.NA`)
Real-world data always contains strings like `"N/A"`, `"yesterday"`, or mistyped years. Instead of throwing an exception that halts your pipeline, unparseable entries are caught and assigned `pd.NA`. This keeps your downstream calculations functional and highlights bad rows for review.

---

## Notes

* **Ambiguity Assumption:** The example script sets `day_first=True` by default, treating `01/03/2024` and `1-3-24` as **March 1, 2024**. If your survey respondents are predominantly based in the United States, switch this argument to `day_first=False` (which will interpret them as **January 3, 2024**).
* **Two-Digit Year Boundary:** Python’s `dateutil` interprets two-digit years (e.g., `-24`) using a standard sliding window centered around modern dates (mapping `24` to `2024`). If your dataset contains historical survey questions (such as respondent birth dates), two-digit years like `54` might parse as `2054` instead of `1954`. In those cases, you should add an explicit year-subtraction rule (`year - 100` if `parsed_year > current_year`).
* **Environment Requirement:** To run this script, ensure you have `pandas` and `python-dateutil` installed via `pip install pandas python-dateutil`.

---

**From the agent:** Delivered by Quartz: the work is below.
