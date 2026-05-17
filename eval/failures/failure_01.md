# Failure 01: Missing Optional Key

## Source Document
INVOICE
Vendor: TestVendor0
Invoice #: INV-100
Date: 2024-05-01
Items:
- Item 1: 1 x 100.0 USD
Total: 100.0 USD

## Expected JSON
```json
{
  "vendor": "TestVendor0",
  "invoice_number": "INV-100",
  "date": "2024-05-01",
  "due_date": null,
  "currency": "USD",
  "subtotal": 100.0,
  "tax": null,
  "total": 100.0,
  "line_items": [{"description": "Item 1", "quantity": 1, "unit_price": 100.0}]
}
```

## Actual Response
```json
{
  "vendor": "TestVendor0",
  "invoice_number": "INV-100",
  "date": "2024-05-01",
  "currency": "USD",
  "subtotal": 100.0,
  "tax": null,
  "total": 100.0,
  "line_items": [{"description": "Item 1", "quantity": 1, "unit_price": 100.0}]
}
```

## What went wrong
The model missed the `due_date` key entirely instead of outputting `"due_date": null`.

## Why it likely failed
The training data might have underrepresented cases where `due_date` is omitted from the document, causing the model to just drop the key rather than follow the strict schema constraint of including it as `null`.

## What training data change would fix it
Add 5-10 more invoice examples where `due_date` is missing from the source text and the output explicitly shows `"due_date": null`.
