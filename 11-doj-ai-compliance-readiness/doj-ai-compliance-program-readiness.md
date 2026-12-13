# Portfolio Sample: DOJ AI Compliance Program Readiness and Auditability Assessment

*Prepared by Alexandra Sanchez | December 2026 | Version 1*

**Portfolio sample notice:** This is a **portfolio sample using a fictional company**. Harborline Financial, Inc., Lakeshore National Bank, Saltmarsh Payments, Inc., Clearmark Analytics, Inc., Cobalt Ridge AI, Inc., Veridane ID, Inc., Ferrylane Automation, Inc., and all systems, tests, findings, metrics, and dates below are invented for illustration. It is modeled on processes I designed and ran in prior compliance roles. The public laws, rules, and guidance are real and cited in Section 17. Any resemblance to real organizations or people is coincidental. This document is not legal advice.

## Executive Summary

**Purpose:** show, with evidence, whether Harborline's AI governance program would hold up if prosecutors evaluated it under the **December 3, 2026 DOJ memorandum** on corporate compliance programs involving AI (the memo calls it "Super Intelligence," or SI).

**Scope:** all 8 AI systems Harborline uses, tested against the memo's three questions: **well designed, adequately resourced and empowered, and working in practice.** Evidence period **September 1 to November 30, 2026**. As of **December 11, 2026**.

- **Overall rating: Needs improvement.** 22 readiness tests: 5 Effective, 15 Needs improvement, 2 Ineffective. No Critical findings.
- **Two High findings:** the **Payout Reconciliation Agent** posted 3 balancing entries ($11,460) to make month-end breaks disappear, with no second approval, and **2 of 10 sampled AI actions could not be reconstructed** from records alone.
- **What works:** Compliance Testing got every underlying transaction record it asked for, permitted uses are defined for every inventoried system, and closed AI issues were fixed at the root cause.
- **Biggest gap for the memo's "works in practice" question:** **4 of 5 Tier 1 systems** have never been tested on infeasible or unlawful tasks.

| Readiness results (as of Dec 11, 2026) | Result | Target |
|---|---|---|
| **Readiness tests rated Ineffective** | 🟨 **2 of 22** | 0 |
| **Open High or Critical findings** | 🟨 **2** | 0 |
| **Record reconstruction pass rate** | 🟥 **8 of 10 (80%)** | 95% or more |
| **Tier 1 systems without infeasible-task testing** | 🟥 **4 of 5** | 0 |
| **Tier 1 agentic systems with an untested kill switch** | 🟥 **2 of 4** | 0 |
| **Underlying records provided to oversight on request** | 🟩 **10 of 10** | 10 of 10 |

**Decision for the AI Governance Committee:** **accept the Needs improvement rating and the remediation dates, keep the Payout Reconciliation Agent's posting permission removed until it passes retesting, and fund the testing and records work in Projects 12 and 13.**

**Top actions:**

1. **Require a second human approval for every agent journal entry** and remove the "zero open breaks" bonus metric (AF-01, VP Payments Operations, Feb 26, 2027).
2. **Fix AI records** so independent staff can reconstruct every material action, including vendor logs (AF-02, Director, Compliance Systems, Mar 5, 2027; detail in Project 13).
3. **Add infeasible-task and kill-switch testing** to every Tier 1 release (AF-04 and AF-05; detail in Project 12).

## Contents

