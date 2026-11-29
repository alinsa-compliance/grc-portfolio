# Vendor Privacy & Security Due Diligence Workbook

*Prepared by Alexandra Sanchez | Portfolio sample template | November 2026*

**Portfolio sample notice:** the sample answers describe a fictional company (Harborline Financial, Inc.) and a fictional vendor (Tidewell Software, Inc.). This is not legal advice.

**Live Google Sheet:** [Vendor Due Diligence Workbook](https://docs.google.com/spreadsheets/d/19WzvBcDLakVGSMFDHd2FjtxeV9tpiNxpnI6-tTYQoYM/edit)

**Excel version:** `Vendor_Due_Diligence_Workbook.xlsx` (same tabs and formulas; the heat map uses FILTER, so it needs Excel 365 or Google Sheets).

## What it does

A questionnaire you send to a vendor, scored the same way as the [Vendor Privacy & Security Risk Review](../../01-vendor-risk-review/vendor-privacy-security-risk-review.md). The vendor's answers feed domain scores, the domain scores suggest a likelihood for each risk, and the risk register drives the heat map and the one-page summary.

## Tabs (one CSV each)

| Tab | CSV | What is on it |
|---|---|---|
| Instructions | `instructions.csv` | How to fill it in, the scoring rules, score bands, and sources |
| Summary | `summary.csv` | One-screen view for the approval memo: questions answered, gaps, overall control strength, highest inherent and residual score, recommendation |
| Lists | `lists.csv` | Dropdown values (responses, evidence levels, treatments, owners) |
| Questionnaire | `questionnaire.csv` | 29 questions in 9 domains, mapped to NIST SP 1326 and CCPA or GDPR, with weight, response, evidence, and points |
| Domain Scores | `domain-scores.csv` | Control strength per domain and a suggested likelihood (1 to 5) |
| Risk Register | `risk-register.csv` | R1 to R9 with inherent and residual likelihood, impact, score, band, tolerance check, required approver, control owner, a key risk indicator with its red threshold, and the control test before go-live |
| Heat Map | `heat-map.csv` | 5x5 grids before and after treatment, with risk IDs in each cell |
| Standards Alignment | `standards-alignment.csv` | Crosswalk of the workbook to IAPP and ISACA domains (self-assessment, not a certification) |

## Scoring

- **Response:** Yes = 1, Partial = 0.5, No = 0. N/A rows are left out.
- **Evidence factor:** Verified = 1, Claimed = 0.75, None = 0.5.
- **Points earned** = weight x response x evidence factor.
- **Risk score** = likelihood x impact (1 to 25).

| Score | Band | What it means |
|---|---|---|
| 1 to 4 | Low | Accept. Risk owner (manager) signs. |
| 5 to 9 | Moderate | Accept with a named director-level owner. |
| 10 to 14 | High | Outside tolerance. Mitigate, or a VP signs off on the residual risk. |
| 15 to 25 | Critical | Outside appetite. Treat or reject. Only a time-limited CISO and CPO exception. |

## Note on the CSV files

The CSVs hold calculated **values**, not formulas, so you can read them on GitHub. Use the Google Sheet or the .xlsx file to work with live formulas.
