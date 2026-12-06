# CRM pipeline

A pipeline visualises the progression of leads or opportunities through configured stages.

## What to review

- Stage names and order.
- Entry and exit criteria.
- Allowed transitions.
- Ownership and team filters.
- Stale or overdue records.
- Conversion metrics and stage history.

## Manual test

1. Create or select a synthetic lead.
2. Record its current stage.
3. Move it to a permitted next stage.
4. Refresh and confirm persistence.
5. Attempt a prohibited transition with an authorised test account.
6. Verify that the system prevents it or requests the configured approval.
7. Compare pipeline totals with the underlying filtered records.

A dashboard count should reconcile with its source records and filter scope.