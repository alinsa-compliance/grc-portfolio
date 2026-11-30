# Compliance Testing Workbook

*Prepared by Alexandra Sanchez | Portfolio sample template | November 2026*

**Portfolio sample notice:** Harborline Financial, Inc. and every test, item, issue, and date here are fictional. This is not legal advice.

**Live Google Sheet:** [Compliance Testing Workbook](https://docs.google.com/spreadsheets/d/1lsQ-GGGPFQWPKgBTtEK2_ifE05PmGzBt7fIeIXcoG94/edit)

**Excel version:** `Compliance_Testing_Workbook.xlsx` (same tabs and formulas).

## What it does

The working file for the [Compliance QA Testing Program](../../05-compliance-testing-program/compliance-qa-testing-program.md). It scores each testable requirement, sets test frequency and sample size, schedules the tests, selects a reproducible random sample, records a completed test, tracks issues to validated closure, and rolls it all up into a dashboard with key risk indicators.

## Tabs (one CSV each)

| Tab | CSV | What is on it |
|---|---|---|
| Instructions | `instructions.csv` | How to use each tab and the sample size formula |
| Dashboard | `dashboard.csv` | 2026 plan progress, on-time rate, conclusions, issues, the 2027 plan by quarter, and KRIs with amber and red levels |
| Test Universe | `test-universe.csv` | 14 requirements (U01 to U14) with citations, impact, likelihood, risk factors, priority score, rating, frequency, and sample size |
| Testing Calendar | `testing-calendar.csv` | 34 tests for 2026 with actual results and 36 planned for 2027 |
| Sample Size | `sample-size.csv` | Calculator plus a lookup table that matches OCC Table 1 |
| Sample Selection | `sample-selection.csv` | A population of 214 Reg E notices, reconciled to the source report, with 59 selected by fixed random number |
| Test Worksheet | `test-worksheet.csv` | The completed Reg E test (12 CFR 1005.11(c)): attributes, item results, and 2 exceptions |
| Issues Log | `issues-log.csv` | Seven sample issues (CT-26-01 to CT-26-07) with rating, root cause, due dates, extensions, validation, and past-due flags |
| Standards Alignment | `standards-alignment.csv` | Crosswalk to the DOJ ECCP (September 2024), ISACA CRISC and COBIT 2019 MEA objectives, the IIA Three Lines Model, and the OCC sampling handbook (self-assessment, not a certification) |
| Holidays | `holidays.csv` | US federal holidays for 2026 and 2027, used for business-day limits |
| Lists | `lists.csv` | Dropdown values |

## Rules built in

| Rule | How the workbook applies it |
|---|---|
| **Priority score** | Impact x likelihood, plus 3 for each of: major change, prior issue, complaint or incident signal |
| **Rating and frequency** | 15 or more High, quarterly, 59 items; 9 to 14 Moderate, twice a year, 45 items; 8 or less Low, yearly, 22 items |
| **Sample size** | n = ROUNDUP(LN(1 - confidence) / LN(1 - tolerance), 0), zero expected exceptions (OCC Sampling Methodologies, Table 1) |
| **Issue due dates** | High 90 days, Moderate 180, Low 365 from the date opened |
| **Closure** | An issue closes only after a validation test passes |

## Note on the CSV files

The CSVs hold calculated **values**, not formulas, as of the Dashboard date of November 30, 2026. Percentages appear as decimals (0.9688 is 96.9%). Days late and past-due flags depend on the as-of date. Use the Google Sheet or the .xlsx file to work with live formulas.
