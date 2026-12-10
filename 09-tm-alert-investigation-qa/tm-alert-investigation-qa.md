# Portfolio Sample: Transaction Monitoring Alert Investigation and QA

*Prepared by Alexandra Sanchez | December 2026 | Version 1*

**Portfolio sample notice:** This is a **portfolio sample using a fictional company**. Harborline Financial, Inc. and all alerts, cases, customers, analysts, scores, and dates below are invented for illustration. The sample narrative is not a real SAR. The public laws, rules, and guidance are real and cited in Section 17. Any resemblance to real organizations or people is coincidental. This document is not legal advice.

## Executive Summary

**Purpose:** set one standard for how Harborline **works a monitoring alert, investigates a case, reaches a SAR decision, and checks the quality** of all three.

**Scope:** Level 1 alert review, Level 2 investigations in the Financial Intelligence Unit (FIU), peer review before every SAR decision, and monthly second-line QA. Results below are for **November 2026**.

- **Alerts are worked within 30 days** (99.8% in November). Escalations go to the FIU the same day.
- **Every SAR decision is peer reviewed first** and every SAR is filed **within 30 calendar days of initial detection**, as 31 CFR 1022.320(b)(3) requires. Our own targets are a decision by **day 20** and filing by **day 25**.
- **QA samples 45 closed alerts and 22 closed cases each month** and scores them on a fixed rubric with critical criteria.
- **November QA:** alert pass rate **88.9%** with **one critical miss** (an alert closed that should have been escalated). Case pass rate **86.4%**, no critical misses, all 13 sampled SARs on time.

| November 2026 results | Result | Target |
|---|---|---|
| **Alert QA pass rate** | 🟥 **40 of 45 (88.9%)** | 95% |
| **Case QA pass rate** | 🟨 **19 of 22 (86.4%)** | 95% |
| **Critical QA fails** | 🟨 **1** (alert disposition) | 0 |
| **Sampled SARs filed within 30 days** | 🟩 **13 of 13** | 100% |
| **Sampled SARs filed after day 25** | 🟨 **2** (days 26 and 27) | 0 |

**Decision for the Compliance Committee:** **approve the investigation and QA standard, make the linked-account check a required step for every Level 1 alert, and approve the tuning request to add shared devices to the funnel and velocity scenarios.**

**Top actions:**

1. **Make the linked-account check a required field** and run a refresher for all Level 1 analysts (QI-01, Transaction Monitoring Manager, Jan 15, 2027).
2. **Add a "how" section to the SAR narrative template** with two worked examples (QI-03, FIU Manager, Feb 26, 2027).
3. **Test and release the shared-device factor** for the funnel and velocity scenarios (QI-04, Transaction Monitoring Manager, Mar 31, 2027).

## Contents

*Select any section below to jump to it.*

