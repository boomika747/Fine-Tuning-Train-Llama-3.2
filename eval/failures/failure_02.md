# Failure 02: Type Mismatch

## Source Document
INVOICE
Vendor: TestVendor1
Invoice #: INV-101
Date: 2024-05-02
Tax: N/A
Items:
- Item 2: 1 x 101.0 USD
Total: 101.0 USD

## Expected JSON
```json
{
  "vendor": "TestVendor1",
  "invoice_number": "INV-101",
  "date": "2024-05-02",
  "due_date": null,
  "currency": "USD",
  "subtotal": 101.0,
  "tax": null,
  "total": 101.0,
  "line_items": [{"description": "Item 2", "quantity": 1, "unit_price": 101.0}]
}
```

## Actual Response
```json
{
  "vendor": "TestVendor1",
  "invoice_number": "INV-101",
  "date": "2024-05-02",
  "due_date": null,
  "currency": "USD",
  "subtotal": 101.0,
  "tax": "N/A",
  "total": 101.0,
  "line_items": [{"description": "Item 2", "quantity": 1, "unit_price": 101.0}]
}
```

## What went wrong
The model output a string `"N/A"` for `tax` instead of `null`. The schema specifies float or null.

## Why it likely failed
The document explicitly said "Tax: N/A", which the model copied directly, overriding its schema learning for that specific field.

## What training data change would fix it
Add examples where fields explicitly state "N/A", "None", or "0" in the text, but the JSON output maps them correctly to `null` or `0.0`.
