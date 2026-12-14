# CRM Sales Enablement — Team Revision & Readiness

This is the internal learning guide for sales representatives, presales consultants, implementation teams and sales managers. Complete the revision and manager review before making customer-facing CRM commitments.

- [Customer-facing CRM brochure](feature-brochure.md)
- [CRM leads guide](leads.md)
- [Contacts guide](contacts.md)
- [Pipeline guide](pipeline.md)
- [Activities and follow-ups](activities.md)
- [Sales workflow guide](../sales.md)
- [Communications and automation](../communications.md)
- [Analytics and reports](../analytics.md)

---

## 1. What are we selling?

**Gately360 CRM is a real-estate-focused customer and sales management workspace.** It connects enquiry capture, lead ownership, customer records, sales pipeline, follow-up activity, campaign attribution, property context and management visibility.

Do not position it as only a lead register. The value proposition is the connected customer journey and its relationship with the wider Gately360 real-estate operations platform.

### 30-second pitch

"Gately360 CRM helps real-estate businesses manage enquiries and customer relationships in one governed workspace. Sales teams can track leads, ownership, pipeline stages, customer interactions and follow-ups, while managers gain visibility into sources, campaigns and sales activity. Where configured, CRM connects with property inventory, site visits, communications and booking workflows — helping teams coordinate the journey from enquiry to customer."

### 2-minute pitch

"Real-estate teams often lose context between marketing enquiries, agent follow-ups, site visits and property discussions. Gately360 brings these activities together. A lead can be captured or entered, assigned to an owner, qualified, linked to a contact, progressed through the sales pipeline and supported by tasks and activity history. Campaign and source information helps management understand where enquiries originate. The wider platform can connect customer activity to project and unit context, visits and booking operations. Tenant-aware permissions and audit foundations help organisations govern who can see and act on customer records. The exact channels and workflows available are confirmed against the customer's environment and configuration."

## 2. Feature catalogue — what each area does

| CRM area | Explain it to a customer | Business value |
|---|---|---|
| Lead management | Capture, organise, assign and progress enquiries. | Clear ownership and fewer missed follow-ups. |
| Contact management | Maintain customer profiles and related records. | Better continuity and less fragmented customer context. |
| Pipeline | Track lead progression through sales stages. | Managers can see movement and bottlenecks. |
| Tasks and activities | Record calls, meetings, reminders and next actions. | More disciplined follow-through. |
| Campaigns and sources | Attribute enquiries to campaigns and channels. | Better marketing visibility. |
| Connectors | Receive leads from supported external sources when activated. | Less manual lead entry. |
| Property context | Relate customer needs to project/unit information where integrated. | More relevant sales conversations. |
| Site visits | Coordinate visit activity where enabled. | Better handoff between enquiry and on-site engagement. |
| Communications | Track communication activity and consent where configured. | More controlled customer engagement. |
| Automation | Execute configured event/condition-based actions. | Reduce repetitive operational work. |
| Reporting | Review pipeline, source, campaign and team activity. | Better sales management. |
| Access and audit | Govern tenant, role and permitted operations. | Stronger operational control. |

## 3. Capability and claim-control matrix

Use this matrix before every demo and proposal. "Repository foundation" means code exists; it does not mean the customer's tenant is configured, activated or accepted.