- [1. Author Note](#1-author-note)
- [2. Roles and Decision Rights](#2-roles-and-decision-rights)
- [3. The Alert to SAR Life Cycle](#3-the-alert-to-sar-life-cycle)
- [4. Level 1 Alert Review](#4-level-1-alert-review)
- [5. Level 2 Investigation Standards](#5-level-2-investigation-standards)
- [6. Worked Example: Case C-26-1187](#6-worked-example-case-c-26-1187)
- [7. SAR Decision and Narrative](#7-sar-decision-and-narrative)
  - [7.1 Decision Rules](#71-decision-rules)
  - [7.2 Sample Narrative](#72-sample-narrative)
- [8. Peer Review](#8-peer-review)
- [9. QA Method](#9-qa-method)
- [10. November 2026 QA Results](#10-november-2026-qa-results)
- [11. QA Issues and Root Causes](#11-qa-issues-and-root-causes)
- [12. Heat Map of Open QA Issues](#12-heat-map-of-open-qa-issues)
- [13. Metrics and KRIs](#13-metrics-and-kris)
- [14. Feedback to Monitoring, Training, and Partners](#14-feedback-to-monitoring-training-and-partners)
- [15. Risk Register](#15-risk-register)
- [16. Standards Alignment](#16-standards-alignment)
  - [16.1 How I Used These Standards](#161-how-i-used-these-standards)
  - [16.2 Crosswalk](#162-crosswalk)
  - [16.3 Self-Assessment and Gaps Fixed](#163-self-assessment-and-gaps-fixed)
- [17. References](#17-references)

## 1. Author Note

This sample shows how I would set up **alert investigation and QA** so that every decision can be followed, checked, and defended, and so that what QA finds goes back into training and tuning.

It is modeled on processes I designed and ran in prior compliance roles, where I did **hands-on transaction monitoring work**, did **secondary and peer review of financial-crimes investigations**, and **supported SAR decisions**. I also validated monitoring systems with threshold and data completeness testing. I rebuilt the process for a fictional company so I can show the method without using any real employer's or customer's details.

The company is the same fictional fintech as my other samples, **Harborline Financial, Inc.** This standard uses the sampling and conclusion approach from the **Compliance QA Testing Program (Project 05)**, the SAR decisioning procedure **PRC-AML-004** from the policy library (Project 06), the SAR FAQ change logged in the **Regulatory Change Tracker (Project 07, RC-25-11)**, and the partner referral rule tested in the **Bank Partner AML Oversight Review (Project 08, O-09)**.

The working tool is the [Alert Investigation and QA Workbook](https://docs.google.com/spreadsheets/d/1-bTT-E0LX87NEePU6YzgoD26z-NnIHPGwT0DnAW1z30/edit). It holds the QA rubric, the November alert and case samples, the worked case, the peer review checklist, QA issues, results by person, a heat map, and a dashboard.

## 2. Roles and Decision Rights

| Role | Responsibility |
|---|---|
| **Level 1 analyst** | Reviews each alert; closes it with a reason code or escalates it to a case |
| **FIU investigator (Level 2)** | Investigates the case, writes the recommendation and the draft narrative |
| **Peer reviewer** | A second investigator who completes the checklist (Section 8) before any decision |
| **FIU Manager** | Makes the SAR decision; may refer to the BSA Officer for complex cases |
| **BSA Officer** | Owns the SAR program; decides escalated cases; signs off on QA results |
| **QA (Compliance Testing, second line)** | Samples and scores closed alerts and cases; owns QA issues until retested |
| **Transaction Monitoring team** | Owns scenarios, thresholds, and tuning requests from QA |

**Separation:** QA testers do not work alerts or cases. A peer reviewer never reviews their own case, and the investigator never makes the final decision on it.

## 3. The Alert to SAR Life Cycle

| Stage | Time standard | Record |
|---|---|---|
| **Alert created** | Day the scenario fires | Alert ID, scenario, amounts |
| **Level 1 review** | Closed or escalated within **30 calendar days** of creation | Reason code or escalation note |
| **Escalation = initial detection** | The escalation date is the **initial detection date**, unless the investigator records an earlier date and why | Detection date in the case |
| **Investigation and peer review** | Recommendation and peer review by **day 18** | Case file and checklist |
| **SAR decision** | By **day 20** (internal) | Decision and reason |
| **SAR filed** | By **day 25** (internal); **no later than day 30** (31 CFR 1022.320(b)(3)) | BSA E-Filing acknowledgment |
| **Partner referral** | Within **5 business days** of the escalation decision when the bank must be told (Project 08, O-09) | Facts-only referral |

**Why day 25:** the MSB rule gives **30 calendar days** from initial detection. Unlike the bank rule, 31 CFR 1022.320(b)(3) has **no extra 30 days** to identify a suspect, so the buffer has to come from our own targets.

## 4. Level 1 Alert Review

Every alert gets the same five steps, recorded in the alert:

1. **Customer profile:** KYC, risk rating, stated occupation and income, account age.
2. **Activity:** the alerted activity and **90 days of history**, with counterparties and amounts summarized.
3. **Linked accounts:** shared devices, phone numbers, emails, and counterparties across Harborline.
4. **Prior alerts and cases** on the customer and linked accounts.
5. **Disposition:** close with a reason code, or escalate.

| Reason code | Use it when |
|---|---|
| **RC1 Activity fits known profile** | The profile and history explain the activity, and the note says how |
| **RC2 Documented source of funds** | A document or verified outreach explains the funds |
| **RC3 Duplicate of open case** | The activity is already in an open case (link it) |
| **RC4 Below risk threshold after review** | Review shows no red flags; the note lists what was checked |
| **RC5 Data or rule error** | The alert fired on bad data or a rule fault; a tuning ticket is raised |

**Escalate** when any red flag is not explained: for example many unrelated senders, funds leaving within a day of arrival, activity far above stated income, a scam complaint, or a link to an account with a case.

## 5. Level 2 Investigation Standards

The DOJ ECCP asks whether investigations are "properly scoped" and "independent, objective, appropriately conducted, and properly documented." For Harborline that means:

- **Scope:** at least **12 months** or the life of the account, **all linked accounts**, and **partner data** where money left through Saltmarsh Payments.
- **Sources:** KYC and onboarding data, full transaction history, device and login data, prior cases, customer outreach, open source searches, and section 314(b) requests where both parties are registered.
- **Evidence:** every fact in the narrative traces to a saved document or data pull.
- **Outreach:** ask the customer about source and purpose when it will not tip them off; record why when we do not ask.
- **Confidentiality:** a SAR and any information that would reveal one stay inside Harborline (31 CFR 1022.320(d)). Referrals to Lakeshore National Bank carry **underlying facts only**.

## 6. Worked Example: Case C-26-1187

| Step | Detail |
|---|---|
| **Alert** | A-26-41377, funnel account scenario, Nov 3, 2026. **41 incoming transfers from 29 senders ($38,460) in 18 days**, then **6 international payouts to one beneficiary ($35,900)**. |
| **Level 1 (Nov 6)** | Account opened Aug 2026; stated occupation student; stated income under $1,500 a month. Activity about **25 times stated income**. Device shared with **two other accounts**. Escalated. **Initial detection: Nov 6.** |
| **Scope** | Life of the account (from Aug 12), both linked accounts, Saltmarsh payout status data with **2 returned payouts**, sender complaints, open source checks on the beneficiary |
| **Facts** | 29 senders with no visible link to the customer, 11 of them over 60. **One sender's scam complaint** (Nov 2): told to send money for a crypto investment. Funds left within 24 hours in **34 of 41** transfers. Linked accounts show the same pattern ($9,870 in, $9,400 out). Two returned payouts were **resent to the same beneficiary at a different bank**. |
| **Outreach** | Asked about source and purpose on Nov 12. Reply Nov 14: "helping a friend move money for a business." No documents. |
| **Peer review** | Nov 24. Two comments: add the returned payouts to the narrative; add the linked account holders as subjects. Both fixed the same day. |
| **Decision** | **File** (Nov 25, day 19). Reason to suspect the accounts move scam proceeds; amount over the $2,000 threshold. |
| **Filed** | Dec 1, **day 25 of 30**. |
| **Other actions** | Accounts restricted Nov 25 and exited Nov 30. Underlying facts referred to Lakeshore on Nov 30 (3 business days). Tuning request for a shared-device factor (QI-04). |

**Continuing activity:** the accounts are closed, so no follow-up review is planned. FinCEN's October 2025 FAQs say a financial institution "is not required to conduct a separate review" after a SAR to see whether activity continued.

## 7. SAR Decision and Narrative

### 7.1 Decision Rules

- **Standard:** a transaction of **$2,000 or more** that Harborline "knows, suspects, or has reason to suspect" involves illegal funds, evasion of BSA rules, no apparent lawful purpose, or use of Harborline to facilitate crime (31 CFR 1022.320(a)(2)).
- **Who decides:** the FIU Manager, after peer review. Complex or sensitive cases go to the BSA Officer.
- **No-SAR decisions:** FinCEN's October 2025 FAQs confirm there is "no requirement or expectation" to document a decision not to file. Harborline still requires **a one-line reason**, because QA and Lakeshore's reviewers need to follow the decision. The FAQs note that "a short, concise statement" will usually do.
- **Structuring-like patterns:** the same FAQs say that activity near a reporting threshold alone is not enough to require a SAR. Our cash-in scenario alerts are investigated for **evasion**, not just amounts.
- **Joint filing:** where Saltmarsh or Lakeshore was part of the same transaction, the rule allows one report with all relevant facts (31 CFR 1022.320(a)(4)). The FIU Manager decides whether to coordinate a joint SAR.

### 7.2 Sample Narrative

FinCEN's narrative guidance asks filers to answer **who, what, when, where, why, and how**. This is a fictional, shortened example based on case C-26-1187.

| Sample narrative (fictional) |
|---|
| Harborline Financial, Inc., a money services business offering peer-to-peer payments and international transfers, is filing this report on three customer accounts that appear to receive and pass on scam proceeds. **Who:** the primary subject opened an account on August 12, 2026 and stated an occupation of student and monthly income under $1,500. Two other subjects use the same device. **What:** between October 16 and November 2, 2026 the primary account received 41 transfers totaling $38,460 from 29 senders with no known link to the subject, and sent 6 international transfers totaling $35,900 to one beneficiary. The linked accounts received $9,870 and sent $9,400 in the same way. **When:** October 16 to November 2, 2026; activity was first detected on November 6, 2026. **Where:** all activity took place through Harborline's mobile app; payouts were made to a beneficiary abroad through Harborline's payout partner. **Why:** activity was about 25 times the stated income; 34 of 41 incoming transfers left within 24 hours; one sender reported being told to send money for a crypto investment; the subject said only that they were helping a friend. **How:** senders paid the subject through peer-to-peer transfers; the subject sent the funds abroad; two payouts were returned by the beneficiary bank and resent to the same beneficiary at another bank. Harborline has restricted and closed the accounts. Supporting documents are kept on file. |

## 8. Peer Review

A second investigator completes this checklist **before every SAR decision**. Any "No" goes back to the investigator and is fixed before the decision.

| # | Check | C-26-1187 | Comment |
|---|---|---|---|
| 1 | Initial detection date recorded, with a reason if earlier than escalation | Yes |  |
| 2 | Lookback covers 12 months or the life of the account | Yes |  |
| 3 | All linked accounts identified and reviewed | Yes | 2 accounts |
| 4 | Partner data reviewed where relevant | Yes |  |
| 5 | Transaction summary ties to source data | Yes |  |
| 6 | Outreach done or reason recorded | Yes |  |
| 7 | Red flags listed and linked to facts | Yes |  |
| 8 | Recommendation follows from the facts and the 1022.320(a)(2) standard | Yes |  |
| 9 | Narrative answers who, what, when, where, why, and how | 🟨 No | Fixed Nov 24 |
| 10 | All subjects included | 🟨 No | Fixed Nov 24 |
| 11 | Nothing in the file or partner referral would reveal a SAR | Yes |  |
| 12 | On track for decision by day 20 and filing by day 25 | Yes | Day 19 |

**Peer review is not QA.** Peer review fixes a case before the decision. QA checks a random sample after closure to see whether the whole process works.

## 9. QA Method

- **Monthly samples:** **45 closed alerts** and **22 closed cases**, picked at random with a recorded seed, from the OCC sampling table with zero expected errors (same as Project 05).
- **Rubric:** each criterion scored 0 (not met), 1 (partly met), or 2 (met).

| Level | Criterion | Pass rule |
|---|---|---|
| **Alert** | C1 Correct disposition (**critical**); C2 Profile; C3 Activity; C4 Linked accounts; C5 Reason code fits; C6 Clear record | C1 = 2 and total **10 or more of 12** |
| **Case** | C1 Decision supported (**critical**); C2 Scope; C3 Evidence; C4 Narrative or decision statement; C5 Timely (**critical**, calculated from dates); C6 Confidentiality (**critical**); C7 Peer review | All critical = 2 and total **12 or more of 14** |

- **Critical fail = same-day fix:** the alert is reopened or the case goes back, and the FIU Manager is told.
- **Calibration:** each month QA and two analysts score the same five items blind, then compare.
- **Use of results:** coaching and training, not ranking. Patterns become QA issues (Section 11).

## 10. November 2026 QA Results

| Measure | Alerts | Cases | Target |
|---|---|---|---|
| **Sampled** | 45 | 22 | 45 and 22 |
| **Passed** | 🟥 40 (88.9%) | 🟨 19 (86.4%) | 95% |
| **Critical fails** | 🟨 1 | 🟩 0 | 0 |
| **SARs filed within 30 days** |  | 🟩 13 of 13 | 100% |
| **SARs filed after day 25** |  | 🟨 2 (days 26, 27) | 0 |
| **Decisions by day 20** |  | 18 of 22 | All |

**What failed:**

| Item | What QA found | Result |
|---|---|---|
| **A-26-40286** | **Closed with RC1, but a device-linked account had a scam complaint** (C1 = 0) | Critical. Reopened Dec 1 as case C-26-1219 with its own recorded detection date |
| **A-26-40534** | Reason code RC1 with no profile notes | Fail (9 of 12) |
| **A-26-40782** | Escalated correctly, but no linked-account check and no history summary | Fail (9 of 12) |
| **A-26-41030** | Reason code RC4 does not match the notes | Fail (9 of 12) |
| **A-26-41309** | Steps not recorded; result cannot be followed | Fail (9 of 12) |
| **C-26-1125** | SAR narrative does not say how funds moved between two accounts | Fail (11 of 14) |
| **C-26-1160** | 90-day lookback; missed a linked account opened in May | Fail (11 of 14) |
| **C-26-1190** | No-SAR statement gives no reason | Fail (11 of 14) |

**The pattern:** four of the five alert fails, including the critical one, trace to **skipped or thin linked-account checks and weak notes**, not to wrong judgment on the facts that were looked at.

## 11. QA Issues and Root Causes

| ID | Issue and root cause | Rating | Owner | Due |
|---|---|---|---|---|
| **QI-01** | **Linked-account check skipped** on low-value alerts. Cause: optional field; analysts treat it as extra work | 🟧 12 High (L3 x I4) | Transaction Monitoring Manager | Jan 15, 2027 |
| **QI-02** | **Reason codes do not match notes.** Cause: guidance has no examples | 🟨 6 Moderate (L3 x I2) | Transaction Monitoring Manager | Feb 26, 2027 |
| **QI-03** | **Narratives miss how funds moved.** Cause: template has no "how" prompt | 🟨 9 Moderate (L3 x I3) | FIU Manager | Feb 26, 2027 |
| **QI-04** | **Funnel and velocity scenarios ignore shared devices.** Cause: scenario built before device data was available | 🟨 9 Moderate (L3 x I3) | Transaction Monitoring Manager | Mar 31, 2027 |
| **QI-05** | **No-SAR statements without a reason.** Cause: case system allows closing with a blank field | 🟩 4 Low (L2 x I2) | FIU Manager | Jan 29, 2027 |
| **QI-06** | **Case lookback defaulted to 90 days.** Fixed Nov 18 and retested | 🟨 6 Moderate (L2 x I3) | FIU Manager | 🟩 Closed |

The ECCP asks whether a company's response to investigations finds "root causes, system vulnerabilities, and accountability lapses." Each issue above names a cause a fix can change, and closes only after QA retests it.

## 12. Heat Map of Open QA Issues

Open QA issues by likelihood and impact. QI-06 is closed and not shown.

| **Likelihood / Impact** | **1 Minimal** | **2 Minor** | **3 Moderate** | **4 Major** | **5 Severe** |
|---|---|---|---|---|---|
| **5 Almost certain** | 🟨 5 | 🟧 10 | 🟥 15 | 🟥 20 | 🟥 25 |
| **4 Likely** | 🟩 4 | 🟨 8 | 🟧 12 | 🟥 16 | 🟥 20 |
| **3 Possible** | 🟩 3 | 🟨 6: **QI-02** | 🟨 9: **QI-03, QI-04** | 🟧 12: **QI-01** | 🟥 15 |
| **2 Unlikely** | 🟩 2 | 🟩 4: **QI-05** | 🟨 6 | 🟨 8 | 🟧 10 |
| **1 Rare** | 🟩 1 | 🟩 2 | 🟩 3 | 🟩 4 | 🟨 5 |

## 13. Metrics and KRIs

The ECCP asks about "timing metrics to ensure responsiveness" in investigations. These are the ones I track:

| KRI | Amber at | Red at | Nov 2026 |
|---|---|---|---|
| **Alert QA pass rate** | Under 95% | Under 90% | 🟥 88.9% |
| **Case QA pass rate** | Under 95% | Under 85% | 🟨 86.4% |
| **Critical QA fails** | 1 | 2 | 🟨 1 |
| **Sampled SARs filed after day 25** | 1 | 3 | 🟨 2 |
| **Alerts worked within 30 days** | Under 98% | Under 95% | 🟩 99.8% |
| **Open High or Critical QA issues** | 1 | 3 | 🟨 1 |
| **Past-due QA issues** | 1 | 2 | 🟩 0 |

Volume measures shown with the KRIs (November): **1,396 alerts closed**, **118 escalated** (8.5%), **37 cases closed**, **13 SARs filed**.

## 14. Feedback to Monitoring, Training, and Partners

- **Monitoring:** QA findings that point to a scenario gap become tuning requests (QI-04). The Transaction Monitoring team tests the change, including **threshold and data completeness checks**, before release.
- **Training:** each month's top two QA themes become a 15-minute session for analysts and investigators; the next QA cycle checks whether they worked.
- **Policy library:** changes to PRC-AML-004 and the Level 1 job aid go through the library review cycle (Project 06).
- **Partners:** cases that show a partner data problem, such as missing returned payouts, go to Partner Oversight (Project 08, F-01).

## 15. Risk Register

Risks to the investigation and QA process, on the same 5x5 scale.

| ID | Risk | Inherent | Main controls | Residual |
|---|---|---|---|---|
| **T1** | **Alert closed that should have been escalated** | 🟥 16 Critical (L4 x I4) | Required linked-account check; QA critical criterion; same-day reopen | 🟨 8 Moderate |
| **T2** | **SAR filed after day 30** | 🟧 10 High (L2 x I5) | Detection date rule; day 20 and day 25 targets; daily aging | 🟩 4 Low |
| **T3** | **SAR-revealing information disclosed** | 🟧 10 High (L2 x I5) | Facts-only referral template; peer review check 11 | 🟩 4 Low |
| **T4** | **Decision not supported by the file** | 🟧 12 High (L3 x I4) | Peer review before decision; QA C1 critical | 🟨 6 Moderate |
| **T5** | **QA becomes a box-ticking exercise** | 🟨 9 Moderate (L3 x I3) | Random sample with seed; blind calibration; issues closed only after retest | 🟩 4 Low |

## 16. Standards Alignment

### 16.1 How I Used These Standards

I checked this standard against the **MSB SAR rule** (31 CFR 1022.320), **FinCEN's SAR FAQs (October 2025)** and **SAR narrative guidance (November 2003)**, the **DOJ Criminal Division's Evaluation of Corporate Compliance Programs (ECCP)**, the **OCC's Sampling Methodologies** booklet, and **ISACA CRISC** and **COBIT 2019**.

- This is my own **self-assessment crosswalk**. It is not a certification, an audit opinion, or a claim that the program is "compliant with" any of these documents.
- The ECCP is guidance that prosecutors use when evaluating a company's compliance program. It is not a checklist. I use it here as a **benchmark for program design**.
- The FFIEC BSA/AML Examination Manual's suspicious activity reporting section informed the life cycle. I cite the manual generally because its sections change over time.

### 16.2 Crosswalk

| Standard and reference | What it says | Where this standard covers it |
|---|---|---|
| **31 CFR 1022.320(a)(2)** | Report transactions of at least $2,000 the MSB "knows, suspects, or has reason to suspect" are suspicious | Section 7.1 |
| **31 CFR 1022.320(b)(3)** | File "no later than 30 calendar days after the date of the initial detection" | Sections 3 and 10 |
| **31 CFR 1022.320(d)** | SARs are confidential; underlying facts may be shared | Sections 5 and 8 |
| **FinCEN SAR FAQs (Oct 2025), Q2 and Q4** | No separate continuing activity review required; no requirement to document a no-SAR decision | Sections 6 and 7.1 |
| **FinCEN SAR narrative guidance (2003)** | Who, what, when, where, why, and how | Section 7.2 |
| **DOJ ECCP III.B Investigation of Misconduct** | "properly scoped"; "independent, objective, appropriately conducted, and properly documented" | Sections 5 and 8 |
| **DOJ ECCP III.B Response to Investigations** | Identify "root causes, system vulnerabilities, and accountability lapses" | Section 11 |
| **DOJ ECCP I.D Investigation Response** | Timing metrics to ensure responsiveness | Sections 3 and 13 |
| **DOJ ECCP III.A Control Testing** | Testing of controls and how results are reported and tracked | Sections 9 and 10 |
| **OCC Sampling Methodologies** | Attribute sample sizes by confidence and tolerable error | Section 9 |
| **ISACA CRISC Domains 3B and 3C** | Control testing, KRIs, and reporting | Sections 9 and 13 |
| **COBIT 2019 MEA02** Managed system of internal control | Monitor controls; report deficiencies | Sections 10 and 11 |

### 16.3 Self-Assessment and Gaps Fixed

I graded my first outline of this standard against a 12-point rubric built from the sources above (0 = missing, 1 = partial, 2 = covered), then fixed the gaps before finishing.

| Rubric criterion | Main sources | Before | After |
|---|---|---|---|
| R1 Risk-based scope and sampling | OCC sampling; ECCP III.A | 1 | 2 |
| R2 Roles, accountability, independence | ECCP III.B; IIA Three Lines Model | 1 | 2 |
| R3 Documented method and criteria | ECCP III.A | 2 | 2 |
| R4 Investigation scope and evidence | ECCP III.B | 1 | 2 |
| R5 Legal deadlines and thresholds | 31 CFR 1022.320(a)(2) and (b)(3) | 1 | 2 |
| R6 Issues, root cause, remediation | ECCP III.B Response to Investigations | 1 | 2 |
| R7 Metrics and KRIs | ECCP I.D; CRISC Domain 3C | 1 | 2 |
| R8 Reporting to governance | COBIT MEA02 | 2 | 2 |
| R9 Narrative quality | FinCEN narrative guidance | 1 | 2 |
| R10 Training and feedback loop | ECCP I.C; ECCP III.B | 1 | 2 |
| R11 Confidentiality and records | 31 CFR 1022.320(c) and (d) | 1 | 2 |
| R12 Current guidance applied | FinCEN SAR FAQs (Oct 2025) | 0 | 2 |
| **Total** |  | **13 / 24** | **24 / 24** |

**Gaps I fixed:**

- **Assumed a 60-day limit when no suspect is known.** That extension is in the bank SAR rule, not the MSB rule. Removed it and set day 20 and day 25 targets (Section 3).
- **Initial detection date was not defined.** Set it to the escalation date unless the investigator records an earlier one (Section 3).
- **QA had no critical criteria.** Added critical criteria and same-day fixes (Section 9).
- **The October 2025 FAQs were not reflected.** Updated the continuing activity and no-SAR rules (Sections 6 and 7.1).
- **QA results did not reach tuning.** Added the tuning request path (Section 14).

**Limit of this grade:** it measures whether the **design** covers each area. The alerts, cases, and scores for Harborline are fictional.

## 17. References

- [31 CFR 1022.320](https://www.ecfr.gov/current/title-31/section-1022.320), reports by money services businesses of suspicious transactions.
- FinCEN, Federal Reserve, FDIC, NCUA, and OCC, [Frequently Asked Questions Regarding Suspicious Activity Reporting Requirements (October 9, 2025)](https://www.fincen.gov/system/files/2025-10/SAR-FAQs-October-2025.pdf).
- FinCEN, [Guidance on Preparing a Complete and Sufficient Suspicious Activity Report Narrative (November 2003)](https://www.fincen.gov/system/files/shared/sarnarrcompletguidfinal_112003.pdf).
- U.S. Department of Justice, Criminal Division, [Evaluation of Corporate Compliance Programs (Updated September 2024)](https://www.justice.gov/criminal/criminal-fraud/page/file/937501/dl), Sections I.D, III.A, and III.B.
- FFIEC, [BSA/AML Examination Manual](https://bsaaml.ffiec.gov/manual).
- OCC, [Comptroller's Handbook, Sampling Methodologies, Version 1.0, May 2020](https://www.occ.treas.gov/publications-and-resources/publications/comptrollers-handbook/files/sampling-methodologies/pub-ch-sampling-methodologies.pdf).
- IIA, [The IIA's Three Lines Model (2020)](https://www.theiia.org/globalassets/site/communication/2020/three-lines-model-updated.pdf).
- ISACA, [CRISC Exam Content Outline](https://www.isaca.org/credentialing/crisc/crisc-exam-content-outline); [Defining Target Capability Levels in COBIT 2019](https://www.isaca.org/resources/news-and-trends/industry-news/2019/defining-target-capability-levels-in-cobit-2019-a-proposal-for-refinement) (MEA02 name).
