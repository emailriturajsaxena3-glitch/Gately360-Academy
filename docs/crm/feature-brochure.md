# Gately360 CRM — Real Estate Customer & Sales Management

> **One connected workspace for enquiries, sales relationships and property-led customer journeys.**

Gately360 CRM helps real-estate developers, sales agencies, channel-led businesses and hybrid organisations bring customer enquiries, sales teams, follow-ups, campaigns and property context into a governed workspace.

**From first enquiry to customer relationship — with clearer ownership, better follow-through and measurable sales activity.**

[Explore the sales-team revision guide](sales-enablement.md) · [Review CRM testing guidance](leads.md)

---

## The business challenge

Real-estate sales teams often work across disconnected lead sheets, personal inboxes, campaign reports, call notes and property registers. This makes it harder to answer basic operating questions:

- Who owns this enquiry, and what happens next?
- Has the customer already been contacted?
- Which campaign or source generated the lead?
- What project, configuration or unit is the customer interested in?
- Was a site visit scheduled, completed and followed up?
- Which leads are ageing or waiting for action?
- Can managers understand pipeline movement and team activity?

Gately360 CRM is designed to connect these activities while respecting tenant boundaries, role permissions and operational audit requirements.

## What the CRM brings together

### 1. Lead acquisition and management

- Central lead workspace and lead records.
- Lead source and campaign attribution.
- Assignment, reassignment and ownership visibility.
- Configurable pipeline stages and lead status tracking.
- Search, filters, saved views and paginated registers.
- Bulk assignment and permitted stage updates.
- Lead details, activity timeline and related-record context.
- Lead-to-contact relationship and conversion visibility.

### 2. Contacts and customer relationships

- Central contact directory and customer profiles.
- Lead/contact relationships and ownership.
- Customer activity and interaction history.
- Search, filtering and record-level access controls.
- Consent and communication history where enabled.

### 3. Sales pipeline and follow-through

- Pipeline and stage visibility.
- Team and agent-oriented lead views.
- Tasks, reminders and follow-up activities.
- Lead ageing and pending-action visibility.
- Site-visit and sales-journey context where configured.
- Sales activity and conversion reporting.

### 4. Project and property context

- Customer requirements and property preferences.
- Project, unit or listing context through connected inventory/sales workspaces.
- Property-match information where available.
- Handoff into the applicable sales, visit or booking workflow.

Inventory availability, pricing, offers and booking confirmation remain governed by their respective modules and approval rules. A CRM enquiry is not a confirmed reservation or sale.

### 5. Campaigns and lead sources

- Campaign and source organisation.
- Lead attribution and campaign-linked enquiries.
- Campaign performance views and funnel context.
- Lead-source performance analysis.

### 6. Connectors and lead intake

The codebase includes connector lifecycle foundations for:
- Custom Webhook
- Google Lead Forms
- Meta Lead Ads

Connector activation is configuration-dependent. It requires tenant-approved credentials, field mapping, source/campaign/assignee configuration and a trusted ingress gateway. Do not promise a live provider connection until it has been activated and tested in the customer's environment.

### 7. Communications and consent

The platform includes foundations for tenant/channel communication workflows, consent and opt-out controls, delivery callbacks and communication history. Email, WhatsApp, SMS and voice availability depends on provider configuration, customer consent, applicable Indian regulatory requirements and environment acceptance.

### 8. Workflow automation

- Tenant-scoped event-driven workflow foundations.
- Trigger and condition-based processing.
- Follow-up task, notification and template-action foundations.
- Execution history and failure/retry visibility.

Advanced capabilities such as a full visual branching canvas, reusable/versioned templates, dry-run preview and maker-checker automation approval are not to be represented as generally available without separate product approval.

### 9. Reporting and sales intelligence

- Lead and pipeline summaries.
- Source and campaign performance.
- Team/agent activity and follow-up visibility.
- Sales funnel context across leads, visits and bookings where the connected data is available.
- Explainable lead-scoring foundation.

Lead scoring is rules-based (explainable_rules_v1), not a trained machine-learning prediction. AI-enhanced scoring and automatic AI-generated customer outreach are not enabled. Weighted forecasting must not be promised until a tenant-approved historical calibration model is available.

### 10. Governance and access control

- Tenant-scoped workspace and data access.
- Owner, Admin, Manager, Agent and Auditor role templates.
- Permission-gated CRM operations.
- Team and record ownership controls.
- Audit and activity history for supported operations.

Actual access depends on the customer's configured roles, permissions and tenant setup.

## Business outcomes

| Business priority | How Gately360 CRM helps |
|---|---|
| Reduce lead leakage | Clear ownership, status and follow-up visibility |
| Improve response discipline | Tasks, reminders and ageing indicators |
| Understand marketing quality | Source and campaign attribution |
| Coordinate sales activity | Shared pipeline and customer history |
| Improve customer continuity | Related leads, contacts and activity context |
| Strengthen management oversight | Team visibility, reports and permission controls |
| Connect sales to operations | Project, inventory, visit and booking handoffs |

## A typical customer journey

1. **Capture** — an enquiry enters through an enabled source or is created by an authorised team member.
2. **Qualify** — the sales team records customer requirements and checks for existing records.
3. **Assign** — ownership is allocated to the appropriate team member.
4. **Engage** — calls, meetings, notes and follow-up tasks are recorded through enabled workflows.
5. **Match** — the team reviews relevant project or property context.
6. **Visit** — a site visit or appointment is coordinated where the relevant workflow is enabled.
7. **Progress** — the opportunity moves through permitted sales stages.
8. **Handoff** — booking and post-sales processes continue in their designated modules.
9. **Review** — managers inspect pipeline, source, campaign and activity performance.

## Designed for real-estate operating models

- **Developers:** organise project enquiries, sales ownership and customer follow-through.
- **Sales agencies:** manage lead allocation, agent activity and campaign/source performance.
- **Channel-led organisations:** maintain governed relationships and sales handoffs.
- **Hybrid businesses:** operate agency and developer workflows within the applicable tenant and permission boundaries.

## What to confirm before a product demonstration

A demonstration must use an approved tenant and role. Confirm:
- Which CRM workspaces are enabled in the target environment.
- Which lead sources and connectors are configured and active.
- Which communication providers are connected and approved for test use.
- Which automation rules and background workers are active.
- Whether project/unit matching and site-visit workflows are available.
- Which reports have populated source data.
- Which actions the demonstration user is permitted to perform.

## Product availability statement

This page describes the Gately360 CRM product scope and repository-backed foundations. It is not a promise that every capability is activated in every tenant or release. Connector activation, external communications, automation execution, property/inventory handoffs and reporting depend on configuration, permissions, provider readiness and acceptance testing. Sales commitments must follow the approved capability and release matrix.

---

**Gately360 — Real Estate Operations, connected.**
