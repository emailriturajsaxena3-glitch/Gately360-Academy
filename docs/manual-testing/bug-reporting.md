# Bug reporting

A useful defect report allows another tester or developer to reproduce the problem.

## Required format

**Title:** Short description of the issue.

**Module:** Where it occurred.

**Environment:** Test/staging, release/build identifier.

**Tenant:** Synthetic test tenant identifier only.

**User role:** Account role used.

**Preconditions:** Required starting state.

**Steps to reproduce:**
1. First action.
2. Second action.
3. Third action.

**Expected result:** What should happen.

**Actual result:** What happened.

**Frequency:** Always / Sometimes / Once.

**Evidence:** Sanitised screenshot, recording or error message.

**Business impact:** What operation is affected.

## Suggested severity

| Severity | Meaning |
|---|---|
| Critical | Security breach, cross-tenant exposure, data corruption or serious financial integrity issue |
| High | Major business workflow blocked or incorrect |
| Medium | Important functionality impaired; controlled workaround exists |
| Low | Minor usability or non-critical issue |

Severity is based on business impact, not annoyance.

## Evidence hygiene

Do not attach passwords, tokens, customer personal information, identity documents, payment details or private infrastructure data. Mask sensitive content before sharing.