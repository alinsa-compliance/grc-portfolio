# AI Audit Trail and Retention Workbook

*Prepared by Alexandra Sanchez | December 2026 | Version 1*

Portfolio sample notice: Harborline Financial, Inc. and every vendor, system, test, finding, and date here are fictional. It is modeled on processes I designed and ran in prior compliance roles. The public rules and guidance are real and cited in the project document. This is not legal advice.

Live Google Sheet: [AI Audit Trail and Retention Workbook](https://docs.google.com/spreadsheets/d/13iJQOLmmXVF3-EWfPA0FqAmizdoyR3ueaGZdog2vfu4/edit)

Excel version: `AI_Audit_Trail_Retention_Workbook.xlsx` (same tabs and formulas).

## What it does

This is the working file for the [AI Audit Trail and Record-Retention Standard](../../13-ai-audit-trail-retention-standard/ai-audit-trail-retention-standard.md). It lists the 16 evidence fields every material AI action must leave behind and measures field coverage by system. It checks retention settings against the schedule, logs legal holds, and tracks vendor log-access clauses. It also scores a 24-action mock reconstruction drill and rates findings, and the dashboard rolls those up.

## Tabs (one CSV each)

| Tab | CSV | What is on it |
|---|---|---|
| Instructions | `instructions.csv` | How to use each tab |
| Dashboard | `dashboard.csv` | Overall rating, drill pass rate, coverage, retention, clause gaps, holds, findings, and KRIs |
| Evidence Fields | `evidence-fields.csv` | 16 required fields (EF-01 to EF-16) and why each matters |
| Field Coverage | `field-coverage.csv` | 6 systems with Yes, Partial, and No counts and calculated coverage against 98% |
| Retention Schedule | `retention-schedule.csv` | 9 record types with required and current periods and a calculated Meets? |
| Legal Holds | `legal-holds.csv` | 3 holds with calculated business days to issue and AI log scope |
| Vendor Clauses | `vendor-clauses.csv` | 7 clauses for 4 vendors with calculated gaps |
| Reconstruction Drill | `reconstruction-drill.csv` | 24 actions checked on seven elements with minutes to rebuild and a calculated result |
| Findings | `findings.csv` | 6 findings (RF-01 to RF-06) with calculated score, rating, due date limit, and status |
| Heat Map | `heat-map.csv` | Open findings on the 5x5 grid |
| Standards Alignment | `standards-alignment.csv` | Crosswalk to the DOJ memo, 31 CFR 1010.430, 1022.320, and 501.601, Fed. R. Civ. P. 37(e), NIST SP 800-92, and the Interagency Guidance on Third-Party Relationships (self-assessment, not a certification) |
| Lists | `lists.csv` | Dropdown values |

## Rules built in

| Rule | How the sheet applies it |
|---|---|
| Finding rating | Likelihood (1 to 5) x Impact (1 to 5). 15 or more Critical, 10 to 14 High, 5 to 9 Moderate, 4 or less Low |
| Due date limits | 30 days from issue for Critical, 90 for High, 180 for Moderate, 365 for Low; targets past the limit are flagged |
| Overall rating | Unsatisfactory if any Critical or 3 or more High; Needs improvement if any High or 3 or more Moderate; otherwise Satisfactory |
| Field coverage | Yes counts 1, Partial counts half; Tier 1 systems need 98% or more |
| Retention | Current setting must be at least the required period; shorter vendor settings need a Harborline copy or a written risk acceptance |
| Reconstruction | Any of the seven elements missing fails the action |

## Sample results (as of December 11, 2026)

| Measure | Result | Target |
|---|---|---|
| Overall rating | Needs improvement | Satisfactory |
| Reconstruction drill pass rate | 19 of 24 (79.2%) | 95% or more |
| Retention settings shorter than the schedule | 3 of 9 | 0 |
| Vendor log clause gaps | 8 of 28 | 0 |
| Median minutes to rebuild an action | 47 | Under 60 |

## Note on the CSV files

The CSVs hold calculated values, not formulas, as of the Dashboard date of December 11, 2026. Percentages appear as decimals (0.8 is 80%). Status and due dates depend on the as-of date. Use the Google Sheet or the .xlsx file to work with live formulas.
