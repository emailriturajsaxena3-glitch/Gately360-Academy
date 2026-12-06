# Gately360 onboarding standard

This page defines the repeatable onboarding path for new joiners and the mentor/QA sign-off expected before independent testing. It starts after organisation-level provisioning; Owners and implementation teams should first follow the [Organisation Owner-to-Team onboarding playbook](organisation-onboarding.md).

## Audience and ownership

- **New joiner:** completes the learning path, asks questions and records evidence honestly.
- **Mentor or team lead:** provisions approved access, explains the assigned role and environment, reviews practice work and signs off readiness.
- **QA lead or product owner:** confirms the release-specific scope, acceptance criteria and test data rules.

## Before the first login

The mentor must confirm:
- [ ] The person's access is approved and tied to the correct tenant and role.
- [ ] The assigned environment and release/build identifier are documented.
- [ ] The person knows which modules are in scope.
- [ ] Synthetic test data and safe test records are available.
- [ ] The person knows how to report a defect and where to ask for help.

Never share another person's account or credentials. Use the organisation's approved access process.

## Suggested first-week learning path

| Stage | Learning and practice | Evidence of completion |
|---|---|---|
| Day 1 | Read [Getting started](getting-started.md), this page and the [Glossary](glossary.md). Sign in and identify tenant, role and environment. | Environment/build/role recorded; basic navigation demonstrated. |
| Day 2 | Learn CRM contacts, leads, activities and pipeline. | Complete an assigned synthetic lead exercise and verify its activity history. |
| Day 3 | Learn projects, inventory, sales, booking and cancellation. | Demonstrate an approved end-to-end practice scenario and check inventory consistency. |
| Day 4 | Learn documents, communications and the assigned operational modules. | Complete an authorised synthetic workflow; record unavailable items as blocked or not available. |
| Day 5 | Read the [Manual testing handbook](manual-testing/index.md), test case library and [Bug reporting](manual-testing/bug-reporting.md). | Execute a small assigned test set, submit evidence and explain one defect report. |

The sequence is a suggested training plan, not a statement that every module is enabled in every environment. The mentor should adapt the scope to the person's role and current release.

## Required testing habits

1. Confirm environment, build, tenant, role and preconditions before every test session.
2. Use synthetic data only; do not copy real customer or KYC data into evidence.
3. Test positive, negative, boundary and permission scenarios.
4. Verify saved data after refresh and check related records, not just success messages.
5. Distinguish **Pass**, **Fail**, **Blocked**, **Not Run** and **Not Applicable**.
6. Record exact reproduction steps, expected result, actual result and sanitised evidence.
7. Never change production data or run destructive tests without explicit written approval.

## Readiness sign-off

A new joiner is ready for supervised test execution when the mentor confirms all of the following:

- [ ] Can identify the correct environment, release, tenant and assigned role.
- [ ] Understands the difference between UI visibility and backend permission enforcement.
- [ ] Can create and use synthetic records safely.
- [ ] Can execute a test case and compare expected versus actual behaviour.
- [ ] Can verify persistence and related-record consistency.
- [ ] Can report a reproducible defect with safe evidence.
- [ ] Knows when to stop and escalate a blocked or risky test.

Independent testing requires the team's normal approval; completing this checklist alone does not grant system access or authorise production testing.

## Learning record template

Record this in the team's approved tracker, not in a public issue:

- Learner:
- Mentor:
- Team / role:
- Environment and build:
- Modules assigned:
- Training dates:
- Practice scenarios completed:
- Open questions / gaps:
- Mentor decision: Ready for supervised testing / Further training required
- Review date:

Do not put personal data, credentials or internal secrets in this public Academy.
