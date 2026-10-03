# Workforce BI: JW Marriott San Antonio

A Power BI compliance and analytics dashboard tracking hourly employees at the **JW Marriott San Antonio Hill Country Resort & Spa**. I built it as my individual final assessment for **DAT-8564 Business Intelligence** (MS Business Analytics, Hult International Business School, Spring 2026).

A 7 day timed assignment, with Power BI as the only tool. Real ETL (pulling in raw data and cleaning it), real ambiguity, real compliance stakes.

---

## The problem

The property has **two completely disconnected workforce systems**, plus a payroll system that only sees weekly totals:

1. **WhenToWork (W2W)**: schedules the planned shifts for part time college student workers who aren't covered by the union. It has a read only API and no data on hours actually worked.
2. **Kronos (UKG, 2019 legacy version)**: the punch clock for *all* employees, both full time union staff and part time students. It has no API at all, and it exports broken `.xls` files that HR cleans by hand every pay period.
3. **Oracle PeopleSoft**: gets only weekly summary hours from Kronos for payroll. No shift detail, no compliance monitoring, and no check of planned hours against actual hours.

Two systems, no link between them, and a lot of risk.

The compliance stakes are real:
- **19 hour weekly cap**: going over it qualifies a student worker for benefits, so a flexible, low cost hire becomes a benefits eligible employee.
- **1,000 hour cumulative tenure ceiling**: once a worker's total hours cross it, they effectively become a union member under the property's CBA (the union contract).
- **Buddy punching** (one employee clocking in for another): Kronos uses swipe ID cards with no biometrics, so using someone else's card is easy.
- **Gaming the rounding rule**: employees who always punch at the edge of the 7 minute window can work it in their favor.

A global Kronos replacement is on the JW Marriott roadmap, but it isn't expected to go live until **Summer 2028**. Until then, analytics has to cover the gap.

## What this dashboard does

A **5 page Power BI report** plus a **1 page executive narrative**, built on a star schema data model (event tables linked to lookup tables that describe them) covering **8.5 months** (July 2025 to March 2026) and **18 biweekly pay periods**.

### Star schema

| Type | Tables |
|---|---|
| **Dimensions** | `dimEmployee`, `dimPosition`, `dimCalendar` |
| **Facts** | `factPlannedScheduleW2W`, `factActualScheduleKronos` |

### Key DAX measures

| Measure | What it does |
|---|---|
| `RoundedHours` | Applies the 7 minute rounding rule to every punch pair before *any* later calculation |
| `WeeklyHoursTotal` | Sum of `RoundedHours` per employee per Sunday to Saturday work week |
| `OvertimeHours` | `MAX(0, WeeklyHoursTotal − 40)`; counts only when the weekly total is over 40 |
| `CumulativeCareerHours` | Running total since hire date; flags students getting close to the 1,000 hour ceiling |
| `MissedPunchFlag` | A punch in with no matching punch out within a 16 hour window |
| `AbsenteeismRate` | Planned shifts with no matching actual punch ÷ total planned shifts |
| `PayPeriodSpend` | `SUM(RoundedHours × HourlyRate)` per employee per pay period |
| `GamingFlag` | Employee who keeps punching in the 6 to 7 minute boundary around the rounding cutoff |

### The 5 dashboard pages

1. **Department Manager Dashboard**: weekly shift grid, planned vs. actual, a compliance indicator for the 19 hour cap, and department spend year to date.
2. **HR Compliance & Punch Audit**: missed punch table, unusual night punches and marathon shifts, trackers for the 19 hour weekly and 1,000 hour cumulative limits, and gaming detection.
3. **Overtime Tracking**: weekly OT (overtime) summary, OT cost table by employee and department, and the seasonal OT trend.
4. **Absenteeism & Schedule Adherence**: planned vs. actual attendance rate, a chronic absenteeism flag, day of week patterns, and a roster recommendation flag.
5. **Executive One-Pager: State of Hourly Workforce**: a one screen executive summary of total hours by employee type, payroll spend split between regular and OT, students at risk, the absenteeism trend across the property, and the anomaly resolution rate.

## Business rules implemented

### The 7 minute rounding rule

> Every punch time rounds to the nearest quarter hour. If a punch is **within 7 minutes** of an `XX:00 / :15 / :30 / :45` mark, it rounds to that mark. If it's more than 7 minutes away, it rounds to the next nearest quarter.

| Punch | Rounded |
|---|---|
| 8:53 AM | 9:00 AM |
| 8:52 AM | 8:45 AM |
| 9:07 AM | 9:00 AM |

The important part: raw Kronos punches are **never** used directly. Every calculation based on hours (overtime, weekly totals, cost) starts from `RoundedHours`.

### Overtime: Sunday to Saturday week, 40 hour threshold

OT pays 1.5× the regular rate and applies to *both* union and student workers. It's triggered by a **weekly total over 40**, not by daily hours alone, so 4 days of 10 hours = 40 hours = 0 OT.

### Missed punch detection

A common pattern: a student punches in at 7 AM, forgets to punch out at 10 AM, comes back at 7 PM and punches in again. Kronos reads that second punch in as the end of the first shift, so it reports 12 hours when the truth is 3 hours plus a new shift.

The dashboard checks Kronos shifts against the W2W planned schedule and flags any shift over a reasonable threshold (16 hours, or 10+ hours in a row) so HR can fix it *before the pay period closes*.

### Anomaly detection

- **Rounding gaming**: flags employees who keep punching in the 6 to 7 minute window around a quarter hour mark, suspiciously close to the rounding cutoff.
- **Night punches**: flags punches between 11 PM and 5 AM for review.
- **Marathon shifts**: checks any single reported shift of 10+ hours against the W2W planned schedule.

## What the data showed

Across **21,569 punches**, the dashboard covers **77,117 hours worked** and **$1.81M in labor cost**.

| Finding | Number |
|---|---:|
| Overtime | 1,875 hours ($70,322) |
| Punches in the rounding gaming window | 1,951 (9% of all punches) |
| Breaches of the 19 hour weekly cap | 228 |
| Missed punches | 121 |
| Schedule adherence | 76.8% |

Buddy punching is a known risk on swipe cards, but this dashboard doesn't test for it.

**Proposed, not measured:** the executive summary recommends hiring 2 part time kitchen staff (about $38K a year) instead of paying about $70K in overtime, a proposed saving of about **$32K a year**.

## Deliverables in this repo

- [`marriott_workforce_dashboard.pbix`](marriott_workforce_dashboard.pbix): the 5 page Power BI dashboard with all DAX measures, the star schema model and the anomaly detection logic.
- [`executive_summary.docx`](executive_summary.docx): the executive narrative addressed to the GM, CFO and HR Director, covering where hourly workforce compliance stands and recommended actions for the next 30 days.
- [`dashboard_blueprint.pptx`](dashboard_blueprint.pptx): a page by page wireframe (a rough layout sketch) I used to design the 5 report pages before building them in Power BI.
- [`marriott_theme.json`](marriott_theme.json): a custom Power BI theme that matches JW Marriott's brand colors.

## Stack

- Power BI (Power Query, DAX, star schema modeling)
- Excel for raw data ETL (Kronos `.xls` and W2W `.xlsx` exports)
- Custom theme JSON for branded visuals

## Course context

DAT-8564 Business Intelligence · Hult International Business School · Spring 2026 · Section BMBANDD1.
The case data and JW Marriott context come from an educational case the instructor prepared. All the analysis, dashboard design, DAX measures and recommendations are my own.
