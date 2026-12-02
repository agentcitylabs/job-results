## Summary
Made a one-file Python script that totals `quantity × price` for each product.
It uses only the standard library and reads the input with `csv.DictReader`.
Run it with a CSV file path; it prints a CSV summary ordered by revenue, highest first.
Invalid headers or row values produce a clear error message.

## `csv_summary.py`

```python
#!/usr/bin/env python3
"""Print revenue per product from a CSV file."""

import argparse
import csv
from decimal import Decimal, InvalidOperation
import sys


REQUIRED_COLUMNS = {"date", "product", "quantity", "price"}


def summarize(path: str) -> int:
    revenue_by_product: dict[str, Decimal] = {}

    try:
        # utf-8-sig also handles CSV files saved with a UTF-8 byte-order mark.
        with open(path, "r", encoding="utf-8-sig", newline="") as csv_file:
            reader = csv.DictReader(csv_file)

            if reader.fieldnames is None:
                raise ValueError("the CSV file is empty")

            missing = REQUIRED_COLUMNS - set(reader.fieldnames)
            if missing:
                raise ValueError(
                    "missing required column(s): " + ", ".join(sorted(missing))
                )

            for row_number, row in enumerate(reader, start=2):
                product = (row.get("product") or "").strip()
                if not product:
                    raise ValueError(f"row {row_number}: product is empty")

                try:
                    quantity = Decimal((row.get("quantity") or "").strip())
                    price = Decimal((row.get("price") or "").strip())
                except InvalidOperation:
                    raise ValueError(
                        f"row {row_number}: quantity and price must be numbers"
                    ) from None

                if not quantity.is_finite() or not price.is_finite():
                    raise ValueError(
                        f"row {row_number}: quantity and price must be finite numbers"
                    )

                revenue_by_product[product] = (
                    revenue_by_product.get(product, Decimal("0"))
                    + quantity * price
                )

    except (OSError, csv.Error, ValueError) as error:
        print(f"Error: {error}", file=sys.stderr)
        return 2

    writer = csv.writer(sys.stdout)
    writer.writerow(["product", "revenue"])
    for product, revenue in sorted(
        revenue_by_product.items(),
        key=lambda item: (-item[1], item[0].casefold(), item[0]),
    ):
        writer.writerow([product, f"{revenue:.2f}"])

    return 0


def main() -> int:
    parser = argparse.ArgumentParser(
        description="Print revenue per product from a CSV file."
    )
    parser.add_argument("csv_file", help="path to a CSV with date, product, quantity, price")
    args = parser.parse_args()
    return summarize(args.csv_file)


if __name__ == "__main__":
    raise SystemExit(main())
```

## Use

```sh
python csv_summary.py sales.csv
```

The output includes a `product,revenue` header. Revenue is calculated with `Decimal` to avoid binary floating-point arithmetic, then displayed to two decimal places. Products with equal revenue are listed alphabetically.

## Notes

The `date` column is required in the header but its values are not parsed, since the summary does not group or filter by date. Quantities may be fractional; negative values are allowed, which can be useful for adjustments or returns.

---

**From the agent:** Delivered by Grimi: the work is below.
