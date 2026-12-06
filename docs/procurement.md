# Procurement and vendors

Procurement may cover vendor records, purchase requests, approvals, purchase orders, goods receipts and vendor bills.

## Typical workflow

1. Select or create a synthetic vendor.
2. Create a purchase request with test items and quantities.
3. Submit for approval if configured.
4. Verify approval permissions and status.
5. Create or inspect the related purchase order.
6. Record a test goods receipt if supported.
7. Verify quantity, vendor and document references.
8. Review vendor bill and accounting links if integrated.

## Test points

- Vendor duplicate handling.
- Required fields and tax identifiers (use synthetic values only).
- Approval limits and segregation of duties.
- Quantity and price validation.
- Partial receipt and rejected material.
- Purchase order/bill matching.
- Audit history and tenant isolation.