# Stores and materials

Stores workflows may include material inward, issue, transfer, stock adjustments and stock valuation.

## Test scenarios

- Receive an approved purchase order.
- Verify stock increases in the correct store.
- Issue material against an authorised request.
- Verify stock decreases correctly.
- Transfer material between stores.
- Verify both source and destination balances.
- Attempt an invalid quantity or unauthorised adjustment.

## Reconciliation checks

Compare stock summaries with transaction history. Verify unit of measure, item identity, warehouse/store, batch/serial tracking if configured, and audit events. Use synthetic test items and do not alter live stock.