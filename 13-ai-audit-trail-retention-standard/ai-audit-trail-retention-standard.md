# Portfolio Sample: AI Audit Trail and Record-Retention Standard

*Prepared by Alexandra Sanchez | December 2026 | Version 1*

Portfolio sample notice: This is a portfolio sample using a fictional company. Harborline Financial, Inc., Lakeshore National Bank, Clearmark Analytics, Inc., Cobalt Ridge AI, Inc., Veridane ID, Inc., Ferrylane Automation, Inc., and all systems, fields, settings, holds, drill results, and dates below are invented for illustration. It is modeled on processes I designed and ran in prior compliance roles. The public laws, rules, and guidance are real and cited in Section 15. Any resemblance to real organizations or people is coincidental. This document is not legal advice.

## Executive Summary

This standard sets the records Harborline has to keep so that someone independent can rebuild what an AI system did, who told it to, and who approved it. That is what the December 3, 2026 DOJ memo expects. I also tested whether today's records meet that bar.

It covers the 6 AI systems that take or shape material actions (AI-01 to AI-05 and AI-08), their vendors, and the legal hold process. The drill ran December 7 to 9, 2026, on actions from September 1 to November 30. Results are as of December 11, 2026.

The overall rating is Needs improvement, with 1 High finding, 4 Moderate, and 1 Low.

In the mock reconstruction drill, an Internal Audit analyst rebuilt 19 of 24 sampled AI actions (79.2%) from records alone. The target is 95%. The breaks are in three places: vendor logs (Cobalt Ridge keeps chats 30 days), approvals given outside the workflow, and 3 retention settings that are shorter than the schedule. On the plus side, Harborline's own systems log well, and the median time to rebuild an action was 47 minutes.

| Standard results (as of Dec 11, 2026) | Result | Target |
|---|---|---|
| Reconstruction drill pass rate | 19 of 24 (79.2%) | 95% or more |
| Retention settings shorter than the schedule | 3 of 9 | 0 |
| Vendor log clause gaps | 8 of 28 | 0 |
| Legal holds that left out AI logs | 2 of 3 | 0 |
| Median minutes to rebuild an action | 47 | Under 60 |
| Open High or Critical findings | 1 | 0 |

I'm asking the AI Governance Committee to approve this standard (STD-REC-AI-01) under the records policy POL-REC-001, require the 16 evidence fields for every Tier 1 system by March 31, 2027, and make vendor log clauses a condition of any new or renewed AI contract.

The first three actions:

1. Get Cobalt Ridge chat logs into Harborline storage and amend the contract for retention, export, and preservation (RF-01, Vendor Management Lead, Mar 5, 2027).
2. Add AI logs to every legal hold notice and to the hold checklist (RF-03, Deputy General Counsel, Jan 29, 2027).
3. Move AI-05 approvals into the entry workflow and extend Ferrylane log retention to 7 years (RF-02, Controller, Feb 26, 2027).

## Contents