| Capability | Current evidence / boundary | Sales wording |
|---|---|---|
| Leads, contacts, pipeline and activities | Established CRM workspace and workflow foundations; verify exact release and role. | May be demonstrated after environment verification. |
| Saved lead views, filters, pagination and bulk actions | UI and workflow foundations exist; verify permissions and current build. | Describe only after a live demo in the approved environment. |
| Campaign and source attribution | CRM campaign/source foundations exist; metrics depend on connected data. | Explain attribution; do not guarantee historical completeness. |
| Property matching and site visits | Connected workflow context exists in the product scope; tenant/module availability must be checked. | Configuration-dependent. |
| Custom Webhook, Google Lead Forms and Meta Lead Ads | Connector lifecycle foundations exist. Activation requires secrets, mapping, source/assignee configuration and trusted ingress gateway. | Never call a connector live until activation and an end-to-end test pass. |
| Email, WhatsApp, SMS and voice | Communication foundations exist; provider configuration, consent and applicable regulatory requirements apply. | Provider- and tenant-dependent; no delivery guarantee without acceptance evidence. |
| Workflow automation | Event-driven and condition-group foundations exist. Advanced visual builder, versioned templates, dry-run and maker-checker features remain separate scope. | Describe configured rules only; do not promise advanced roadmap features. |
| Lead scoring / intelligence | Explainable rules-based scoring foundation; ai_enhanced=false. | Call it rules-based scoring, not AI/ML prediction. |
| Sales outlook / forecasting | Committed booking and confirmed-sales outlook foundation; calibrated weighted forecast is not enabled. | Do not promise predictive conversion probabilities. |
| CPQ / advanced quotation | Advanced quote lifecycle and tax/charge/approval slices remain roadmap/acceptance work. | Do not sell as generally available. |
| Tenant access and audit | Tenant-aware permission and audit foundations exist. | Demonstrate using approved role accounts; never claim security based on UI hiding alone. |

**Mandatory rule:** If a capability is not visible and successfully exercised in the approved demo tenant, describe it as configuration-dependent, under validation or not currently available. Do not improvise a delivery date.

## 4. Customer discovery questions

### Business model
1. Are you a developer, broker/agency, channel partner or hybrid organisation?
2. How many projects, sales teams, agents and active enquiries do you manage?
3. Do multiple legal entities, brands or business units need separate workspaces?

### Lead acquisition
4. Which sources generate enquiries today — website, Meta, Google, property portals, referrals, walk-ins or channel partners?
5. How are leads currently assigned, and how do you prevent duplicate ownership?
6. What response-time or follow-up SLA do managers expect?

### Sales workflow
7. What are your lead stages and qualification criteria?
8. Do you schedule site visits and record outcomes?
9. How do agents identify suitable projects, configurations and units?
10. Which actions require manager or owner approval?

### Customer engagement
11. Which communication channels do you use, and which providers are contracted?
12. How do you record customer consent and opt-outs?
13. Do you need message templates, reminders or automated follow-ups?

### Reporting and governance
14. Which source, campaign, agent and conversion reports are essential?
15. What tenant, team and role restrictions are required?
16. Which system currently owns inventory, booking and accounting records?

## 5. Suggested demonstration flow

Use a synthetic customer and a non-production environment. Confirm all records and integrations are safe to use.

| Step | Demonstrate | Explain |
|---|---|---|
| 1. Workspace | Open CRM and identify the user's role and tenant. | Access is governed by tenant and permissions. |
| 2. Lead register | Search, filter and open a synthetic lead. | Central enquiry visibility. |
| 3. Lead profile | Review summary, ownership and timeline. | Shared customer context. |
| 4. Contact | Open the linked contact and related activity. | Relationship continuity. |
| 5. Pipeline | Show a permitted stage transition. | Sales progression and ownership. |
| 6. Follow-up | Create a task/activity and verify it on the record. | Next-action discipline. |
| 7. Campaign/source | Show attribution and available performance metrics. | Marketing visibility; metrics rely on source data. |
| 8. Property context | Show project/unit context only if enabled. | Connection to real-estate operations. |
| 9. Connector/automation | Show configuration status, not secret values. | Explain activation and acceptance dependencies. |
| 10. Reporting/governance | Show an available report and role restrictions. | Management visibility and controlled access. |

Do not use a live customer record, real outbound message, production connector or production booking in a sales demo.

## 6. Objection handling

**"We already use spreadsheets."**  
Spreadsheets can store rows, but a governed CRM workflow adds ownership, stage progression, linked activity history, permission controls and reporting in a shared operating context.

**"Can every lead source integrate automatically?"**  
Gately360 has connector foundations for selected providers and custom webhooks. Each source must be configured, activated and tested. Confirm the specific source and environment before committing.

**"Does it automatically send WhatsApp messages?"**  
Communication workflows depend on provider configuration, consent, templates and regulatory requirements. We should validate the customer's provider and approved use case before promising delivery.

**"Does AI predict which leads will convert?"**  
The current lead-intelligence foundation uses explainable rules. It is not a trained ML conversion model, and AI-enhanced scoring is not enabled.

