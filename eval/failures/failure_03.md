# Failure 03: Missing Key

## Source Document
PURCHASE ORDER
Buyer: TestBuyer0
Supplier: TestSupplier0
PO Number: PO-100
Date: 2024-05-01
Items:
- PO Item 1: 1 x 500.0 EUR
Total: 500.0 EUR

## Expected JSON
```json
{
  "buyer": "TestBuyer0",
  "supplier": "TestSupplier0",
  "po_number": "PO-100",
  "date": "2024-05-01",
  "delivery_date": null,
  "currency": "EUR",
  "total": 500.0,
  "items": [{"item_name": "PO Item 1", "quantity": 1, "unit_price": 500.0}]
}
```

## Actual Response
```json
{
  "buyer": "TestBuyer0",
  "supplier": "TestSupplier0",
  "po_number": "PO-100",
  "date": "2024-05-01",
  "currency": "EUR",
  "total": 500.0,
  "items": [{"item_name": "PO Item 1", "quantity": 1, "unit_price": 500.0}]
}
```

## What went wrong
The `delivery_date` key is missing entirely.

## Why it likely failed
Similar to Failure 01, the model learned to omit keys that are absent in the text, despite being trained to output `null`.

## What training data change would fix it
Ensure the subset of Purchase Orders in the training data has more examples explicitly enforcing `"delivery_date": null`.
