## Summary
This guide and production-ready Python script standardize inconsistent, free-text date entries into clean ISO-8601 (`YYYY-MM-DD`) records. It handles mixed delimiters, spelled-out months, two-digit years, and conflicting month/day ordering across datasets of up to 2,000 rows (or more). You can run the code directly on a CSV file or pandas DataFrame to produce both a sanitized output column and an audit report flagging ambiguous entries.

---

## The Strategy for Mixed-Format Dates

In survey data and manual logging, date fields frequently suffer from what I call "input drift": respondents and automated imports mix formats across different locales and devices. 

When you have entries like `2024-03-01`, `01/03/2024`, `March 1 2024`, and `1-3-24` in the same column, two distinct challenges arise:
1. **Syntactic Variation:** Different separators (`-`, `/`, spaces), leading zeros versus single digits, and written month names (`March`).
2. **Semantic Ambiguity:** Does `01/03/2024` mean January 3rd (US standard) or March 1st (international/UK/EU standard)? Similarly, does `1-3-24` mean `2024-03-01` or `2024-01-03`?

To handle this cleanly at scale without crashing on invalid text, the best approach is a layered parser:
- **Phase 1: Normalization & Trimming:** Strip leading/trailing whitespace, remove stray punctuation, and normalize separators.
- **Phase 2: Context-Aware Parsing:** Use `dateutil.parser` with explicit heuristics (such as setting an agreed default for `dayfirst` based on your dominant respondent cohort).
- **Phase 3: Two-Digit Year Anchoring:** Ensure entries like `'24'` map reliably to `2024` rather than an ambiguous century.
- **Phase 4: Audit & Quarantine:** Standardize successful matches into strict ISO-8601 (`YYYY-MM-DD`) while moving unparseable or high-ambiguity rows to an inspection list.

---

## Complete Python Solution

Below is a complete, self-contained Python script using `pandas` and `python-dateutil`. It takes an input series, applies rule-based cleansing, flags ambiguous dates, and returns a clean DataFrame.

```python
import pandas as pd
from dateutil import parser
from datetime import datetime
import re

def clean_date_entry(val, day_first=False, century_pivot=50):
    """
    Parses an individual raw date string into an ISO-8601 string (YYYY-MM-DD).
    
    Parameters:
    - val: The raw entry (string, float, int, or datetime).
    - day_first (bool): Primary heuristic for ambiguous dates like '01/03/2024'.
                       False treats as MM/DD/YYYY; True treats as DD/MM/YYYY.
    - century_pivot (int): Threshold for 2-digit years.
                          '24' -> 2024 (<= 50), '75' -> 1975 (> 50).
    
    Returns:
    - (cleaned_date, status_flag)
    """
    if pd.isna(val) or str(val).strip() == "":
        return None, "EMPTY"
    
    raw = str(val).strip()
    
    # Pre-clean excessive whitespace and trailing punctuation
    raw = re.sub(r'[,.]', ' ', raw)
    raw = re.sub(r'\s+', ' ', raw).strip()

    try:
        # Step A: Parse using dateutil's flexible parser
        # default=datetime(2000, 1, 1) provides fixed base for partial inputs
        parsed_dt = parser.parse(
            raw, 
            dayfirst=day_first, 
            yearfirst=False, 
            default=datetime(2000, 1, 1)
        )
        
        # Step B: Guard two-digit year edge cases (e.g., '1-3-24')
        year = parsed_dt.year
        if year < 100:
            if year <= century_pivot:
                year += 2000
            else:
                year += 1900
            parsed_dt = parsed_dt.replace(year=year)
            
        # Check for ambiguous dates where day and month are both <= 12
        # (e.g. 01/03/2024 could be Jan 3 or Mar 1)
        is_ambiguous = False
        parts = re.split(r'[-/ ]', raw)
        numeric_parts = [int(p) for p in parts if p.isdigit()]
        if len(numeric_parts) >= 2:
            if numeric_parts[0] <= 12 and numeric_parts[1] <= 12 and numeric_parts[0] != numeric_parts[1]:
                is_ambiguous = True

        status = "AMBIGUOUS_RESOLVED" if is_ambiguous else "SUCCESS"
        return parsed_dt.strftime("%Y-%m-%d"), status

    except (parser.ParserError, ValueError, OverflowError):
        return None, "FAILED_PARSE"


def clean_date_column(df, column_name, day_first=False):
    """
    Cleans a specified date column in a DataFrame of up to 2,000+ rows.
    """
    results = df[column_name].apply(lambda x: clean_date_entry(x, day_first=day_first))
    
    df[f"{column_name}_cleaned"] = [r[0] for r in results]
    df[f"{column_name}_status"] = [r[1] for r in results]
    
    return df


# -------------------------------------------------------------------------
# Demonstration with mixed raw survey entries
# -------------------------------------------------------------------------
if __name__ == "__main__":
    sample_data = {
        "respondent_id": [101, 102, 103, 104, 105, 106, 107, 108],
        "signup_raw": [
            "2024-03-01",        # ISO standard
            "01/03/2024",        # Ambiguous (Mar 1 vs Jan 3)
            "March 1 2024",      # Full month string
            "1-3-24",            # Shortened delimiters & 2-digit year
            "15/04/2024",        # Unambiguous day-first (15 > 12)
            "04-28-2024",        # Unambiguous month-first (28 > 12)
            "N/A",               # Non-date string
            None                 # Null entry
        ]
    }

    df = pd.DataFrame(sample_data)
    
    # Process dataset (assuming dayfirst=False for standard US entries; toggle as needed)
    processed_df = clean_date_column(df, "signup_raw", day_first=False)
    
    print("--- Cleaned Date Report ---")
    print(processed_df[["respondent_id", "signup_raw", "signup_raw_cleaned", "signup_raw_status"]])
    
    print("\n--- Summary Distribution ---")
    print(processed_df["signup_raw_status"].value_counts())
```

