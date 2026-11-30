# Portfolio Sample: Compliance Knowledge Base and Policy Library

*Prepared by Alexandra Sanchez | November 2026 | Version 1*

**Portfolio sample notice:** This is a **portfolio sample using a fictional company**. Harborline Financial, Inc. and all names, documents, owners, metrics, and dates below are invented for illustration. Any resemblance to real organizations is coincidental. This document is not legal advice.

## Executive Summary

**Purpose:** one trusted place for compliance **policies, procedures, job aids, and FAQs**, with clear owners, regular reviews, and answers people can find.

**Scope:** 33 documents and 15 FAQs. The library is the **only source** for the Policy Assistant (Project 04).

- **Four document types** with templates and **controlled tags**. **Reviews by risk tier**; job aids **every year**.
- **Overdue reviews escalate** to the owner, the Chief Compliance Officer, then the Committee.
- **Change-in-law decisions within 10 business days.** Every FAQ **links to its source section**.

| Library health (as of Nov 30, 2026) | Result | Target |
|---|---|---|
| **Overdue reviews** | 🟥 **3 of 29 (10.3%)** | Under 5% |
| **Search success rate** | 🟩 **71.2%** (from 60.9% in June) | 70% |
| **Owners who have left** | 🟨 **2 documents** | 0 |
| **Change-in-law decisions on time** | 🟩 **5 of 5** | 100% |

**Decision for the Policy Governance Committee:** **approve the owner reassignment rule and yearly job aid reviews.**

**Top actions:**

1. **Reassign owners** of JA-FRD-002 and PRC-TPR-004 (Policy Office, Dec 7).
2. **Fix the job aid** that conflicts with its procedure and misled the AI assistant (Fraud Ops, Dec 11).
3. **Finish overdue reviews** of PRC-AML-006 and PRC-PRV-005 (owners, Dec 18).

## Contents

*Select any section below to jump to it.*

