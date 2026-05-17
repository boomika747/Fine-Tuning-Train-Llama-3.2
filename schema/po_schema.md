# Purchase Order Schema

This document defines the exact JSON schema that every extracted purchase order must follow.

## Required Keys

- `buyer` (string): The name of the company or entity placing the order. If absent, use `null`.
- `supplier` (string): The name of the company or entity receiving the order. If absent, use `null`.
- `po_number` (string): The unique identifier for the purchase order. If absent, use `null`.
- `date` (string): The date the purchase order was issued, strictly in `YYYY-MM-DD` format. If absent or unparseable, use `null`.
- `delivery_date` (string | null): The requested or expected delivery date, strictly in `YYYY-MM-DD` format. If absent, use `null`.
- `currency` (string): The 3-letter ISO currency code (e.g., `USD`, `EUR`, `GBP`). If absent but implied by a symbol, use the inferred ISO code. If entirely absent, use `null`.
- `total` (float): The final total amount of the purchase order. If absent, use `null`.
- `items` (array of objects): A list of items ordered. If there are no items, use an empty array `[]`.
  - Each object must contain:
    - `item_name` (string): The name or description of the item. If absent, use `null`.
    - `quantity` (int): The number of items ordered. If absent, use `1`.
    - `unit_price` (float): The price per single unit. If absent, use `null`.
