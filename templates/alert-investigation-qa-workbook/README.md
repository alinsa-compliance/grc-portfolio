# Alert Investigation and QA Workbook

*Prepared by Alexandra Sanchez | Portfolio sample template | December 2026*

**Portfolio sample notice:** Harborline Financial, Inc. and every alert, case, customer, analyst, score, and date here are fictional. The public rules and guidance are real and cited in the project document. No real SAR or customer data belongs in this file. This is not legal advice.

**Live Google Sheet:** [Alert Investigation and QA Workbook](https://docs.google.com/spreadsheets/d/1-bTT-E0LX87NEePU6YzgoD26z-NnIHPGwT0DnAW1z30/edit)

**Excel version:** `Alert_Investigation_QA_Workbook.xlsx` (same tabs and formulas).

## What it does

The QA tool for the [Transaction Monitoring Alert Investigation and QA](../../09-tm-alert-investigation-qa/tm-alert-investigation-qa.md) standard. Reviewers score a monthly random sample of closed alerts and cases on a fixed rubric. The sheet works out totals, critical fails, pass or fail, SAR due dates and days used, and results by person, then rolls them up into a dashboard with KRIs. It also holds a worked case, the peer review checklist, and QA issues tracked to retest.

## Tabs (one CSV each)

| Tab | CSV | What is on it |
|---|---|---|
| Instructions | `instructions.csv` | How to score, the pass rules, the initial detection rule, internal targets, and sample sizes |
| Dashboard | `dashboard.csv` | November population counts, alert and case QA results, SAR timeliness, QA issues, and KRIs with amber and red levels |
| Alert QA | `alert-qa.csv` | 45 sampled alerts with scenario, dates, disposition, reason code, six criterion scores, and calculated total, critical fail, result, and days to close |
| Case QA | `case-qa.csv` | 22 sampled cases with detection, decision, and filing dates, criterion scores, and calculated SAR due date, days used, timeliness score, and result |
| QA Rubric | `qa-rubric.csv` | The 13 criteria, what a 2 looks like, and which are critical |
| Worked Case | `worked-case.csv` | Case C-26-1187 from alert to SAR decision |
| Peer Review | `peer-review.csv` | The 12-point second-reviewer checklist completed for C-26-1187 |
| QA Issues | `qa-issues.csv` | 6 issues (QI-01 to QI-06) with likelihood, impact, owner, action, and calculated rating and status |
| Analyst Summary | `analyst-summary.csv` | Items sampled, passed, pass rate, and critical fails by analyst and investigator |
| Heat Map | `heat-map.csv` | Open QA issues by likelihood and impact on the 5x5 grid |
| Standards Alignment | `standards-alignment.csv` | Crosswalk to 31 CFR 1022.320, the FinCEN SAR FAQs (October 2025) and narrative guidance (2003), the DOJ ECCP (September 2024), OCC sampling, and ISACA CRISC and COBIT (self-assessment, not a certification) |
| Holidays | `holidays.csv` | US federal holidays for 2025 to 2027 |
| Lists | `lists.csv` | Dropdown values |

## Rules built in

| Rule | How the sheet applies it |
|---|---|
| **Alert pass rule** | C1 (correct disposition) = 2 and total of 10 or more out of 12 |
| **Case pass rule** | C1 (decision), C5 (timeliness), and C6 (confidentiality) = 2 and total of 12 or more out of 14 |
| **SAR timeliness** | Filed no later than 30 calendar days after initial detection (31 CFR 1022.320(b)(3)); C5 calculates from the dates |
| **Internal targets** | Decision by day 20; filing by day 25 |
| **Initial detection** | The escalation date, unless the investigator records an earlier date and why |
| **QA issue rating** | Likelihood (1 to 5) x Impact (1 to 5) on the same bands as the other samples; closed only after QA retests |

## Sample results (November 2026)

| Measure | Result | Target |
|---|---|---|
| Alert QA pass rate | 40 of 45 (88.9%) | 95% |
| Case QA pass rate | 19 of 22 (86.4%) | 95% |
| Critical QA fails | 1 | 0 |
| Sampled SARs filed within 30 days | 13 of 13 | 100% |
| Sampled SARs filed after day 25 | 2 | 0 |

## Note on the CSV files

The CSVs hold calculated **values**, not formulas, as of the Dashboard date of December 4, 2026. Percentages appear as decimals (0.8889 is 88.9%). Use the Google Sheet or the .xlsx file to work with live formulas.
