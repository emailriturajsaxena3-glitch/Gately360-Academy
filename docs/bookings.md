# Booking and cancellation

Booking is a high-impact workflow because it can affect inventory, customer commitments, collections and accounting.

## Booking test preparation

- Use a designated test environment.
- Use a synthetic customer and a test unit.
- Confirm the approved booking and cancellation rules.
- Confirm whether payment gateway or accounting integrations are disabled or in test mode.

## Typical test flow

1. Select a unit shown as available.
2. Start the approved booking process.
3. Enter synthetic customer and booking details.
4. Complete required approvals or document steps.
5. Save and capture the booking reference.
6. Refresh the relevant screens.
7. Verify the booking and unit states agree.

## Cancellation checks

Verify authorisation, reason capture, status transition, inventory release rules, document/payment implications and audit history. Do not assume cancellation automatically refunds or reverses a payment.

## Concurrency

Attempt competing bookings only with an approved QA procedure. The system should prevent prohibited double booking and clearly report the losing request.