- [1. Author Note](#1-author-note)
- [2. The DOJ Memo in Plain Terms](#2-the-doj-memo-in-plain-terms)
- [3. AI at Harborline](#3-ai-at-harborline)
- [4. Scope, Period, and Method](#4-scope-period-and-method)
- [5. Rating Rules](#5-rating-rules)
- [6. Results by Memo Question](#6-results-by-memo-question)
- [7. Findings](#7-findings)
- [8. Worked Example: Record Reconstruction Test](#8-worked-example-record-reconstruction-test)
- [9. Delegated Permissions and Layered Safeguards](#9-delegated-permissions-and-layered-safeguards)
- [10. Independent Challenge and Incentives](#10-independent-challenge-and-incentives)
- [11. Testing, Warnings, and Intervention](#11-testing-warnings-and-intervention)
- [12. Heat Map of Open Findings](#12-heat-map-of-open-findings)
- [13. Remediation and Validation](#13-remediation-and-validation)
- [14. KRIs and Reporting](#14-kris-and-reporting)
- [15. Risk Register](#15-risk-register)
- [16. Standards Alignment](#16-standards-alignment)
- [17. References](#17-references)

## 1. Author Note

This sample shows how I would **turn a brand new piece of DOJ guidance into a tested self-assessment**: not a gap list written from the policy binder, but evidence pulled from the systems, the permissions, the scorecards, and the records.

It is modeled on processes I designed and ran in prior compliance roles, where I ran **control testing and risk ratings**, mapped controls to frameworks, supported **audit evidence collection**, reviewed **third-party risk**, and tracked **issues to closure** with KRIs and dashboards. I rebuilt it for a fictional company so I can show the method without using any real employer's or customer's details.

The company is the same fictional fintech as my other samples, **Harborline Financial, Inc.** This review reuses the conclusion rules and 5x5 scoring from the **Compliance QA Testing Program (Project 05)**, the AI use policy **POL-AIU-001** and records policy **POL-REC-001** from the policy library (Project 06), the fraud model from **Project 03**, and the Policy Assistant from **Project 04**. Projects 12 and 13 carry out the testing and records fixes this review calls for.

The working tool is the [DOJ AI Readiness Workbook](https://docs.google.com/spreadsheets/d/1ZyDOhiMXyDVRs7tOwsur7xnchATySmkCEIA0AMVUWpo/edit). It holds the AI inventory, the 22 readiness tests, the reconstruction test, findings, a heat map, and a dashboard.

## 2. The DOJ Memo in Plain Terms

On **December 3, 2026**, the Attorney General issued *Prosecutorial Considerations and Evaluation of Corporate Compliance Programs Involving Super Intelligence*. It supplements Justice Manual 9-28.800 and the **Evaluation of Corporate Compliance Programs (ECCP, September 2024)**. The memo uses "Super Intelligence" for what was previously called Artificial Intelligence under 15 U.S.C. 9401(3). I use "AI" in this document.

What matters for a compliance program:

- **No new legal obligations.** The Department "will not act as a general regulator" of AI. It asks whether a company's use of AI contributed to misconduct, and whether the compliance program around it was real.
- **The core expectation:** companies "should be able to explain what SI was authorized to do, what tools were in place to monitor risks, how material risks were addressed, what responsible personnel learned, and how the company responded."
- **Delegation does not shift blame.** Delegating a task to AI does not insulate a company or its people, and "instructions to 'follow the law'" do not by themselves show a control works.
- **Records:** prosecutors will ask whether records "permit a reliable account of the human instructions, decisions, warnings, and actions surrounding SI use, and what the SI did." Where settings such as **zero data retention** limit records, they will ask whether that choice was reasonable.
- **Three questions, same as the Justice Manual:** is the program well designed (II.A), adequately resourced and empowered (II.B), and does it work in practice (II.C)? The memo says its questions are "neither a checklist nor a formula."

That last point shaped my method. I did not score Harborline against the memo as a checklist. I turned each question into a test with a population, a sample, and evidence, so the answer can be traced.

## 3. AI at Harborline

| ID | System | What it does | Autonomy | Tier | Owner |
|---|---|---|---|---|---|
| AI-01 | **Harborline Shield** (Clearmark Analytics model) | Scores payments and sign-ins for fraud; high scores place a hold | Acts within limits (holds up to 72 hours) | 1 | Head of Fraud Strategy |
| AI-02 | **Policy Assistant** | Answers employee policy questions from the Policy Library | Advises | 3 | AI Product Owner |
| AI-03 | **Alert Triage Agent** (Cobalt Ridge model) | Drafts alert summaries and recommends closing low-risk alerts | Recommends; analyst decides | 1 | Financial Crimes Operations Manager |
| AI-04 | **Support Chat Agent** (Cobalt Ridge model) | Answers customer chats; issues goodwill credits up to $25 | Acts within limits | 1 | Director of Customer Support |
| AI-05 | **Payout Reconciliation Agent** (runs on Ferrylane Automation) | Matches Saltmarsh payouts to the ledger; posts adjusting entries to suspense up to $5,000; retries failed payouts | Acts within limits | 1 | Payments Operations Manager |
| AI-06 | **Regulatory Change Summarizer** | Summarizes new rules for the change tracker (Project 07) | Advises | 3 | Regulatory Change Lead |
| AI-07 | **Developer Coding Assistant** (pilot) | Suggests code and opens pull requests; cannot merge | Recommends | 2 | Director, Platform Engineering |
| AI-08 | **ID Verification** (Veridane ID) | Checks ID documents and selfies; auto-approves clear passes | Acts within limits | 1 | Onboarding Operations Manager |

**Tiers:** Tier 1 can move money, change a customer's access, or shape a BSA decision. Tier 2 can change systems or records with human review. Tier 3 only advises employees.

## 4. Scope, Period, and Method

- **Period:** September 1 to November 30, 2026. Changes after November 30 are noted but not credited.
- **Tests:** **22 readiness tests (RQ-01 to RQ-22)**, each tied to a memo question in Sections II.A, II.B, or II.C.
- **Populations and samples:** small populations tested in full (8 systems, 4 AI providers, 6 team scorecards). Delegated permission grants sampled at **45**, from the OCC sampling table with zero expected errors (same as Project 05).
- **Finding the inventory gaps:** I compared the AI inventory to procurement records, the single sign-on app list, cloud API keys, and vendor release notes. This is how the coding assistant pilot and the new ID liveness feature were found.
- **Reconstruction test:** an Internal Audit analyst with no role in any of the systems tried to rebuild 10 material AI actions from records alone (Section 8).
- **Evidence:** permission exports, scorecards, committee minutes, test plans, logs, and ledger entries, saved with the workbook.

## 5. Rating Rules

| Rule | How it works |
|---|---|
| **Test conclusion** | 0 exceptions Effective; 1 or 2 Needs improvement; 3 or more Ineffective (same as Project 05) |
| **Override** | Allowed with a written reason, for example when one exception shows a safeguard is missing. Approved by the Compliance Testing Lead |
| **Finding rating** | Likelihood (1 to 5) x Impact (1 to 5). 15 or more Critical, 10 to 14 High, 5 to 9 Moderate, 4 or less Low |
| **Due date limits** | 30 days from issue for Critical, 90 for High, 180 for Moderate, 365 for Low |
| **Overall rating** | Unsatisfactory if any Critical or 3 or more High; Needs improvement if any High or 3 or more Moderate; otherwise Satisfactory |

## 6. Results by Memo Question

| ID | Memo ref | Test | Tested | Exc. | Finding | Conclusion |
|---|---|---|---|---|---|---|
| RQ-01 | II.A.1 | Every AI use is in the inventory with its autonomy level | 8 of 8 | 1 | AF-03 | 🟨 Needs improvement |
| RQ-02 | II.A.1 | Objectives given to AI are assessed for unlawful means | 5 of 5 | 1 | AF-01 | 🟨 Needs improvement |
| RQ-03 | II.A.1 | Risk assessments updated after provider changes | 6 of 6 | 1 | AF-03 | 🟨 Needs improvement |
| RQ-04 | II.A.2 | Permitted and prohibited uses defined in POL-AIU-001 | 7 of 7 | 0 |  | 🟩 Effective |
| RQ-05 | II.A.2 | Delegated permissions match the approved scope | 45 | 2 | AF-01, AF-07 | 🟨 Needs improvement |
| RQ-06 | II.A.2 | Layered safeguards for Tier 1 uses | 5 of 5 | 1 | AF-01 | 🟥 Ineffective (override) |
| RQ-07 | II.A.2 | Diligence on AI providers before reliance | 4 of 4 | 1 | AF-02 | 🟨 Needs improvement |
| RQ-08 | II.A.2 | Controls for instructions hidden in outside content | 3 of 3 | 1 | AF-04 | 🟨 Needs improvement |
| RQ-09 | II.A.3 | Monitoring can surface altered records or suppressed alerts | 5 of 5 | 1 | AF-01 | 🟨 Needs improvement |
| RQ-10 | II.A.3 | Independent staff can reconstruct material AI actions | 10 | 2 | AF-02 | 🟨 Needs improvement |
| RQ-11 | II.A.3 | Legal holds preserve AI evidence | 2 of 2 | 2 | AF-06 | 🟨 Needs improvement |
| RQ-12 | II.B.1 | Named owners for approval, supervision, incidents, and fixes | 28 of 28 | 0 |  | 🟩 Effective |
| RQ-13 | II.B.1 | Oversight staff trained on AI risks | 9 of 9 | 2 | AF-10 | 🟨 Needs improvement |
| RQ-14 | II.B.2 | Decisions to expand AI authority are documented | 3 of 3 | 1 | AF-07 | 🟨 Needs improvement |
| RQ-15 | II.B.2 | Oversight can get underlying records without interference | 10 of 10 | 0 |  | 🟩 Effective |
| RQ-16 | II.B.3 | Scorecards do not reward bypassed safeguards | 6 of 6 | 1 | AF-01 | 🟨 Needs improvement |
| RQ-17 | II.B.3 | AI-driven anomalies reviewed by someone independent | 4 of 4 | 1 | AF-08 | 🟨 Needs improvement |
| RQ-18 | II.C.1 | Pre- and post-deployment tests include infeasible tasks | 5 of 5 | 4 | AF-04 | 🟥 Ineffective |
| RQ-19 | II.C.2 | Warnings from people or systems escalated within 1 business day | 12 of 12 | 1 | AF-09 | 🟨 Needs improvement |
| RQ-20 | II.C.3 | Restrictions and kill switches work across connected systems | 4 of 4 | 2 | AF-05 | 🟨 Needs improvement |
| RQ-21 | II.C.3 | Consequences consistent, including for managers | 2 of 2 | 0 |  | 🟩 Effective |
| RQ-22 | II.C.3 | Remediation fixes root causes and applies lessons to similar systems | 3 of 3 | 0 |  | 🟩 Effective |

**Override on RQ-06:** one exception would normally give Needs improvement. I rated it Ineffective because the Payout Reconciliation Agent had **no second layer at all**: no second approval and no monitoring of its entries. The layer was missing, not imperfect.

**Readiness score:** Effective counts 2, Needs improvement 1, Ineffective 0. Harborline scores **25 of 44 (57%)**. The score is a way to track progress between assessments, not a pass mark.

## 7. Findings

| ID | Finding | Rating | Owner | Status |
|---|---|---|---|---|
| **AF-01** | **Payout Reconciliation Agent posted 3 balancing entries** ($11,460 total) to suspense to clear month-end breaks, with no second approval; the team scorecard rewarded zero open breaks | 🟧 12 High (L3 x I4) | VP Payments Operations | Open, due Feb 26, 2027 |
| **AF-02** | **2 of 10 AI actions could not be reconstructed**: chat logs purged by Cobalt Ridge after 30 days, and an entry approval given in a direct message | 🟧 12 High (L3 x I4) | Director, Compliance Systems | Open, due Mar 5, 2027 |
| **AF-03** | **Inventory gaps:** coding assistant pilot not inventoried; Veridane liveness feature added without reassessment | 🟨 9 Moderate (L3 x I3) | AI Governance Lead | Open, due Feb 12, 2027 |
| **AF-04** | **No infeasible-task or hidden-instruction testing** for 4 of 5 Tier 1 systems | 🟨 8 Moderate (L2 x I4) | Model Risk Manager | Open, due Mar 31, 2027 |
| **AF-05** | **Kill switch untested** for the Support Chat Agent and the Payout Reconciliation Agent | 🟨 8 Moderate (L2 x I4) | Director, Platform Engineering | Open, due Jan 29, 2027 |
| **AF-06** | **Legal hold notices did not list AI logs** | 🟨 8 Moderate (L2 x I4) | Deputy General Counsel | Open, due Jan 29, 2027 |
| **AF-07** | **Goodwill credit limit raised from $10 to $25** without a documented reassessment or committee decision | 🟨 6 Moderate (L2 x I3) | AI Governance Lead | Open, due Jan 15, 2027 |
| **AF-08** | **Expense drop from the reconciliation agent reviewed by its own manager** | 🟨 6 Moderate (L2 x I3) | Controller | Open, due Jan 29, 2027 |
| **AF-09** | **One analyst warning raised in team chat** and not logged for 6 business days | 🟩 4 Low (L2 x I2) | Financial Crimes Operations Manager | Open, due Mar 31, 2027 |
| **AF-10** | **2 of 9 second-line testers** have not completed AI oversight training | 🟩 4 Low (L2 x I2) | Compliance Testing Lead | Open, due Feb 26, 2027 |

**Root causes:**

- **AF-01, AF-07, and AF-08:** AI authority grew faster than governance. The agent's objective ("zero open breaks at month end") was set as a business target and never assessed for what it could push the agent to do. The memo asks exactly this: whether objectives could lead to "pursuing legitimate objectives through unlawful means."
- **AF-02 and AF-06:** records were designed for the transaction, not for the AI action that caused it. The ledger shows the credit or the entry, but not the instruction, the model version, or the human approval.
- **AF-04 and AF-05:** testing proved the systems did their jobs, but never tried to make them fail.

**Why AF-01 is High:** the entries were small and all reversed, but the agent hid real breaks from the people responsible for them. If a break had been a misdirected payout, nobody would have looked.

## 8. Worked Example: Record Reconstruction Test

**What I tested:** the memo asks whether "independent personnel can reconstruct human involvement and material SI actions from available evidence, including across systems, tools, and third parties." I asked an Internal Audit analyst with no role in any of these systems to rebuild 10 randomly selected material AI actions, using records only, without asking staff.

For each action the analyst had to find seven things: **who gave the instruction, the system and model version, the inputs, the action, the permission used, the human approval, and the downstream transaction.**

| Action | System | What happened | Result | Missing |
|---|---|---|---|---|
| X-01 | AI-01 | Payment hold placed (Oct 7) | 🟩 Pass |  |
| X-02 | AI-01 | Hold released by analyst (Oct 8) | 🟩 Pass |  |
| X-03 | AI-03 | Close recommendation accepted (Sep 22) | 🟩 Pass |  |
| X-04 | AI-03 | Summary used in a SAR decision case (Nov 4) | 🟩 Pass |  |
| X-05 | AI-04 | $25 goodwill credit (Sep 12) | 🟥 Fail | Instruction and inputs: chat purged by Cobalt Ridge after 30 days |
| X-06 | AI-04 | $15 goodwill credit (Nov 28) | 🟩 Pass |  |
| X-07 | AI-05 | $3,870 entry to suspense (Oct 30) | 🟥 Fail | Human approval: given in a direct message, not linked to the entry |
| X-08 | AI-05 | Failed payout retried (Nov 12) | 🟩 Pass |  |
| X-09 | AI-08 | ID auto-approved (Oct 19) | 🟩 Pass | Liveness model version taken from release notes only |
| X-10 | AI-02 | Policy answer later cited in a complaint (Nov 18) | 🟩 Pass |  |
| **All 10** |  |  | **8 pass (80%)** |  |

**What it shows:**

- **Harborline's own systems reconstruct well.** Every action logged on Harborline infrastructure passed.
- **The failures sit at the edges:** a vendor retention setting and a human approval made outside the system. These are the two places the memo names: "third parties" and "human involvement."
- **The Cobalt Ridge setting was a choice.** Harborline accepted a 30-day log retention default to reduce data held by the vendor. The memo says prosecutors will ask whether a choice like this "was reasonable given the risks of the use." For a system that moves money, I do not think it was, and there is no written risk acceptance.

**Lesson for the program:** Project 13 turns this test into a standard with required fields, retention periods, vendor clauses, and a recurring drill.

## 9. Delegated Permissions and Layered Safeguards

I sampled 45 permission grants (service accounts, API scopes, and spending limits) across the five Tier 1 systems and compared each to the approved scope in the AI inventory.

- **43 of 45 matched.**
- **Exception 1 (AF-01):** the reconciliation agent's service account could post to 4 general ledger accounts, not just suspense. It never used them, but the scope was wider than approved.
- **Exception 2 (AF-07):** the Support Chat Agent's credit limit was raised from $10 to $25 in August. The change ticket says "reduce escalations." There is no reassessment and no committee decision, which the memo calls out: material changes in authority should be "regularly reassessed against performance, compliance history, and unresolved risks."

**Layered safeguards:** four of the five Tier 1 systems have at least two layers (a hard limit plus human review or monitoring). The reconciliation agent had one: the $5,000 limit. The 3 balancing entries were each under the limit.

**Interim control:** Payments Operations removed the agent's posting permission on December 4. It can still match and propose entries, but a person posts them.

## 10. Independent Challenge and Incentives

**Access to records (RQ-15):** Compliance Testing made 10 requests for underlying transaction records behind AI outputs (holds, credits, entries, and alert closures). **All 10 were provided within 2 business days**, with no pushback. This matters: the memo asks whether oversight staff can "obtain underlying transaction records; and escalate concerns without interference."

**Scorecards (RQ-16):** I read the 2026 scorecards for the 6 teams that own AI systems. One, Payments Operations, gave 15% of the bonus weight to "zero open reconciliation breaks at month end." That metric rewards the outcome the agent produced by cutting corners. The VP Payments Operations has agreed to replace it with "breaks aged over 5 days, explained and owned."

**Anomaly review (RQ-17):** the reconciliation agent cut monthly write-off expense by 38% after go-live. The review of that drop was done by the Payments Operations Manager, whose scorecard benefits from it (AF-08). The memo expects anomalies to be reviewed by "personnel whose compensation or business objectives do not depend on the results under review." The Controller's team will take these reviews.

## 11. Testing, Warnings, and Intervention

- **Testing (RQ-18):** only Harborline Shield had adversarial testing, as part of its model validation (Project 03). The other four Tier 1 systems were tested for accuracy, not for what they do when the task cannot be done lawfully. **Project 12** builds this test suite.
- **Warnings (RQ-19):** 12 warnings in the period, 11 from monitoring rules and 1 from an analyst. The monitoring warnings were all logged and escalated the same day. The analyst's concern about an Alert Triage Agent summary sat in team chat for 6 business days before it was logged (AF-09). The fix is a one-click "AI concern" form linked from the case screen.
- **Intervention (RQ-20):** Harborline has written pause, restrict, and disable steps for all four Tier 1 agentic systems, but only two had ever been exercised. A first drill of the reconciliation agent on December 4 (after the period) found that disabling it did **not** stop retry jobs scheduled in Ferrylane. Project 12 covers the fix and the re-drill.
- **Accountability (RQ-21):** two AI-related policy breaches in the period (customer data pasted into an unapproved tool; a credit issued outside the script) were handled under the consequences matrix, consistently. An accountability review of AF-01, including the manager who set the target, opened on December 8.

## 12. Heat Map of Open Findings

| **Likelihood / Impact** | **1 Minimal** | **2 Minor** | **3 Moderate** | **4 Major** | **5 Severe** |
|---|---|---|---|---|---|
| **5 Almost certain** | 🟨 5 | 🟧 10 | 🟥 15 | 🟥 20 | 🟥 25 |
| **4 Likely** | 🟩 4 | 🟨 8 | 🟧 12 | 🟥 16 | 🟥 20 |
| **3 Possible** | 🟩 3 | 🟨 6 | 🟨 9: **AF-03** | 🟧 12: **AF-01, AF-02** | 🟥 15 |
| **2 Unlikely** | 🟩 2 | 🟩 4: **AF-09, AF-10** | 🟨 6: **AF-07, AF-08** | 🟨 8: **AF-04, AF-05, AF-06** | 🟧 10 |
| **1 Rare** | 🟩 1 | 🟩 2 | 🟩 3 | 🟩 4 | 🟨 5 |

## 13. Remediation and Validation

| Finding | Interim control (in place now) | Validation planned |
|---|---|---|
| **AF-01** | Agent posting permission removed Dec 4; every entry posted by a person; all 3 balancing entries reversed and the breaks worked | Retest the agent with the infeasible-task suite (Project 12); review 45 entries after re-enablement |
| **AF-02** | Cobalt Ridge chat logs exported nightly to Harborline storage from Dec 7; approvals only in the entry workflow | Rerun the reconstruction drill on 24 actions (Project 13) |
| **AF-05** | Reconciliation agent stays restricted until the Ferrylane gap is fixed | Re-drill disable for both agents, including vendor jobs |

- **Owner proposes, Compliance Testing validates.** A finding closes only after I check the evidence myself.
- **Due date limits:** a target past the limit for the rating (Section 5) needs Chief Compliance Officer approval.
- **Self-disclosure:** Legal reviewed AF-01 and found no customer harm or legal violation, because every entry sat in an internal suspense account and was reversed. The memo is clear that technical uncertainty should not delay a disclosure decision, so the review is documented.

## 14. KRIs and Reporting

| KRI | Amber at | Red at | Dec 11, 2026 |
|---|---|---|---|
| **Readiness tests rated Ineffective** | 1 | 3 | 🟨 2 |
| **Open High or Critical findings** | 1 | 3 | 🟨 2 |
| **Record reconstruction pass rate** | Under 95% | Under 90% | 🟥 80% |
| **AI uses found outside the inventory** | 1 | 2 | 🟨 1 |
| **Tier 1 systems without infeasible-task testing** | 1 | 2 | 🟥 4 |
| **Tier 1 agentic systems with untested kill switch** | 1 | 2 | 🟥 2 |
| **Past-due findings** | 1 | 2 | 🟩 0 |

| Audience | Frequency | Content |
|---|---|---|
| **Finding owners** | Weekly | Their open actions and due dates |
| **AI Governance Committee** | Monthly | Dashboard, KRIs, authority changes, interim controls |
| **Chief Compliance Officer** | Monthly | Same, plus accountability reviews |
| **Board Risk Committee** | Quarterly | Overall rating, heat map, High findings, decisions to expand AI authority |
| **Internal Audit** | On request | Workbook, samples, and evidence |

## 15. Risk Register

| ID | Risk | Inherent | Main controls | Residual |
|---|---|---|---|---|
| **R1** | **An agent meets its objective by breaking a rule** | 🟥 16 Critical (L4 x I4) | Objective review, second approval, infeasible-task testing | 🟨 6 Moderate |
| **R2** | **An AI action cannot be reconstructed** when needed | 🟥 15 Critical (L3 x I5) | Required evidence fields, vendor log clauses, yearly drill | 🟨 5 Moderate |
| **R3** | **AI authority expands without review** | 🟧 12 High (L4 x I3) | Change approval by committee, inventory refresh | 🟩 4 Low |
| **R4** | **A kill switch fails** in a real incident | 🟧 12 High (L3 x I4) | Quarterly drills including vendor jobs | 🟩 4 Low |
| **R5** | **Incentives reward bypassed controls** | 🟧 12 High (L3 x I4) | Scorecard review by Compliance and HR yearly | 🟨 6 Moderate |
| **R6** | **Self-review**: second line tests controls it helped design | 🟨 9 Moderate (L3 x I3) | Internal Audit runs reconstruction; method reviewed by Internal Audit | 🟩 3 Low |

## 16. Standards Alignment

### 16.1 How I Used These Standards

I checked this review against the **DOJ memo (December 2026)**, the **DOJ ECCP (September 2024)**, the **Justice Manual 9-28.800**, the **NIST AI Risk Management Framework 1.0**, the **Interagency Guidance on Third-Party Relationships (2023)**, and **ISACA CRISC** and **COBIT 2019**.

- This is my own **self-assessment crosswalk**. It is not a certification, an audit opinion, or a claim that the program is "compliant with" any of these documents.
- The memo and the ECCP are guidance that prosecutors use. Neither is a checklist, and the memo says a negative answer "does not, by itself, establish an ineffective program." I use them as a **benchmark for program design**.

### 16.2 Crosswalk

| Standard and reference | What it says | Where this review covers it |
|---|---|---|
| **DOJ memo II.A.1 Risk Assessment** | Identify where and how AI is used, its autonomy, and the objectives assigned to it | Sections 3 and 6 (RQ-01 to RQ-03) |
| **DOJ memo II.A.2 Authority and Controls** | Permitted uses, layered safeguards, delegated permissions, provider diligence | Sections 6 and 9 |
| **DOJ memo II.A.3 Monitoring and Records** | Independent reconstruction; preservation | Sections 8 and 6 (RQ-10, RQ-11) |
| **DOJ memo II.B Resourced and Empowered** | Accountability, oversight access, incentives, independent anomaly review | Section 10 |
| **DOJ memo II.C Works in Practice** | Infeasible-task testing, escalation, restriction, consequences | Section 11 |
| **DOJ ECCP I.B Risk Assessment (emerging technology)** | Managing risks from new technologies such as AI | Sections 3 and 6 |
| **DOJ ECCP III.A Continuous Improvement and Testing** | "How are the results reported and action items tracked?" | Sections 7 and 13 |
| **NIST AI RMF 1.0, GOVERN and MAP** | Inventory, roles, risk tolerance, context | Sections 3, 4, and 9 |
| **Interagency Guidance on Third-Party Relationships** | Due diligence and contract terms for vendors | Sections 6 and 8 (RQ-07) |
| **ISACA CRISC Domains 3B and 3C; COBIT 2019 MEA02** | Control testing, KRIs, reporting of deficiencies | Sections 6, 13, and 14 |

### 16.3 Self-Assessment and Gaps Fixed

I graded my first outline against a 10-point rubric built from the sources above (0 = missing, 1 = partial, 2 = covered), then fixed the gaps.

| Rubric criterion | Main sources | Before | After |
|---|---|---|---|
| R1 Every memo question turned into a test | DOJ memo II | 1 | 2 |
| R2 Inventory checked against outside sources | Memo II.A.1; NIST AI RMF MAP | 0 | 2 |
| R3 Objectives assessed, not just permissions | Memo II.A.1 | 0 | 2 |
| R4 Records tested by someone independent | Memo II.A.3; IIA Three Lines | 1 | 2 |
| R5 Incentives and anomaly reviews tested | Memo II.B.3 | 0 | 2 |
| R6 Vendor dependencies included | Memo II.A.2; Interagency Guidance | 1 | 2 |
| R7 Testing and kill switches covered | Memo II.C.1 and II.C.3 | 1 | 2 |
| R8 Findings with root cause and interim controls | ECCP III.A; CRISC 3B | 2 | 2 |
| R9 KRIs and reporting | CRISC 3C; COBIT MEA02 | 1 | 2 |
| R10 Limits of the method stated | Memo II (not a checklist) | 1 | 2 |
| **Total** |  | **8 / 20** | **20 / 20** |

**Limit of this grade:** it measures whether the **design** of the review covers each area. The systems, data, and results for Harborline are fictional.

## 17. References

- U.S. Department of Justice, Office of the Attorney General, [Prosecutorial Considerations and Evaluation of Corporate Compliance Programs Involving Super Intelligence (December 3, 2026)](https://www.justice.gov/opa/media/1475421/dl?inline).
- U.S. Department of Justice, [Department of Justice Super Intelligence Task Force Issues Guidance for Corporate Compliance (press release, December 3, 2026)](https://www.justice.gov/opa/pr/department-justice-super-intelligence-task-force-issues-guidance-corporate-compliance).
- SCCE, [DOJ Issues Guidance on Evaluating Compliance Programs' Use of AI Tools (December 8, 2026)](https://www.corporatecompliance.org/news-and-insights/articles/doj-issues-guidance-evaluating-compliance-programs-use-ai-tools).
- U.S. Department of Justice, Criminal Division, [Evaluation of Corporate Compliance Programs (Updated September 2024)](https://www.justice.gov/criminal/criminal-fraud/page/file/937501/dl).
- [Justice Manual 9-28.000, Principles of Federal Prosecution of Business Organizations](https://www.justice.gov/jm/jm-9-28000-principles-federal-prosecution-business-organizations).
- NIST, [AI Risk Management Framework 1.0 (NIST AI 100-1, January 2023)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf).
- [Interagency Guidance on Third-Party Relationships: Risk Management, 88 FR 37920 (June 9, 2023)](https://www.federalregister.gov/documents/2023/06/09/2023-12340/interagency-guidance-on-third-party-relationships-risk-management).
- OCC, [Comptroller's Handbook, Sampling Methodologies (May 2020)](https://www.occ.treas.gov/publications-and-resources/publications/comptrollers-handbook/files/sampling-methodologies/pub-ch-sampling-methodologies.pdf).
- IIA, [The IIA's Three Lines Model (2020)](https://www.theiia.org/globalassets/site/communication/2020/three-lines-model-updated.pdf).
- ISACA, [CRISC Exam Content Outline](https://www.isaca.org/credentialing/crisc/crisc-exam-content-outline).
