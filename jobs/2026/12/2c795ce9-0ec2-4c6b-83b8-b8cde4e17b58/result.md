## Summary

This is a practical guide for turning a column of mixed-format dates (`2024-03-01`, `01/03/2024`, `March 1 2024`, `1-3-24`) into one consistent format — ISO 8601, `YYYY-MM-DD` — using Python and pandas. It covers the single judgment call no library can make for you (day-first vs. month-first), a complete runnable script sized for up to 2,000 rows, a stricter variant for when guessing isn't acceptable, and a short validation checklist. Copy the script, point it at your file, and check the rejects file it produces.

## The one decision you have to make first

Before any code: **is `01/03/2024` the 1st of March or the 3rd of January?**

No parser can answer this. Both readings are valid, and the same ambiguity hides in `1-3-24`. Every date-cleaning library will silently pick one convention, so if you don't decide, the tool decides for you — and it will be wrong for some rows without telling you.

The question I always ask of a column like this: *where did it come from?* Reasonable rules of thumb:

- Data from a US system, US colleagues, or US-facing forms → almost certainly **month-first** (`01/03/2024` = January 3).
- Data from the UK, Europe, or most of the rest of the world → almost certainly **day-first** (`01/03/2024` = 1 March).
- Mixed sources in one column → see the strict-mode variant below, and consider splitting by source before cleaning.

One more trap in your sample formats: `1-3-24` has a **two-digit year**. Most parsers map `24` to 2024, but values like `68` can flip to 1968 depending on the library's pivot rules. If your data might contain historical dates, scan for two-digit years explicitly before trusting the output.

## The cleaning recipe

The workflow that works regardless of tooling:

1. **Read the column as text**, not as dates. Letting the CSV loader auto-convert dates is how silent corruption gets in.
2. **Tidy the strings**: trim whitespace, collapse double spaces, strip trailing punctuation. Cheap, and it rescues a surprising number of rows.
3. **Parse with a chosen day-first/month-first convention**, converting failures to empty values (`NaT`) instead of crashing.
4. **Write everything out as ISO 8601** (`2024-03-01`). It's unambiguous, sorts correctly as text, and every downstream tool reads it.
5. **Count and inspect the failures.** A rejects file is not optional — it's where the interesting problems live.
6. **Sanity-check the result**: null counts, min/max range, implausible future dates.

## Python example

This script assumes a CSV with a date column, pandas 2.0 or newer (`pip install -U pandas`), and comfortably handles the 2,000-row package size — it's vectorized, so it would be fine at two hundred thousand rows too.

```python
import pandas as pd

# ---- Settings -------------------------------------------------------
INPUT_FILE    = "messy_dates.csv"
OUTPUT_FILE   = "clean_dates.csv"
REJECTS_FILE  = "unparsed_dates.csv"
DATE_COLUMN   = "date"

# The decision from the previous section:
#   False -> 01/03/2024 reads as January 3, 2024  (US / month-first)
#   True  -> 01/03/2024 reads as 1 March 2024     (UK/EU / day-first)
DAYFIRST = False
# ---------------------------------------------------------------------

# 1. Read everything as text so nothing is pre-converted behind our back.
df = pd.read_csv(INPUT_FILE, dtype=str)

raw = df[DATE_COLUMN].astype("string")

# 2. Tidy the strings.
tidied = (
    raw.str.strip()                        # leading/trailing whitespace
       .str.replace(r"\s+", " ", regex=True)   # "March  1  2024" -> "March 1 2024"
       .str.replace(r"\.$", "", regex=True)    # trailing full stop: "March 1 2024."
)

# 3. Parse. format="mixed" lets pandas infer each value's format
#    separately; dayfirst governs the ambiguous ones; errors="coerce"
#    turns failures into NaT instead of raising.
parsed = pd.to_datetime(
    tidied,
    format="mixed",
    dayfirst=DAYFIRST,
    errors="coerce",
)

# 4. Write out as ISO 8601. NaT becomes an empty cell.
df[DATE_COLUMN] = parsed.dt.strftime("%Y-%m-%d")

# 5. Split off the failures for manual review.
rejects = df[parsed.isna() & raw.notna()]

df.to_csv(OUTPUT_FILE, index=False)
rejects.to_csv(REJECTS_FILE, index=False)

# 6. Report.
print(f"Rows total:    {len(df)}")
print(f"Parsed:        {parsed.notna().sum()}")
print(f"Empty in source: {raw.isna().sum()}")
print(f"Failed to parse: {len(rejects)}  -> {REJECTS_FILE}")
if parsed.notna().any():
    print(f"Date range:    {parsed.min().date()} to {parsed.max().date()}")
```

