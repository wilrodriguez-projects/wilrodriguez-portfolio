# Assumptions and Data Dictionary

## Scenario boundaries
- Fictional single office, 120 voice numbers, one SIP migration wave.
- Fictional carriers: Atlas Voice Services, Northstar Fiber Network, Meridian Telecom Exchange.
- Snapshot 9 Dec 2026; target 18 Dec 2026; fallback 22 Dec 2026.
- All dates and status outcomes are simulated; no underlying carrier statements or customer records exist.
- Owners are role titles, not named individuals.

## KPI definitions
- **Completion %:** complete milestones ÷ all milestones.
- **On-time completion %:** completed milestones with actual completion ≤ baseline due date ÷ completed milestones.
- **Open critical milestones:** critical-path milestones whose status is not Complete.
- **Overdue open milestones:** milestones not Complete with baseline date before snapshot date.
- **Open actions:** actions whose status is not Complete.
- **Overdue actions:** actions not Complete with due date before snapshot date.
- **Risk score:** probability × impact, each on a 1–5 ordinal scale. High risk is ≥15.
- **Forecast variance days:** forecast date minus baseline due date; positive is late, zero is on baseline, negative is early.
- **Readiness gate:** HOLD while any critical milestone is open or any open milestone is overdue; otherwise READY FOR GO/NO-GO REVIEW. Final go/no-go remains a human sponsor decision.

## Core fields
| Field | Meaning |
|---|---|
| MilestoneID | Unique milestone key |
| CarrierID | Foreign key to carrier dimension; use C-XALL for multi-carrier coordination |
| WorkstreamID | Foreign key to workstream dimension |
| BaselineDueDate | Approved baseline date used for variance/overdue calculations |
| ForecastDate | Current planning forecast; does not itself equal evidence of delivery |
| ActualCompletionDate | Date accepted completion evidence was recorded; blank until complete |
| Status | Complete, In Progress, At Risk, Blocked, or Planned |
| CriticalPath | Yes/No; whether slip can affect the cutover date or acceptance gate |
| DependencyIDs | Upstream milestone identifiers and/or prerequisite description |
| AcceptanceEvidence | What must be recorded to mark the milestone complete |
| OwnerRole | Accountable role, not a real person |

## Power BI modeling notes
Use Carrier and Workstream as dimensions. Use a date dimension and keep Baseline Due active; use inactive date relationships for Forecast and Actual when the analysis needs them. Use a fixed snapshot date for a reproducible portfolio view; production dashboards should parameterize the as-of date and use governed source data.
