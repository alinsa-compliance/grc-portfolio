# Regulatory Change Tracker

*Prepared by Alexandra Sanchez | Portfolio sample template | December 2026*

**Portfolio sample notice:** Harborline Financial, Inc. and every owner, action, metric, internal change, and date it logged here are fictional. The public rules and guidance named in the register are real and cited in the project document. This is not legal advice.

**Live Google Sheet:** [Regulatory Change Tracker](https://docs.google.com/spreadsheets/d/1XxpwYchpsb7jmAFoKsJz5aSM5KilKgnuNvdjkzg4ReY/edit)

**Excel version:** `Regulatory_Change_Tracker.xlsx` (same tabs and formulas).

## What it does

The working register for the [Regulatory Change Management Program and Tracker](../../07-regulatory-change-tracker/regulatory-change-management-tracker.md). It works out triage and decision due dates in business days, scores each change by impact and urgency, sets the date its actions are due, tracks every action to a validated close, keeps an audit trail, and rolls it all up into a dashboard with key risk indicators and a heat map.

## Tabs (one CSV each)

| Tab | CSV | What is on it |
|---|---|---|
| Instructions | `instructions.csv` | How to use each tab, time limits, scoring, and lead times |
| Dashboard | `dashboard.csv` | Open changes, timeliness, open changes by rating, effective-date flags, action status, and KRIs with amber and red levels |
| Change Register | `change-register.csv` | 11 changes (RC-25-07 to RC-26-08) with source, dates, decision, owner, affected documents, and calculated due dates, rating, and flags |
| Action Plan | `action-plan.csv` | 20 actions with owner, due date, evidence, validation, and calculated status |
| Impact Assessment | `impact-assessment.csv` | Worked example for RC-26-03, the OFAC sham transactions advisory |
| Heat Map | `heat-map.csv` | Open changes by urgency and impact on the 5x5 grid |
| Change Log | `change-log.csv` | Audit trail of decisions, status changes, late actions, and corrections |
| Sources Watchlist | `sources-watchlist.csv` | 12 sources (regulators, outside counsel, and internal triggers) with owner, check frequency, and next check due |
| Standards Alignment | `standards-alignment.csv` | Crosswalk to the DOJ ECCP (September 2024), 31 CFR 1022.210, IAPP CIPM, and ISACA CRISC and COBIT (self-assessment, not a certification) |
| Holidays | `holidays.csv` | US federal holidays for 2025 to 2027, used for business-day limits |
| Lists | `lists.csv` | Dropdown values |

## Rules built in

| Rule | How the sheet applies it |
|---|---|
| **Triage** | Within 5 business days of logging |
| **Applicability decision** | Within 10 business days of logging; Applies, Applies with no change needed, Does not apply, or Monitoring |
| **Rating** | Impact (1 to 5) x Urgency (1 to 5). Urgency from days between logging and the effective or target date. 15 or more Critical, 10 to 14 High, 5 to 9 Moderate, 4 or less Low |
| **Lead time** | Actions due 30 days before the effective date for Critical and High, 15 days for Moderate, by the effective date for Low; never less than 30 days after logging |
| **Closure** | An action closes only after Compliance validates the evidence; a change closes only when all its actions are closed |
| **Flags** | Effective date passed with open actions; effective within 60 days with open actions; past-due actions; decision late |

## Sample results (as of December 4, 2026)

| Measure | Result | Target |
|---|---|---|
| Decisions within 10 business days | 9 of 10 (90.0%) | 100% |
| Actions past due | 1 of 20 | 0 |
| On-time action completion | 9 of 11 completed (81.8%) | 90% |
| Open changes | 4 (1 Critical, 1 High, 1 Moderate, 1 not yet rated) | No target |

## Note on the CSV files

The CSVs hold calculated **values**, not formulas, as of the Dashboard date of December 4, 2026. Percentages appear as decimals (0.9 is 90.0%). Status and day counts depend on the as-of date. Use the Google Sheet or the .xlsx file to work with live formulas.
