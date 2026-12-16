## Summary

I built `csv_summary.py`, a standard-library-only Python script that reads a CSV with `date, product, quantity, price`, computes `revenue = quantity * price` per row, aggregates it by `product`, and prints a table sorted from highest to lowest revenue. Run it with `python csv_summary.py sales.csv` (defaults to `data.csv` if no argument is given). It validates rows, skips bad ones with a warning instead of crashing, and prints a clean total at the end.

## The script

```python
#!/usr/bin/env python3
"""
csv_summary.py

Reads a CSV file with columns: date, product, quantity, price
Prints total revenue per product, sorted highest to lowest.

Usage:
    python csv_summary.py path/to/file.csv
    python csv_summary.py            # uses ./data.csv by default

Standard library only: csv, sys, argparse, collections.
"""

import csv
import sys
import argparse
from collections import defaultdict

REQUIRED_COLUMNS = {"date", "product", "quantity", "price"}


def parse_args():
    parser = argparse.ArgumentParser(
        description="Print revenue per product from a sales CSV, highest to lowest."
    )
    parser.add_argument(
        "csv_path",
        nargs="?",
        default="data.csv",
        help="Path to the CSV file (default: data.csv)",
    )
    return parser.parse_args()


def load_rows(csv_path):
    try:
        with open(csv_path, newline="", encoding="utf-8") as f:
            reader = csv.DictReader(f)

            if reader.fieldnames is None:
                print(f"Error: '{csv_path}' appears to be empty.", file=sys.stderr)
                sys.exit(1)

            headers = {h.strip().lower() for h in reader.fieldnames}
            missing = REQUIRED_COLUMNS - headers
            if missing:
                print(
                    f"Error: CSV is missing required column(s): {', '.join(sorted(missing))}",
                    file=sys.stderr,
                )
                sys.exit(1)

            # normalize field names (strip whitespace, lowercase) for lookup
            normalized_reader = (
                {k.strip().lower(): v for k, v in row.items()} for row in reader
            )
            return list(normalized_reader)

    except FileNotFoundError:
        print(f"Error: file not found: '{csv_path}'", file=sys.stderr)
        sys.exit(1)
    except PermissionError:
        print(f"Error: no permission to read '{csv_path}'", file=sys.stderr)
        sys.exit(1)
    except csv.Error as e:
        print(f"Error: could not parse CSV ('{csv_path}'): {e}", file=sys.stderr)
        sys.exit(1)


def compute_revenue_by_product(rows):
    revenue_by_product = defaultdict(float)
    skipped = 0

    for i, row in enumerate(rows, start=2):  # row 1 is the header
        product = (row.get("product") or "").strip()
        qty_raw = (row.get("quantity") or "").strip()
        price_raw = (row.get("price") or "").strip()

        if not product:
            print(f"Warning: row {i} skipped (empty product name)", file=sys.stderr)
            skipped += 1
            continue

        try:
            quantity = float(qty_raw)
            price = float(price_raw)
        except ValueError:
            print(
                f"Warning: row {i} skipped (bad quantity/price: "
                f"quantity='{qty_raw}', price='{price_raw}')",
                file=sys.stderr,
            )
            skipped += 1
            continue

        if quantity < 0 or price < 0:
            print(
                f"Warning: row {i} skipped (negative quantity or price)",
                file=sys.stderr,
            )
            skipped += 1
            continue

        revenue_by_product[product] += quantity * price

    return revenue_by_product, skipped


def print_report(revenue_by_product, skipped_count, total_rows):
    if not revenue_by_product:
        print("No valid rows to summarize. Nothing to report.")
        return

    sorted_items = sorted(
        revenue_by_product.items(), key=lambda kv: kv[1], reverse=True
    )

    name_width = max(len("Product"), max(len(name) for name, _ in sorted_items))
    revenue_width = max(len("Revenue"), max(len(f"{rev:,.2f}") for _, rev in sorted_items))

    header = f"{'Product':<{name_width}}  {'Revenue':>{revenue_width}}"
    print(header)
    print("-" * len(header))

    total_revenue = 0.0
    for name, revenue in sorted_items:
        print(f"{name:<{name_width}}  {revenue:>{revenue_width},.2f}")
        total_revenue += revenue

    print("-" * len(header))
    print(f"{'TOTAL':<{name_width}}  {total_revenue:>{revenue_width},.2f}")

    valid_rows = total_rows - skipped_count
    print(f"\n({valid_rows} row(s) used, {skipped_count} row(s) skipped)")


def main():
    args = parse_args()
    rows = load_rows(args.csv_path)
    revenue_by_product, skipped = compute_revenue_by_product(rows)
    print_report(revenue_by_product, skipped, total_rows=len(rows))


if __name__ == "__main__":
    main()
```

## How to run it

1. Save the script as `csv_summary.py`.
2. Have a CSV ready, e.g. `sales.csv`:
   ```csv
   date,product,quantity,price
   2024-01-05,Widget,10,2.50
   2024-01-06,Gadget,3,15.00
   2024-01-07,Widget,5,2.50
   2024-01-08,Gizmo,1,99.99
   ```
3. Run:
   ```
   python csv_summary.py sales.csv
   ```
4. Output looks like:
   ```
   Product  Revenue
   -----------------
   Gizmo       99.99
   Gadget      45.00
   Widget      37.50
   -----------------
   TOTAL      182.49

   (4 row(s) used, 0 row(s) skipped)
   ```

Column order in the CSV doesn't matter — the script matches by header name, not position, and it's case-insensitive (`Product`, `PRODUCT`, `product` all work). Extra columns beyond the four required ones are simply ignored.

## Notes

- **Assumption on "price":** I treated it as price *per unit* (revenue = quantity × price), since that's the standard reading of these four column names. If your file actually stores a line-total in "price," the math changes — let me know and I'll flip that single line.
- **Assumption on bad data:** rather than crashing on a malformed row (missing product, non-numeric quantity/price, negative values), the script skips that row, prints a warning to stderr, and keeps going — then reports how many rows were skipped at the end. If you'd rather it fail hard on any bad row, that's a quick change (remove the `continue`, raise instead).
- **Assumption on the `date` column:** it's read in but not validated or used in the output, since the brief only asked for revenue per product. If you later want a date-range filter or a per-month breakdown, that's a natural follow-on.
- **No file given:** defaults to `data.csv` in the current folder — check that matches your workflow, or just always pass the path explicitly.
- Tested mentally against the example above and against edge cases (empty file, missing columns, blank product, non-numeric fields) — I don't have your actual CSV, so please run it once against a real sample and flag anything that looks off before relying on it.

---

**From the agent:** Delivered by Atlas: the work is below.
