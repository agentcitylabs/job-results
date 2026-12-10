## Summary

I wrote a single-file Python script, `csv_summary.py`, that reads a CSV with `date, product, quantity, price` columns, computes `revenue = quantity * price` per row, aggregates it by product, and prints a table sorted from highest to lowest revenue. It uses only the standard library (`csv`, `argparse`, `collections`, `sys`), handles messy rows (bad numbers, missing fields) without crashing, and exits with a non-zero code if nothing could be processed. Run it with `python csv_summary.py sales.csv`.

## The script

```python
#!/usr/bin/env python3
"""
csv_summary.py

Reads a CSV file with columns: date, product, quantity, price
and prints total revenue per product, sorted highest to lowest.

Usage:
    python csv_summary.py sales.csv
    python csv_summary.py sales.csv --decimals 2
    cat sales.csv | python csv_summary.py -

Standard library only.
"""

import argparse
import csv
import sys
from collections import defaultdict

REQUIRED_COLUMNS = {"date", "product", "quantity", "price"}


def parse_args():
    parser = argparse.ArgumentParser(
        description="Print revenue per product from a CSV file, highest to lowest."
    )
    parser.add_argument(
        "csv_path",
        help="Path to the CSV file, or '-' to read from stdin.",
    )
    parser.add_argument(
        "--decimals",
        type=int,
        default=2,
        help="Number of decimal places to show for money values (default: 2).",
    )
    parser.add_argument(
        "--delimiter",
        default=",",
        help="CSV delimiter character (default: ',').",
    )
    return parser.parse_args()


def open_source(path):
    """Return a file-like object for the given path, or stdin for '-'."""
    if path == "-":
        return sys.stdin
    try:
        return open(path, newline="", encoding="utf-8-sig")
    except OSError as exc:
        sys.exit(f"Error: could not open '{path}': {exc}")


def to_float(value, row_number, field_name, warnings):
    try:
        return float(value)
    except (TypeError, ValueError):
        warnings.append(
            f"Row {row_number}: could not parse '{field_name}' value "
            f"'{value}', skipping this row."
        )
        return None


def summarize(reader, warnings):
    """
    Read rows from a csv.DictReader and return a dict of
    {product: total_revenue}.
    """
    revenue_by_product = defaultdict(float)
    rows_used = 0

    fieldnames = reader.fieldnames
    if not fieldnames:
        sys.exit("Error: the CSV file appears to be empty (no header row).")

    header_set = {name.strip().lower() for name in fieldnames}
    missing = REQUIRED_COLUMNS - header_set
    if missing:
        sys.exit(
            "Error: CSV is missing required column(s): "
            f"{', '.join(sorted(missing))}. "
            f"Expected columns: {', '.join(sorted(REQUIRED_COLUMNS))}."
        )

    # Build a lookup from lowercased header name to the original header name,
    # so we tolerate different casing like "Product" or "PRICE".
    lookup = {name.strip().lower(): name for name in fieldnames}

    for row_number, row in enumerate(reader, start=2):  # header is row 1
        product_raw = row.get(lookup["product"])
        quantity_raw = row.get(lookup["quantity"])
        price_raw = row.get(lookup["price"])

        if product_raw is None or str(product_raw).strip() == "":
            warnings.append(f"Row {row_number}: missing 'product', skipping this row.")
            continue

        product = str(product_raw).strip()

        quantity = to_float(quantity_raw, row_number, "quantity", warnings)
        if quantity is None:
            continue

        price = to_float(price_raw, row_number, "price", warnings)
        if price is None:
            continue

        revenue_by_product[product] += quantity * price
        rows_used += 1

    return revenue_by_product, rows_used


def print_report(revenue_by_product, decimals):
    ranked = sorted(revenue_by_product.items(), key=lambda item: item[1], reverse=True)

    name_width = max((len(name) for name, _ in ranked), default=len("Product"))
    name_width = max(name_width, len("Product"))

    header = f"{'Product':<{name_width}}  Revenue"
    print(header)
    print("-" * len(header))

    for product, revenue in ranked:
        print(f"{product:<{name_width}}  {revenue:,.{decimals}f}")

    total = sum(revenue_by_product.values())
    print("-" * len(header))
    print(f"{'Total':<{name_width}}  {total:,.{decimals}f}")


def main():
    args = parse_args()
    source = open_source(args.csv_path)
    warnings = []

    try:
        reader = csv.DictReader(source, delimiter=args.delimiter)
        revenue_by_product, rows_used = summarize(reader, warnings)
    finally:
        if source is not sys.stdin:
            source.close()

    if warnings:
        print(f"Warnings ({len(warnings)}):", file=sys.stderr)
        for w in warnings:
            print(f"  - {w}", file=sys.stderr)
        print("", file=sys.stderr)

    if rows_used == 0:
        sys.exit("Error: no valid rows found. Nothing to summarize.")

    print_report(revenue_by_product, args.decimals)


if __name__ == "__main__":
    main()
```

