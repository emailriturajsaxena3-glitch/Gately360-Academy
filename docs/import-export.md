# Import and export

Import/export can affect many records at once and should be tested with extra care.

## Import test

1. Obtain the approved template.
2. Use synthetic records only.
3. Test a valid small file.
4. Test missing columns, invalid formats and duplicate rows.
5. Review row-level errors before retrying.
6. Verify exactly which records were created or updated.

## Export test

Check selected columns, filters, row counts, encoding, date/number formats and permission boundaries. Confirm that exported data does not include fields the user is not authorised to see.

Never upload real customer data or export production personal information into public issue trackers.