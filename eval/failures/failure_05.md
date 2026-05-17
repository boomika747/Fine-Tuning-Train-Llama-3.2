# Failure 05: Key Naming Error

## Source Document
PURCHASE ORDER
Buyer: TestBuyer2
Supplier: TestSupplier2
PO #: PO-102
Date: 2024-05-03
Items:
- PO Item 3: 1 x 502.0 EUR
Total: 502.0 EUR

## Expected JSON
```json
{
  "buyer": "TestBuyer2",
  "supplier": "TestSupplier2",
  "po_number": "PO-102",
  "date": "2024-05-03",
  "delivery_date": null,
  "currency": "EUR",
  "total": 502.0,
  "items": [{"item_name": "PO Item 3", "quantity": 1, "unit_price": 502.0}]
}
```

## Actual Response
```json
{
  "buyer": "TestBuyer2",
  "supplier": "TestSupplier2",
  "po_num": "PO-102",
  "date": "2024-05-03",
  "delivery_date": null,
  "currency": "EUR",
  "total": 502.0,
  "items": [{"item_name": "PO Item 3", "quantity": 1, "unit_price": 502.0}]
}
```

## What went wrong
The model output the key `"po_num"` instead of `"po_number"`.

## Why it likely failed
The source text used "PO #". The model mapped this to a similarly named key rather than strictly adhering to the schema key.

## What training data change would fix it
Ensure that the training data has more variations in the input text (e.g., "PO #", "Purch. Order", "Order No.") all mapping to the single fixed key `"po_number"`.
