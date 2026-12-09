# Partner Oversight Workbook

*Prepared by Alexandra Sanchez | Portfolio sample template | December 2026*

**Portfolio sample notice:** Harborline Financial, Inc., Lakeshore National Bank, Saltmarsh Payments, Inc., the program agreement, and every obligation, test, finding, and date here are fictional. The public rules and guidance are real and cited in the project document. This is not legal advice.

**Live Google Sheet:** [Partner Oversight Workbook](https://docs.google.com/spreadsheets/d/14OL9GFBeyG3ZfdJFHV-l3l0qIUUG43-vAoxEd8X5BuE/edit)

**Excel version:** `Partner_Oversight_Workbook.xlsx` (same tabs and formulas).

## What it does

The working file for the [Bank Partner AML Oversight Review](../../08-bank-partner-aml-oversight/bank-partner-aml-oversight-review.md). It tests each AML obligation in a partner bank program agreement, rates findings and tracks them to validated closure, logs every evidence request from the bank or its examiners with a 10-business-day due date, tracks monthly service levels, checks a downstream payout partner before new corridors go live, and rolls it all up into an overall rating, KRIs, and a heat map.

## Tabs (one CSV each)

| Tab | CSV | What is on it |
|---|---|---|
| Instructions | `instructions.csv` | How to use each tab, conclusion rules, sample sizes, rating bands, and the overall rating rule |
| Dashboard | `dashboard.csv` | Overall rating, conclusions, findings by rating and status, evidence timeliness, service levels, partner readiness, and KRIs with amber and red levels |
| Obligations Review | `obligations-review.csv` | 16 obligations (O-01 to O-16) with test, population, sample, exceptions, overrides with reasons, and calculated conclusions |
| Findings | `findings.csv` | 7 findings (F-01 to F-07) with likelihood, impact, owner, action, validation, and calculated score, rating, due date limit, and status |
| Evidence Index | `evidence-index.csv` | 24 requests (E-01 to E-24) across three rounds with calculated due dates, status, and business days late |
| SLA Metrics | `sla-metrics.csv` | Six monthly service levels for June to November 2026 |
| Partner Due Diligence | `partner-due-diligence.csv` | 15-item checklist (DD-01 to DD-15) for Saltmarsh Payments' three new corridors |
| Heat Map | `heat-map.csv` | Open findings by likelihood and impact on the 5x5 grid |
| Standards Alignment | `standards-alignment.csv` | Crosswalk to the Interagency Guidance on Third-Party Relationships, the DOJ ECCP (September 2024), 31 CFR 1022.210, 1022.320, and 1022.380, the OFAC Framework, and ISACA CRISC and COBIT (self-assessment, not a certification) |
| Holidays | `holidays.csv` | US federal holidays for 2025 to 2027, used for business-day due dates |
| Lists | `lists.csv` | Dropdown values |

## Rules built in

| Rule | How the sheet applies it |
|---|---|
| **Conclusions** | 0 exceptions Effective; 1 or 2 Needs improvement; 3 or more Ineffective. Overrides need a written reason |
| **Finding rating** | Likelihood (1 to 5) x Impact (1 to 5). 15 or more Critical, 10 to 14 High, 5 to 9 Moderate, 4 or less Low |
| **Due date limits** | 30 days from issue for Critical, 90 for High, 180 for Moderate, 365 for Low; targets past the limit are flagged |
| **Closure** | Closed only after Partner Oversight validates the evidence |
| **Evidence requests** | Due 10 business days after the request; no SAR or information that would reveal one is ever sent (31 CFR 1022.320(d)) |
| **Overall rating** | Unsatisfactory if any Critical or 3 or more High; Needs improvement if any High or 3 or more Moderate; otherwise Satisfactory |
| **Go-live** | New corridors launch only when every due diligence item is Satisfactory |

## Sample results (as of December 4, 2026)

| Measure | Result | Target |
|---|---|---|
| Overall rating | Needs improvement | Satisfactory |
| Obligations rated Ineffective | 2 of 16 | 0 |
| Open High or Critical findings | 2 | 0 |
| Evidence sent on time | 21 of 23 (91.3%) | 100% |
| Saltmarsh go-live readiness | Not ready (2 gaps, 3 pending) | Ready |

## Note on the CSV files

The CSVs hold calculated **values**, not formulas, as of the Dashboard date of December 4, 2026. Percentages appear as decimals (0.913 is 91.3%). Status and day counts depend on the as-of date. Use the Google Sheet or the .xlsx file to work with live formulas.