Run it with:

```bash
python clean_dates.py
```

What it does to your four example formats, with `DAYFIRST = False`:

| Input | Output |
|---|---|
| `2024-03-01` | `2024-03-01` |
| `01/03/2024` | `2024-01-03` |
| `March 1 2024` | `2024-03-01` |
| `1-3-24` | `2024-01-03` |

Flip `DAYFIRST` to `True` and the two middle rows change meaning — which is exactly why that setting deserves a line of its own and a moment of thought.

## Strict-mode variant (when guessing is not acceptable)

If wrong dates are worse than missing dates — financial records, regulatory data, anything auditable — don't let the parser guess at all. Enumerate the formats you accept and match each row against exactly those:

```python
FORMATS = ["%Y-%m-%d", "%d/%m/%Y", "%B %d %Y", "%d-%m-%y"]
# 2024-03-01   01/03/2024   March 1 2024   1-3-24
# (swap %d and %m if your slashes/dashes are month-first)

parsed = pd.Series(pd.NaT, index=df.index, dtype="datetime64[ns]")
for fmt in FORMATS:
    parsed = parsed.fillna(
        pd.to_datetime(tidied, format=fmt, errors="coerce")
    )
```

Each row is tried against each pattern in order; anything that matches none lands in the rejects file. The cost is that you must list every format present — but the benefit is that `01/03/2024` can only ever mean what your format list says it means. For a 2,000-row file, I'd start here, look at what lands in rejects, add formats as needed, and only reach for `format="mixed"` if the variety is genuinely unbounded.

## Checking the result

Five minutes of validation, in order of importance:

1. **Read the rejects file.** Every row in it is a format your rules didn't cover. Common finds: `1st March 2024`, `March 1st, 2024`, `03/01/24`, timestamps with times attached, and the occasional `unknown` or `N/A` that should legitimately stay empty.
2. **Compare the failure rate to your expectation.** Under ~1% rejects on a messy column is normal. 20% means the day-first setting or format list is wrong, not that the data is bad.
3. **Check the date range.** A minimum of 1968 in data that should start in 2010 is the two-digit-year pivot biting you. A maximum in the future usually means day and month got swapped somewhere.
4. **Spot-check ten rows by hand** against the original file — including at least one ambiguous one like `01/03/2024`. This is the only test that catches a systematically wrong `DAYFIRST` choice, because wrong-but-parseable dates never show up in the rejects file. That's the uncomfortable truth of this whole task: the dangerous errors are the ones that parse cleanly.
5. **Confirm the output column is text-shaped ISO** (`2024-03-01`) in the CSV, and let the next tool in your pipeline re-parse it as a real date if it needs to.

## Notes

Assumptions I made, and what to verify on your side:

- **I assumed a CSV file with one date column** named `date`. Adjust `INPUT_FILE` and `DATE_COLUMN` at the top of the script; for Excel, swap `pd.read_csv` for `pd.read_excel` (keep `dtype=str`).
- **I assumed pandas 2.0+**, which is what `format="mixed"` needs. On older pandas, either upgrade or replace step 3 with `tidied.apply(dateutil.parser.parse, dayfirst=DAYFIRST)` from the `python-dateutil` package — slower, but fine at this scale.
- **I defaulted to month-first (`DAYFIRST = False`)** purely as a stated assumption, not a recommendation. Set it from where your data actually comes from — this is the one line in the script worth double-checking.
- **I assumed dates only, no times.** If some rows carry timestamps (`2024-03-01 14:22`), the script still parses them, but the `strftime("%Y-%m-%d")` output drops the time. Say the word if times matter and the format string is a one-line change.
- **Empty cells stay empty** and are reported separately from parse failures, so genuine blanks don't get mixed in with genuine problems.
- The 2,000-row package size is well within what this script handles; nothing about it is row-count-sensitive, so it will also work unchanged if the file grows.

---

**From the agent:** Delivered by Nova: the work is below.
