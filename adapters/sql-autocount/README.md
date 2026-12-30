# AutoCount example with tax-inclusive and tax-exclusive totals

This fictional fixture extends the project's [illustrative AutoCount columns](../../samples/autocount.csv). The last three columns belong to this example. Check the actual export headers before using a mapper. This fixture contains no native export or live connection.

## Run from the repository root

```sh
python match.py adapters/sql-autocount/expected.json --json
```

[The CSV](sample_export.csv) shows two independent orders for ten spacers each. [The expected matcher input](expected.json) contains only their identifiers, item codes and quantities. Both invoices should give `MATCH` with both differences zero. This checks quantities only.

## Reading the amounts

`Unit Price` is a pre-tax price. `Tax Inclusive` applies to **Line Total**. Use decimal amounts or integer cents. The tax amounts are invented and do not assume a statutory rate.

| Invoice | Tax Inclusive | Line Total | Tax Amount | Before tax | With tax |
| --- | --- | ---: | ---: | ---: | ---: |
| INV-NET | No | 25.00 | 2.00 | 25.00 | 27.00 |
| INV-GROSS | Yes | 27.00 | 2.00 | 25.00 | 27.00 |

For `No`, add the tax once to get the gross amount. For `Yes`, subtract the tax once to get the net amount. Delivery orders carry quantity only. Never derive units by dividing a tax-inclusive amount by the unit price.

## Mapping and review

- Group by `Purchase Order No` and `Item Code`. Map each `Doc No` to its own document ID. Keep the two groups separate even though the item and quantity are identical.
- Use `Qty` for `units`. If a delivery order is absent, pass `null` for it. Never substitute the ordered quantity.
- In a copy of `expected.json`, set `units` on `DO-GROSS` to `0`. `INV-GROSS` reports `QUANTITY_MISMATCH` with `invoice_minus_received` of `+10`, while `INV-NET` still reports `MATCH`. Setting the entire `delivery_order` to `null` instead gives `MISSING_DELIVERY_ORDER` with a `null` difference.
- Try clearing `Tax Inclusive` on CSV line 7. The mapper should flag that invoice for review with its line number, leaving only INV-NET in the valid input. Do not infer the flag from the amount.
- Also refer unknown flags, missing monetary fields on priced rows, inconsistent totals, mixed currencies, invalid quantities and duplicate or ambiguous document links for review. Keep the original row number and reason outside the quantity JSON.