**"Can we automate any sales process?"**  
The platform has event-driven and condition-based automation foundations. The exact trigger/action set and advanced workflow-builder capabilities must be checked against the current release.

**"Does CRM confirm inventory and bookings?"**  
CRM can connect to project, unit and booking workflows. Inventory availability and booking confirmation are controlled by the relevant operational modules and approvals.

## 7. Commercial qualification and handoff

Before preparing a proposal, record:
- Customer organisation and operating model.
- Number of tenants/business units and expected users.
- Lead volume and source mix.
- Required CRM stages and assignment model.
- Required campaigns, connectors and providers.
- Communication and consent requirements.
- Property, site-visit and booking integration needs.
- Reports and management KPIs.
- Required roles and approval controls.
- Environment, rollout scope and acceptance owner.
- Any capability marked configuration-dependent, under validation or unavailable.

Presales must hand off a written scope to implementation. Do not convert an assumption made during a demo into a contractual commitment.

## 8. Sales-team revision quiz

Answer these before manager sign-off.

1. What is the difference between a lead and a contact?
2. Why must the sales representative check for an existing lead/contact before creating a record?
3. What information should be captured when assigning a lead?
4. Why is a CRM stage change not proof of a confirmed booking?
5. What must be true before a connector can be described as live?
6. What is the current lead-scoring approach — rules-based or trained ML?
7. Can the sales team promise weighted conversion forecasts?
8. What checks are required before demonstrating WhatsApp/SMS/voice?
9. Why should a demo use synthetic data and a non-production environment?
10. What should happen when a customer asks for a feature marked configuration-dependent or under validation?

### Answer key

1. A lead is a potential sales opportunity; a contact is the person/organisation record. The relationship depends on the workflow.
2. To reduce duplicates and preserve customer history and ownership.
3. Owner/team, source/campaign, status, customer requirements and next action, as required by the configured process.
4. Booking confirmation belongs to the booking workflow and its validations/approvals.
5. Credentials/secrets, mappings, source and assignee, gateway configuration, activation and end-to-end test must be complete.
6. Explainable rules-based scoring; not a trained ML model.
7. No. Weighted forecasting requires a tenant-approved calibrated model.
8. Provider configuration, approved templates/routes, customer consent, delivery callbacks and applicable regulatory checks.
9. To protect customer data and prevent unintended production actions or messages.
10. Record the requirement, confirm it with product/implementation, and avoid a delivery promise until approved.

## 9. Manager review and sales-readiness sign-off

A representative is ready to sell the CRM only after the manager confirms:

- [ ] Can explain the 30-second and 2-minute pitches accurately.
- [ ] Can describe the lead, contact, pipeline and activity workflows.
- [ ] Can explain source/campaign attribution without overstating data quality.
- [ ] Understands connector activation prerequisites.
- [ ] Understands communications consent and provider dependencies.
- [ ] Distinguishes rules-based scoring from AI/ML.
- [ ] Does not promise weighted forecasts or advanced CPQ/automation roadmap items.
- [ ] Can complete the approved demo flow using synthetic data.
- [ ] Can identify configuration-dependent and unavailable capabilities.
- [ ] Can capture discovery requirements and produce a scoped implementation handoff.

**Readiness record**

| Field | Record |
|---|---|
| Representative | |
| Manager / reviewer | |
| Training date | |
| Demo environment and build | |
| Demo tenant and role | |
| Quiz result | |
| Gaps / follow-up training | |
| Decision | Ready for supervised customer demos / Further revision required |
| Review date | |

A completed training page does not itself authorise a commercial commitment. Sales leadership and product/implementation owners retain approval of scope, pricing, timelines and customer-specific commitments.

---

## 10. Feedback and revision control

When a feature or screen differs from this guide, record:
- Academy page and section.
- Product environment and build identifier.
- Tenant role (never include credentials).
- Expected behaviour and observed behaviour.
- Sanitised screenshot or synthetic example.
- Whether the issue is a documentation correction, configuration gap or product defect.

Submit corrections through the Academy repository review process. Do not publish customer data, internal secrets or private deployment details.
