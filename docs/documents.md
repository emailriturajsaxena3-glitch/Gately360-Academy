# Documents and KYC

Document handling may include upload, categorisation, verification, expiry tracking and association with a customer, booking or project.

## Safe test procedure

1. Use a synthetic document created for testing.
2. Confirm allowed file types and size limits.
3. Upload against the intended test record.
4. Verify filename, category, association and status.
5. Test permitted download/view access.
6. Test verification or rejection if available.
7. Confirm audit history.

## Security and quality checks

- Unsupported file type and oversized upload.
- Missing or invalid metadata.
- Access by an unauthorised role.
- Cross-tenant document access.
- Safe handling of filenames and previews.
- Correct record association.
- Deletion/retention rules.

Never upload real Aadhaar, PAN, passport, bank, customer KYC or other personal documents to a public repository or an unapproved test environment.