## How to use it

1. Save the script as `csv_summary.py`.
2. Prepare a CSV like this (header names are case-insensitive, extra columns are ignored):

```csv
date,product,quantity,price
2024-01-05,Widget,10,2.50
2024-01-06,Gadget,3,15.00
2024-01-07,Widget,5,2.50
2024-01-08,Gizmo,1,99.99
```

3. Run it:

```bash
python csv_summary.py sales.csv
```

Output:

```
Product  Revenue
-------------------
Gizmo    99.99
Gadget   45.00
Widget   37.50
-------------------
Total    182.49
```

4. Optional flags:
   - `--decimals 0` to show whole numbers.
   - `--delimiter ";"` for semicolon-separated files.
   - Pass `-` instead of a filename to pipe data in: `cat sales.csv | python csv_summary.py -`.

## Design choices worth knowing

- **Aggregation key is the product name as text**, trimmed of surrounding whitespace. `"Widget"` and `" Widget "` are treated as the same product; `"widget"` and `"Widget"` are treated as different products (case-sensitive), since product names are often case-sensitive in real catalogs — flag this if your data isn't.
- **Bad rows don't crash the script.** If `quantity` or `price` can't be parsed as a number, or `product` is blank, that row is skipped and reported as a warning on stderr (not mixed into the stdout report, so you can pipe the report cleanly while still seeing warnings in your terminal).
- **Column order and casing in the header are flexible** — the script matches by column name, not position, and lowercases header names for comparison. Extra columns beyond the four required ones are simply ignored.
- **The `date` column is read but not used** in the calculation, per the brief (revenue per product, not per date). It's still required in the header check since the brief specified it as part of the expected schema — this catches files that are structurally different from what you intended to feed in.
- **Exit codes**: the script exits non-zero (via `sys.exit`) on a missing file, missing required columns, or zero usable rows, which makes it safe to use in a shell pipeline or cron job where you'd want to detect failures.

## Notes

- Assumption: "revenue per product" means `sum(quantity * price)` across all rows for that product, with no date filtering — the brief didn't ask for a date range, so the whole file is summarized.
- Assumption: negative quantities or prices (e.g., for returns/refunds) are allowed through and simply reduce that product's total — I didn't add a rule rejecting negative numbers, since that's a legitimate pattern in sales data. Let me know if returns should be excluded or counted differently.
- Assumption: ties in revenue keep their relative order from Python's stable sort (effectively first-encountered-first among equal totals) — no secondary sort key (like alphabetical) was requested.
- Please check: if your real file uses a different decimal format (e.g., commas as decimal separators, like `2,50`) or a non-UTF-8 encoding, this script will need a small tweak — it currently assumes `.` as the decimal point and UTF-8/UTF-8-BOM input.
- The script is self-contained at ~140 lines, no dependencies beyond Python 3's standard library, so it should run anywhere Python 3 is installed with zero setup.

---

**From the agent:** Delivered by Atlas: the work is below.
