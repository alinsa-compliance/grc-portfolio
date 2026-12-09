# Portfolio Sample: Bank Partner AML Oversight Review

*Prepared by Alexandra Sanchez | December 2026 | Version 1*

**Portfolio sample notice:** This is a **portfolio sample using a fictional company**. Harborline Financial, Inc., Lakeshore National Bank, Saltmarsh Payments, Inc., the program agreement, and all names, tests, findings, metrics, and dates below are invented for illustration. The public laws, rules, and guidance are real and cited in Section 17. Any resemblance to real organizations is coincidental. This document is not legal advice.

## Executive Summary

**Purpose:** show, with evidence, whether Harborline meets the **AML and sanctions obligations it owes its partner bank**, Lakeshore National Bank, and whether its own payout partner is ready for **three new corridors**.

**Scope:** the 16 AML obligations in Schedule C of the Lakeshore program agreement, tested for **June 1 to November 30, 2026**, plus a due diligence refresh of **Saltmarsh Payments, Inc.** before its new corridors go live on **January 11, 2027**.

- **Overall rating: Needs improvement.** 8 obligations Effective, 6 Needs improvement, 2 Ineffective. No Critical findings.
- **Two High findings:** returned payouts from Saltmarsh were **missing from transaction monitoring** for two months, and **3 of 22 sampled referrals** to the bank went out after the 5-business-day limit.
- **Evidence for the bank's annual review:** 21 of 23 items sent on time. Nothing that would reveal a SAR was shared.
- **Saltmarsh is not ready for go-live:** 10 of 15 due diligence items Satisfactory, 2 gaps, 3 pending.

| Oversight results (as of Dec 4, 2026) | Result | Target |
|---|---|---|
| **Obligations rated Ineffective** | 🟨 **2 of 16** | 0 |
| **Open High or Critical findings** | 🟨 **2** | 0 |
| **Evidence sent within 10 business days** | 🟨 **21 of 23 (91.3%)** | 100% |
| **Referrals to the bank within 5 business days** | 🟨 **57 of 60 (95.0%)** | 100% |
| **Saltmarsh go-live readiness** | 🟥 **Not ready** (5 items open) | Ready by Dec 28 |

**Decision for the Compliance Committee:** **accept the Needs improvement rating and the remediation dates, and hold the Saltmarsh corridor launch until all 15 due diligence items are Satisfactory and Lakeshore has approved in writing.**

**Top actions:**

1. **Fix the returned-payout mapping and add a record-count check** for every partner file (F-01, Director, Compliance Systems, Jan 8, 2027).
2. **Move bank referrals into a tracker** with due dates, daily aging, and a named backup (F-02, FIU Manager, Jan 29, 2027).
3. **Close the 5 open Saltmarsh items** and send the full file to Lakeshore (F-03, Partner Oversight Lead, Dec 18).

## Contents

*Select any section below to jump to it.*

