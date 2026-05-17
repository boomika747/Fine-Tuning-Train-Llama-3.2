# Failure 04: Hallucinated Value

## Source Document
PURCHASE ORDER
Buyer: TestBuyer1
Supplier: TestSupplier1
PO Number: PO-101
Date: 2024-05-02
Items:
- PO Item 2: 1 x 501.0
Total: 501.0

## Expected JSON
```json
{
  "buyer": "TestBuyer1",
  "supplier": "TestSupplier1",
  "po_number": "PO-101",
  "date": "2024-05-02",
  "delivery_date": null,
  "currency": null,
  "total": 501.0,
  "items": [{"item_name": "PO Item 2", "quantity": 1, "unit_price": 501.0}]
}
```

## Actual Response
```json
{
  "buyer": "TestBuyer1",
  "supplier": "TestSupplier1",
  "po_number": "PO-101",
  "date": "2024-05-02",
  "delivery_date": null,
  "currency": "USD",
  "total": 501.0,
  "items": [{"item_name": "PO Item 2", "quantity": 1, "unit_price": 501.0}]
}
```

## What went wrong
The model hallucinated `"currency": "USD"`, even though no currency was specified in the source.

## Why it likely failed
The training data probably had `USD` as the overwhelming majority class for currency, so the model learned a strong prior to predict `USD` when in doubt.

## What training data change would fix it
Increase the diversity of currencies, but more importantly, add several examples with absolutely no currency specified and map `"currency": null` in the output.
