# Power BI Report Blueprint — Telecom Carrier Delivery Dashboard

## Purpose and simulation boundary
A portfolio simulation for one fictional office and a single SIP migration wave: 120 voice numbers, three fictional telecom carriers, target cutover **18 Dec 2026**, status snapshot **9 Dec 2026**. Every carrier, date, milestone, risk, and result is invented. This is not a record of an actual carrier engagement or production service.

## Import and model
Import the six CSV files in this folder. Use a star-style model:

- `DimCarrier[CarrierID]` 1 → * `FactMilestones[CarrierID]`
- `DimCarrier[CarrierID]` 1 → * `FactActions[CarrierID]`
- `DimCarrier[CarrierID]` 1 → * `FactRisks[CarrierID]`
- `DimWorkstream[WorkstreamID]` 1 → * `FactMilestones[WorkstreamID]`
- `DimDate[Date]` → `FactMilestones[BaselineDueDate]` (active); add inactive relationships to `ForecastDate` and `ActualCompletionDate` for date-specific measures.
- `DimDate[Date]` → `FactActions[DueDate]` (active).
- `FactMilestones[MilestoneID]` 1 → * `FactActions[RelatedMilestoneID]` if using the action-to-milestone drill-through.

Set `DimDate[Date]` as the date table. Sort `MonthName` by `MonthNumber`. Set date fields to Date, probabilities and impact to whole numbers, and status/critical-path fields to text. Keep carrier and workstream dimensions single-direction filtering into facts.

## Core DAX measures
```DAX
Milestone Count = COUNTROWS(FactMilestones)

Completed Milestones =
CALCULATE([Milestone Count], FactMilestones[Status] = "Complete")

Completion % = DIVIDE([Completed Milestones], [Milestone Count], 0)

Completed On Time =
CALCULATE(
    [Milestone Count],
    FILTER(
        FactMilestones,
        FactMilestones[Status] = "Complete" &&
        NOT ISBLANK(FactMilestones[ActualCompletionDate]) &&
        FactMilestones[ActualCompletionDate] <= FactMilestones[BaselineDueDate]
    )
)

On-Time Completion % = DIVIDE([Completed On Time], [Completed Milestones], 0)

Open Critical Milestones =
CALCULATE(
    [Milestone Count],
    FactMilestones[CriticalPath] = "Yes",
    FactMilestones[Status] <> "Complete"
)

Overdue Open Milestones =
CALCULATE(
    [Milestone Count],
    FILTER(
        FactMilestones,
        FactMilestones[Status] <> "Complete" &&
        FactMilestones[BaselineDueDate] < DATE(2026,12,9)
    )
)

Open Actions =
CALCULATE(COUNTROWS(FactActions), FactActions[Status] <> "Complete")

Overdue Actions =
CALCULATE(
    COUNTROWS(FactActions),
    FILTER(FactActions, FactActions[Status] <> "Complete" && FactActions[DueDate] < DATE(2026,12,9))
)

High Risks =
CALCULATE(
    COUNTROWS(FactRisks),
    FILTER(FactRisks, FactRisks[Probability] * FactRisks[Impact] >= 15)
)

Forecast Slip Days =
MAXX(
    FILTER(FactMilestones, FactMilestones[Status] <> "Complete"),
    DATEDIFF(FactMilestones[BaselineDueDate], FactMilestones[ForecastDate], DAY)
)

Readiness Gate =
IF(
    [Open Critical Milestones] > 0 || [Overdue Open Milestones] > 0,
    "HOLD — critical evidence open",
    "READY FOR GO/NO-GO REVIEW"
)
```

For a reusable model, replace the fixed snapshot date in the overdue measures with a disconnected `AsOfDate` parameter or a controlled report snapshot date. The fixed date above makes the published simulation reproducible.

## Report pages and visuals

### 1. Executive Readiness
- KPI cards: Completion %, On-Time Completion %, Open Critical Milestones, Overdue Actions, High Risks, Target Cutover.
- Stacked column: milestone counts by carrier and status.
- Table: critical-path milestones with baseline date, forecast, variance, status, dependency, owner, and next action.
- Decision callout: **Conditional target — Dec 18; hold final go until critical gates pass.**

### 2. Carrier Performance
- Matrix by carrier/workstream: complete, open, at risk, blocked, late completions.
- Bar chart: open actions by carrier and priority.
- Trend view: baseline versus forecast dates by milestone; highlight the Northstar circuit handoff slip.
- Drill-through to carrier milestones, contacts tier, acceptance evidence, and linked actions.

### 3. Risk and Decisions
- Risk matrix: probability × impact; include residual score after mitigations.
- Decision register table: selected option, rationale, impact, trigger/review date, owner, status.
- Escalation queue: overdue or due-within-48-hours actions and the trigger for leadership escalation.

## Decision logic to make visible
1. Keep 18 Dec as a conditional target only while the carrier circuit and routing gates remain recoverable; move to the 22 Dec fallback if circuit acceptance is not evidenced by 13 Dec 17:00.
2. Do not split the 120-number port simply to protect the calendar. Partial porting increases routing and rollback complexity; inventory and FOC accuracy are prerequisites.
3. Do not accept an unvalidated alternate circuit as a schedule workaround. Network Engineering must approve design and test evidence.
4. Keep a 60-minute post-cutover validation window and retain legacy service until Operations accepts the handoff.

## Visual and accessibility guidance
Use navy for structural context, teal for complete/on-track, amber for at risk, and red for blocked/decision required. Do not encode status by color alone: include text labels, legends, and accessible contrast. Keep the executive page to decisions and exceptions; place detail in drill-through pages.
