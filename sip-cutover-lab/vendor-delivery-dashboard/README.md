# Telecom Carrier Delivery Dashboard

**Portfolio case study | Fictional data | Snapshot: 9 Dec 2026**

A detailed vendor-delivery and cutover-readiness simulation for a single fictional office migrating **120 voice numbers** to SIP, with a target cutover of **18 Dec 2026**. It models delivery across three fictional telecom carriers and turns milestone variance, dependencies, actions, risks, and decisions into an executive readiness view.

> **Simulation notice:** Carrier names, dates, people/roles, service records, milestones, risks, and outcomes are invented for demonstration. No real carrier engagement, customer information, telephone numbers, or production evidence is represented.

## Dashboard snapshots

The previews below expose the main decisions and data views without requiring a workbook or Power BI Desktop. They use the same fictional project dataset as the downloadable files. The Power BI image is a **design preview** generated from the normalized CSV model; a `.pbix` report is not included yet.

### Excel executive readiness dashboard

![Executive readiness dashboard preview](snapshots/01-executive-readiness.png)

### Carrier delivery scorecard

![Carrier delivery scorecard preview](snapshots/02-carrier-scorecard.png)

### Power BI risk, actions, and decisions page design

![Power BI risk, actions, and decisions design preview](snapshots/03-power-bi-risk-actions-preview.png)

## Portfolio downloads

- [Download the Excel delivery dashboard](Telecom_Carrier_Delivery_Dashboard.xlsx)
- [Power BI report blueprint and DAX measures](PowerBI-Report-Blueprint.md)
- [Power BI normalized data files](.)

## What the work demonstrates

- Integrated carrier milestone tracking with baseline, forecast, actual, critical-path, dependency, acceptance-evidence, and owner fields
- Exception-based status reporting and transparent on-time performance calculations
- Action aging, due-date checkpoints, and escalation paths
- Risk scoring with mitigation, contingency, trigger, and residual exposure
- Decision records that show options, rationale, impact, and review triggers
- A Power BI-ready star-style data model with measures for readiness and carrier performance

## Scenario and executive recommendation

The fictional program has three carrier work packages:

1. **Atlas Voice Services** — SIP trunking, a controlled 120-number port, inbound routing, and failover.
2. **Northstar Fiber Network** — access circuit, construction, demarc handoff, and voice-quality acceptance.
3. **Meridian Telecom Exchange** — E911 data validation, interop testing, and after-hours support coverage.
4. **Cross-carrier PMO** — joint cutover bridge, change authorization, and go/no-go coordination.

At the 9 Dec snapshot, the recommended decision is **HOLD final cutover approval**. Preserve 18 Dec as a conditional target while carrier recovery remains possible. The Northstar circuit handoff is the critical path; if accepted circuit evidence is not available by **13 Dec at 17:00**, activate the **22 Dec fallback** and notify stakeholders. Do not split the 120-number port or use an unvalidated alternate path to protect the date. Final approval requires evidence for circuit acceptance, voice quality, number inventory/FOC, routing/failover, E911, carrier bridge staffing, and operational rollback/handoff.

## Workbook tabs

- **Executive Dashboard** — KPI cards, carrier status chart, variance chart, and decision callout.
- **Milestone Tracker** — 23 carrier/project milestones with due/forecast/actual dates, dependencies, criticality, acceptance evidence, owners, and next actions.
- **Action Log** — 12 tracked actions with status, priority, role owner, checkpoint, and escalation notes.
- **Decision Log** — four explicit delivery decisions with options, selected option, rationale, impact, trigger, and approver role.
- **Risk Register** — six risks with probability/impact, mitigation, contingency, trigger, and residual exposure.
- **Power BI Data Map** — tables, relationships, and refresh/use guidance.
- **Assumptions & Data Dictionary** — scenario boundaries, KPI definitions, and field explanations.

## Power BI

Import the CSV files in this folder into Power BI Desktop and follow [PowerBI-Report-Blueprint.md](PowerBI-Report-Blueprint.md) for relationships, DAX, report pages, and decision logic. The Excel dashboard is a reviewable workbook; the CSVs are the normalized Power BI source model. The report blueprint makes the Power BI implementation reproducible and reviewable.

## Key assumptions

- One fictional office; one migration wave; 120 voice numbers.
- Snapshot date: 9 Dec 2026; target cutover: 18 Dec 2026; fallback: 22 Dec 2026.
- “On-time completion” uses actual completion date ≤ baseline due date.
- An open milestone is overdue when baseline due date is before the snapshot date.
- Risk score = probability (1–5) × impact (1–5); high risk threshold is 15.
- Forecast dates are planning estimates, not carrier commitments unless supporting evidence is explicitly recorded.
- No user, carrier, site, telephone-number, or production data is real.

## Recommended review path

1. Read the executive recommendation and inspect the critical-path exceptions.
2. Filter the milestone tracker by carrier and inspect evidence and dependency fields.
3. Review the decisions and risks to understand why the target date is conditional.
4. Load the normalized CSV model into Power BI and rebuild the executive, carrier, and risk pages.