- [1. Author Note](#1-author-note)
- [2. Purpose and Scope](#2-purpose-and-scope)
- [3. Governance Model](#3-governance-model)
  - [3.1 Document Hierarchy](#31-document-hierarchy)
  - [3.2 Roles and Responsibilities](#32-roles-and-responsibilities)
- [4. Taxonomy and Tagging](#4-taxonomy-and-tagging)
- [5. Document Templates](#5-document-templates)
- [6. Version Control](#6-version-control)
- [7. Owners and Review Cycles](#7-owners-and-review-cycles)
- [8. Retirement and Archiving](#8-retirement-and-archiving)
- [9. Search and FAQ Design](#9-search-and-faq-design)
  - [9.1 Search](#91-search)
  - [9.2 FAQs](#92-faqs)
- [10. Change-in-Law Intake](#10-change-in-law-intake)
- [11. Training and Attestation Links](#11-training-and-attestation-links)
- [12. Metrics and KRIs](#12-metrics-and-kris)
- [13. Risk Register](#13-risk-register)
- [14. Quality Checks and Reporting](#14-quality-checks-and-reporting)
- [15. Current State of the Library](#15-current-state-of-the-library)
- [16. Standards Alignment](#16-standards-alignment)
  - [16.1 How I Used These Standards](#161-how-i-used-these-standards)
  - [16.2 Crosswalk](#162-crosswalk)
  - [16.3 Self-Assessment and Gaps Fixed](#163-self-assessment-and-gaps-fixed)
- [17. References](#17-references)

## 1. Author Note

This sample shows how I would **run a compliance policy library and knowledge base** so people can find the right answer and trust that it is current.

I have **trained and led analysts on new investigation procedures**. That work taught me that a procedure only helps if people can find it, understand it, and know it is the current version. A library with stale or conflicting documents creates errors that look like people problems but are really document problems.

The company is the same fictional fintech as my other samples, **Harborline Financial, Inc.** This library feeds the **Policy Assistant** in Project 04, and its review process is tested by **Compliance Testing** in Project 05 (test area U12).

The working tool is the [Policy Library Inventory and FAQ](https://docs.google.com/spreadsheets/d/1TwdpPYF9SF6ZuSZoVUcWKhSnpBiTy64_0X4miSSZ7R8/edit). It holds the inventory with review status formulas and overdue flags, the FAQ, a change-in-law intake log, attestations, search metrics, and a dashboard.

## 2. Purpose and Scope

**What the library is for:**

- Give employees **one place** to find what they must do and how.
- Make sure every document has an **owner, an approver, and a review date**.
- Show regulators, auditors, and the Committee that policies are **current, approved, and communicated**.
- Feed the **Policy Assistant** only with current, approved content.

**In scope:** policies, standards, procedures, job aids, forms, guides, and FAQs owned by Compliance, Legal, Security, Operations, and Support.

**Out of scope:** HR policies, contracts, and team working notes. Those may link to the library but are not managed in it.

## 3. Governance Model

### 3.1 Document Hierarchy

| Type | What it does | Approved by | Example |
|---|---|---|---|
| **Policy** | Says **what** we must do and **why**; sets principles and accountability | Board or Compliance Committee | POL-AML-001 AML Program Policy |
| **Standard** | Sets **specific, measurable requirements** that support a policy | Relevant committee | STD-ISC-002 Data Classification |
| **Procedure** | Says **how**, step by step, with roles and time limits | Chief Compliance Officer or delegate | PRC-PAY-002 Reg E Error Resolution |
| **Job aid, form, guide** | **Quick help** for one task; must match its procedure | Business owner | JA-SUP-011 Verifying caller identity |

**Rule:** a lower document **cannot contradict** a higher one. If it does, the higher one wins and the lower one is fixed within **10 business days**.

### 3.2 Roles and Responsibilities

| Role | Responsibilities | Line |
|---|---|---|
| **Document owner** | Writes and reviews the document on time; tells the Policy Office about process changes | First or second |
| **Approver** | Approves new documents and material changes | Per hierarchy |
| **Policy Office** | Runs the library, templates, tags, search, and FAQs; tracks reviews; reassigns owners | Second line |
| **Legal and Compliance reviewers** | Check legal accuracy of Tier 1 documents before approval | Second line |
| **Policy Governance Committee** | Sets library rules; receives overdue escalations; approves exceptions | Governance |
| **Compliance Testing** | Tests the review process twice a year (Project 05, U12) | Second line |
| **Internal Audit** | Audits the library as part of its plan | Third line |

## 4. Taxonomy and Tagging

Every document gets an **ID** and a fixed set of **tags** from controlled lists. Free-text tags are not allowed, so search and reports stay clean.

| Field | Values | Why it matters |
|---|---|---|
| **Doc ID** | Type prefix + domain + number, for example **PRC-AML-004** | Stable link that never changes, even when the title does |
| **Type** | Policy, Standard, Procedure, Job aid, Form, Guide | Sets the approver and template |
| **Domain** | AML and sanctions, Privacy, Payments, Fraud, Third-party risk, AI use, Complaints, Customer support, Information security, Records, Training, Ethics, Governance | Browsing, ownership reports |
| **Jurisdiction** | All, US federal, California, EU, US and EU | Lets Irish staff filter to what applies to them |
| **Audience** | All staff or named teams | Targets training and attestations |
| **Risk tier** | Tier 1, 2, or 3 | Sets the review cycle and Policy Assistant tier |
| **Regulation tags** | Citations such as **12 CFR 1005.11** or **GDPR Art. 12** | Connects change-in-law intake to affected documents |
| **Training module** | Module ID | Links the document to training (Section 11) |

## 5. Document Templates

Each type has a template. Every template starts with the same **first-page box**:

- **Doc ID, title, version, effective date, owner, approver, next review date.**
- **Who this applies to** and **what it replaces**.
- **Three-line summary** in plain language.

Then:

- **Policies:** purpose, scope, principles, roles, exceptions, related documents, regulatory references.
- **Procedures:** trigger, numbered steps with the role that does each, **time limits**, records to keep, escalation, related job aids.
- **Job aids:** one task, one page, screenshots allowed, link back to the procedure section.

**Writing rules:** short sentences, active voice, defined terms in a glossary, and **numbers written the way the rule says them** (for example, "10 business days," never just "10 days").

## 6. Version Control

- **One copy only.** The library is the single source. Copies saved elsewhere are not valid, and the footer says so.
- **Version numbers:** a **major** change (new requirement, new time limit, new role) moves 2.3 to 3.0 and needs approval and a new attestation. A **minor** change (typo, broken link, formatting) moves 2.3 to 2.4 and needs owner sign-off only.
- **Change log** at the end of every document: version, date, what changed, who approved.
- **Effective date** can be later than the approval date, so teams can train before the change goes live.
- **Prior versions** go to the archive and are **removed from search and from the Policy Assistant's index** the same day.

## 7. Owners and Review Cycles

| Document | Review cycle | Notes |
|---|---|---|
| **Tier 1** | Every 12 months | Legal deadlines, AML, privacy rights, fraud holds, complaints |
| **Tier 2** | Every 24 months | Supporting standards and procedures |
| **Tier 3** | Every 36 months | Guides and reference material |
| **Job aids and forms** | Every 12 months, any tier | Processes change faster than policies |

**A review can also be triggered early** by a change in law (Section 10), a test finding (Project 05), an AI assistant issue (Project 04), or a process or system change.

**Overdue escalation:**

- **1 to 30 days overdue:** reminder to the owner and the owner's manager.
- **31 to 60 days:** escalated to the **Chief Compliance Officer**.
- **More than 60 days:** reported to the **Policy Governance Committee** by name.

**Owner leaves Harborline:** the Policy Office reassigns the document **within 10 business days**. People Operations sends a list of leavers every week. This rule was added after Compliance Testing found documents past their review dates because their owners had left (issue CT-26-05, Project 05).

## 8. Retirement and Archiving

A document is **retired** when it is replaced, the process ends, or the law no longer applies.

1. The owner or the Policy Office proposes retirement with a reason.
2. The approver signs off.
3. The Policy Office moves it to the **archive**, removes it from **search and the Policy Assistant**, and adds a **redirect** to the replacement.
4. FAQs and job aids that point to it are updated or retired the same week.
5. Archived versions are kept under the **records retention schedule** (POL-REC-001), so we can show what rule applied on any past date.

**Check:** the inventory flags any **retired document that still gets views**, which usually means a broken link somewhere.

## 9. Search and FAQ Design

### 9.1 Search

- **Titles that match how people ask:** "Reg E error resolution," not "Payments Dispute Operating Standard."
- **Synonym list:** "dispute" finds error resolution; "DSAR" finds access requests; "hold" finds payment hold review.
- **Best bets:** for the 20 most common searches, the right document is pinned to the top.
- **Zero-result log:** every search with no results is reviewed monthly. Each one becomes a synonym, a new FAQ, or a gap for an owner to fill.

**Search success** means the user opened one of the **top five results** and did **not search again within two minutes**. It is a proxy, so I check it against FAQ views and help-channel questions.

### 9.2 FAQs

- **Sources:** the top searches, the help channel, Policy Assistant questions, and new-hire training questions.
- **Every answer** is two or three sentences and **links to the source document and section**.
- **Owner** is the owner of the source document.
- **Reviewed every 12 months** and **immediately** if the source document changes. The FAQ tab flags any FAQ whose source was reviewed after the FAQ was.

## 10. Change-in-Law Intake

**Sources we watch:** the Federal Register, CFPB, FinCEN, OFAC, the California Privacy Protection Agency, the EDPB and Ireland's Data Protection Commission, outside counsel alerts, and IAPP news. Internal changes, such as new products or new AI use cases, come in the same way.

1. **Log it** in the intake tab the day it arrives.
2. **Decide within 10 business days** whether it applies: Applies, Applies with no change needed, Does not apply, or Monitoring. Legal confirms Tier 1 decisions.
3. **List the affected documents** using the regulation tags.
4. **Set update dates** that land before the effective date, with time for training.
5. **Tell the other programs:** new test areas or triggers for Compliance Testing (Project 05) and new test prompts for the Policy Assistant (Project 04).
6. **Close** only when every affected document, FAQ, and training module is updated.

## 11. Training and Attestation Links

- Every Tier 1 policy and procedure lists a **training module**. New hires get the modules for their team before they get system access.
- **Yearly attestation:** all staff attest to the Code of Conduct and the Tier 1 policies that apply to them.
- **Material change attestation:** when a Tier 1 document gets a major version, the affected teams attest **within 30 days** of the effective date.
- **Target:** 95% completion within the window. Managers get a weekly list of who has not finished.
- **Confirming people can find policies:** the yearly attestation includes **two short questions** that ask staff to find a specific answer in the library. Wrong answers point us to search or FAQ gaps.

## 12. Metrics and KRIs

| KRI | Amber | Red | Nov 2026 |
|---|---|---|---|
| **Overdue rate** (approved documents) | 5% | 10% | 🟥 10.3% |
| **Tier 1 documents overdue** | 1 | 3 or more | 🟨 2 |
| **Overdue more than 60 days** | 1 | 2 or more | 🟨 1 |
| **Owners to reassign** | 1 | 3 or more | 🟨 2 |
| **Search success rate** | Under 70% | Under 60% | 🟩 71.2% |
| **Zero-result rate** | 5% | 8% | 🟩 4.7% |
| **Attestation campaigns below 95%** | 1 | 2 or more | 🟨 1 |
| **Change-in-law decisions late** | 1 | 2 or more | 🟩 0 |

I also track **views by document** over 90 days. Low views on a Tier 1 procedure can mean people do not know it exists. High views on a job aid can mean the procedure is too hard to use.

## 13. Risk Register

I score these risks on the same **5x5 scale** as my other samples (likelihood x impact). Residual scores assume the controls in this document are working.

| ID | Risk | Inherent | Main controls | Residual |
|---|---|---|---|---|
| **K1** | **Stale document** gives wrong legal time limits | 🟥 16 Critical (L4 x I4) | Tier-based reviews, escalation, change-in-law intake | 🟨 8 Moderate |
| **K2** | **Conflicting documents** (procedure vs job aid) | 🟧 12 High (L4 x I3) | Hierarchy rule, job aids reviewed yearly, link back to procedure | 🟨 6 Moderate |
| **K3** | **Retired version still used** or indexed | 🟧 12 High (L3 x I4) | Same-day removal from search and assistant, redirects, view flag | 🟩 4 Low |
| **K4** | **Owner leaves** and nobody reviews | 🟧 12 High (L4 x I3) | Weekly leaver list, 10-day reassignment | 🟩 4 Low |
| **K5** | **People cannot find** the right document | 🟧 12 High (L4 x I3) | Synonyms, best bets, FAQs, zero-result review | 🟨 6 Moderate |
| **K6** | **New law missed** | 🟧 10 High (L2 x I5) | Named sources, intake log, 10-day decision, Legal sign-off | 🟨 5 Moderate |

## 14. Quality Checks and Reporting

- **Monthly:** the Policy Office sends each owner their due and overdue list, and reviews zero-result searches.
- **Quarterly:** a **library health report** to the Policy Governance Committee: the dashboard, overdue documents by name, owner gaps, change-in-law status, search trends, and attestation results.
- **Quarterly spot check:** the Policy Office picks **five Tier 1 procedures** and checks that their job aids and FAQs match.
- **Twice a year:** Compliance Testing tests the review process (Project 05, U12).
- **Yearly:** the Committee reviews this governance model and the review cycles.

## 15. Current State of the Library

As of **November 30, 2026**, from the workbook:

- **33 documents:** 29 approved, 1 draft (the AI assistant QA procedure), 3 retired.
- **3 overdue:** PRC-AML-006 (10 days), PRC-PRV-005 (36 days, with the Chief Compliance Officer), and **JA-FRD-002 (81 days, at Committee)**. Two are Tier 1.
- **JA-FRD-002** is the payment hold job aid that **conflicts with its procedure**. The Policy Assistant picked it over the procedure in Project 04 (issue AI-05). Its owner has left Harborline.
- **2 due in the next 30 days:** POL-REC-001 and JA-PAY-004.
- **FAQs:** 14 approved, 1 overdue (data classification). **FAQ-PAY-002** replaced the old Reg E FAQ on Nov 27, after the Policy Assistant repeated the old one's wrong time unit (Project 04, AI-01). The old FAQ is retired.
- **Search:** success rate up from **60.9% in June to 71.2% in November** after synonyms and best bets went in, and zero-result searches down from **9.5% to 4.7%**.
- **Attestations:** the payment hold procedure campaign is at **86.7%** on its last day. Managers have the list.
- **FAQ coverage gap:** 9 approved Tier 1 documents have **no FAQ yet**. I would start with the Code of Conduct and the AML Program Policy, which get the most views.

## 16. Standards Alignment

### 16.1 How I Used These Standards

I checked this library against the **DOJ Criminal Division's Evaluation of Corporate Compliance Programs (ECCP)**, the **IAPP CIPM Body of Knowledge**, and the public description of **ISO 30401:2018** (knowledge management systems).

- This is my own **self-assessment crosswalk**. It is not a certification, an audit opinion, or a claim that the library is "compliant with" any of these documents.
- The ECCP is guidance that prosecutors use when evaluating a company's compliance program. It is not a checklist. I use it here as a **benchmark for program design**.
- **ISO 30401** is a paid standard. I read only the **public abstract** on iso.org, which says it "sets requirements and provides guidelines for establishing, implementing, maintaining, reviewing and improving an effective management system for knowledge management in organizations." I do not map to its clauses. ISO also lists the standard as **under revision**.

### 16.2 Crosswalk

| Standard and reference | What it says | Where this library covers it |
|---|---|---|
| **DOJ ECCP I.B Design** | Process for designing and updating policies, including "to address emerging risks, including those associated with the use of new technologies"; whether business units were consulted | Sections 3, 5, 6, and 10 |
| **DOJ ECCP I.B Comprehensiveness** | Policies that deal with the spectrum of risks, "including changes to the legal and regulatory landscape and the use of new technologies" | Sections 4 and 10 |
| **DOJ ECCP I.B Accessibility** | "Have the policies and procedures been published in a searchable format for easy reference? How does the company confirm that employees know how to access relevant policies? Does the company track access ..." | Sections 9, 11, and 12 |
| **DOJ ECCP I.B Responsibility for Operational Integration** | Who integrates policies; rollout that ensures understanding; reinforcement through internal controls | Sections 3.2, 7, and 11 |
| **DOJ ECCP I.C Training and Communications** | "periodic training and certification for all directors, officers, relevant employees" | Section 11 |
| **DOJ ECCP III.A Evolving Updates** | How often the company has "reviewed its compliance policies, procedures, and practices"; gap analysis | Sections 7, 14, and 15 |
| **IAPP CIPM II.A** | Create policies and processes across the privacy program life cycle | Sections 3, 5, and 6 |
| **IAPP CIPM II.C** | Metrics per audience; "track multiple jurisdictions for changes in privacy law to ensure continuous alignment" | Sections 10 and 12 |
| **IAPP CIPM II.D** | "Develop targeted employee, management and contractor trainings, and awareness activities" | Section 11 |
| **COBIT 2019 MEA03** Managed compliance with external requirements | Identify external requirements and confirm compliance | Section 10 |
| **ISACA CRISC Domain 3C** | KRIs, monitoring, and reporting | Sections 12 and 14 |
| **ISO 30401:2018** (public abstract only) | A management system for organizational knowledge that is established, maintained, reviewed, and improved | Sections 3, 7, 9, and 14 |

### 16.3 Self-Assessment and Gaps Fixed

I graded my first outline of this library against a 12-point rubric built from the sources above (0 = missing, 1 = partial, 2 = covered), then fixed the gaps before finishing.

| Rubric criterion | Main sources | Before | After |
|---|---|---|---|
| R1 Risk-based scope and prioritization | ECCP I.A; CRISC Domain 2 | 1 | 2 |
| R2 Roles, accountability, independence | IIA Three Lines Model; CIPM II.B | 2 | 2 |
| R3 Documented method and criteria | CIPM II.A; ECCP I.B Design | 2 | 2 |
| R4 Testing or review in practice | ECCP III.A; Project 05 testing | 1 | 2 |
| R5 Thresholds and decisions | CRISC Domain 1B | 1 | 2 |
| R6 Issues, root cause, remediation | ECCP III.C | 1 | 2 |
| R7 Metrics and KRIs | CRISC Domain 3C; CIPM II.C | 2 | 2 |
| R8 Reporting to governance | COBIT MEA01; ECCP III.A | 2 | 2 |
| R9 Change and continuous improvement | ECCP I.B Design; CIPM II.C | 2 | 2 |
| R10 Training and communication | ECCP I.C; CIPM II.D | 2 | 2 |
| R11 Data access, records, evidence | ECCP II.B; records schedule | 1 | 2 |
| R12 Accessibility, search, document life cycle | ECCP I.B Accessibility; ISO 30401 (abstract) | 1 | 2 |
| **Total** |  | **18 / 24** | **24 / 24** |

**Gaps I fixed:**

- **No risk register** for the library itself. Added Section 13.
- **No check that people can actually find policies** (ECCP I.B Accessibility). Added the attestation questions and view tracking in Sections 11 and 12.
- **No owner-leaver rule.** Added it to Section 7 after linking the library to test finding CT-26-05.
- **No spot check that job aids match procedures.** Added it to Section 14, after the Project 04 assistant error traced to a conflicting job aid.
- **Retired versions could stay in search.** Added same-day removal and the "retired but still viewed" flag (Sections 6 and 8).
- **No thresholds for KRIs.** Added amber and red levels in Section 12.

**Limit of this grade:** it measures whether the **design** covers each area. The library contents and metrics are fictional.

## 17. References

- U.S. Department of Justice, Criminal Division, [Evaluation of Corporate Compliance Programs (Updated September 2024)](https://www.justice.gov/criminal/criminal-fraud/page/file/937501/dl), Sections I.B, I.C, and III.A.
- IAPP, [CIPM Body of Knowledge, Version 4.2.0, effective Sept. 1, 2025](https://assets.contentstack.io/v3/assets/bltd4dd5b2d705252bc/blt39d7942c0a9a9f0f/CIPM_BoK_EBP.pdf), Domain II.
- ISO, [ISO 30401:2018 Knowledge management systems: Requirements](https://www.iso.org/standard/68683.html) (public page only).
- IIA, [The IIA's Three Lines Model (2020)](https://www.theiia.org/globalassets/site/communication/2020/three-lines-model-updated.pdf).
- ISACA, [CRISC Exam Content Outline](https://www.isaca.org/credentialing/crisc/crisc-exam-content-outline); [Defining Target Capability Levels in COBIT 2019](https://www.isaca.org/resources/news-and-trends/industry-news/2019/defining-target-capability-levels-in-cobit-2019-a-proposal-for-refinement) (MEA03 name).