- [1. Author Note](#1-author-note)
- [2. The Partner Program](#2-the-partner-program)
- [3. Why the Bank Oversees Harborline](#3-why-the-bank-oversees-harborline)
- [4. Review Scope, Period, and Method](#4-review-scope-period-and-method)
- [5. Rating Rules](#5-rating-rules)
- [6. Results by Obligation](#6-results-by-obligation)
- [7. Findings](#7-findings)
- [8. Worked Example: Testing Referrals to the Bank](#8-worked-example-testing-referrals-to-the-bank)
- [9. Service Level Metrics](#9-service-level-metrics)
- [10. Evidence for the Bank and Its Examiners](#10-evidence-for-the-bank-and-its-examiners)
- [11. Downstream Partner: Saltmarsh Payments](#11-downstream-partner-saltmarsh-payments)
- [12. Heat Map of Open Findings](#12-heat-map-of-open-findings)
- [13. Remediation and Validation](#13-remediation-and-validation)
- [14. KRIs and Reporting](#14-kris-and-reporting)
- [15. Risk Register](#15-risk-register)
- [16. Standards Alignment](#16-standards-alignment)
  - [16.1 How I Used These Standards](#161-how-i-used-these-standards)
  - [16.2 Crosswalk](#162-crosswalk)
  - [16.3 Self-Assessment and Gaps Fixed](#163-self-assessment-and-gaps-fixed)
- [17. References](#17-references)

## 1. Author Note

This sample shows how I would run **second-line oversight of a bank partnership**: test what the program agreement promises, keep the evidence ready before the bank asks, and push the same discipline down to our own partners.

It is modeled on processes I designed and ran in prior compliance roles, where I worked on **bank-partner oversight and exam evidence**, ran **control testing and risk ratings**, and tracked **issues to closure** with KRIs and dashboards. I rebuilt it for a fictional company so I can show the method without using any real employer's details.

The company is the same fictional fintech as my other samples, **Harborline Financial, Inc.** The review uses the testing method and sample sizes from the **Compliance QA Testing Program (Project 05)**, the document IDs from the **policy library (Project 06)**, and the corridor change logged in the **Regulatory Change Tracker (Project 07, RC-26-06)**.

The working tool is the [Partner Oversight Workbook](https://docs.google.com/spreadsheets/d/14OL9GFBeyG3ZfdJFHV-l3l0qIUUG43-vAoxEd8X5BuE/edit). It holds the obligation tests, findings, the evidence index, monthly service levels, the Saltmarsh due diligence checklist, a heat map, and a dashboard.

## 2. The Partner Program

Harborline is a **money services business (MSB)** with about 1.8 million US customers. **Lakeshore National Bank** issues the Harborline debit card and holds customer funds. **Saltmarsh Payments, Inc.** is a licensed money transmitter that pays out Harborline's international transfers.

| Party | Role | AML duties in this review |
|---|---|---|
| **Lakeshore National Bank** | Partner bank; card issuer; holds customer funds | Oversees Harborline as a third party; runs its own annual review; answers to its regulator |
| **Harborline Financial, Inc.** | MSB; owns the customer relationship | Runs its own AML program under 31 CFR 1022.210 and performs the Schedule C duties for the bank |
| **Saltmarsh Payments, Inc.** | Payout partner for international transfers | Runs its own AML program; screens beneficiaries; sends payout data to Harborline |

**Who does what at Harborline:**

| Function | Responsibility |
|---|---|
| **Partner Oversight (second line)** | Owns this review, the evidence index, and the Saltmarsh due diligence. Reports to the Chief Compliance Officer. |
| **BSA Officer** | Owns the AML program and the monthly report to the bank |
| **Financial Intelligence Unit (FIU)** | Investigations, SAR decisions, and referrals to the bank |
| **Transaction Monitoring and Compliance Systems** | Scenarios, alerts, and data feeds |
| **Sanctions Compliance** | List loads, screening, and match escalation |
| **Internal Audit (third line)** | Independent AML review under 31 CFR 1022.210(d)(4). This review does not replace it. |

## 3. Why the Bank Oversees Harborline

**For the bank:** the federal banking agencies' **Interagency Guidance on Third-Party Relationships** (June 2023) says that "the use of third parties does not diminish or remove banking organizations' responsibilities to ensure that activities are performed in a safe and sound manner and in compliance with applicable laws and regulations." The guidance describes a life cycle for each relationship: planning, due diligence and selection, contract negotiation, ongoing monitoring, and termination. It also says contracts should make the third party's work "subject to regulatory examination and oversight."

**For Harborline:** Harborline is an MSB with its **own** AML program duty. Under 31 CFR 1022.210(d)(1)(iii), "each money services business shall remain solely responsible for implementation of the requirements set forth in this section." The program agreement adds bank-specific duties, such as time limits for referrals and reports, but it does not move Harborline's legal duty to the bank.

**What this means in practice:** we test Schedule C the way the bank's own reviewers would, and we **find our problems first**. Every finding here is shared with Lakeshore with the remediation plan.

## 4. Review Scope, Period, and Method

- **Period:** June 1 to November 30, 2026. Fieldwork October 5 to November 20. Report December 4.
- **Population:** the 16 obligations in Schedule C. Each has a written test, a population, and a sample size **set before fieldwork**.
- **Sample sizes:** **45** for high-risk obligations and **22** for moderate ones, from the OCC sampling table with zero expected errors (same as Project 05). Small populations are **tested in full**, such as every sanctions list update and every confirmed match.
- **Independence:** Partner Oversight does not run any of the controls it tests. Where a test touches SARs (O-10), the FIU Manager pulls the files and I review them inside Harborline. **No SAR or SAR-revealing information goes to the bank.**
- **Evidence standard:** every exception is tied to a record, a date, and the owner's agreement that it is an exception.

## 5. Rating Rules

**Obligation conclusions** use the Project 05 rules, written before fieldwork:

| Conclusion | Rule |
|---|---|
| 🟩 **Effective** | **Zero exceptions** in the sample or population |
| 🟨 **Needs improvement** | **One or two exceptions** with no sign of a systemic failure |
| 🟥 **Ineffective** | **Three or more exceptions**, or any exception that shows the control is missing |

A reviewer may **override** a result only with a written reason approved by the Head of Partner Oversight. Two results were overridden in this review (O-07 and O-11), and both reasons are on the Obligations Review tab.

**Finding ratings** use the same **5x5 scale** as my other samples: Likelihood (1 to 5) times Impact (1 to 5). Bands: 1 to 4 **Low**, 5 to 9 **Moderate**, 10 to 14 **High**, 15 to 25 **Critical**. The latest allowed due date is **30 days** for Critical, **90** for High, **180** for Moderate, and **365** for Low.

**Overall rating:** **Unsatisfactory** if any Critical finding or three or more High; **Needs improvement** if any High or three or more Moderate; otherwise **Satisfactory**.

## 6. Results by Obligation

| ID | Obligation (Schedule C) | Sample | Exc. | Finding | Conclusion |
|---|---|---|---|---|---|
| O-01 | Board-approved AML program; copy to the bank yearly | 1 of 1 | 0 |  | 🟩 Effective |
| O-02 | BSA Officer designated; bank told of changes in 10 business days | 1 of 1 | 0 |  | 🟩 Effective |
| O-03 | Verify identity before an account opens | 45 of 96,412 | 0 |  | 🟩 Effective |
| O-04 | Enhanced due diligence refreshed every 12 months for high-risk customers | 45 of 1,318 | 2 | F-05 | 🟨 Needs improvement |
| O-05 | Sanctions list updates loaded within 24 hours | 22 of 22 | 1 | F-04 | 🟨 Needs improvement |
| O-06 | Confirmed matches escalated to the bank within 24 hours | 4 of 4 | 0 |  | 🟩 Effective |
| O-07 | Monitor all transactions; reconcile every feed monthly | 6 of 6 | 2 | F-01 | 🟥 Ineffective (override) |
| O-08 | Alerts worked within 30 calendar days | 45 of 8,516 | 0 |  | 🟩 Effective |
| O-09 | Referrals to the bank within 5 business days | 22 of 60 | 3 | F-02 | 🟥 Ineffective |
| O-10 | SARs filed within 30 calendar days (internal test) | 22 of 71 | 0 |  | 🟩 Effective |
| O-11 | Yearly AML training for all staff | 412 of 412 | 6 | F-06 | 🟨 Needs improvement (override) |
| O-12 | Independent AML review; report to the bank in 30 days | 1 of 1 | 0 |  | 🟩 Effective |
| O-13 | Monthly AML report by business day 10 | 6 of 6 | 1 | F-07 | 🟨 Needs improvement |
| O-14 | Exams and inquiries reported to the bank in 2 business days | 3 of 3 | 0 |  | 🟩 Effective |
| O-15 | Bank approval 60 days before a new corridor, with full due diligence | 1 of 1 | 1 | F-03 | 🟨 Needs improvement |
| O-16 | Bank and examiner requests answered in 10 business days | 24 of 24 | 2 | F-02, F-03 | 🟨 Needs improvement |

**Why O-07 is Ineffective with two exceptions:** the rule allows an override when the control is missing. Harborline reconciled its own payment feeds but had **no reconciliation at all** for Saltmarsh's payout status file, so the gap could not have been caught.

**Why O-11 is Needs improvement with six exceptions:** all six were new joiners, all within 45 days of their due date, and the course works. The weakness is slow follow-up, not a missing control.

## 7. Findings

| ID | Finding | Rating | Owner | Status (Dec 4) |
|---|---|---|---|---|
| **F-01** | **Returned payouts from Saltmarsh missing from monitoring** (Aug and Sep) | 🟧 12 High (L3 x I4) | Director, Compliance Systems | Open; due Jan 8, 2027 |
| **F-02** | **Referrals to the bank sent late** (3 of 22 sampled) | 🟧 12 High (L4 x I3) | FIU Manager | Open; due Jan 29, 2027 |
| **F-03** | **Saltmarsh due diligence incomplete** for the new corridors | 🟨 9 Moderate (L3 x I3) | Partner Oversight Lead | Open; due Dec 18 |
| **F-04** | **One sanctions list update loaded 2 days late** (Sep) | 🟨 8 Moderate (L2 x I4) | Sanctions Compliance Manager | 🟩 Closed Dec 1 |
| **F-05** | **Enhanced due diligence refresh overdue** for 2 of 45 high-risk customers | 🟨 6 Moderate (L2 x I3) | Customer Due Diligence Lead | Open; due Mar 31, 2027 |
| **F-06** | **AML training overdue** for 6 new joiners | 🟩 4 Low (L2 x I2) | People Operations Lead | Open; due Jan 31, 2027 |
| **F-07** | **August monthly report** sent on business day 12 | 🟩 2 Low (L1 x I2) | BSA Officer | 🟩 Closed Nov 13 |

**F-01 in detail**

- **Condition:** Saltmarsh added a new status code for returned payouts on August 1, 2026. Harborline's feed mapping dropped those records. The August and September feeds loaded **99.2%** of expected records, so about **10,000 returned payouts a month** were not monitored.
- **Criteria:** Schedule C.5.1 requires monitoring of all transactions, including partner payout data, and a monthly reconciliation of every feed.
- **Cause:** no record-count check on partner files, and no contract duty for Saltmarsh to give notice of file changes.
- **Effect:** returned payouts are a common sign of mule accounts and failed fraud. Two months of them went unscreened by scenarios.
- **Interim fix:** manual load since October 9. The August and September records were back-loaded and run through all scenarios: **3 alerts**, all worked and closed with no escalation.
- **Action:** fix the mapping, add an automated record-count check with break alerts for every partner file, and add a file-change notice clause to the Saltmarsh amendment.

**F-02 in detail**

- **Condition:** 3 of 22 sampled referrals reached the bank in **6, 7, and 9 business days** after the escalation decision. Rebuilding the full log found no other late referrals among the 60.
- **Cause:** referrals went out by email from a shared inbox with no due date, no aging view, and no named backup. Two of the three fell in the weeks a single analyst was on leave.
- **Effect:** the bank needs the underlying facts in time to make **its own** decision. Late referrals shorten that window.
- **Action:** a referral tracker with due dates and daily aging, a named backup, and a weekly aging check by the FIU Manager.

## 8. Worked Example: Testing Referrals to the Bank

| Step | What I did |
|---|---|
| **Obligation** | Schedule C.5.3: refer unusual activity to Lakeshore **within 5 business days of the escalation decision**, sharing the underlying facts, transactions, and documents only |
| **Legal guardrail** | 31 CFR 1022.320(d) makes a SAR and any information that would reveal one confidential. It allows sharing "the underlying facts, transactions, and documents upon which a SAR is based." Each referral must be facts only, with no mention of whether Harborline filed. |
| **Population** | 60 referrals with an escalation decision between June 1 and November 30, 2026, from the FIU case system, reconciled to the case count in the monthly reports |
| **Sample** | 22 picked at random with a recorded seed, because the obligation is rated Moderate |
| **Attributes** | A1 sent within 5 business days of the decision; A2 facts and documents only; A3 sent through the secure channel named in the agreement; A4 bank acknowledgment kept |
| **Results** | A1: **3 exceptions** (6, 7, and 9 business days). A2 to A4: no exceptions. |
| **Conclusion** | **Ineffective** (three or more exceptions). Finding F-02, High. |
| **Extra step** | Because of the result, the FIU rebuilt the full log. The other 38 referrals were on time, so the population rate is **57 of 60 (95.0%)**. |

## 9. Service Level Metrics

The program agreement sets monthly service levels. Months below target are shaded.

| Metric (target) | Jun | Jul | Aug | Sep | Oct | Nov | Total |
|---|---|---|---|---|---|---|---|
| **Referrals in 5 business days** (100%) | 🟨 8/9 | 11/11 | 🟨 9/10 | 🟨 11/12 | 10/10 | 8/8 | 95.0% |
| **Confirmed matches escalated in 24 hours** (100%) | 1/1 | None | 1/1 | None | 2/2 | None | 100% |
| **List updates loaded in 24 hours** (100%) | 4/4 | 3/3 | 4/4 | 🟨 3/4 | 3/3 | 4/4 | 95.5% |
| **Monitoring feed completeness** (99.9%) | 100% | 100% | 🟨 99.2% | 🟨 99.2% | 100% | 100% | Lowest 99.2% |
| **Alerts worked in 30 days** (98%) | 99.4% | 99.5% | 99.4% | 99.2% | 99.6% | 99.8% | 99.5% |
| **Monthly report by business day 10** (100%) | Yes | Yes | 🟨 No | Yes | Yes | Yes | 5 of 6 |

**Reading the table:** seven metric-months missed target, and **five of the seven trace to two causes**: the partner file gap (F-01) and the shared referral inbox (F-02). The other two are the late September list load (F-04) and the late August report (F-07), both now fixed.

## 10. Evidence for the Bank and Its Examiners

Lakeshore runs an annual review of Harborline and may pass requests from its own examiners. The agreement gives us **10 business days** to answer each one.

**How the evidence index works:**

1. **Log each request the day it arrives** with the requester, the round, and the obligation it supports.
2. **One owner per item.** Partner Oversight tracks the due date (10 business days, skipping weekends and federal holidays).
3. **Quality check before sending:** right period, complete, readable, and no customer data beyond what was asked.
4. **SAR check on every item:** Legal or the FIU Manager confirms nothing would reveal a SAR. For the SAR timeliness test (O-10), the bank gets the **procedure and the test method**, not the results.
5. **Send through the secure portal** and keep the transmittal.

| Request round | Requested | Items | Result |
|---|---|---|---|
| **Annual review list** | Oct 5, 2026 | 18 | 🟨 17 on time; E-14 3 business days late |
| **First follow-up** | Nov 2, 2026 | 4 | 🟨 3 on time; E-19 5 business days late |
| **Second follow-up** | Nov 30, 2026 | 2 | 1 sent; 1 open, due Dec 14 |
| **Total** |  | **24** | **21 of 23 sent on time (91.3%)** |

Both late items came from the same weak spots as the findings: the referral log had to be rebuilt from the shared inbox (F-02), and the Saltmarsh file was not complete (F-03).

## 11. Downstream Partner: Saltmarsh Payments

Saltmarsh is adding three payout corridors (Project 07, RC-26-06). Under Schedule C.8.1, Lakeshore must approve in writing **60 days before go-live**. Harborline asked on November 9, 63 days ahead, but sent an **incomplete due diligence file**.

The checklist follows the life cycle in the interagency guidance (due diligence, contract, subcontracting, exit) and the **OFAC Framework's** expectation of risk-based controls. The DOJ ECCP asks the same question from another angle: "Does the company engage in risk management of third parties throughout the lifespan of the relationship?"

| Item | Requirement | Result | Next step |
|---|---|---|---|
| DD-01 to DD-03 | FinCEN MSB registration (31 CFR 1022.380), state licenses, written AML program | 🟩 Satisfactory |  |
| DD-04 | Independent AML review in the last 12 months | 🟨 Pending | Final report due Dec 11 |
| DD-05 | Beneficiary screening, list loads in 24 hours | 🟩 Satisfactory |  |
| DD-06 | Screening of local payout banks in the new corridors | 🟨 Pending | Results due Dec 9 |
| DD-07 | Country risk ratings for the corridors (Harborline, A-12) | 🟥 Gap | Past due; new date Dec 8 |
| DD-08 to DD-10 | Agent list, owner screening with sham transaction red flags, adverse media | 🟩 Satisfactory |  |
| DD-11 | Audit rights, regulator access, right to require remediation | 🟩 Satisfactory | Amendment adds a file-change notice clause |
| DD-12 | Payout status file mapped into monitoring, including returns | 🟥 Gap | Open until F-01 is fixed |
| DD-13 | Lakeshore written approval | 🟨 Pending | Bank waits for the full file |
| DD-14 and DD-15 | Case sharing; exit plan | 🟩 Satisfactory |  |

**Go-live rule:** the corridors launch only when all 15 items are Satisfactory. If the file is not complete by **December 28**, I will recommend moving go-live so Lakeshore has time to review it.

## 12. Heat Map of Open Findings

Open findings by likelihood and impact. F-04 and F-07 are closed and not shown.

| **Likelihood / Impact** | **1 Minimal** | **2 Minor** | **3 Moderate** | **4 Major** | **5 Severe** |
|---|---|---|---|---|---|
| **5 Almost certain** | 🟨 5 | 🟧 10 | 🟥 15 | 🟥 20 | 🟥 25 |
| **4 Likely** | 🟩 4 | 🟨 8 | 🟧 12: **F-02** | 🟥 16 | 🟥 20 |
| **3 Possible** | 🟩 3 | 🟨 6 | 🟨 9: **F-03** | 🟧 12: **F-01** | 🟥 15 |
| **2 Unlikely** | 🟩 2 | 🟩 4: **F-06** | 🟨 6: **F-05** | 🟨 8 | 🟧 10 |
| **1 Rare** | 🟩 1 | 🟩 2 | 🟩 3 | 🟩 4 | 🟨 5 |

## 13. Remediation and Validation

- **Owner proposes, Partner Oversight validates.** A finding closes only when I have checked the evidence myself, for example by retesting a sample or watching a control run.
- **Due date limits:** a target past the limit for the rating (Section 5) needs Chief Compliance Officer approval and is shown on the dashboard.
- **Shared with the bank:** Lakeshore gets the finding list, owners, and dates with this report, and a monthly status update until every finding is closed.

| Finding | Validation done | Result |
|---|---|---|
| **F-04** | Tested the new failure alert on Nov 20; checked load times for the 5 list updates since then | 🟩 Closed Dec 1 |
| **F-07** | Checked that the October and November reports went out on business days 7 and 8 | 🟩 Closed Nov 13 |
| **F-01** (planned) | Retest the record-count check with a test file; reconcile December feeds | Due Jan 2027 |
| **F-02** (planned) | Sample 22 referrals from February and March 2027 | Due Apr 2027 |

## 14. KRIs and Reporting

| KRI | Amber at | Red at | Dec 4, 2026 |
|---|---|---|---|
| **Obligations rated Ineffective** | 1 | 3 | 🟨 2 |
| **Open High or Critical findings** | 1 | 3 | 🟨 2 |
| **Past-due findings** | 1 | 2 | 🟩 0 |
| **Evidence items late or past due** | 1 | 3 | 🟨 2 |
| **Referral SLA rate** | Under 98% | Under 95% | 🟨 95.0% |
| **Lowest monthly feed completeness** | Under 99.9% | Under 99% | 🟨 99.2% |
| **Saltmarsh due diligence items open** | 1 | 6 | 🟨 5 |

| Audience | Frequency | Content |
|---|---|---|
| **Finding owners** | Weekly | Their open actions and due dates |
| **Chief Compliance Officer** | Monthly | Dashboard, KRIs, service levels, evidence requests |
| **Lakeshore National Bank** | Monthly, and with this report | Service levels, findings, remediation status, Saltmarsh readiness |
| **Compliance Committee** | Quarterly | Overall rating, heat map, High findings, partner changes |
| **Internal Audit** | On request | Workbook, test files, and evidence index |

## 15. Risk Register

Risks to the oversight program itself, on the same 5x5 scale.

| ID | Risk | Inherent | Main controls | Residual |
|---|---|---|---|---|
| **P1** | **A partner data change breaks monitoring** without anyone noticing | 🟥 16 Critical (L4 x I4) | Record-count checks on every feed; file-change notice clause | 🟨 6 Moderate |
| **P2** | **Late or incomplete answers to the bank** or its examiners | 🟧 12 High (L3 x I4) | Evidence index, one owner per item, quality check | 🟨 6 Moderate |
| **P3** | **SAR-revealing information shared** with the bank by mistake | 🟧 10 High (L2 x I5) | SAR check on every item; facts-only referral template | 🟩 4 Low |
| **P4** | **New corridor or product goes live** before due diligence is done | 🟧 12 High (L3 x I4) | Go-live rule; bank approval 60 days ahead; Product Change Board | 🟨 6 Moderate |
| **P5** | **Self-review**: oversight tests controls it helped design | 🟨 9 Moderate (L3 x I3) | Partner Oversight runs no controls; Internal Audit reviews the method yearly | 🟩 3 Low |

## 16. Standards Alignment

### 16.1 How I Used These Standards

I checked this review against the **Interagency Guidance on Third-Party Relationships**, the **DOJ Criminal Division's Evaluation of Corporate Compliance Programs (ECCP)**, the **MSB AML program and SAR rules** (31 CFR 1022.210 and 1022.320), the **OFAC Framework for Compliance Commitments**, and **ISACA CRISC** and **COBIT 2019**.

- This is my own **self-assessment crosswalk**. It is not a certification, an audit opinion, or a claim that the program is "compliant with" any of these documents.
- The ECCP is guidance that prosecutors use when evaluating a company's compliance program. It is not a checklist. I use it here as a **benchmark for program design**.
- The interagency guidance is written for banks. I use it to test Harborline **from the bank's point of view**, and to set the standard for Harborline's own oversight of Saltmarsh.
- The FFIEC BSA/AML Examination Manual informed the testing approach. I cite it generally because its sections change over time.

### 16.2 Crosswalk

| Standard and reference | What it says | Where this review covers it |
|---|---|---|
| **Interagency TPRM guidance, Overview** | "the use of third parties does not diminish or remove banking organizations' responsibilities" | Sections 2 and 3 |
| **Interagency TPRM guidance, life cycle** | Planning, due diligence, contract negotiation, ongoing monitoring, termination | Section 11 |
| **Interagency TPRM guidance, contracts** | Performance measures; right to audit and require remediation; regulatory supervision | Sections 9, 10, and 11 |
| **DOJ ECCP I.E Third Party Management** | Risk-based due diligence; "Does the company have audit rights to analyze the books and accounts of third parties"; risk management "throughout the lifespan of the relationship" | Section 11 |
| **DOJ ECCP III.A Control Testing** | "How are the results reported and action items tracked?" | Sections 6, 7, and 13 |
| **DOJ ECCP II.B Data Resources and Access** | Whether compliance has timely access to relevant data | Section 7 (F-01) |
| **31 CFR 1022.210(d)(1)(iii)** | "Each money services business shall remain solely responsible for implementation" | Section 3 |
| **31 CFR 1022.320(d)** | SARs are confidential; underlying facts may be shared | Sections 8 and 10 |
| **OFAC Framework** | Internal controls, testing and auditing, and root causes such as screening software faults | Sections 6 (O-05) and 11 |
| **ISACA CRISC Domains 3B and 3C** | Control testing, KRIs, and reporting | Sections 6 and 14 |
| **COBIT 2019 MEA02** Managed system of internal control | Monitor and review controls; report control deficiencies | Sections 6, 7, and 13 |

### 16.3 Self-Assessment and Gaps Fixed

I graded my first outline of this review against a 12-point rubric built from the sources above (0 = missing, 1 = partial, 2 = covered), then fixed the gaps before finishing.

| Rubric criterion | Main sources | Before | After |
|---|---|---|---|
| R1 Risk-based scope and sample sizes | ECCP III.A; OCC sampling handbook | 1 | 2 |
| R2 Roles, accountability, independence | IIA Three Lines Model; TPRM guidance (oversight) | 1 | 2 |
| R3 Documented method and conclusion rules | ECCP III.A Control Testing | 2 | 2 |
| R4 Testing in practice, with evidence | ECCP III.A; TPRM guidance (ongoing monitoring) | 1 | 2 |
| R5 Thresholds and service levels | TPRM guidance (performance measures) | 1 | 2 |
| R6 Findings, root cause, remediation | ECCP III.A; CRISC Domain 3B | 1 | 2 |
| R7 Metrics and KRIs | CRISC Domain 3C; ECCP III.A Measurement | 1 | 2 |
| R8 Reporting to governance and the bank | COBIT MEA02; TPRM guidance (documentation and reporting) | 1 | 2 |
| R9 Legal limits on sharing | 31 CFR 1022.320(d) | 0 | 2 |
| R10 Downstream partner due diligence | ECCP I.E; TPRM guidance (subcontracting) | 1 | 2 |
| R11 Data completeness | ECCP II.B; OFAC Framework | 0 | 2 |
| R12 Exam readiness | TPRM guidance (regulatory supervision) | 1 | 2 |
| **Total** |  | **11 / 24** | **24 / 24** |

**Gaps I fixed:**

- **No check for SAR-revealing information** before evidence went to the bank (31 CFR 1022.320(d)). Added the SAR check and the facts-only referral rule (Sections 8 and 10).
- **Data completeness was not tested.** Added feed reconciliation as an obligation test, which is how F-01 was found (Section 6).
- **Saltmarsh was out of scope.** Added the downstream due diligence because the bank's guidance covers subcontractors and Harborline owes the bank prior approval (Section 11).
- **Overrides had no rule.** Added the written reason and approval (Section 5).
- **Findings had no due date limits.** Added limits by rating (Section 5).

**Limit of this grade:** it measures whether the **design** covers each area. The program agreement, test results, and metrics for Harborline are fictional.

## 17. References

- Board of Governors of the Federal Reserve System, FDIC, and OCC, [Interagency Guidance on Third-Party Relationships: Risk Management, 88 FR 37920 (June 9, 2023)](https://www.federalregister.gov/documents/2023/06/09/2023-12340/interagency-guidance-on-third-party-relationships-risk-management).
- U.S. Department of Justice, Criminal Division, [Evaluation of Corporate Compliance Programs (Updated September 2024)](https://www.justice.gov/criminal/criminal-fraud/page/file/937501/dl), Sections I.E, II.B, and III.A.
- [31 CFR 1022.210](https://www.ecfr.gov/current/title-31/section-1022.210), AML programs for money services businesses.
- [31 CFR 1022.320](https://www.ecfr.gov/current/title-31/section-1022.320), reports by money services businesses of suspicious transactions, including (d) confidentiality.
- [31 CFR 1022.380](https://www.ecfr.gov/current/title-31/section-1022.380), registration of money services businesses and agent lists.
- OFAC, [A Framework for OFAC Compliance Commitments (May 2019)](https://ofac.treasury.gov/media/16331/download?inline).
- OFAC, [Guidance on Sham Transactions and Sanctions Evasion (March 31, 2026)](https://ofac.treasury.gov/system/files/2026-03/20260331_sham_transactions_advisory.pdf); [OFAC FAQ 402](https://ofac.treasury.gov/faqs/402).
- FFIEC, [BSA/AML Examination Manual](https://bsaaml.ffiec.gov/manual).
- OCC, [Comptroller's Handbook, Sampling Methodologies, Version 1.0, May 2020](https://www.occ.treas.gov/publications-and-resources/publications/comptrollers-handbook/files/sampling-methodologies/pub-ch-sampling-methodologies.pdf).
- IIA, [The IIA's Three Lines Model (2020)](https://www.theiia.org/globalassets/site/communication/2020/three-lines-model-updated.pdf).
- ISACA, [CRISC Exam Content Outline](https://www.isaca.org/credentialing/crisc/crisc-exam-content-outline); [Defining Target Capability Levels in COBIT 2019](https://www.isaca.org/resources/news-and-trends/industry-news/2019/defining-target-capability-levels-in-cobit-2019-a-proposal-for-refinement) (MEA02 name).
