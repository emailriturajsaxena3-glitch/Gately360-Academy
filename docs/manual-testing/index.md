# Manual testing handbook

This handbook introduces a consistent, evidence-based approach to testing Gately360.

## Test lifecycle

1. Understand the requirement and acceptance criteria.
2. Confirm environment, build, tenant and test role.
3. Prepare synthetic data and preconditions.
4. Execute positive, negative, boundary and permission tests.
5. Verify persistence and related-record consistency.
6. Capture sanitised evidence.
7. Log defects with reproducible steps.
8. Retest fixes and perform regression checks.

## Test status definitions

- **Pass:** actual behaviour matches the expected result.
- **Fail:** actual behaviour differs.
- **Blocked:** cannot proceed because of environment, dependency or access.
- **Not Run:** not executed yet.
- **Not Applicable:** not relevant to this environment, with reason recorded.

Never mark an untested feature as passed.

## Test design basics

For each form, test valid data, missing required data, invalid formats, boundary values, duplicate submissions, search/filters, permissions, persistence after refresh, related-record consistency and loading/empty/error states.

For each workflow, test both successful and unsuccessful paths.

See the [Test case library](test-cases.md), [E2E scenarios](e2e-scenarios.md), [Bug reporting](bug-reporting.md) and [Fresher checklist](fresher-checklist.md).