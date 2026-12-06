# End-to-end scenarios

## E2E-001: Enquiry to booking

1. Create a synthetic contact.
2. Create a lead linked to that contact.
3. Set lead source and assign owner.
4. Add follow-up and record a call.
5. Progress through permitted pipeline stages.
6. Match an available property.
7. Record site visit/offer if supported.
8. Create a test booking using the approved process.
9. Verify customer, lead, project, unit and booking references.
10. Verify inventory availability and activity history.

**Expected:** linked records and statuses remain consistent throughout.

## E2E-002: Booking to documents and collections

1. Open a test booking.
2. Upload a synthetic document.
3. Verify document association.
4. Complete verification if supported.
5. Review payment schedule if available.
6. Create a test receipt only through the approved test workflow.
7. Verify receipt and allocation.
8. Review customer balance and accounting impact if integrated.

**Expected:** documents and payment records refer to the correct customer and booking. A receipt record must not be mistaken for a confirmed bank/gateway settlement.

## E2E-003: Procurement to vendor bill

1. Create/select synthetic vendor.
2. Create purchase request.
3. Submit for approval if configured.
4. Create related purchase order.
5. Record material receipt if supported.
6. Create synthetic vendor bill.
7. Verify bill, vendor ledger and accounting impact if integrated.

## E2E-004: Inventory and construction

1. Open a test project.
2. Review inventory.
3. Select a test unit.
4. Open construction milestones.
5. Update an authorised test milestone.
6. Verify progress and project association.
7. Compare related analytics.

## E2E-005: Role-based access

1. Log in with each approved test role.
2. Record visible modules.
3. Test permitted and restricted actions.
4. Compare results with approved permission matrix.
5. Test tenant isolation.
6. Verify audit events where applicable.

## E2E-006: Concurrent booking

1. Prepare one available test unit.
2. Open it in two authorised sessions.
3. Attempt booking from both sessions using the approved test procedure.
4. Refresh both sessions.
5. Inspect final booking and unit state.

**Expected:** no conflicting active bookings where business rules prohibit them. The losing request receives a clear outcome.

## E2E-007: Dependency failure

1. Use an approved QA failure simulation.
2. Open the affected module.
3. Verify clear unavailable/error state.
4. Confirm unrelated workspace areas remain usable.
5. Confirm no misleading data is shown.
6. Restore the dependency and verify recovery.

Never disable shared production services for this test.