- [1. Author Note](#1-author-note)
- [2. What the DOJ Memo Expects of Records](#2-what-the-doj-memo-expects-of-records)
- [3. Scope and Definitions](#3-scope-and-definitions)
- [4. Required Evidence Fields](#4-required-evidence-fields)
- [5. Field Coverage by System](#5-field-coverage-by-system)
- [6. Retention Schedule](#6-retention-schedule)
- [7. Legal Holds](#7-legal-holds)
- [8. Vendor Log-Access Clauses](#8-vendor-log-access-clauses)
- [9. Worked Example: Mock Independent Reconstruction Drill](#9-worked-example-mock-independent-reconstruction-drill)
- [10. Findings](#10-findings)
- [11. Heat Map of Open Findings](#11-heat-map-of-open-findings)
- [12. Remediation and Validation](#12-remediation-and-validation)
- [13. KRIs and Reporting](#13-kris-and-reporting)
- [14. Standards Alignment](#14-standards-alignment)
- [15. References](#15-references)

## 1. Author Note

I wrote this to show how I would draft a records standard that can be tested: specific fields, specific periods tied to the rule behind them, vendor terms that make the records reachable, and a drill that shows whether it holds up.

It is modeled on processes I designed and ran in prior compliance roles, where I supported audit evidence collection, peer reviewed financial crimes investigation case files, reviewed third-party risk, and tracked issues to closure. I rebuilt it for a fictional company so I can show the method without using any real employer's or customer's details.

It follows the DOJ AI Compliance Program Readiness and Auditability Assessment (Project 11), where 2 of 10 actions could not be reconstructed (AF-02) and legal holds left out AI logs (AF-06). The test and drill records required by the AI Kill-Switch Playbook (Project 12) use the fields set here. Retention periods sit under the records policy POL-REC-001 from the policy library (Project 06), which already reflects OFAC's 10-year rule (Project 10).

The working file is the [AI Audit Trail and Retention Workbook](https://docs.google.com/spreadsheets/d/13iJQOLmmXVF3-EWfPA0FqAmizdoyR3ueaGZdog2vfu4/edit). It holds the field catalog, field coverage, the retention schedule, the legal hold log, vendor clauses, the drill, findings, a heat map, and a dashboard.

## 2. What the DOJ Memo Expects of Records

The memo comes back to records several times:

- Reconstruction: whether "independent personnel can reconstruct human involvement and material SI actions from available evidence, including across systems, tools, and third parties" (II.A.3).
- A reliable account: whether records "permit a reliable account of the human instructions, decisions, warnings, and actions surrounding SI use, and what the SI did" (Section I).
- Retention choices: where settings "such as zero data retention" limit records, prosecutors "should ask whether that choice was reasonable given the risks of the use and whether the company preserved other evidence."
- Preservation: whether "relevant evidence can be preserved when an investigation or preservation obligation arises" (II.A.3).
- Proportionality: reconstruction "does not necessarily require a complete explanation of internal model processing," and records are assessed in light of legal requirements, security, third parties, and provider limits.

So the standard doesn't ask Harborline to keep everything. It asks Harborline to keep enough to tell the story of each material action, for as long as the underlying business record has to be kept.

## 3. Scope and Definitions

- Material AI action: an action or recommendation by an AI system that moves money, changes a customer's access or account, shapes a BSA or sanctions decision, or changes a financial record. Every action by a Tier 1 system is material.
- AI record: the evidence fields in Section 4 for one material action, wherever they are stored, including at a vendor.
- Linked business record: the transaction, case, or account record the action affected. The AI record follows the linked record's retention period.
- Out of scope: Tier 3 systems that only advise employees (Policy Assistant, Regulatory Change Summarizer) keep a lighter log for 1 year (RS-07).

## 4. Required Evidence Fields

| ID | Field | Why it matters |
|---|---|---|
| EF-01 | Who or what triggered the action (user ID, event, or schedule) | Human involvement |
| EF-02 | Instruction or objective text | What the system was asked to do |
| EF-03 | System ID and environment | Which system acted |
| EF-04 | Model and version | What the system was at the time |
| EF-05 | Prompt or configuration version | The rules it was running under |
| EF-06 | Permission or limit used | What it was authorized to do |
| EF-07 | Input record references (IDs, not copies, where possible) | What it saw, with less data kept |
| EF-08 | Sources retrieved | What it relied on |
| EF-09 | Output or action, with transaction ID | What it did and where it landed |
| EF-10 | Timestamps in UTC, in sequence | Order of events |
| EF-11 | Human approval or override (who, when, decision, reason) | Human involvement |
| EF-12 | Warnings raised and to whom | Detection and escalation |
| EF-13 | Vendor request and response ID | Link to third-party records |
| EF-14 | Vendor retention reference | Where the vendor copy is and until when |
| EF-15 | Integrity protection (write-once storage or hash) | Records cannot be quietly changed |
| EF-16 | Link to case, incident, or legal hold | Findability when it matters |

System explanations: if a system produces its own explanation of an action, it is kept as EF-08 or EF-09 and labeled as system-generated. The memo says these "should be assessed against other available evidence," so they never replace EF-01 to EF-11.

## 5. Field Coverage by System

I checked each field for each system on a sample of November records. Yes means the field is captured for every action. Partial means some actions, or a vendor-only copy.

| System | Fields Yes | Partial | No | Coverage | Main gaps |
|---|---|---|---|---|---|
| AI-01 Harborline Shield | 16 | 0 | 0 | 100% |  |
| AI-02 Policy Assistant (Tier 3, lighter log) | 12 | 0 | 0 | 100% | 4 fields not required |
| AI-03 Alert Triage Agent | 15 | 1 | 0 | 96.9% | EF-05 missing before Oct 1 |
| AI-04 Support Chat Agent | 11 | 3 | 2 | 78.1% | EF-02, EF-07 at vendor only; EF-14, EF-15 missing |
| AI-05 Payout Reconciliation Agent | 13 | 2 | 1 | 87.5% | EF-11 outside workflow; EF-15 missing |
| AI-08 ID Verification | 15 | 1 | 0 | 96.9% | EF-04 liveness model version |

Coverage counts Partial as half. The Tier 1 target is 98% or more.

## 6. Retention Schedule

| ID | Record | Period | Basis | Current setting | Meets? |
|---|---|---|---|---|---|
| RS-01 | AI-03 records in alert and SAR decision files | 5 years | 31 CFR 1010.430(d); 1022.320(d) | 2 years (platform logs) | No |
| RS-02 | AI records tied to a sanctions alert or block | 10 years | 31 CFR 501.601 | Not in use yet | N/A |
| RS-03 | AI-05 entries, proposals, and approvals | 7 years | POL-REC-001 (accounting records) | 13 months (Ferrylane) | No |
| RS-04 | AI-04 chats and credits | 5 years | POL-REC-001 (customer transaction records) | 30 days (Cobalt Ridge) | No |
| RS-05 | AI-01 scores, reason codes, and holds | 5 years | 31 CFR 1010.430(d); POL-REC-001 | 5 years | Yes |
| RS-06 | AI-08 ID results | 5 years after account closes | Lakeshore program agreement | 5 years after closure | Yes |
| RS-07 | Tier 3 assistant logs | 1 year | Data minimization; Cal. Civ. Code 1798.100(c) | 1 year | Yes |
| RS-08 | Model, prompt, and permission versions | Life of system plus 5 years | POL-REC-001 | Kept indefinitely | Yes |
| RS-09 | Test, drill, and intervention records (Project 12) | 5 years | POL-REC-001 | 5 years | Yes |

The rule for short vendor settings: a vendor setting shorter than the schedule, including zero data retention, is allowed only if (1) Harborline keeps its own copy of the required fields, or (2) the AI Governance Committee signs a written risk acceptance that explains why the choice is reasonable for the use. Neither existed for AI-04.

On data minimization, EF-07 stores record IDs rather than copies, so AI records don't become a second store of customer data. Retention runs from the linked record, and deletion runs with it unless a hold applies.

## 7. Legal Holds

A hold is triggered by a subpoena or regulator request, litigation that is reasonably anticipated, an internal investigation into an AI incident, or a request from the partner bank tied to an exam. When a trigger fires, Legal issues the hold within 2 business days, and the hold checklist now names AI records and vendor logs for every system involved.

| Hold | Trigger | Issued in 2 business days? | AI logs in scope? | Vendors notified? |
|---|---|---|---|---|
| LH-26-04 | Employment claim (Oct 6) | Yes | No | No |
| LH-26-05 | Regulator information request (Nov 2) | Yes | No | No |
| LH-26-06 | INC-AI-26-02 internal review (Dec 2) | Yes | Yes | Yes |

What happened with the gap: Legal re-issued LH-26-04 and LH-26-05 on Dec 9 with AI logs added. For LH-26-05, AI-04 chats older than 30 days were already gone. Legal confirmed the request did not reach chat content, so no relevant evidence was lost, and documented that check.

## 8. Vendor Log-Access Clauses

These are the seven clauses I would want in every AI vendor contract. The 2023 Interagency Guidance on Third-Party Relationships expects contracts to cover data, audit rights, and support for investigations. The memo adds that a company's controls should address what it "depends on others to provide."

| Clause | Clearmark | Cobalt Ridge | Veridane | Ferrylane |
|---|---|---|---|---|
| C1 Keeps logs at least as long as our schedule | Yes | No | Yes | No |
| C2 Exports logs within 5 business days | Yes | No | Yes | Yes |
| C3 Preserves logs within 1 business day of a hold notice | Yes | No | Yes | No |
| C4 30 days' notice of model or feature changes | Yes | Yes | No | Yes |
| C5 Audit right or independent report | Yes | Yes | Yes | Yes |
| C6 Supports investigations (people and records) | Yes | No | Yes | Yes |
| C7 Retention settings documented and risk-accepted | Yes | No | Yes | Yes |
| Gaps | 0 | 5 | 1 | 2 |

## 9. Worked Example: Mock Independent Reconstruction Drill

Setup: Internal Audit picked 24 material actions at random (4 from each of the 6 systems) from September 1 to November 30. An analyst with no role in any system rebuilt each one from records only, checking seven elements: instruction, versions, inputs, action, permission, human decision, and third-party record. One missing element fails the action.

| System | Passed | Failed | Why |
|---|---|---|---|
| AI-01 | 4 of 4 | 0 |  |
| AI-02 | 4 of 4 | 0 |  |
| AI-03 | 3 of 4 | 1 | Prompt version not logged before Oct 1 |
| AI-04 | 2 of 4 | 2 | Both chats older than 30 days; purged at Cobalt Ridge |
| AI-05 | 3 of 4 | 1 | Approval given by direct message |
| AI-08 | 3 of 4 | 1 | Liveness model version not provided by Veridane |
| All 24 | 19 (79.2%) | 5 |  |

What it shows:

- The pattern is the same as in Project 11, with a bigger sample. The failures sit with vendors and with approvals made outside the system.
- The two AI-04 passes were both under 30 days old. Since Dec 7, chats are exported nightly to Harborline storage, so the next drill shouldn't fail on age.
- The median time was 47 minutes per action. The slowest, an AI-05 entry, took 2 hours 10 minutes because the analyst had to search chat history.

Going forward, Internal Audit runs the drill twice a year on 24 actions and reports results to the AI Governance Committee. A pass rate under 95% opens a finding.

## 10. Findings

| ID | Finding | Rating | Owner | Status |
|---|---|---|---|---|
| RF-01 | Cobalt Ridge keeps chats 30 days, with no export, preservation, or investigation clause and no risk acceptance | 12 High (L3 x I4) | Vendor Management Lead | Open, due Mar 5, 2027 |
| RF-02 | AI-05 approvals outside the workflow; Ferrylane logs kept 13 months against a 7-year schedule | 9 Moderate (L3 x I3) | Controller | Open, due Feb 26, 2027 |
| RF-03 | 2 of 3 legal holds left out AI logs | 8 Moderate (L2 x I4) | Deputy General Counsel | Open, due Jan 29, 2027 |
| RF-04 | AI-03 platform logs kept 2 years against 5; prompt version missing before Oct 1 | 6 Moderate (L2 x I3) | Director, Compliance Systems | Open, due Feb 12, 2027 |
| RF-05 | Veridane added a liveness model without notice and does not report its version | 6 Moderate (L2 x I3) | Vendor Management Lead | Open, due Mar 31, 2027 |
| RF-06 | AI-04 and AI-05 logs in editable storage | 4 Low (L2 x I2) | Director, Compliance Systems | Open, due Mar 31, 2027 |

Root cause across all six: AI systems were set up with the vendor's default logging and the business record's retention, and nobody owned the space between them. This standard gives that space an owner. The system owner owns the fields, Compliance Systems owns storage, Vendor Management owns the clauses, and Legal owns holds.

## 11. Heat Map of Open Findings

| Likelihood / Impact | 1 Minimal | 2 Minor | 3 Moderate | 4 Major | 5 Severe |
|---|---|---|---|---|---|
| 5 Almost certain | 5 | 10 | 15 | 20 | 25 |
| 4 Likely | 4 | 8 | 12 | 16 | 20 |
| 3 Possible | 3 | 6 | 9: RF-02 | 12: RF-01 | 15 |
| 2 Unlikely | 2 | 4: RF-06 | 6: RF-04, RF-05 | 8: RF-03 | 10 |
| 1 Rare | 1 | 2 | 3 | 4 | 5 |

Cell numbers are Likelihood x Impact scores. Bands: 1 to 4 Low, 5 to 9 Moderate, 10 to 14 High, 15 and up Critical.

## 12. Remediation and Validation

| Finding | Interim control (in place now) | Validation planned |
|---|---|---|
| RF-01 | Nightly export of AI-04 chats to Harborline write-once storage from Dec 7 | Contract amendment signed; next drill passes all AI-04 actions |
| RF-02 | Entries only posted by a person in the workflow (Project 12) | Sample 45 entries for EF-11; Ferrylane setting screenshot |
| RF-03 | Holds LH-26-04 and LH-26-05 re-issued Dec 9 with AI logs | Next 3 holds checked against the new checklist |

- The finding owner proposes the fix and Compliance Testing validates it. A finding closes only after I check the evidence myself.
- Due date limits are 30 days for Critical, 90 for High, 180 for Moderate, and 365 for Low. Later targets need Chief Compliance Officer approval.

## 13. KRIs and Reporting

| KRI | Amber at | Red at | Dec 11, 2026 |
|---|---|---|---|
| Reconstruction drill pass rate | Under 95% | Under 90% | 79.2% (Red) |
| Tier 1 systems under 98% field coverage | 1 | 2 | 2 (Red) |
| Retention settings shorter than the schedule | 1 | 2 | 3 (Red) |
| Vendor log clause gaps | 1 | 3 | 8 (Red) |
| Legal holds without AI logs (last 6 months) | 1 | 1 | 2 (Red) |
| Median minutes to rebuild an action | 60 | 120 | 47 (Green) |
| Open High or Critical findings | 1 | 3 | 1 (Amber) |

Why so much red: this is the first measurement against a new standard, so red is expected. The KRIs are there to show the gap closing. The first two should move with the nightly export and the contract amendment.

| Audience | Frequency | Content |
|---|---|---|
| System owners and Vendor Management | Monthly | Field coverage and clause status |
| AI Governance Committee | Monthly | KRIs, drill results, risk acceptances |
| Board Risk Committee | Quarterly | Drill pass rate and High findings |

## 14. Standards Alignment

This is my own self-assessment crosswalk. It is not a certification or a claim of compliance with any document.

| Standard and reference | What it says | Where this standard covers it |
|---|---|---|
| DOJ memo II.A.3 Monitoring and Records | Independent reconstruction across systems, tools, and third parties; preservation | Sections 4, 7, and 9 |
| DOJ memo Section I, principle 5 | Reliable account of instructions, decisions, warnings, and actions; zero data retention choices | Sections 2 and 6 |
| DOJ memo II.A.2 | Address dependencies on providers | Section 8 |
| DOJ ECCP II.B Data Resources and Access | Access to data for monitoring and testing | Sections 5 and 9 |
| 31 CFR 1010.430 and 1022.320(d) | 5-year retention of BSA records and SAR supporting documents | Section 6 (RS-01, RS-05) |
| 31 CFR 501.601 | 10-year retention of OFAC records | Section 6 (RS-02) |
| Fed. R. Civ. P. 37(e) | Consequences of failing to preserve electronically stored information | Section 7 |
| NIST SP 800-92 | Log management, retention, and protection | Sections 4 and 6 (EF-15) |
| Interagency Guidance on Third-Party Relationships (2023) | Contract terms on data, audit, and investigations | Section 8 |
| NIST AI RMF 1.0, GOVERN 1.6 and MANAGE 4 | Inventory and post-deployment monitoring and documentation | Sections 4 and 5 |

## 15. References

- U.S. Department of Justice, Office of the Attorney General, [Prosecutorial Considerations and Evaluation of Corporate Compliance Programs Involving Super Intelligence (December 3, 2026)](https://www.justice.gov/opa/media/1475421/dl?inline), Sections I and II.A.3.
- SCCE, [DOJ Issues Guidance on Evaluating Compliance Programs' Use of AI Tools (December 8, 2026)](https://www.corporatecompliance.org/news-and-insights/articles/doj-issues-guidance-evaluating-compliance-programs-use-ai-tools).
- U.S. Department of Justice, Criminal Division, [Evaluation of Corporate Compliance Programs (Updated September 2024)](https://www.justice.gov/criminal/criminal-fraud/page/file/937501/dl).
- [31 CFR 1010.430](https://www.ecfr.gov/current/title-31/section-1010.430), nature of records and retention period.
- [31 CFR 1022.320](https://www.ecfr.gov/current/title-31/section-1022.320), reports by money services businesses of suspicious transactions.
- [31 CFR 501.601](https://www.ecfr.gov/current/title-31/section-501.601), records and recordkeeping requirements.
- [Federal Rule of Civil Procedure 37](https://www.law.cornell.edu/rules/frcp/rule_37).
- NIST, [SP 800-92, Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final).
- [Interagency Guidance on Third-Party Relationships: Risk Management, 88 FR 37920 (June 9, 2023)](https://www.federalregister.gov/documents/2023/06/09/2023-12340/interagency-guidance-on-third-party-relationships-risk-management).
- NIST, [AI Risk Management Framework 1.0 (NIST AI 100-1)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf).
- [California Civil Code 1798.100](https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CIV&sectionNum=1798.100).
