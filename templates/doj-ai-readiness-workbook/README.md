# DOJ AI Readiness Workbook

*Prepared by Alexandra Sanchez | December 2026 | Version 1*

**Portfolio sample notice:** Harborline Financial, Inc. and every vendor, system, test, finding, and date here are fictional. It is modeled on processes I designed and ran in prior compliance roles. The public rules and guidance are real and cited in the project document. This is not legal advice.

**Live Google Sheet:** [DOJ AI Readiness Workbook](https://docs.google.com/spreadsheets/d/1ZyDOhiMXyDVRs7tOwsur7xnchATySmkCEIA0AMVUWpo/edit)

**Excel version:** `DOJ_AI_Readiness_Workbook.xlsx` (same tabs and formulas).

## What it does

The working file for the [DOJ AI Compliance Program Readiness and Auditability Assessment](../../11-doj-ai-compliance-readiness/doj-ai-compliance-program-readiness.md). It inventories every AI system with its autonomy and delegated authority, tests 22 readiness questions tied to Section II of the December 3, 2026 DOJ memo with fixed conclusion rules, scores a record reconstruction test, rates findings, and rolls it all up into an overall rating, a readiness score, KRIs, and a heat map.

## Tabs (one CSV each)

| Tab | CSV | What is on it |
|---|---|---|
| Instructions | `instructions.csv` | How to use each tab, conclusion rules, rating bands, and the overall rating rule |
| Dashboard | `dashboard.csv` | Overall rating, test conclusions, readiness score, findings, and KRIs with amber and red levels |
| AI Inventory | `ai-inventory.csv` | 8 AI systems with autonomy, tier, owner, provider, permissions, testing status, and a calculated attention flag |
| Readiness Tests | `readiness-tests.csv` | 22 tests (RQ-01 to RQ-22) mapped to memo Sections II.A, II.B, and II.C with calculated conclusions and points |
| Reconstruction Test | `reconstruction-test.csv` | 10 material AI actions checked on seven elements with a calculated pass or fail |
| Findings | `findings.csv` | 10 findings (AF-01 to AF-10) with calculated score, rating, due date limit, and status |
| Heat Map | `heat-map.csv` | Open findings on the 5x5 grid |
| Standards Alignment | `standards-alignment.csv` | Crosswalk to the DOJ memo, Justice Manual 9-28.800, the DOJ ECCP (September 2024), NIST AI RMF 1.0, ISACA CRISC, and COBIT 2019 (self-assessment, not a certification) |
| Lists | `lists.csv` | Dropdown values |

## Rules built in

| Rule | How the sheet applies it |
|---|---|
| **Finding rating** | Likelihood (1 to 5) x Impact (1 to 5). 15 or more Critical, 10 to 14 High, 5 to 9 Moderate, 4 or less Low |
| **Due date limits** | 30 days from issue for Critical, 90 for High, 180 for Moderate, 365 for Low; targets past the limit are flagged |
| **Overall rating** | Unsatisfactory if any Critical or 3 or more High; Needs improvement if any High or 3 or more Moderate; otherwise Satisfactory |
| **Test conclusions** | 0 exceptions Effective; 1 or 2 Needs improvement; 3 or more Ineffective. Overrides need a written reason |
| **Readiness score** | Effective 2, Needs improvement 1, Ineffective 0, divided by the maximum |
| **Reconstruction** | Any of the seven elements missing fails the action |

## Sample results (as of December 11, 2026)

| Measure | Result | Target |
|---|---|---|
| Overall rating | Needs improvement | Satisfactory |
| Tests rated Ineffective | 2 of 22 | 0 |
| Readiness score | 57% | Tracked over time |
| Record reconstruction pass rate | 8 of 10 (80%) | 95% or more |
| Open High or Critical findings | 2 | 0 |

## Note on the CSV files

The CSVs hold calculated **values**, not formulas, as of the Dashboard date of December 11, 2026. Percentages appear as decimals (0.8 is 80%). Status and due dates depend on the as-of date. Use the Google Sheet or the .xlsx file to work with live formulas.
