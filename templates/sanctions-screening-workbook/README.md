# Sanctions Screening Workbook

*Prepared by Alexandra Sanchez | Portfolio sample template | December 2026*

**Portfolio sample notice:** Harborline Financial, Inc., Lakeshore National Bank, Saltmarsh Payments, Inc., the test names, and every control, test, finding, and date here are fictional. The test names are invented and belong only in a test list in a test environment. The public rules and guidance are real and cited in the project document. This is not legal advice.

**Live Google Sheet:** [Sanctions Screening Workbook](https://docs.google.com/spreadsheets/d/163HGtpKQQD6lrgdyKSpz5yjs9bULjzqLrqHMsw2E3dI/edit)

**Excel version:** `Sanctions_Screening_Workbook.xlsx` (same tabs and formulas).

## What it does

The working file for the [Sanctions Screening Controls Review](../../10-sanctions-screening-review/sanctions-screening-controls-review.md). It tests each screening control with fixed conclusion rules, logs OFAC list updates against a 24-hour standard, checks that every screened field is populated, runs name and country variations against the current and a proposed matching threshold, samples cleared alerts, tracks OFAC blocked and rejected report deadlines, rates findings, and rolls it all up into an overall rating, KRIs, and a heat map.

## Tabs (one CSV each)

| Tab | CSV | What is on it |
|---|---|---|
| Instructions | `instructions.csv` | How to use each tab, conclusion rules, rating bands, and the overall rating rule |
| Dashboard | `dashboard.csv` | Overall rating, conclusions, findings by rating and status, screening test results, and KRIs with amber and red levels |
| Control Tests | `control-tests.csv` | 12 controls (SC-01 to SC-12) with test, population, sample, exceptions, overrides with reasons, and calculated conclusions |
| List Loads | `list-loads.csv` | 11 OFAC list updates with publication and live times and calculated hours |
| Data Completeness | `data-completeness.csv` | 9 fields across 4 feeds with records sent, records populated, and pass or fail against 99.5% |
| Threshold Test | `threshold-test.csv` | 40 test strings against 8 fictional test list entries, scored at a current (85) and proposed (82) threshold you can change |
| Alert QA | `alert-qa.csv` | 45 sampled cleared alerts with four attributes and a calculated pass or fail |
| OFAC Reports | `ofac-reports.csv` | Blocked, rejected, and annual reports with calculated due dates (10 business days; September 30 for the annual report) |
| Findings | `findings.csv` | 7 findings (SF-01 to SF-07) with likelihood, impact, owner, action, validation, and calculated score, rating, due date limit, and status |
| Heat Map | `heat-map.csv` | Open findings by likelihood and impact on the 5x5 grid |
| Standards Alignment | `standards-alignment.csv` | Crosswalk to the OFAC Framework, the Wolfsberg Guidance on Sanctions Screening, 31 CFR 501.601, 501.603, and 501.604, the DOJ ECCP (September 2024), and ISACA CRISC and COBIT (self-assessment, not a certification) |
| Holidays | `holidays.csv` | US federal holidays for 2025 to 2027, used for business-day due dates |
| Lists | `lists.csv` | Dropdown values |

## Rules built in

| Rule | How the sheet applies it |
|---|---|
| **Conclusions** | 0 exceptions Effective; 1 or 2 Needs improvement; 3 or more Ineffective. Overrides need a written reason |
| **List updates** | Live in screening within 24 hours of publication |
| **Data completeness** | Each screened field at least 99.5% populated; a blank field cannot be screened |
| **Threshold test** | Every test string should hit; a miss shows a setting or rule gap |
| **OFAC reports** | Blocked and rejected reports due 10 business days after the event (31 CFR 501.603 and 501.604); annual report of property held on June 30 due September 30 |
| **Finding rating** | Likelihood (1 to 5) x Impact (1 to 5). 15 or more Critical, 10 to 14 High, 5 to 9 Moderate, 4 or less Low |
| **Due date limits** | 30 days from issue for Critical, 90 for High, 180 for Moderate, 365 for Low; targets past the limit are flagged |
| **Overall rating** | Unsatisfactory if any Critical or 3 or more High; Needs improvement if any High or 3 or more Moderate; otherwise Satisfactory |

## Sample results (as of December 4, 2026)

| Measure | Result | Target |
|---|---|---|
| Overall rating | Needs improvement | Satisfactory |
| Controls rated Ineffective | 2 of 12 | 0 |
| Open High or Critical findings | 2 | 0 |
| Threshold test misses (current / proposed) | 4 of 40 / 1 of 40 | 0 |
| Fields below completeness threshold | 2 of 9 | 0 |
| OFAC reports filed on time | 5 of 5 | 5 of 5 |

## Note on the CSV files

The CSVs hold calculated **values**, not formulas, as of the Dashboard date of December 4, 2026. Percentages appear as decimals (0.978 is 97.8%). Status and due dates depend on the as-of date. Use the Google Sheet or the .xlsx file to work with live formulas.
