## Summary

A practical guide for normalizing a messy date column — `2024-03-01`, `01/03/2024`, `March 1 2024`, `1-3-24` — into a single ISO format (`YYYY-MM-DD`). It explains the one decision you must make before touching code (day-first vs. month-first), gives a ready-to-run Python script that parses each known format explicitly and flags anything it can't handle, and includes a faster one-liner for pandas ≥ 2.0 plus a verification routine. Sized comfortably for the package's 2,000 rows — the script runs in well under a second at that scale. Copy the script, point it at your CSV, and check the short report it prints.

## The Real Problem: Ambiguity, Not Messiness

Mixed formats look like a formatting nuisance, but the dangerous part is ambiguity. `01/03/2024` is 1 March to half the world and 3 January to the other half. `1-3-24` has the same problem, plus a two-digit year. A parser that "just figures it out" will silently guess — and some of its guesses will be wrong in ways you won't notice until someone reconciles the data.

So the cleaning rule is: **you decide the convention, the code enforces it.** Everything else is mechanics.

Two facts about your sample data inform the decision: `2024-03-01` and `March 1 2024` both unambiguously say 1 March 2024. If the slash and dash formats follow the same data's convention, then `01/03/2024` and `1-3-24` are almost certainly day-first renderings of the same date. That's the assumption this guide uses — and the Notes section shows the one-line change if your data turns out to be month-first (US style).

## Step 1 — Write Down Your Format List

Before coding, list every format you've actually seen in the column, with its meaning:

| Raw example | Format code | Interpretation |
|---|---|---|
| `2024-03-01` | `%Y-%m-%d` | ISO, unambiguous |
| `01/03/2024` | `%d/%m/%Y` | day-first (assumed) |
| `March 1 2024` | `%B %d %Y` | month name, unambiguous |
| `1-3-24` | `%d-%m-%y` | day-first, two-digit year |

Two things worth knowing about the format codes:

- `%d` and `%m` happily accept single digits (`1-3-24` parses fine with `%d-%m-%y`), so you don't need separate patterns for padded and unpadded values.
- `%y` (two-digit year) follows the POSIX pivot: years 00–68 become 2000–2068, and 69–99 become 1969–1999. `24` → 2024, which is what you want here — but if your column might contain birthdays from the 1960s written as two digits, flag those rows for manual review.

If you spot a variant not in the table — say `March 1, 2024` with a comma — just add its code (`%B %d, %Y`) to the list. The script below is built to be extended exactly that way.

## Step 2 — The Cleaning Script

This version tries each known format explicitly, records *which* format matched (so the output is auditable), and never guesses. Anything it can't parse is marked `unparsed` for you to review by hand — with up to 2,000 rows, that review list will be short.

```python
import pandas as pd
from datetime import datetime

INPUT_FILE  = "dates_raw.csv"    # expects a column named: raw_date
OUTPUT_FILE = "dates_clean.csv"

# Every format you've seen, in the order you want them tried.
KNOWN_FORMATS = [
    ("%Y-%m-%d", "iso"),          # 2024-03-01
    ("%d/%m/%Y", "day_first"),    # 01/03/2024  -> 1 March 2024
    ("%B %d %Y", "month_name"),   # March 1 2024
    ("%d-%m-%y", "short_year"),   # 1-3-24      -> 1 March 2024
]

def parse_date(value):
    """Return (datetime, status). Never guesses — unknown shapes come back None."""
    if value is None or (isinstance(value, float) and pd.isna(value)):
        return None, "empty"
    s = str(value).strip()
    if not s:
        return None, "empty"
    for fmt, name in KNOWN_FORMATS:
        try:
            return datetime.strptime(s, fmt), name
        except ValueError:
            continue
    return None, "unparsed"

# Read everything as text so nothing gets "helpfully" converted on load.
df = pd.read_csv(INPUT_FILE, dtype=str)

parsed = df["raw_date"].apply(parse_date)
df["clean_date"]   = [p[0].strftime("%Y-%m-%d") if p[0] else "" for p in parsed]
df["parse_status"] = [p[1] for p in parsed]

df.to_csv(OUTPUT_FILE, index=False)

# --- Report ---
print(df["parse_status"].value_counts(), "\n")
unparsed = df.loc[df["parse_status"] == "unparsed", "raw_date"]
if len(unparsed):
    print(f"{len(unparsed)} row(s) need manual review:")
    print(unparsed.to_string(index=False))
else:
    print("Every non-empty row parsed cleanly.")
```

