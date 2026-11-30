# Policy Library Inventory and FAQ

*Prepared by Alexandra Sanchez | Portfolio sample template | November 2026*

**Portfolio sample notice:** Harborline Financial, Inc. and every document, owner, metric, and date here are fictional. This is not legal advice.

**Live Google Sheet:** [Policy Library Inventory and FAQ](https://docs.google.com/spreadsheets/d/1TwdpPYF9SF6ZuSZoVUcWKhSnpBiTy64_0X4miSSZ7R8/edit)

**Excel version:** `Policy_Library_Inventory.xlsx` (same tabs and formulas).

## What it does

The working inventory for the [Compliance Knowledge Base and Policy Library](../../06-policy-library-knowledge-base/compliance-knowledge-base-policy-library.md). It works out each document's review cycle, next review date, status, days overdue, and who an overdue review escalates to. It also tracks FAQs, change-in-law decisions, attestations, and search results, and rolls them up into a dashboard.

## Tabs (one CSV each)

| Tab | CSV | What is on it |
|---|---|---|
| Instructions | `instructions.csv` | How to use each tab, review cycles, and escalation rules |
| Dashboard | `dashboard.csv` | Library health: overdue rate, documents due soon, owners to reassign, FAQ status, search metrics, attestations, change-in-law timeliness, and KRIs |
| Policy Inventory | `policy-inventory.csv` | 33 documents (policies, standards, procedures, guides, job aids, and a form) with owner, tier, dates, and calculated status |
| FAQ | `faq.csv` | 15 FAQs, each linked to a source document and section, with search terms and review status |
| Change-in-Law Intake | `change-in-law-intake.csv` | Five sample changes with the decision, affected documents, and the 10-business-day check |
| Attestations | `attestations.csv` | Read-and-attest campaigns against a 95% target |
| Search Metrics | `search-metrics.csv` | Monthly search success and zero-result rates |
| Standards Alignment | `standards-alignment.csv` | Crosswalk to the DOJ ECCP (September 2024), ISO 30401 (public abstract), IAPP CIPM, and ISACA CRISC and COBIT (self-assessment, not a certification) |
| Lists | `lists.csv` | Dropdown values and controlled tags |

## Rules built in

| Rule | How the sheet applies it |
|---|---|
| **Review cycle** | Tier 1 every 12 months, Tier 2 every 24, Tier 3 every 36. Job aids and forms every 12 months whatever their tier |
| **Status** | Draft and Retired from the lifecycle; approved documents show Overdue, Due in 30 days, or Current |
| **Escalation** | 1 to 30 days overdue to the owner; 31 to 60 to the Chief Compliance Officer; more than 60 to the Policy Governance Committee |
| **Owner left** | Flags any document whose owner has left so it can be reassigned within 10 business days |
| **Change in law** | Decision on whether a change applies within 10 business days of receipt |

## Note on the CSV files

The CSVs hold calculated **values**, not formulas, as of the Dashboard date of November 30, 2026. Percentages appear as decimals (0.712 is 71.2%). Status and days overdue depend on the as-of date. Use the Google Sheet or the .xlsx file to work with live formulas.
