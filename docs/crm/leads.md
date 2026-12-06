# CRM leads

A lead represents a potential sales opportunity. Source, assignment, status and follow-up rules should be confirmed with the business owner.

## Typical lead workflow

1. Search for an existing lead to avoid duplicates.
2. Create a synthetic lead or convert an approved synthetic enquiry.
3. Set the source and required customer/project details.
4. Assign an owner if the workflow supports assignment.
5. Set the initial status.
6. Add a follow-up activity.
7. Update the status only through permitted transitions.
8. Verify the activity timeline and related records.

## Test points

- Lead source and mandatory fields.
- Duplicate handling.
- Assignment and reassignment permissions.
- Valid and invalid status transitions.
- Follow-up dates and overdue indicators.
- Search/filter accuracy.
- Lead-to-contact and lead-to-booking relationships.
- Audit history and tenant boundaries.

Do not treat a status label as proof that a lead has completed the underlying business process.