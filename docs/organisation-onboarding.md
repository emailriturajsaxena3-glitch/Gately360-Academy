# Organisation setup and Owner-to-Team onboarding

This playbook describes how a customer organisation should be brought onto Gately360, from its first Owner account through team access, business configuration, operational readiness and ongoing access administration.

It is written for customer Owners, authorised administrators, implementation/onboarding teams, team managers and QA. It is not a substitute for the live product's current UI, a signed permission matrix, or a tenant-specific implementation plan.

## Read this before starting

Gately360 is multi-tenant. A tenant is the organisation boundary. A person may belong to one or more tenants, but access in one tenant must not imply access to another.

### What is confirmed in the application code versus what is a rollout procedure?

The merged Gately360 PR [#144](https://github.com/emailriturajsaxena3-glitch/Gately360/pull/144) documents and tests the following implementation rules:

- First authenticated workspace creation bootstraps the creator as the tenant's first Owner.
- Each tenant has one active Owner. The platform can have many Owners across different customer tenants.
- Ordinary invitations and ordinary membership updates cannot assign or promote a user to Owner.
- Team invitations support subordinate roles such as Admin, Manager, Agent and Auditor; the Owner role is excluded from the ordinary invitation selector.
- Ownership transfer is a separate guarded database operation. The existing Owner is demoted to Admin in the same transaction and the transfer is audited.
- The customer-facing ownership-transfer UI/API is not exposed in the implementation described by PR #144.

The remaining business-setup sequence in this guide (projects, teams, sales stages, inventory, templates, integrations, training and go-live) is an **implementation/onboarding checklist**. Its exact screens, availability and required fields must be confirmed in the target release and tenant. Do not interpret a recommended step as proof that a particular feature is deployed or enabled.

## End-to-end onboarding map

| Stage | Accountable person | Outcome / exit evidence |
|---|---|---|
| 0. Prepare the customer | Gately360 implementation lead + customer sponsor | Approved organisation details, operating model, named Owner, scope and onboarding plan |
| 1. Create the first workspace | Customer's authorised Owner | Authenticated workspace creator is the first tenant Owner |
| 2. Secure and configure the Owner workspace | Owner | Owner identity, organisation context and access are verified |
| 3. Invite Admin(s) | Owner | Named Admin accounts invited and accepted; access checked |
| 4. Establish teams and Managers | Owner / authorised Admin | Team structure and reporting responsibility recorded |
| 5. Invite Agents and other staff | Owner / authorised Admin | Individual accounts, role and team assignments verified |
| 6. Apply least-privilege access | Owner / access administrator | Role, module, action, team and project scope reviewed |
| 7. Configure business operations | Owner + module owners | Approved projects, inventory, pipelines and operational settings ready where available |
| 8. Validate and train | Managers + QA / implementation lead | Role-based scenarios pass; users trained |
| 9. Go live and monitor | Customer Owner + implementation lead | Readiness sign-off, support route and review cadence agreed |
| 10. Maintain access | Owner / authorised Admin | Joiner, mover, leaver and periodic access reviews controlled |

## Stage 0 — Prepare the customer organisation

Before creating the workspace, the implementation lead should collect and validate the following through the customer's approved onboarding channel. Do not put real identity documents, passwords or sensitive customer records in public Academy issues.

| Information | Why it is needed | Owner |
|---|---|---|
| Legal / trading organisation name | Correct tenant identity | Customer sponsor |
| Operating model: Developer, Agency or Hybrid | Determines which business workflows are relevant | Customer sponsor |
| Primary business contact and nominated Owner | Account ownership and escalation | Customer sponsor |
| Initial Admin and Manager nominees | Planned access provisioning | Customer Owner |
| Teams, locations and reporting structure | Organises operational responsibility | Customer Owner |
| Projects / developments in initial scope | Defines rollout boundary | Business/project owner |
| Sales process and lead stages | Aligns CRM and sales configuration | Sales lead |
| Inventory/unit structure and source of truth | Prevents inconsistent availability | Inventory/project owner |
| Document, approval and communication requirements | Defines controls and templates | Relevant process owners |
| Environment, release and target go-live | Establishes what is being validated | Implementation lead |

**Decision gate:** the customer sponsor has nominated an authorised Owner, confirmed the organisation identity and agreed the initial rollout scope.

## Stage 1 — Create the first workspace and Owner

The implementation path documented in PR #144 is:

1. The nominated customer representative opens Gately360 and creates an account using their own individual business email and password, or an identity provider enabled for that environment.
2. They complete the required authentication/email verification.
3. They choose **Create your first workspace** and provide the organisation's legal or trading name and operating mode(s), as presented by the deployed application.
4. The workspace-creation backend bootstraps the authenticated creator as the tenant's first Owner.
5. The Owner signs in using their own account and verifies that the correct organisation/workspace is active.

### Owner safeguards

- The Owner must be an authorised representative of the customer organisation.
- Do not use a shared mailbox or shared password as a team login.
- Do not nominate the Gately360 salesperson or an implementation consultant as the customer's Owner merely for convenience.
- Do not attempt to create an Owner from the ordinary invitation role selector.
- Do not create a second Owner by editing a membership row or bypassing the application.
- If workspace creation or Owner bootstrap fails, stop and use the approved support/escalation route. Do not manually insert an Owner.

### Owner verification checklist

- [ ] Correct customer organisation/workspace is visible.
- [ ] Owner is signed in under their own verified identity.
- [ ] Owner can reach the workspace/team area available to their account.
- [ ] No duplicate or unintended tenant was created.
- [ ] Initial operating mode and onboarding scope are recorded.
- [ ] Environment and release/build are recorded for the onboarding record.

## Stage 2 — Secure the Owner workspace

The Owner should complete these checks before inviting the team:

1. Confirm the organisation name and operating context.
2. Confirm that the Owner account uses a controlled, recoverable business identity.
3. Enable the customer's approved account-security controls where supported.
4. Identify a second operational contact for continuity, without making that person a second Owner.
5. Review available organisation, team and administration settings.
6. Agree who may invite users, assign teams and approve sensitive actions.
7. Record the support route for access recovery and urgent revocation.

Some settings may not be exposed in every release. Mark unavailable settings as **Not Available** rather than inventing a workaround.

## Stage 3 — Invite the first Admin

The PR #144 implementation notes describe the following Team & access invitation flow:

1. Sign in as the tenant Owner.
2. Open **Workspace → Team & access** (confirm the exact label in the deployed release).
3. Find **Invite a team member**.
4. Enter the Admin's individual business email address.
5. Select **Admin** from the available non-Owner roles.
6. Assign a team only if the relevant team already exists and the assignment is appropriate; otherwise complete team setup first or leave it unassigned if the UI permits.
7. Send the invitation.
8. The invitee accepts the invitation and establishes/uses their own account.
9. Verify that the person appears as an active member with the intended role and tenant.

If the configured email delivery path is unavailable and the application presents a backup invitation link, share it only with the intended recipient through an approved secure channel and ensure the recipient identity matches the invitation. Never post invitation links publicly.

### Admin access boundary

An Admin receives the permissions granted by the current tenant Admin role template. Admin is not equivalent to Owner. In particular, an Admin must not be able to create or promote another Owner or perform an ownership transfer through ordinary team management. Verify actual permissions in the target environment.

## Stage 4 — Establish teams and Managers

Create the organisation's operational structure before bulk-inviting Agents where possible.

Example structure (adapt to the customer's real organisation):

| Team | Typical responsibility | Suggested lead |
|---|---|---|
| Sales – Project A | Leads, follow-ups and bookings for Project A | Sales Manager |
| Sales – Project B | Leads, follow-ups and bookings for Project B | Sales Manager |
| CRM / Inside Sales | Enquiry qualification and lead distribution | CRM Manager |
| Customer Relations | Customer updates and handover coordination | Customer Relations Manager |
| Finance / Collections | Receivables, payment follow-ups and reconciliation | Finance Manager |
| Project Operations | Project progress, vendors and site coordination | Project Operations Manager |

These are example organisational teams, not a claim that each team is pre-created in Gately360.

For each team, record:
- Team name and purpose.
- Team lead / Manager.
- Projects or business areas covered.
- Members and backup coverage.
- Records the team should be able to view or act on.
- Escalation owner.

Invite the Manager using their own email and the Manager role where available. Verify membership and team assignment. A Manager should receive only the operational permissions and data scope approved for that responsibility.

## Stage 5 — Invite Agents and other employees

Repeat the individual invitation process for each employee:

1. Confirm the person's employment/contractor status and manager approval.
2. Use their own named email identity.
3. Select the least-privileged appropriate role (for example Agent, Manager or Auditor where available).
4. Assign the correct team.
5. Assign project or business scope only where supported and approved.
6. Send the invitation and have the recipient accept it personally.
7. Verify active membership, tenant, role and team assignment.
8. Ask the user to sign in and confirm only the expected workspace and modules are available.

Never share Owner/Admin credentials with Agents. Do not create generic shared accounts such as sales1@ or agent-team@ unless a formally approved identity policy explicitly permits them and the application supports the required auditability.

## Stage 6 — Assign access correctly

Access should be reviewed across separate dimensions. A role name alone is not enough.

| Access dimension | Question to answer | Example validation |
|---|---|---|
| Tenant | Which customer organisation can the user enter? | User from Tenant B cannot access Tenant A records |
| Role | What responsibility does the person hold? | Agent is not accidentally assigned Admin |
| Module | Which business areas should be visible? | Sales Agent sees approved sales areas only |
| Action | Which actions can they perform? | View versus create/edit/delete/approve/post |
| Team | Which team's work can they see or manage? | Agent cannot browse another restricted team's leads |
| Project | Which projects/developments are in scope? | Project A Agent cannot alter Project B inventory |
| Record ownership | Which records are assigned to the user? | Assignment and reassignment rules behave correctly |
| Sensitive approvals | Which financial/commercial actions require approval? | Agent cannot approve an action reserved for Finance/Manager |
| Audit | Can material access changes be traced? | Role/team change records actor, target and time where supported |

### Suggested role responsibility model

This is a **planning guide**, not the authoritative permission matrix. Actual permissions must be read from the deployed tenant's approved configuration and tested.

| Role | Intended responsibility | Do not assume |
|---|---|---|
| Owner | Accountable customer-organisation owner; initial tenant creator; controls high-level tenant access | That every operational task should be performed by the Owner |
| Admin | Day-to-day tenant administration within granted permissions | That Admin can create another Owner or transfer ownership |
| Manager | Supervises an assigned team or operational function | That a Manager can administer all teams or sensitive finance |
| Agent | Performs assigned frontline work such as lead follow-up or sales tasks | That an Agent can access all projects, teams or customer records |
| Auditor | Read-only review where configured | That every screen or export is automatically read-only |
| Custom role | Narrow responsibility defined by the customer | That a custom role is safe until each action is tested |

### Least-privilege assignment rules

- Give each person one named account.
- Start with the minimum role needed to perform the job.
- Add team/project scope only after confirming the business need.
- Separate data visibility from approval authority.
- Keep sensitive finance, deletion, bulk export and administration permissions restricted.
- Do not grant access because someone is senior; grant it because the responsibility requires it.
- Recheck effective permissions after every role/team change.
- Test backend/API denial as well as menu visibility; hiding a button is not sufficient authorisation.

## Stage 7 — Configure the business before inviting the whole organisation

The Owner should appoint a business owner for each setup area. Complete only the modules in the customer's contracted and enabled scope.

| Setup area | What the customer should define | Validation evidence |
|---|---|---|
| Organisation profile | Business identity, operating mode and contacts | Correct workspace context |
| Teams and users | Teams, Managers, Agents and reporting | Membership/role/team list reviewed |
| Projects | Project identity, location, phases and responsible team | Approved project list |
| Inventory | Unit/block/tower identifiers, status and availability source | Sample units reconcile with source of truth |
| CRM | Lead sources, stages, assignment and follow-up rules | Synthetic lead moves through approved stages |
| Sales / bookings | Pricing/offer rules, booking stages and cancellation controls | Synthetic booking scenario and inventory check |
| Documents | Required document types, templates and access boundaries | Synthetic document workflow |
| Communications | Approved sender configuration, templates and notification rules | Test message delivered to controlled recipient |
| Procurement / stores / construction | Vendors, items, material controls and project processes | Sample authorised transaction where enabled |
| Accounting | Chart/configuration, approvals, invoice and collection process | Finance owner validates sample workflow |
| Analytics | KPI definitions, filters and access to reports | Sample totals reconcile with source records |

Do not upload real customer KYC or financial data during training. Use synthetic data in designated test environments. Production configuration and migration require the customer's normal approval and change-control process.

## Stage 8 — Role-based acceptance and training

Run at least one acceptance scenario per role before go-live.

| Test account | Minimum checks |
|---|---|
| Owner | Workspace identity, team access, invite flow, organisation-level controls and audit visibility |
| Admin | Permitted user/team administration; confirm Owner creation/promotion is denied |
| Manager | Assigned team visibility, permitted assignment/review actions and cross-team restrictions |
| Agent | Assigned lead/customer/project workflow; restricted records and approvals denied |
| Auditor | Read-only access; create/edit/delete/post actions denied unless explicitly granted |

For every test, record environment, release/build, tenant, test user role, preconditions, expected result, actual result and sanitised evidence. Use **Pass**, **Fail**, **Blocked**, **Not Run** or **Not Applicable**.

## Stage 9 — Go-live readiness gate

Do not declare the organisation ready merely because invitations were sent.

- [ ] Customer Owner is confirmed and can sign in.
- [ ] Organisation/workspace identity and operating mode are correct.
- [ ] Admin(s) accepted invitations and passed access checks.
- [ ] Teams and Managers are assigned.
- [ ] Agents and other staff have individual accounts.
- [ ] Role, module, action, team and project access has been reviewed.
- [ ] Restricted actions are denied on the server/API, not just hidden in the UI.
- [ ] Initial project/inventory/CRM/sales setup is validated for the enabled scope.
- [ ] Notifications and invitation delivery have been tested where configured.
- [ ] Audit events and escalation route have been checked where supported.
- [ ] Users completed role-specific training.
- [ ] Known gaps, workarounds and unavailable features are documented and accepted.
- [ ] Customer Owner and implementation lead approve the go-live record.

## Stage 10 — Ongoing joiner, mover and leaver process

### Joiner
1. Receive manager-approved access request.
2. Confirm tenant, named identity, role, team and project scope.
3. Invite the user through the approved flow.
4. Verify acceptance and effective permissions.
5. Complete role-specific training.

### Mover / role change
1. Obtain manager and access-owner approval.
2. Review the old role's access and new role's requirements.
3. Remove obsolete team/project permissions as well as adding new ones.
4. Verify the resulting permissions and audit trail.
5. Notify the user and relevant manager.

### Leaver
1. Receive confirmed exit instruction from the authorised customer contact.
2. Revoke or deactivate access through the supported administrative process promptly.
3. Remove team/project assignments and active sessions where supported.
4. Reassign open leads, tasks, approvals and owned records according to customer policy.
5. Recover company-managed assets and revoke external integrations/tokens through their respective systems.
6. Verify the former user cannot sign in or access tenant records.
7. Retain audit and business records according to the customer's retention policy.

### Periodic access review
At an agreed cadence (for example monthly or quarterly), the Owner/access administrator should review active users, roles, teams, project scope, dormant accounts, privileged permissions and leavers. Record reviewer, date, exceptions and remediation owner.

## Ownership transfer and account recovery

Ownership transfer is not a normal role edit in Team & access. PR #144 describes a guarded database operation that transfers ownership to an already active authenticated member, demotes the previous Owner to Admin in the same transaction and records an audit event. The customer-facing transfer UI/API was explicitly documented as **not yet exposed** in that implementation.

Until a supported customer-facing workflow is available and verified:
- Do not tell customers to promote an Admin to Owner.
- Do not use SQL/manual membership edits as a workaround.
- Route ownership changes or lost-Owner recovery through the approved identity-verified support and release process.
- Verify the resulting one-Owner invariant and audit event after the authorised operation.

## Troubleshooting and escalation

| Symptom | Safe response |
|---|---|
| Workspace creation does not complete | Stop; capture sanitised error, environment and timestamp; escalate. Do not create duplicate workspaces repeatedly. |
| Owner cannot see Team & access | Verify active tenant, release, role and permissions; escalate if Owner access is missing. |
| Invitation email not received | Verify recipient address and configured delivery; check whether a supported backup link is offered; do not forward links broadly. |
| Invitee cannot accept invitation | Check recipient identity, expiry/status and environment; request a fresh invitation through the supported process if appropriate. |
| Wrong role or team assigned | Stop the user's work in the affected scope; have an authorised administrator correct it and verify the audit trail. |
| Agent sees another team's/project's data | Treat as a potential access-control defect; preserve sanitised evidence and escalate immediately. |
| Admin attempts to create/promote Owner | Expected to be rejected by the ordinary flow; do not bypass it. Ownership changes use the separate approved process. |
| Owner is locked out or unavailable | Use identity-verified recovery/support; never manually insert a replacement Owner. |

## Organisation onboarding record template

Keep the completed record in the customer's approved private project/tracker, not in this public Academy.

- Customer organisation:
- Tenant/workspace reference (non-secret internal reference only):
- Operating model:
- Environment and release/build:
- Customer Owner (business contact):
- Implementation lead:
- Admins invited / accepted:
- Managers and teams:
- Agents / other roles:
- Projects in initial scope:
- Modules enabled and validated:
- Permission matrix version / approval reference:
- Role-based acceptance results:
- Known gaps / exceptions:
- Go-live decision and approvers:
- Next access-review date:
- Support / escalation route:

Never record passwords, tokens, invitation links, personal identity documents or real customer KYC data in this template.

## Related Academy guides

- [Getting started](getting-started.md)
- [New joiner onboarding](onboarding.md)
- [Teams, roles and RBAC](rbac.md)
- [Administration and settings](administration.md)
- [Manual testing handbook](manual-testing/index.md)
