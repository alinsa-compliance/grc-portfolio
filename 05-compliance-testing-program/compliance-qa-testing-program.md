# Portfolio Sample: Compliance QA Testing Program

*Prepared by Alexandra Sanchez | November 2026 | Version 1*

**Portfolio sample notice:** This is a **portfolio sample using a fictional company**. Harborline Financial, Inc. and all names, tests, samples, issues, and dates below are invented for illustration. Any resemblance to real organizations is coincidental. This document is not legal advice.

## Executive Summary

**Purpose:** how **Compliance Testing** decides what to test, how much, and how often, and how findings get **fixed and proven fixed**.

**Scope:** second-line testing of 14 requirements in AML, payments, privacy, fraud, complaints, vendors, and policies. Harborline is a **money services business (MSB)**.

- A **priority score** (impact x likelihood, plus points for **change, prior issues, complaints**) sets **frequency** and **sample size** (59, 45, or 22).
- **Written scripts** with pass criteria set before fieldwork. **Random samples** from a **reconciled population**.
- Issues get a **rating, root cause, owner, and due date**, and close only after **validation**.

| 2026 results (as of Nov 30, 2026) | Result | Target |
|---|---|---|
| **Tests completed on time** | 🟩 **31 of 32 (96.9%)** | 90% |
| **Tests past their report date** | 🟨 **2** | 0 |
| **Ineffective conclusions** | 🟨 **1** (plus 25 Effective, 6 Needs improvement) | 0 |
| **Issues past due** | 🟨 **2 of 7** | 0 |

**Decision for the Compliance Committee:** **approve the 2027 plan of 36 tests**, with five High areas tested quarterly.

**Top actions:**

1. **Close the two past-due issues** (CT-26-05, CT-26-06) by Dec 31, 2026.
2. **Validate the payment hold fix** (CT-26-03) in the Q4 test.
3. **Extend the Reg E alert** to results letters (CT-26-07, Feb 22, 2027).

## Contents

*Select any section below to jump to it.*