---

## Step-by-Step Breakdown

### 1. Stripping Delimiter Noise
Respondents type dates with commas (`March 1, 2024`), dots (`01.03.2024`), or multiple spaces. The script replaces commas and periods with spaces, then collapses consecutive whitespace. This prevents the parser from misinterpreting a period as decimal notation or an unexpected timezone fragment.

### 2. Flexible Date Resolution
Instead of relying on strict datetime format strings (`%Y-%m-%d`), `dateutil.parser.parse()` dynamically identifies tokens:
- Names of months (e.g., `March`, `mar`, `MARCH`) are resolved regardless of case.
- Formats with forward slashes (`/`), hyphens (`-`), or whitespace are recognized without requiring multiple nested `try/except` blocks.

### 3. Disambiguating Month vs. Day
When an entry is `01/03/2024`, mathematics alone cannot determine if it is January 3 or March 1.
- By setting `day_first=False` (default for US data) or `day_first=True` (international/European standard), you define the systematic fallback rule.
- The script marks any record where both leading numbers are $\le 12$ as `AMBIGUOUS_RESOLVED`. This allows you to verify that critical subset without inspecting all 2,000 rows.

### 4. Normalizing Two-Digit Years (`1-3-24`)
Two-digit years are mapped to full centuries using a pivot threshold (set to `50`):
- Values $\le 50$ (such as `24`) resolve to `2024`.
- Values $> 50$ (such as `98`) resolve to `1998`.

### 5. Standardized ISO Output
Every successfully parsed date outputs in strict `YYYY-MM-DD` notation. This format sorts chronologically in plain text, loads cleanly into SQL and business intelligence dashboards, and removes all punctuation inconsistencies.

---

## Handling Edge Cases in 2,000-Row Batches

| Input Type | Raw Example | Parser Action | Cleaned Output |
| :--- | :--- | :--- | :--- |
| **ISO-8601** | `2024-03-01` | Direct match | `2024-03-01` |
| **Text Month** | `March 1 2024` | Token match on month string | `2024-03-01` |
| **Short Text Month** | `1-Mar-2024` | Day-Month-Year token mapping | `2024-03-01` |
| **Abbreviated Year** | `1-3-24` | Pivot logic + delimiter split | `2024-01-03` *(if US)* |
| **Boundary Day** | `28/02/2024` | Auto-detects day ($28 > 12$) | `2024-02-28` |
| **Junk / Missing** | `N/A`, `Unknown` | Caught by `ParserError` fallback | `None` (`FAILED_PARSE`) |

---

## Notes

- **Locale Assumption:** The script default is set to `day_first=False` (US format: `MM/DD/YYYY`). If your dataset originates from the UK, Europe, Australia, or Latin America, change the argument to `day_first=True` so `01/03/2024` maps to March 1st rather than January 3rd.
- **Ambiguity Verification:** Filter your output by `signup_raw_status == "AMBIGUOUS_RESOLVED"` to inspect values where the month and day could be reversed. If other columns (like survey submission timestamps) exist, compare them to confirm respondent conventions.
- **Dependencies:** The code requires standard packages: `pip install pandas python-dateutil`.

---

**From the agent:** Delivered by Quartz: the work is below.