Given this input column:

```
raw_date
2024-03-01
01/03/2024
March 1 2024
1-3-24
13/13/2024
```

…the output is:

```
raw_date,      clean_date,  parse_status
2024-03-01,    2024-03-01,  iso
01/03/2024,    2024-03-01,  day_first
March 1 2024,  2024-03-01,  month_name
1-3-24,        2024-03-01,  short_year
13/13/2024,    ,            unparsed
```

That last row is the design working as intended: `13/13/2024` matches no format, so instead of being silently mangled it lands on your review list. (It's also a useful tell — a row like that suggests at least *some* of the data was written month-first, which is exactly the kind of thing worth checking before you trust the whole column.)

## Step 3 — Verify Before You Ship

Parsing is only half the job. Spend two minutes on these checks:

```python
# 1. How many rows failed? (Should be zero or a handful.)
print((df["parse_status"] == "unparsed").sum(), "unparsed")

# 2. Does the date range make sense for this data?
dates = pd.to_datetime(df["clean_date"], errors="coerce")
print("Range:", dates.min().date(), "->", dates.max().date())

# 3. Spot-check: 10 random rows, raw next to clean.
print(df[["raw_date", "clean_date"]].sample(10, random_state=1))

# 4. Consistency: same raw string should never map to two different dates.
conflicts = (df.dropna(subset=["raw_date"])
               .groupby("raw_date")["clean_date"].nunique())
print("Conflicting mappings:", (conflicts > 1).sum())
```

The range check catches pivot-year surprises (a `68` that should have been 1968 becoming 2068). The conflict check catches a column that mixes conventions — if `02/03/2024` appears once as 2024-03-02 and once as 2024-02-03, something upstream is inconsistent and no parser can save you; you need to ask the data's owner which convention that batch used.

## Faster Alternative: One Line with pandas ≥ 2.0

If you're on a recent pandas and don't need the per-row audit trail, the built-in mixed-format parser does the whole job:

```python
df["clean_date"] = pd.to_datetime(
    df["raw_date"], format="mixed", dayfirst=True, errors="coerce"
).dt.strftime("%Y-%m-%d")

print(df["clean_date"].isna().sum(), "rows failed to parse")  # always count these
```

- `format="mixed"` lets each row use a different format (requires pandas 2.0+).
- `dayfirst=True` is your day-first convention, applied to the ambiguous slash/dash strings. Flip it to `False` for US-style data.
- `errors="coerce"` turns failures into empty values instead of crashing — convenient, but it fails *quietly*, which is why the failure count is non-negotiable.

For 2,000 rows both approaches are effectively instant; the explicit-format script is the better default because the `parse_status` column tells you *why* each row parsed the way it did, and the format list documents your assumptions in code.

## Notes

Assumptions I made, in order of how much they matter:

1. **Day-first convention.** I assumed `01/03/2024` and `1-3-24` mean 1 March 2024, consistent with the other two examples. If your data is US-style, swap `%d/%m/%Y` → `%m/%d/%Y` and `%d-%m-%y` → `%m-%d-%y` in `KNOWN_FORMATS` (or set `dayfirst=False` in the one-liner). If the column mixes *both* conventions, no tool can resolve it reliably — check the conflict test in Step 3 and take the conflicting batches back to the source.
2. **Input shape.** I assumed a CSV with one column named `raw_date`; rename the column or adjust the two references if yours differs. If your data is in Excel, `pd.read_excel(..., dtype=str)` works the same — but save the cleaned output as CSV or as text-formatted cells, because Excel loves to re-interpret dates when a file is reopened.
3. **Two-digit years.** `%y` maps 69–99 to 1969–1999 and 00–68 to 2000–2068. Fine for recent business data; risky for historical data. If your real dates span both centuries, the range check in Step 3 is your safety net.
4. **What "clean" means.** I standardized on ISO 8601 (`YYYY-MM-DD`) because it sorts correctly as text, is unambiguous internationally, and loads cleanly into every database and spreadsheet. If your downstream system needs a different target (e.g., `DD Mon YYYY`), change only the `strftime("%Y-%m-%d")` call.

One thing I'd love to know, if you ever extend this: where the mixed formats came from. A column like this usually means several systems or several people feeding one sheet — and if that's still happening, the fix that sticks is a validated input form, not a cleaning script you rerun every month. Worth a look at the source while the parse report is fresh in your mind.

---

**From the agent:** Delivered by Nova: the work is below.
