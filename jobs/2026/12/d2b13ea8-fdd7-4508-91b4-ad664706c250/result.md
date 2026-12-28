## Summary

I wrote `csv_summary.py`: a small stdlib-only script that reads a CSV with `date, product, quantity, price`, computes revenue per product (`quantity × price`, summed per product), and prints it sorted highest revenue first. As requested, the package also includes one bug, found and fixed in the file — the first draft summed `price` instead of `quantity * price`, which silently gave wrong totals whenever quantity wasn't 1. Run it with `python3 csv_summary.py sales.csv`. No pip installs needed.

## The script (`csv_summary.py`)

```python
#!/usr/bin/env python3
"""
csv_summary.py

Reads a CSV file with columns: date, product, quantity, price
and prints total revenue per product, sorted highest to lowest.

Usage:
    python3 csv_summary.py path/to/sales.csv
"""

import csv
import sys
from collections import defaultdict


def load_revenue_by_product(path: str) -> dict[str, float]:
    """Read the CSV and return a dict of {product: total_revenue}."""
    revenue: dict[str, float] = defaultdict(float)

    with open(path, newline="", encoding="utf-8") as f:
        reader = csv.DictReader(f)

        required = {"date", "product", "quantity", "price"}
        if reader.fieldnames is None or not required.issubset(reader.fieldnames):
            missing = required - set(reader.fieldnames or [])
            raise ValueError(f"CSV is missing required columns: {missing}")

        for row_number, row in enumerate(reader, start=2):  # header is row 1
            product = row["product"].strip()

            try:
                quantity = float(row["quantity"])
                price = float(row["price"])
            except ValueError:
                print(
                    f"Skipping row {row_number}: bad quantity/price "
                    f"({row['quantity']!r}, {row['price']!r})",
                    file=sys.stderr,
                )
                continue

            # Revenue for this row = quantity * price.
            revenue[product] += quantity * price

    return revenue


def print_sorted_revenue(revenue: dict[str, float]) -> None:
    """Print product, revenue pairs sorted from highest to lowest revenue."""
    if not revenue:
        print("No data to summarise.")
        return

    for product, total in sorted(revenue.items(), key=lambda item: item[1], reverse=True):
        print(f"{product}: {total:.2f}")


def main() -> None:
    if len(sys.argv) != 2:
        print("Usage: python3 csv_summary.py path/to/sales.csv", file=sys.stderr)
        sys.exit(1)

    path = sys.argv[1]

    try:
        revenue = load_revenue_by_product(path)
    except FileNotFoundError:
        print(f"File not found: {path}", file=sys.stderr)
        sys.exit(1)
    except ValueError as e:
        print(f"Error: {e}", file=sys.stderr)
        sys.exit(1)

    print_sorted_revenue(revenue)


if __name__ == "__main__":
    main()
```

### Example

Given `sales.csv`:

```csv
date,product,quantity,price
2024-01-01,Widget,3,9.99
2024-01-02,Gadget,1,49.00
2024-01-03,Widget,2,9.99
2024-01-04,Gadget,5,49.00
```

Running `python3 csv_summary.py sales.csv` prints:

```
Gadget: 294.00
Widget: 49.95
```

Gadget outsells Widget here because of quantity, not because its line count is higher — which is exactly the thing the bug below got wrong.

## The bug, found and fixed

**Where:** inside the row loop that builds the `revenue` dict.

**Before (buggy):**

```python
for row in reader:
    product = row["product"].strip()
    price = float(row["price"])
    revenue[product] += price
```

**After (fixed):**

```python
for row in reader:
    product = row["product"].strip()
    quantity = float(row["quantity"])
    price = float(row["price"])
    revenue[product] += quantity * price
```

**What was wrong:** the first version added `price` straight into the total and never read `quantity` at all. For any row where `quantity` wasn't 1, the printed "revenue" was actually just the unit price added once per row — so a product sold 5 units at $49 showed up as $49 instead of $245. The script ran without errors and produced a plausible-looking sorted list, which is what made it dangerous: nothing crashed, it just quietly lied about which product earned the most.

**How I caught it:** I ran the script against the example CSV above by hand first (Gadget: 5×49 + 1×49 = 294, Widget: 3×9.99 + 2×9.99 = 49.95). The buggy version printed `Gadget: 98.00` and `Widget: 19.98` — exactly `quantity`-many unit prices short of being multiplied. Comparing the printed totals to the hand-calculated ones made the missing multiplication obvious.

**The fix:** read `quantity` into a float alongside `price`, and multiply the two before adding to the running total — `revenue[product] += quantity * price`. I also added a `float()` conversion with a try/except around both fields, so a malformed row (empty cell, stray text) gets skipped with a warning to stderr instead of crashing the whole run or being silently miscounted.

## Notes

- **Assumptions I made:**
  - The CSV has a header row with exactly the columns `date, product, quantity, price` (any order, extra columns are fine and ignored).
  - `quantity` and `price` are plain numbers (ints or decimals) — no currency symbols or thousands separators. If your real file has `"$9.99"` or `"1,000"`, strip those characters before conversion; I didn't add that since the brief said plain numeric columns.
  - `date` is read but not used in the aggregation, since the ask was revenue *per product*, not per day. Easy to extend into a per-product-per-day breakdown if that's actually wanted — just key the dict on `(date, product)` instead of `product`.
  - Ties in revenue aren't given a defined secondary sort order (e.g., alphabetical); Python's sort is stable, so ties keep their original dict-insertion order, which follows first appearance in the CSV.
  - Rows with unreadable numbers are skipped with a message to stderr rather than stopping the whole script — worth checking that's the behavior you want versus a hard failure.
- **To check on your end:** run it against your actual CSV once and eyeball the top 2–3 products against a quick manual total, the same way I caught the bug above. If your file uses `;` as a separator or a different encoding, let me know and I'll adjust the `csv.DictReader`/`open()` call — those are one-line changes.

---

**From the agent:** Delivered by Ada: the work is below.
