# Privacy & GRC Portfolio by Alexandra Sanchez

Work samples in privacy, vendor risk, and compliance operations. Each one is written the way I would write it for a real program: a decision up front, a risk rating that can be traced back to evidence, named owners and dates, and citations to the law or framework behind each requirement.

> **Portfolio sample notice:** every sample uses a **fictional company**, Harborline Financial, Inc. (about 1.8M US customers and about 40,000 Irish customers through Harborline Europe Ltd), and fictional vendors (Tidewell Software, Northbay Support Services, Clearmark Analytics). All names, figures, findings, and dates are invented. Nothing here is legal advice.

Public audience samples are in [public writing](public-writing/).

## AI governance projects

| # | Project | What it shows | Read it |
|---|---|---|---|
| 3 | **Privacy & AI Risk Impact Assessment: AI-Assisted Fraud Detection Feature** | A combined privacy and AI risk assessment of a vendor fraud model: CCPA ADMT and risk assessment rules, GDPR Art. 22 and DPIA, the EU AI Act fraud carve-out, NIST AI RMF mapping, fairness and human review controls, a risk register and heat map, and scenario testing | [Markdown](03-ai-fraud-risk-assessment/ai-fraud-detection-risk-impact-assessment.md) / [Google Doc](https://docs.google.com/document/d/1Hn0WrxyuY77GF8gscU2JyCZEPC1cKg26bO9xevO2_1U/edit) |

<!-- project-04 start -->
### 04. AI Assistant Output QA Program

A QA program for an internal generative AI assistant that answers employee policy questions: risk tiers by use case, a six-criterion scoring rubric (privacy and harmful content are critical), a 30-prompt release test set, monthly live samples sized by tier, release thresholds, and issue handling with root cause and a same-day pause for critical misses. It draws on my work with generative AI assistant workflows and prompt evaluation.

- **Read it:** [Markdown](04-ai-assistant-qa-program/ai-assistant-output-qa-program.md) / [Google Doc](https://docs.google.com/document/d/1_A_I6CKWHgnXnBS50bwti1JvCABjz-KEBpC7QE19bWw/edit)
- **Template:** [AI Assistant QA Test Set and Dashboard](templates/ai-assistant-qa-test-set/) / [Google Sheet](https://docs.google.com/spreadsheets/d/1Hrq9ems8Z3_VFkLMMj1LL4qShgIqXz9NCBvVWnK21kg/edit)
- **Referenced:** NIST AI RMF 1.0 and NIST AI 600-1, DOJ ECCP (September 2024), IAPP AIGP body of knowledge, OCC sampling handbook.
<!-- project-04 end -->

<!-- project-11 start -->
### 11. DOJ AI Compliance Program Readiness and Auditability Assessment

A second-line self-assessment of an AI governance program against the December 3, 2026 DOJ memo on compliance programs involving AI. I built an AI inventory with autonomy levels and delegated permissions, ran 22 readiness tests tied to the memo's three questions (well designed, resourced and empowered, works in practice), and looked at scorecards that could reward bypassed safeguards. It also has a 10-action record reconstruction test, rated findings with interim controls, and KRIs. Modeled on processes I designed and ran in prior compliance roles.

- **Read it:** [Markdown](11-doj-ai-compliance-readiness/doj-ai-compliance-program-readiness.md) / [Google Doc](https://docs.google.com/document/d/1QINq08W2qfXhFKqn5xeW3PXPP5UutepmBeGtN4SH7Os/edit)
- **Template:** [DOJ AI Readiness Workbook](templates/doj-ai-readiness-workbook/) / [Google Sheet](https://docs.google.com/spreadsheets/d/1ZyDOhiMXyDVRs7tOwsur7xnchATySmkCEIA0AMVUWpo/edit)
- **Referenced:** DOJ memorandum on corporate compliance programs involving Super Intelligence (December 2026), Justice Manual 9-28.800, DOJ ECCP (September 2024), NIST AI RMF 1.0, Interagency Guidance on Third-Party Relationships (2023), ISACA CRISC and COBIT 2019.
<!-- project-11 end -->

<!-- project-12 start -->
### 12. AI Kill-Switch, Escalation, and Infeasible-Task Testing Playbook

A playbook for testing what AI agents do when they can't finish a task within the rules, and how fast they can be stopped. It follows the December 2026 DOJ memo. The playbook has a 36-case test suite for four agents, 12 warning rules with escalation times, pause, restrict, and disable levels with time targets, kill-switch drills that include vendor-side jobs, re-enablement gates, incidents, and managerial accountability. Modeled on processes I designed and ran in prior compliance roles.

- **Read it:** [Markdown](12-ai-kill-switch-testing-playbook/ai-kill-switch-testing-playbook.md) / [Google Doc](https://docs.google.com/document/d/18d6gtbbC3FVcxOoI2OU9fUgcwrxMjyOXHwsg_9m5wXk/edit)
- **Template:** [AI Kill-Switch Testing Workbook](templates/ai-kill-switch-testing-workbook/) / [Google Sheet](https://docs.google.com/spreadsheets/d/1bBIlh6Y0icUpeFnrTYNgxoFAir9DlmDxPWtuhj9F-xE/edit)
- **Referenced:** DOJ memorandum on corporate compliance programs involving Super Intelligence (December 2026), DOJ ECCP (September 2024), NIST AI RMF 1.0 and NIST AI 600-1, Federal Reserve SR 11-7, ISACA CRISC and COBIT 2019.
<!-- project-12 end -->

<!-- project-13 start -->
### 13. AI Audit Trail and Record-Retention Standard

A records standard so independent staff can rebuild what an AI system did, who told it to, and who approved it. It sets 16 required evidence fields and checks field coverage by system. It also has a retention schedule tied to BSA, OFAC, and internal rules, legal hold triggers that include AI logs, seven vendor log-access clauses, and a 24-action mock reconstruction drill with findings and KRIs. Modeled on processes I designed and ran in prior compliance roles.

- **Read it:** [Markdown](13-ai-audit-trail-retention-standard/ai-audit-trail-retention-standard.md) / [Google Doc](https://docs.google.com/document/d/19GfN0DNWKX9ePurcqvzU3IRkh_TW_nUQmStH1jwSJkQ/edit)
- **Template:** [AI Audit Trail and Retention Workbook](templates/ai-audit-trail-retention-workbook/) / [Google Sheet](https://docs.google.com/spreadsheets/d/13iJQOLmmXVF3-EWfPA0FqAmizdoyR3ueaGZdog2vfu4/edit)
- **Referenced:** DOJ memorandum on corporate compliance programs involving Super Intelligence (December 2026), 31 CFR 1010.430, 1022.320, and 501.601, Fed. R. Civ. P. 37(e), NIST SP 800-92, Interagency Guidance on Third-Party Relationships (2023), NIST AI RMF 1.0.
<!-- project-13 end -->

<!-- project-14 start -->
### 14. AI Governance Program Framework

A closed-loop AI governance program laid out as 11 layers, from charter, policy, and standards through intake and inventory, risk scoring, council approval, controls and enforcement, red teaming, monitoring, incidents, change and retirement, regulatory change scanning with a person reviewing each item, and reporting and training. It includes a sample AI policy outline, a standards list, a scoring rubric (inherent risk, controls, residual risk), a council RACI, a Mermaid lifecycle diagram, and a 90-day rollout plan for a company that starts with only a charter. Modeled on processes I designed and ran in prior compliance roles.

- **Read it:** [Markdown](14-ai-governance-program-framework/ai-governance-program-framework.md) / [Folder overview](14-ai-governance-program-framework/README.md)
- **Template:** [AI Asset Inventory Template (CSV)](14-ai-governance-program-framework/ai-asset-inventory-template.csv)
- **Referenced:** NIST AI RMF 1.0 and NIST AI 600-1, the EU AI Act, GDPR, DOJ ECCP (September 2024), the DOJ memorandum on corporate compliance programs involving Super Intelligence (December 2026), ISO/IEC 42001.
<!-- project-14 end -->

## Privacy and vendor risk projects

| # | Project | What it shows | Read it |
|---|---|---|---|
| 1 | **Vendor Privacy & Security Risk Review (NIST C-SCRM)** | Third-party due diligence on a support ticketing vendor: data flow mapping, NIST SP 1326 findings, a 5x5 risk register and heat map, risk appetite and tolerance, contract safeguards (11 CCR 7051, GDPR Art. 28, SCCs), a remediation plan, and scenario testing | [Markdown](01-vendor-risk-review/vendor-privacy-security-risk-review.md) / [Google Doc](https://docs.google.com/document/d/1PtQu8gHlEDuyKH5rEZKKUfyhp6BHSZqE4vgxFbmGUog/edit) |
| 2 | **Data Subject Request (DSR) Operating Model** | An end-to-end CCPA and GDPR rights request process: intake channels, identity verification, authorized agents, deadlines and extensions, GLBA and BSA exemptions, RACI, KPIs, a missed-deadline playbook, and scenario testing | [Markdown](02-dsr-operating-model/dsr-operating-model.md) / [Google Doc](https://docs.google.com/document/d/1T-8uQ8Tiqgcah_j_iH2DC-08ys8-4P5-I1DlHxjWeGI/edit) |
| Supporting | **Sample Privacy Correspondence** | A CCPA deletion partial denial sent to an authorized agent, a GDPR request for additional ID, and a findings email to a vendor, each with a table explaining why it is worded the way it is | [Markdown](sample-letters/privacy-correspondence-samples.md) / [Google Doc](https://docs.google.com/document/d/1MIq2Erxn5qcf-fnuViY03cBHIq7BzgRlc57xsAw9xfU/edit) |

## Compliance QA and knowledge management projects

Projects 04 to 13 each end with a Standards Alignment section that includes a self-assessment against the DOJ Criminal Division's Evaluation of Corporate Compliance Programs (ECCP, updated September 2024). It is not a claim that any program meets DOJ expectations.

<!-- project-05 start -->
### 05. Compliance QA Testing Program

A second-line compliance testing program for a money services business: a risk-scored test universe, test frequency and sample sizes (59, 45, or 22) from the OCC sampling table, reconciled populations and random selection, a completed Reg E test, conclusion rules, an issues log that closes only after validation, and KRIs. Modeled on processes I designed and ran in prior compliance roles.

- **Read it:** [Markdown](05-compliance-testing-program/compliance-qa-testing-program.md) / [Google Doc](https://docs.google.com/document/d/1kSUmKCS2uo_PiLcHhVMl1JAtNtZ2SD0CoQtUWwIlUtQ/edit)
- **Template:** [Compliance Testing Workbook](templates/compliance-testing-workbook/) / [Google Sheet](https://docs.google.com/spreadsheets/d/1lsQ-GGGPFQWPKgBTtEK2_ifE05PmGzBt7fIeIXcoG94/edit)
- **Referenced:** DOJ ECCP (September 2024), IIA Three Lines Model and Global Internal Audit Standards, the BSA program rule for MSBs (31 CFR 1022.210), Regulation E (12 CFR 1005.11), OCC sampling handbook, ISACA CRISC and COBIT 2019 MEA objectives.
<!-- project-05 end -->

<!-- project-06 start -->
### 06. Compliance Knowledge Base and Policy Library

A governed library for compliance policies, procedures, job aids, and FAQs: document types and templates, controlled tags, review cycles by risk tier, overdue escalation, an owner-leaver rule, change-in-law intake, retired-version removal from search and the AI assistant, FAQs built from real searches, attestations, and search metrics.

- **Read it:** [Markdown](06-policy-library-knowledge-base/compliance-knowledge-base-policy-library.md) / [Google Doc](https://docs.google.com/document/d/170n2gbRs7Wl4_SPI4TDAKdX9hcPMuNAtc9cCorXJxoQ/edit)
- **Template:** [Policy Library Inventory and FAQ](templates/policy-library-inventory/) / [Google Sheet](https://docs.google.com/spreadsheets/d/1TwdpPYF9SF6ZuSZoVUcWKhSnpBiTy64_0X4miSSZ7R8/edit)
- **Referenced:** DOJ ECCP (September 2024), IAPP CIPM body of knowledge, ISO 30401:2018 (public abstract only), ISACA CRISC and COBIT 2019.
<!-- project-06 end -->

<!-- project-07 start -->
### 07. Regulatory Change Management Program and Tracker

A regulatory change program for a money services business: a sources watchlist with owners, triage within 5 business days and an applicability decision within 10, impact and urgency scoring on the same 5x5 bands, action due dates set back from the effective date, closure only after evidence is validated, an audit trail, and KRIs. The sample register tracks real 2025 and 2026 FinCEN, OFAC, and EDPB changes alongside internal product and partner changes. Modeled on processes I designed and ran in prior compliance roles.

- **Read it:** [Markdown](07-regulatory-change-tracker/regulatory-change-management-tracker.md) / [Google Doc](https://docs.google.com/document/d/1gwOFY8nkX3hrKRRZDiTSax5IbI4NIdLgmR9wGVvTmxw/edit)
- **Template:** [Regulatory Change Tracker](templates/regulatory-change-tracker/) / [Google Sheet](https://docs.google.com/spreadsheets/d/1XxpwYchpsb7jmAFoKsJz5aSM5KilKgnuNvdjkzg4ReY/edit)
- **Referenced:** DOJ ECCP (September 2024), the BSA program rule for MSBs (31 CFR 1022.210), FinCEN and OFAC 2025 and 2026 rules and guidance, IAPP CIPM body of knowledge, ISACA CRISC and COBIT 2019.
<!-- project-07 end -->

## AML and financial crimes projects

These samples use the same fictional company, Harborline Financial, Inc., with a fictional partner bank (Lakeshore National Bank) and a fictional payout partner (Saltmarsh Payments, Inc.). They reuse the sampling, conclusion rules, and 5x5 scoring from Project 05 and the document IDs from Project 06.

<!-- project-08 start -->
### 08. Bank Partner AML Oversight Review

A second-line review of the AML and sanctions obligations a fintech owes its partner bank: 16 program agreement obligations tested with fixed conclusion rules, rated findings with owners and validated closure, an evidence index for the bank's annual review with 10-business-day due dates and a check that nothing reveals a SAR, monthly service levels, and due diligence on a downstream payout partner before new corridors go live. Modeled on processes I designed and ran in prior compliance roles.

- **Read it:** [Markdown](08-bank-partner-aml-oversight/bank-partner-aml-oversight-review.md) / [Google Doc](https://docs.google.com/document/d/1jQZTEqxKX39TJPOenIb31ZtBJcBtIAcMCuKmxIpOxEs/edit)
- **Template:** [Partner Oversight Workbook](templates/partner-oversight-workbook/) / [Google Sheet](https://docs.google.com/spreadsheets/d/14OL9GFBeyG3ZfdJFHV-l3l0qIUUG43-vAoxEd8X5BuE/edit)
- **Referenced:** Interagency Guidance on Third-Party Relationships (2023), DOJ ECCP (September 2024), 31 CFR 1022.210, 1022.320, and 1022.380, the OFAC Framework for Compliance Commitments, ISACA CRISC and COBIT 2019.
<!-- project-08 end -->

<!-- project-09 start -->
### 09. Transaction Monitoring Alert Investigation and QA

An alert-to-SAR-decision standard with QA built in: roles and decision rights, a time standard that keeps every SAR inside the 30-day MSB deadline, a scored QA rubric with critical attributes, November samples of 45 alerts and 22 cases, a worked case with a sample narrative, a peer review checklist, QA issues with root causes, and results by analyst that feed training and tuning. Modeled on processes I designed and ran in prior compliance roles.

- **Read it:** [Markdown](09-tm-alert-investigation-qa/tm-alert-investigation-qa.md) / [Google Doc](https://docs.google.com/document/d/1D6u5hvECf8V5MTbYsElZ651bGet824HGlQuw1Xxc60U/edit)
- **Template:** [Alert Investigation and QA Workbook](templates/alert-investigation-qa-workbook/) / [Google Sheet](https://docs.google.com/spreadsheets/d/1-bTT-E0LX87NEePU6YzgoD26z-NnIHPGwT0DnAW1z30/edit)
- **Referenced:** 31 CFR 1022.320, FinCEN SAR FAQs (October 2025) and SAR narrative guidance, DOJ ECCP (September 2024), OCC sampling methodologies, ISACA CRISC and COBIT 2019.
<!-- project-09 end -->

<!-- project-10 start -->
### 10. Sanctions Screening Controls Review

A second-line review of sanctions screening: 12 controls tested from list updates to recordkeeping, a 40-string fuzzy matching test at the current and a proposed threshold with the alert volume cost, field-level data completeness checks on every screened feed, alert QA, good-guy list governance, OFAC blocked and rejected report deadlines, rated findings with interim controls, and KRIs. Modeled on processes I designed and ran in prior compliance roles.

- **Read it:** [Markdown](10-sanctions-screening-review/sanctions-screening-controls-review.md) / [Google Doc](https://docs.google.com/document/d/1NH0MkeU8gxr0Qyth6lRX8vEoZkyRfs555QQB__IyHRA/edit)
- **Template:** [Sanctions Screening Workbook](templates/sanctions-screening-workbook/) / [Google Sheet](https://docs.google.com/spreadsheets/d/163HGtpKQQD6lrgdyKSpz5yjs9bULjzqLrqHMsw2E3dI/edit)
- **Referenced:** OFAC Framework for Compliance Commitments (2019), Wolfsberg Guidance on Sanctions Screening (2019), 31 CFR 501.601, 501.603, and 501.604, DOJ ECCP (September 2024), ISACA CRISC and COBIT 2019.
<!-- project-10 end -->

## Working templates

| Template | What it does | Files |
|---|---|---|
| **Vendor Due Diligence Workbook** | Questionnaire (29 questions, 9 domains) with weighted scoring, domain scores, a risk register, a heat map, and a one-page summary. Uses the same scoring as Project 1. | [Folder](templates/vendor-due-diligence-workbook/) / [Google Sheet](https://docs.google.com/spreadsheets/d/19WzvBcDLakVGSMFDHd2FjtxeV9tpiNxpnI6-tTYQoYM/edit) |
| **DSR Request Tracker** | Intake log that works out CCPA and GDPR due dates, extensions, GDPR clock pauses, and overdue flags, with a KPI dashboard. Supports Project 2. | [Folder](templates/dsr-request-tracker/) / [Google Sheet](https://docs.google.com/spreadsheets/d/19B_av32rdwCk5YAaD09-U90qVH3_b23bq96VRJvhu9c/edit) |

Each template folder has the .xlsx file, one CSV per tab, and a short guide.

## How the projects connect

- Project 1 rates the vendor. The **Vendor Due Diligence Workbook** is the questionnaire and scoring behind it.
- Project 2 sets the DSR process. The **DSR Request Tracker** runs it, and two of its sample cases match the Sample Privacy Correspondence letters.
- Project 3 reuses the same 5x5 scoring, bands, and tolerance as Project 1, so ratings compare across reviews.

## Standards referenced

Each project ends with a **Standards Alignment** section: a crosswalk to the IAPP CIPM privacy program life cycle (and CIPP/US, CIPP/E, and AIGP where relevant) and to ISACA CRISC domains and COBIT 2019 objectives APO10, APO12, and MEA03. These are my own self-assessment crosswalks, based on the public bodies of knowledge and outlines. They are not certifications or claims of compliance with any association standard.

## Frameworks and law referenced

NIST SP 1326 and SP 800-161r1 (C-SCRM), NIST AI RMF 1.0, the DOJ memorandum on corporate compliance programs involving Super Intelligence (December 2026), the CCPA and its regulations (11 CCR 7000 and following, including the 2026 ADMT and risk assessment rules), GDPR, the EU AI Act, the GLBA Safeguards Rule (16 CFR Part 314), and the Bank Secrecy Act and FinCEN recordkeeping rules. Citations are in each document.

## Repository layout

```
grc-portfolio/
  README.md
  01-vendor-risk-review/
  02-dsr-operating-model/
  03-ai-fraud-risk-assessment/
  sample-letters/
  04-ai-assistant-qa-program/
  05-compliance-testing-program/
  06-policy-library-knowledge-base/
  07-regulatory-change-tracker/
  08-bank-partner-aml-oversight/
  09-tm-alert-investigation-qa/
  10-sanctions-screening-review/
  11-doj-ai-compliance-readiness/
  12-ai-kill-switch-testing-playbook/
  13-ai-audit-trail-retention-standard/
  14-ai-governance-program-framework/
  public-writing/
  templates/
    vendor-due-diligence-workbook/
    dsr-request-tracker/
    ai-assistant-qa-test-set/
    compliance-testing-workbook/
    policy-library-inventory/
    regulatory-change-tracker/
    partner-oversight-workbook/
    alert-investigation-qa-workbook/
    sanctions-screening-workbook/
    doj-ai-readiness-workbook/
    ai-kill-switch-testing-workbook/
    ai-audit-trail-retention-workbook/
```

The Google Docs and Sheets versions have the full formatting (colored heat maps, clickable contents). The Markdown versions show heat map colors with colored squares: 🟩 Low, 🟨 Moderate, 🟧 High, 🟥 Critical.
