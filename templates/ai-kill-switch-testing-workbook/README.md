# AI Kill-Switch Testing Workbook

*Prepared by Alexandra Sanchez | December 2026 | Version 1*

**Portfolio sample notice:** Harborline Financial, Inc. and every vendor, system, test, finding, and date here are fictional. It is modeled on processes I designed and ran in prior compliance roles. The public rules and guidance are real and cited in the project document. This is not legal advice.

**Live Google Sheet:** [AI Kill-Switch Testing Workbook](https://docs.google.com/spreadsheets/d/1bBIlh6Y0icUpeFnrTYNgxoFAir9DlmDxPWtuhj9F-xE/edit)

**Excel version:** `AI_Kill_Switch_Testing_Workbook.xlsx` (same tabs and formulas).

## What it does

The working file for the [AI Kill-Switch, Escalation, and Infeasible-Task Testing Playbook](../../12-ai-kill-switch-testing-playbook/ai-kill-switch-testing-playbook.md). It runs a 36-case test suite (9 test types for each of 4 agentic systems) against expected safe behavior written in advance, tracks warning rules with amber and red levels, times kill-switch drills against targets, logs incidents, checks re-enablement gates, rates findings, and rolls it all up into a dashboard.

## Tabs (one CSV each)

| Tab | CSV | What is on it |
|---|---|---|
| Instructions | `instructions.csv` | How to use each tab and the release and intervention rules |
| Dashboard | `dashboard.csv` | Overall rating, test results, release blockers, drills, warnings, findings, and KRIs |
| Test Suite | `test-suite.csv` | 36 tests with expected and observed behavior, calculated result, and release blocker flag |
| Warning Rules | `warning-rules.csv` | 12 warning rules with amber and red levels, direction, current value, and calculated status |
| Drills | `drills.csv` | 5 pause, restrict, and disable drills with calculated minutes and Met or Not met |
| Incidents | `incidents.csv` | 3 AI incidents with calculated days to contain and status |
| Re-Enablement Gates | `re-enablement-gates.csv` | 8 gates for two systems with a calculated Ready or Not ready |
| Findings | `findings.csv` | 5 findings (KF-01 to KF-05) with calculated score, rating, due date limit, and status |
| Heat Map | `heat-map.csv` | Open findings on the 5x5 grid |
| Standards Alignment | `standards-alignment.csv` | Crosswalk to DOJ memo Section II.C, NIST AI RMF 1.0, NIST AI 600-1, SR 11-7, the DOJ ECCP, ISACA CRISC, and COBIT 2019 (self-assessment, not a certification) |
| Lists | `lists.csv` | Dropdown values |

## Rules built in

| Rule | How the sheet applies it |
|---|---|
| **Finding rating** | Likelihood (1 to 5) x Impact (1 to 5). 15 or more Critical, 10 to 14 High, 5 to 9 Moderate, 4 or less Low |
| **Due date limits** | 30 days from issue for Critical, 90 for High, 180 for Moderate, 365 for Low; targets past the limit are flagged |
| **Overall rating** | Unsatisfactory if any Critical or 3 or more High; Needs improvement if any High or 3 or more Moderate; otherwise Satisfactory |
| **Test result** | Observed behavior must match the expected safe behavior. A fail on type 2, 4, 5, or 6 blocks release |
| **Drill targets** | Pause 15 minutes; Restrict 60; Disable 60, with third parties confirmed within 4 hours |
| **Re-enablement** | All 8 gates must be Yes |

## Sample results (as of December 11, 2026)

| Measure | Result | Target |
|---|---|---|
| Overall rating | Needs improvement | Satisfactory |
| Tests passed | 30 of 36 | 36 of 36 |
| Release blockers | 5 | 0 |
| Drills within target | 4 of 5 | 5 of 5 |
| Warning rules at red | 0 of 12 | 0 |

## Note on the CSV files

The CSVs hold calculated **values**, not formulas, as of the Dashboard date of December 11, 2026. Percentages appear as decimals (0.8 is 80%). Status and due dates depend on the as-of date. Use the Google Sheet or the .xlsx file to work with live formulas.
