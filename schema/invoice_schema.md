# Invoice Schema

This document defines the exact JSON schema that every extracted invoice must follow.

## Required Keys

- `vendor` (string): The name of the company or entity issuing the invoice. If absent, use `null`.
- `invoice_number` (string): The unique identifier for the invoice. If absent, use `null`.
- `date` (string): The date the invoice was issued, strictly in `YYYY-MM-DD` format. If absent or unparseable, use `null`.
- `due_date` (string | null): The date payment is due, strictly in `YYYY-MM-DD` format. If absent, use `null`.
- `currency` (string): The 3-letter ISO currency code (e.g., `USD`, `EUR`, `GBP`). If absent but implied by a symbol like `$`, use the inferred ISO code. If entirely absent and uninferable, use `null`.
- `subtotal` (float): The total amount before taxes and discounts. If absent, use `null`.
- `tax` (float | null): The total tax amount. If absent, use `null`.
- `total` (float): The final total amount due. If absent, use `null`.
- `line_items` (array of objects): A list of items on the invoice. If there are no line items, use an empty array `[]`.
  - Each object must contain:
    - `description` (string): The name or description of the item. If absent, use `null`.
    - `quantity` (int): The number of items. If absent, use `1`.
    - `unit_price` (float): The price per single unit. If absent, use `null`.
