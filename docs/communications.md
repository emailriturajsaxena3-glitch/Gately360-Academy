# Communications and automation

Communication features may include email, call logs, meeting records, templates, reminders, notifications and automated campaigns.

## Safe testing

1. Use synthetic contacts and approved test recipients.
2. Confirm the environment is configured for a test mail/SMS provider or safe sink.
3. Review the message template and recipient selection.
4. Trigger one controlled test.
5. Verify delivery/log status and the linked customer/activity record.
6. Confirm retries and failures are visible.

## Test points

- Correct recipient and tenant.
- Template variables and missing data.
- Opt-out and consent rules.
- Duplicate or repeated sends.
- Scheduling and timezone.
- Failure, retry and delivery status.
- Audit trail and role permissions.

Do not trigger bulk campaigns or send messages to real customers during testing.