- [1. Author Note](#1-author-note)
- [2. Purpose, Scope, and Independence](#2-purpose-scope-and-independence)
  - [2.1 What Compliance Testing Covers](#21-what-compliance-testing-covers)
  - [2.2 Where Testing Sits in the Three Lines](#22-where-testing-sits-in-the-three-lines)
- [3. Test Universe and Risk-Based Selection](#3-test-universe-and-risk-based-selection)
  - [3.1 Priority Score](#31-priority-score)
  - [3.2 2026 Ratings](#32-2026-ratings)
- [4. 2027 Annual Testing Plan](#4-2027-annual-testing-plan)
- [5. Sample Size Methodology](#5-sample-size-methodology)
  - [5.1 The Idea in Plain Terms](#51-the-idea-in-plain-terms)
  - [5.2 Harborline's Standard Sizes](#52-harborlines-standard-sizes)
  - [5.3 Selecting the Sample](#53-selecting-the-sample)
- [6. Test Frequency and Triggers](#6-test-frequency-and-triggers)
- [7. Test Scripts](#7-test-scripts)
  - [7.1 What Every Script Contains](#71-what-every-script-contains)
  - [7.2 Example: Reg E Error Resolution](#72-example-reg-e-error-resolution)
- [8. Pass Criteria and Test Conclusions](#8-pass-criteria-and-test-conclusions)
- [9. Issue Rating](#9-issue-rating)
- [10. Root Cause Analysis](#10-root-cause-analysis)
- [11. Remediation Tracking and Validation](#11-remediation-tracking-and-validation)
- [12. Reporting to Committee](#12-reporting-to-committee)
- [13. Data Access and Testing Resources](#13-data-access-and-testing-resources)
- [14. Program Metrics and KRIs](#14-program-metrics-and-kris)
- [15. Quality of Our Own Work and Continuous Improvement](#15-quality-of-our-own-work-and-continuous-improvement)
- [16. 2026 Results](#16-2026-results)
- [17. Standards Alignment](#17-standards-alignment)
  - [17.1 How I Used These Standards](#171-how-i-used-these-standards)
  - [17.2 Crosswalk](#172-crosswalk)
  - [17.3 Self-Assessment and Gaps Fixed](#173-self-assessment-and-gaps-fixed)
- [18. References](#18-references)

## 1. Author Note

This sample shows how I would **design and run a compliance testing program** from the ground up.

I spent **more than six years in bank compliance testing**, where I designed testing plans myself: **what to test, how big the sample should be, and how often to test**. This program is modeled on that work, rebuilt for a fictional company so I can show the method without using any real employer's details.

The company is the same fictional fintech as my other samples, **Harborline Financial, Inc.** Several tests here check the processes from my earlier samples: the DSR process (Project 02), payment hold reviews (Project 03), the AI assistant QA program (Project 04), and the policy library (Project 06).

The working tool is the [Compliance Testing Workbook](https://docs.google.com/spreadsheets/d/1lsQ-GGGPFQWPKgBTtEK2_ifE05PmGzBt7fIeIXcoG94/edit). It holds the test universe and scoring, the testing calendar, a sample size calculator, a reproducible random sample, a completed Reg E test worksheet, the issues log, and a dashboard.

## 2. Purpose, Scope, and Independence

### 2.1 What Compliance Testing Covers

- **Purpose:** give the Compliance Committee **evidence** that key controls work in practice, and find problems before a regulator or customer does.
- **In scope:** the 14 requirements in the test universe (Section 3), across US federal rules, state privacy law, GDPR for Harborline Europe Ltd, and Harborline policy.
- **Out of scope:** financial reporting controls, IT general controls, and the BSA **independent review**, which Internal Audit performs.

### 2.2 Where Testing Sits in the Three Lines

I use the **IIA's Three Lines Model (2020)** to set who does what:

- **First line:** business teams own their controls and fix issues.
- **Second line:** Compliance Testing. The model lists **compliance with laws and regulations** and **quality assurance** among the risk areas that second line roles can cover.
- **Third line:** Internal Audit gives **independent assurance** on all of this, including our own work.

**How we stay objective:**

- Testers **do not test a process they designed, run, or advised on** in the last 12 months.
- Testers report to the **Chief Compliance Officer**, not to any business line.
- Results go to the **Compliance Committee unchanged**. Business owners can add a written response but cannot edit findings.

**What I do not claim:** the IIA's Global Internal Audit Standards define independence for **internal audit**: "the freedom from conditions that may impair the ability of the internal audit function to carry out internal audit responsibilities in an unbiased manner." Compliance Testing is a **second line** function, so it is **objective but not independent** in that sense.

**The BSA independent review:** the MSB rule requires a review "to monitor and maintain an adequate program," and the reviewer cannot be the person designated as the BSA compliance officer (31 CFR 1022.210(d)(4)). Internal Audit performs that review. Our test results are one input to it.

## 3. Test Universe and Risk-Based Selection

### 3.1 Priority Score

The test universe lists every **requirement we can test** with an owner and a citation. Each one gets a **priority score**:

- **Impact** (1 to 5): harm to customers, legal exposure, and size of the population.
- **Likelihood** (1 to 5): how complex the process is, how manual it is, and what past results showed.
- **Plus 3 points each** for: a **major change** in the last 12 months, a **prior issue**, and a **complaint or incident signal**.

| Priority score | Risk rating | Frequency | Sample size |
|---|---|---|---|
| **15 or more** | 🟧 **High** | Quarterly | 59 |
| **9 to 14** | 🟨 **Moderate** | Twice a year | 45 |
| **8 or less** | 🟩 **Low** | Yearly | 22 |

**Coverage rule:** every requirement in the universe is tested **at least once a year**, whatever its score.

### 3.2 2026 Ratings

| ID | Test area | Citation | Score | Rating |
|---|---|---|---|---|
| **U01** | Reg E error resolution | 12 CFR 1005.11(c) | 25 | 🟧 High |
| **U02** | SAR filing timeliness | 31 CFR 1022.320(b)(3) | 18 | 🟧 High |
| **U11** | Payment hold reviews | PRC-FRD-005 (Project 03) | 18 | 🟧 High |
| **U04** | Customer due diligence at onboarding | 31 CFR 1022.210(d)(1); POL-AML-001 | 15 | 🟧 High |
| **U08** | Privacy rights requests | Civ. Code 1798.130(a)(2)(A); GDPR Art. 12(3) | 15 | 🟧 High |
| **U03** | SAR confidentiality | 31 CFR 1022.320(d) | 13 | 🟨 Moderate |
| **U07** | AML training completion | 31 CFR 1022.210(d)(3) | 12 | 🟨 Moderate |
| **U10** | Complaints handling | POL-CMP-001 | 12 | 🟨 Moderate |
| **U13** | AI assistant QA operation | Project 04 program | 12 | 🟨 Moderate |
| **U09** | Vendor due diligence | 16 CFR 314.4(f); POL-TPR-001 | 11 | 🟨 Moderate |
| **U05** | Sanctions screening alerts | PRC-AML-006 | 10 | 🟨 Moderate |
| **U12** | Policy library reviews | KB-GOV-001 (Project 06) | 9 | 🟨 Moderate |
| **U06** | Funds transfer recordkeeping | 31 CFR 1010.410(e) | 6 | 🟩 Low |
| **U14** | SAR record retention | 31 CFR 1022.320(c) | 3 | 🟩 Low |

## 4. 2027 Annual Testing Plan

The plan has **36 tests**: 20 for the five High areas, 14 for the seven Moderate areas, and 2 for the Low areas.

| Quarter | Tests | Areas |
|---|---|---|
| **Q1** | 10 | All five High areas; SAR confidentiality; sanctions alerts; AML training; vendor due diligence; first test of the AI assistant QA program |
| **Q2** | 7 | All five High areas; complaints handling; policy library reviews |
| **Q3** | 12 | All five High areas; the five Q1 Moderate areas again; funds transfer records; SAR record retention |
| **Q4** | 7 | All five High areas; complaints handling; policy library reviews |

Each test has a **planned start**, a **report date six weeks later**, and a named tester in the workbook's Testing Calendar.

**Before the plan is final**, I re-score the universe with 2026 results. Areas with 2026 issues get the prior-issue points, so they stay High or move up.

## 5. Sample Size Methodology

### 5.1 The Idea in Plain Terms

A sample answers one question: **can we say, with enough confidence, that the error rate is below a level we can accept?** Two choices set the size:

- **Confidence level:** how sure we want to be. Higher confidence means a bigger sample.
- **Tolerance rate:** the highest error rate we can live with. A lower tolerance means a bigger sample.

If a random sample of that size has **zero errors**, we can make that statement. The size **does not depend on the population size** once the population is large.

I use the table in the **OCC Comptroller's Handbook, Sampling Methodologies (2020)**, which is built on this formula: **n = ln(1 - confidence) / ln(1 - tolerance)**, rounded up.

| Tolerance rate | 90% confidence | 95% confidence | 99% confidence |
|---|---|---|---|
| **3%** | 76 | 99 | 152 |
| **5%** | 45 | **59** | 90 |
| **10%** | **22** | 29 | 44 |

### 5.2 Harborline's Standard Sizes

| Risk rating | Confidence | Tolerance | Sample size |
|---|---|---|---|
| **High** | 95% | 5% | **59** |
| **Moderate** | 90% | 5% | **45** |
| **Low** | 90% | 10% | **22** |

**Special cases:**

- **Small populations:** if there are fewer items than the sample size, **test all of them**.
- **Controls that run a few times a year** (for example, a quarterly certification): test **every occurrence** in the period.
- **Known high-risk items** (for example, notices from a branch with a prior issue): we may add them on purpose, but they are **reported separately** and do not count toward the conclusion. The OCC handbook calls this **judgmental sampling**, and its results cannot be applied to the whole population.

### 5.3 Selecting the Sample

1. Get the **full population** for the test period from the system of record.
2. **Reconcile the count** to an independent report (for example, a monthly volume report). If it does not match, stop and find out why.
3. Give every item a **random number**, generated once with a recorded seed and saved as values so the selection can be repeated.
4. Select the items with the **lowest random numbers** up to the sample size.

The workbook's **Sample Selection** tab shows this for test T26-U01-Q4: **214 notices**, reconciled to the source report, **59 selected**.

## 6. Test Frequency and Triggers

**Planned frequency** comes from the risk rating (Section 3). On top of that, an **unplanned test** is added within 90 days when:

- A **new law or rule** changes a tested requirement (from the change-in-law intake in Project 06).
- A **major system or process change** goes live, such as a new case system or a new model threshold.
- A **complaint trend, incident, or audit finding** points to a control failure.
- An issue is **remediated** and needs **validation** (Section 11).

## 7. Test Scripts

### 7.1 What Every Script Contains

- **Objective** and the **requirement with its citation**.
- **Population** definition, period, and source system.
- **Sample size** and how it was picked.
- **Attributes:** the specific yes or no checks, each tied to the rule.
- **Evidence** to collect for each item.
- **Pass criteria and conclusion rules** (Section 8), written before fieldwork.
- **Tester, peer reviewer, and dates.**

### 7.2 Example: Reg E Error Resolution

**Requirement:** 12 CFR 1005.11(c). Scope is notices on accounts open more than 30 days, with no point-of-sale or foreign transactions, so the **10 business day and 45 day** limits apply.

| Attribute | Check | Rule |
|---|---|---|
| **A1** | Error determined within **10 business days**, or provisional credit given within 10 business days and determined within **45 days** | 1005.11(c)(1) and (c)(2) |
| **A2** | Results reported to the consumer within **3 business days** after the investigation | 1005.11(c)(1) |
| **A3** | Error corrected within **1 business day** after it was found (N/A if no error) | 1005.11(c)(1) |

The **Test Worksheet** tab calculates each attribute from the dates using business days and the Holidays tab. The tester only enters dates and evidence notes.

**Result of T26-U01-Q4:** **2 exceptions in 59** (3.4%). One notice took 12 business days with no provisional credit. One results letter went out 5 business days late. Conclusion: **Needs improvement**, issue CT-26-07.

## 8. Pass Criteria and Test Conclusions

Each item **passes** only if every attribute passes. The test conclusion follows fixed rules:

| Conclusion | Rule |
|---|---|
| 🟩 **Effective** | **Zero exceptions** in a statistical sample. We can say, at the stated confidence, that the error rate is below the tolerance rate. |
| 🟨 **Needs improvement** | **One or two exceptions** with no sign of a systemic failure. An issue is raised. |
| 🟥 **Ineffective** | **Three or more exceptions**, or **any exception** that shows the control is missing or a legal deadline was missed broadly. An issue is raised and the area moves to High. |

**Why one exception matters:** the sample sizes assume zero errors. With even one, we can no longer say the error rate is below the tolerance, so it is always reported.

## 9. Issue Rating

| Rating | When it applies | Remediation due |
|---|---|---|
| 🟧 **High** | Customer harm, a missed legal deadline, or a regulatory reporting failure; or an Ineffective conclusion | **90 days** |
| 🟨 **Moderate** | Control weakness with limited harm; a policy breach with no legal effect | **180 days** |
| 🟩 **Low** | Documentation or process gaps with no customer or legal effect | **365 days** |

**Extensions:** one extension, approved by the Chief Compliance Officer, with a written reason. A second extension goes to the Compliance Committee.

## 10. Root Cause Analysis

Every Moderate or High issue gets a **root cause**, not just a description of what went wrong. I use a short **"why" chain** with the process owner until we reach something a fix can change.

Each root cause goes in one of **five categories**, so we can spot patterns across tests:

- **People:** staffing, training, or turnover.
- **Process:** a step is missing, unclear, or done by hand.
- **Technology:** a system does not flag, block, or record what it should.
- **Policy or design:** the policy or control was wrong from the start.
- **Third party:** a vendor did not perform.

**Pattern check:** each quarter I look across all open and closed issues. In 2026, **two Reg E issues** (CT-26-01 and CT-26-07) traced to the same alert, which showed the first fix was too narrow.

## 11. Remediation Tracking and Validation

1. **Action plan:** the first-line owner writes the fix, the owner's name, and the due date within **15 business days** of the report.
2. **Tracking:** the Issues Log works out the due date from the rating and flags anything past due against the reporting date.
3. **Remediated:** the owner gives evidence that the fix is in place. The past-due clock stops, and the issue waits for validation.
4. **Validation:** Compliance Testing runs a **new sample** after the fix has operated for at least one full cycle. A tester who did not raise the issue does the validation.
5. **Closed** only if validation passes. If it fails, the issue reopens with a new due date and goes to the Committee.

## 12. Reporting to Committee

| Audience | Frequency | Content |
|---|---|---|
| **Business owners** | End of each test | Draft findings; 5 business days to respond |
| **Chief Compliance Officer** | Monthly | Dashboard: plan status, new issues, past-due issues, KRIs |
| **Compliance Committee** | Quarterly | Test conclusions, issue aging, root cause patterns, validation results, plan changes for approval |
| **Board Risk Committee** | Yearly | Program summary and the next year's plan |
| **Internal Audit** | Quarterly | Copies of all reports and workpapers on request |

Plan changes (adding, dropping, or moving tests) need **Compliance Committee approval** and are recorded in the minutes.

## 13. Data Access and Testing Resources

Testing only works if testers can **get the data on time** and **trust it**.

- **Read-only access** for testers to the case systems, payments ledger, AML case manager, and privacy tracker. Requests for other data are answered within **5 business days**.
- **Population completeness:** every population is reconciled to an independent count before sampling (Section 5.3).
- **Data quality checks:** testers confirm key date fields are filled and in range before calculating attributes.
- **Analytics:** where a full population can be tested with a query (for example, all SARs and their filing dates), we test **100%** instead of sampling.
- **Staffing:** three testers and a lead. The plan of 36 tests fits about **12 tests per tester per year**. If access is blocked or staffing falls short, the lead reports it to the Committee as a **resource risk**.

## 14. Program Metrics and KRIs

| KRI | Amber | Red | 2026 value |
|---|---|---|---|
| **Tests completed on time** | Under 90% | Under 80% | 🟩 96.9% |
| **Tests past their report date** | 1 | 3 or more | 🟨 2 |
| **Ineffective conclusions this year** | 1 | 2 or more | 🟨 1 |
| **Open High issues past due** | 1 | 2 or more | 🟩 0 |
| **Issues past due (all ratings)** | 1 | 3 or more | 🟨 2 |
| **Issues with extensions** | 2 | 4 or more | 🟩 1 |

I also track **validation pass rate** (2026: 3 of 3) and the **share of issues by root cause**.

## 15. Quality of Our Own Work and Continuous Improvement

- **Peer review:** a second tester reviews every workpaper before the report goes out.
- **Yearly methodology review:** I check the scoring, sample sizes, and conclusion rules against the year's results and any new guidance, and bring changes to the Committee.
- **Lessons learned:** after each Ineffective conclusion, I check whether earlier testing should have caught it and update scripts.
- **Internal Audit** reviews this program as part of its own plan.

## 16. 2026 Results

- **34 tests planned**; **32 completed**, **31 on time**. Two Q4 tests (customer due diligence, payment hold reviews) are in reporting past their date.
- **Conclusions:** 25 Effective, 6 Needs improvement, **1 Ineffective** (payment hold reviews in Q2: 9 of 59 holds reviewed after the 24-hour limit).
- **Issues:** 7 raised. **3 closed** after validation, **1 remediated** and waiting for validation, **3 open**, of which **2 are past due**.

| Issue | What we found | Rating | Root cause | Status |
|---|---|---|---|---|
| **CT-26-01** | Late provisional credit on 2 of 59 Reg E notices | High | Technology: no day-8 alert | Closed (validated) |
| **CT-26-02** | 3 of 45 new hires late on AML training | Moderate | Process: missing from onboarding checklist | Closed (validated) |
| **CT-26-03** | 9 of 59 payment holds reviewed late | High | People: weekend staffing | Remediated, pending validation |
| **CT-26-04** | 2 of 45 complaints acknowledged late | Moderate | Process: email complaints not logged | Closed (validated) |
| **CT-26-05** | 4 of 31 library documents past review date | Moderate | People: owners left, no reassignment | 🟥 Open, past due |
| **CT-26-06** | One GDPR extension notice sent late | Moderate | Process: no tracker prompt | 🟥 Open, past due |
| **CT-26-07** | 2 of 59 Reg E notices failed a time limit | High | Process: alert did not cover results letters | Open |

## 17. Standards Alignment

### 17.1 How I Used These Standards

I checked this program against the **DOJ Criminal Division's Evaluation of Corporate Compliance Programs (ECCP)**, **ISACA CRISC** and **COBIT 2019**, the **IIA's Three Lines Model** and **Global Internal Audit Standards**, and the **OCC's Sampling Methodologies** booklet.

- This is my own **self-assessment crosswalk**. It is not a certification, an audit opinion, or a claim that the program is "compliant with" any of these documents.
- The ECCP is guidance that prosecutors use when evaluating a company's compliance program. It says its topics "form neither a checklist nor a formula." I use it here as a **benchmark for program design**.
- COBIT objective names come from ISACA's public articles. The full COBIT 2019 text is a paid publication.

### 17.2 Crosswalk

| Standard and reference | What it says | Where this program covers it |
|---|---|---|
| **DOJ ECCP I.A Risk-Tailored Resource Allocation** | "Does the company deploy its compliance resources in a risk-based manner, with greater scrutiny applied to greater areas of risk?" | Sections 3, 4, and 5.2 |
| **DOJ ECCP II.B Data Resources and Access** | Whether compliance staff have "sufficient direct or indirect access to relevant sources of data to allow for timely and effective monitoring and/or testing" | Section 13 |
| **DOJ ECCP III.A Control Testing** | "what testing of controls, collection and analysis of compliance data ... does the company undertake? How are the results reported and action items tracked?" | Sections 7, 8, 11, and 12 |
| **DOJ ECCP III.A Evolving Updates and Measurement** | How often risk assessments and policies are updated; "How and how often does the company measure the success and effectiveness of its compliance program?" | Sections 3.2, 6, 14, and 15 |
| **DOJ ECCP III.C Analysis and Remediation** | "a thoughtful root cause analysis of misconduct and timely and appropriately remediate to address the root causes"; "Were any systemic issues identified?" | Sections 10 and 11 |
| **ISACA CRISC Domain 2** Risk assessment | Risk identification, analysis, and the risk register | Section 3 |
| **ISACA CRISC Domain 3B** Control design and implementation | Control testing and effectiveness evaluation | Sections 5, 7, and 8 |
| **ISACA CRISC Domain 3C** Risk monitoring and reporting | Action plans, KRIs, and reporting | Sections 11, 12, and 14 |
| **COBIT 2019 MEA01** Managed performance and conformance monitoring | Monitoring against agreed targets and systematic reporting | Sections 12 and 14 |
| **COBIT 2019 MEA02** Managed system of internal control | Monitoring and reviewing internal controls | Sections 7, 8, and 15 |
| **COBIT 2019 MEA03** Managed compliance with external requirements | Identifying and confirming compliance with external requirements | Sections 3 and 6 |
| **IIA Three Lines Model** Principles 3 to 5 | Second line roles include compliance and quality assurance; internal audit gives independent assurance | Section 2.2 |
| **IIA Global Internal Audit Standards** Principle 7 | Definition of independence for the internal audit function | Section 2.2 (used to explain what this program does **not** claim) |
| **31 CFR 1022.210(d)(4)** | Independent review of the MSB AML program; reviewer is not the BSA compliance officer | Sections 2.1 and 2.2 |
| **OCC Sampling Methodologies** | Sample sizes by confidence and tolerance; random selection; judgmental sampling limits | Section 5 |

### 17.3 Self-Assessment and Gaps Fixed

I graded my first outline of this program against a 12-point rubric built from the sources above (0 = missing, 1 = partial, 2 = covered), then fixed the gaps before finishing.

| Rubric criterion | Main sources | Before | After |
|---|---|---|---|
| R1 Risk-based scope and prioritization | ECCP I.A; CRISC Domain 2 | 2 | 2 |
| R2 Roles, accountability, independence | IIA Three Lines Model; CRISC 1A | 1 | 2 |
| R3 Documented method and criteria | CRISC Domain 3B; COBIT MEA02 | 2 | 2 |
| R4 Testing in practice, with sampling | ECCP III.A; OCC sampling | 2 | 2 |
| R5 Thresholds and conclusions | CRISC Domain 1B; OCC sampling | 1 | 2 |
| R6 Issues, root cause, remediation, validation | ECCP III.C; CRISC Domain 3C | 2 | 2 |
| R7 Metrics and KRIs | CRISC Domain 3C; ECCP III.A Measurement | 1 | 2 |
| R8 Reporting to governance | COBIT MEA01; ECCP III.A | 2 | 2 |
| R9 Change and continuous improvement | ECCP III.A Evolving Updates | 1 | 2 |
| R10 Training and communication | ECCP I.C | 1 | 1 |
| R11 Data access, records, evidence | ECCP II.B | 0 | 2 |
| R12 Objectivity and independence of testing | IIA GIAS Principle 7; 31 CFR 1022.210(d)(4) | 1 | 2 |
| **Total** |  | **16 / 24** | **23 / 24** |

**Gaps I fixed:**

- **No data access or population checks** (ECCP II.B). Added Section 13 and the reconciliation step in Section 5.3.
- **Independence wording was loose.** I first called the team "independent." I changed it to **objective, second line**, quoted the IIA definition, and explained the BSA independent review (Section 2.2).
- **Conclusion rules were not written down** before fieldwork. Added Section 8.
- **No KRIs**, only counts. Added Section 14.
- **No unplanned test triggers or yearly method review** (ECCP III.A). Added Sections 6 and 15.
- **No pattern check across issues** (ECCP III.C "systemic issues"). Added it to Section 10.

**Still partial (R10):** the program trains testers but does not include **training for business owners** on remediation and evidence. That belongs in the Compliance training plan.

**Limit of this grade:** it measures whether the **design** covers each area. The test results are fictional.

## 18. References

- U.S. Department of Justice, Criminal Division, [Evaluation of Corporate Compliance Programs (Updated September 2024)](https://www.justice.gov/criminal/criminal-fraud/page/file/937501/dl).
- OCC, [Comptroller's Handbook, Sampling Methodologies, Version 1.0, May 2020](https://www.occ.treas.gov/publications-and-resources/publications/comptrollers-handbook/files/sampling-methodologies/pub-ch-sampling-methodologies.pdf).
- IIA, [The IIA's Three Lines Model (2020)](https://www.theiia.org/globalassets/site/communication/2020/three-lines-model-updated.pdf).
- IIA, [Global Internal Audit Standards (January 9, 2024)](https://www.theiia.org/globalassets/site/standards/globalinternalauditstandards_2024january9.pdf), Glossary and Principle 7.
- ISACA, [CRISC Exam Content Outline](https://www.isaca.org/credentialing/crisc/crisc-exam-content-outline).
- ISACA, [Governing Digital Transformation Using COBIT 2019](https://www.isaca.org/resources/news-and-trends/industry-news/2019/governing-digital-transformation-using-cobit-2019) (MEA01 name) and [Defining Target Capability Levels in COBIT 2019](https://www.isaca.org/resources/news-and-trends/industry-news/2019/defining-target-capability-levels-in-cobit-2019-a-proposal-for-refinement) (MEA02 and MEA03 names).
- Regulations: [12 CFR 1005.11](https://www.ecfr.gov/current/title-12/section-1005.11); [31 CFR 1022.210](https://www.ecfr.gov/current/title-31/section-1022.210); [31 CFR 1022.320](https://www.ecfr.gov/current/title-31/section-1022.320); [31 CFR 1010.410](https://www.ecfr.gov/current/title-31/section-1010.410); [16 CFR 314.4](https://www.ecfr.gov/current/title-16/section-314.4).
