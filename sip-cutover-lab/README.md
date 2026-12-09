# SIP Cutover UAT & Defect Tracker

Portfolio demonstration for a **fictional SIP migration wave**. The workbook models UAT scenarios, results, defects, retests, and sign-off readiness.

> **Simulation notice:** All scenarios, outcomes, defects, and counts are fictional. They are not production test evidence, customer information, or an actual business sign-off.

## Jira project snapshots

These screenshots document the fictional Jira setup: the project work list, epic and child work items, and the scope confirmation issue.

### Project work list
![Jira project work list](screenshots/01-project-work-list.webp)

### Epic and child work items
![Jira epic with child work items](screenshots/02-epic-child-work-items.webp)

### Scope confirmation issue
![Jira scope confirmation issue](screenshots/03-scope-confirmation-issue.webp)

## Vendor delivery dashboard

A companion portfolio simulation models delivery across three fictional telecom carriers, with carrier milestone variance, critical-path dependencies, action aging, risk scoring, explicit delivery decisions, and an executive readiness view.

- [Open the Vendor Delivery Dashboard case study](vendor-delivery-dashboard/README.md)
- [Download the Excel dashboard](vendor-delivery-dashboard/Telecom_Carrier_Delivery_Dashboard.xlsx)
- [Power BI report blueprint, model relationships, and DAX](vendor-delivery-dashboard/PowerBI-Report-Blueprint.md)

All carrier names, dates, actions, and outcomes are simulated. The recommended decision at the 9 Dec 2026 snapshot is to hold final cutover approval while keeping 18 Dec conditional, with 22 Dec as the fallback if circuit acceptance misses the stated gate.

## What the tracker demonstrates

- Eight inbound, outbound, routing, voicemail, caller ID, and failover test cases
- A formula-driven summary of test status and defect counts
- Defect ownership, severity, status, and retest tracking
- A sign-off gate based on the simulated acceptance criteria

## Files

- The Excel tracker workbook is not published in this repository.
- The workbook includes **Summary**, **UAT Cases**, and **Defect Log** tabs.

The sample summary shows 4 Passed, 1 Failed, 1 Blocked, and 2 Not Run. These are illustrative counts that update from the case statuses.

## Sheet previews

### Summary
![Summary sheet preview](previews/Summary.png)

### UAT cases
![UAT cases preview](previews/UAT_Cases.png)

### Defect log
![Defect log preview](previews/Defect_Log.png)

## Use safely

Replace the sample scenarios with approved cases for your environment. Record expected and actual results, evidence references, owners, and retest outcomes. Do not enter confidential customer, carrier, phone-number, or production data into a public copy.
