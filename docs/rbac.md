# Teams, roles and RBAC

For the complete customer setup sequence—from first Owner creation to Admin, Manager and Agent invitations, team/project assignment, access verification and leaver handling—use the [Organisation Owner-to-Team onboarding playbook](organisation-onboarding.md). This page focuses on permission concepts and testing.

## What is RBAC?

Role-Based Access Control determines which users can access modules and perform actions. Test actual permissions; do not infer access from a role's name.

Review these boundaries separately:

1. Tenant access.
2. Module access.
3. Action permissions (view/create/edit/delete/approve/post).
4. Team-level visibility.
5. Record ownership.
6. Sensitive financial actions.
7. Administrative privileges.
8. Audit history.

## Role test procedure

1. Log in using an approved test account.
2. Record visible modules.
3. Test view access.
4. Test create/edit actions.
5. Test delete/archive where available.
6. Test approval/posting actions.
7. Attempt a restricted action.
8. Compare results with the approved permission matrix.
9. Record evidence.

Historical implementation notes mentioned Owner, Admin, Manager, Agent and Auditor templates. Treat those as historical context only; obtain the current approved role/permission matrix before testing.

## Tenant isolation

Use two authorised test tenants if available. Create a synthetic record in Tenant A, then verify that a user belonging only to Tenant B cannot discover or access it through lists, direct links or related workflows.

A hidden menu is not proof of backend authorisation. Verify that restricted API actions are denied as well.