# Manual test case library

Use these as starter scenarios. Confirm exact UI labels and expected business rules against the assigned environment before execution.

## Authentication

| ID | Scenario | Expected result |
|---|---|---|
| AUTH-001 | Valid login | User reaches authorised workspace |
| AUTH-002 | Invalid login | Clear error; no access |
| AUTH-003 | Protected route while logged out | Authentication required |
| AUTH-004 | Logout then browser back | Protected content remains inaccessible |
| AUTH-005 | Open module without permission | Access denied |
| AUTH-006 | Access another tenant's record | Access denied |

## CRM

| ID | Scenario | Expected result |
|---|---|---|
| CRM-CON-001 | Create valid contact | Contact saved |
| CRM-CON-002 | Missing required contact field | Validation appears |
| CRM-LEAD-001 | Create valid lead | Lead saved |
| CRM-LEAD-003 | Assign lead | Correct owner shown |
| CRM-LEAD-005 | Permitted status change | Status and history update |
| CRM-ACT-001 | Add follow-up | Activity linked to correct record |

## Inventory and booking

| ID | Scenario | Expected result |
|---|---|---|
| INV-001 | Open project inventory | Correct units appear |
| INV-004 | Duplicate unit | Duplicate prevented/handled |
| INV-005 | Change unit availability | Only valid transition succeeds |
| BOOK-001 | Book available test unit | Booking and inventory update consistently |
| BOOK-002 | Book unavailable unit | Conflicting booking prevented |
| BOOK-003 | Two users book same unit | No prohibited double booking |
| BOOK-004 | Cancel test booking | Booking and inventory states remain consistent |

## Documents and communications

| ID | Scenario | Expected result |
|---|---|---|
| DOC-001 | Upload supported synthetic file | File stored and linked correctly |
| DOC-002 | Upload unsupported file | Clear validation |
| DOC-003 | Access another user's restricted document | Access denied |
| COMM-001 | View communication history | Correct customer association |
| COMM-002 | Trigger test automation | Only intended test recipients selected |

## Finance and operations

| ID | Scenario | Expected result |
|---|---|---|
| PROC-001 | Create purchase request | Request saved |
| STORE-001 | Material inward | Stock increases correctly |
| STORE-002 | Material issue | Stock decreases correctly |
| STORE-003 | Transfer between stores | Both balances update consistently |
| ACC-001 | Create balanced test voucher | Entry saved and balanced |
| ACC-002 | Unbalanced voucher | Rejected or validation shown |
| ACC-003 | Trial balance | Totals agree with ledger data |
| ACC-004 | Bank reconciliation | Matches and outstanding items are consistent |

## RBAC and reporting

| ID | Scenario | Expected result |
|---|---|---|
| RBAC-001 | Role performs permitted action | Action succeeds |
| RBAC-002 | Role attempts restricted action | Action denied |
| RBAC-003 | Tenant B accesses Tenant A data | Access denied |
| AUD-001 | Perform audited action | Correct audit event appears |
| REP-001 | Generate filtered report | Results match source records |
| REP-002 | Export filtered report | Export matches screen |

## Execution record

Copy this structure into your team's approved test tracker:

```text
Test ID:
Module:
Environment / build:
Tenant:
User role:
Preconditions:
Synthetic test data:
Steps:
Expected result:
Actual result:
Status:
Evidence:
Defect ID:
Tester:
Execution date:
```
