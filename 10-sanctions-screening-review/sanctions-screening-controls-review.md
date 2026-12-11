# Portfolio Sample: Sanctions Screening Controls Review

*Prepared by Alexandra Sanchez | December 2026 | Version 1*

**Portfolio sample notice:** This is a **portfolio sample using a fictional company**. Harborline Financial, Inc., Lakeshore National Bank, Saltmarsh Payments, Inc., the test names, and all controls, tests, findings, metrics, and dates below are invented for illustration. The test names are made up and would only ever sit in a test list in a test environment. The public laws, rules, and guidance are real and cited in Section 18. Any resemblance to real organizations or people is coincidental. This document is not legal advice.

## Executive Summary

**Purpose:** show, with evidence, whether Harborline's **sanctions screening** would catch the names, countries, and banks it is meant to catch, and whether the people and reports around it work as written.

**Scope:** 12 screening controls in the sanctions screening procedure (PRC-AML-006), tested for **September 1 to November 30, 2026**, with OFAC reports tested from June 1. The review covers customer screening, payment screening, list updates, data completeness, fuzzy matching, alert handling, OFAC reporting, and recordkeeping.

- **Overall rating: Needs improvement.** 6 controls Effective, 4 Needs improvement, 2 Ineffective. No Critical findings.
- **Two High findings:** **2.6% of Saltmarsh payouts** reach screening without a beneficiary country, and the current matching threshold **misses 4 of 40** common name variations.
- **What works:** every sampled customer and payment was screened before the account opened or the money moved, and all **5 OFAC reports** were filed on time.
- **New corridors:** the Saltmarsh test file has **no bank identifier (BIC)** at all, so the go-live hold from the partner review (Project 08) stays in place until it is fixed.

| Screening results (as of Dec 4, 2026) | Result | Target |
|---|---|---|
| **Controls rated Ineffective** | 🟨 **2 of 12** | 0 |
| **Open High or Critical findings** | 🟨 **2** | 0 |
| **List updates live within 24 hours** | 🟨 **10 of 11** (late one fixed) | 11 of 11 |
| **Threshold test misses** (current setting) | 🟥 **4 of 40** | 0 |
| **Fields below completeness threshold** | 🟥 **2 of 9** | 0 |
| **OFAC reports filed within 10 business days** | 🟩 **5 of 5** | 5 of 5 |

**Decision for the Compliance Committee:** **accept the Needs improvement rating and the remediation dates, approve lowering the individual name threshold from 85 to 82 with the added analyst time it needs, and keep the Saltmarsh corridors on hold until beneficiary country and BIC are in every payout record.**

**Top actions:**

1. **Make beneficiary country mandatory** in the Saltmarsh file, reject records without it, and add a daily completeness check (SF-01, Director, Compliance Systems, Jan 8, 2027).
2. **Lower the individual name threshold to 82 and add a name order rule**, then retest all 40 strings (SF-02, Sanctions Compliance Manager, Feb 26, 2027).
3. **Add the BIC to the Saltmarsh file** and screen it before go-live (SF-06, Director, Compliance Systems, Dec 18).

## Contents

*Select any section below to jump to it.*

- [1. Author Note](#1-author-note)
- [2. Screening at Harborline](#2-screening-at-harborline)
- [3. Why Screening Is Tested This Way](#3-why-screening-is-tested-this-way)
- [4. Review Scope, Period, and Method](#4-review-scope-period-and-method)
- [5. Rating Rules](#5-rating-rules)
- [6. Results by Control](#6-results-by-control)
- [7. Findings](#7-findings)
- [8. Worked Example: Threshold Testing](#8-worked-example-threshold-testing)
- [9. Data Completeness](#9-data-completeness)
- [10. List Updates](#10-list-updates)
- [11. Alert Handling and the Good-Guy List](#11-alert-handling-and-the-good-guy-list)
- [12. OFAC Reports and Records](#12-ofac-reports-and-records)
- [13. Heat Map of Open Findings](#13-heat-map-of-open-findings)
- [14. Remediation, Interim Controls, and Validation](#14-remediation-interim-controls-and-validation)
- [15. KRIs and Reporting](#15-kris-and-reporting)
- [16. Risk Register](#16-risk-register)
- [17. Standards Alignment](#17-standards-alignment)
  - [17.1 How I Used These Standards](#171-how-i-used-these-standards)
  - [17.2 Crosswalk](#172-crosswalk)
  - [17.3 Self-Assessment and Gaps Fixed](#173-self-assessment-and-gaps-fixed)
- [18. References](#18-references)

## 1. Author Note

This sample shows how I would **test a sanctions screening program from the inside**: not just whether a screening tool exists, but whether the data reaching it is complete, whether its settings catch the variations that matter, and whether the people clearing alerts write down why.

It is modeled on processes I designed and ran in prior compliance roles, where I worked with **sanctions screening**, validated monitoring systems with **threshold and data completeness testing**, ran **control testing and risk ratings**, and tracked **issues to closure** with KRIs and dashboards. I rebuilt it for a fictional company so I can show the method without using any real employer's or customer's details.

The company is the same fictional fintech as my other samples, **Harborline Financial, Inc.** The review uses the sampling and conclusion rules from the **Compliance QA Testing Program (Project 05)**, the screening procedure **PRC-AML-006** and records policy **POL-REC-001** from the policy library (Project 06), sanctions changes logged in the **Regulatory Change Tracker (Project 07)**, the list load finding and go-live hold from the **Bank Partner AML Oversight Review (Project 08)**, and the QA approach from **Transaction Monitoring Alert Investigation and QA (Project 09)**.

The working tool is the [Sanctions Screening Workbook](https://docs.google.com/spreadsheets/d/163HGtpKQQD6lrgdyKSpz5yjs9bULjzqLrqHMsw2E3dI/edit). It holds the control tests, list load log, data completeness checks, the threshold test, the alert QA sample, the OFAC report log, findings, a heat map, and a dashboard.

## 2. Screening at Harborline

Harborline screens three things against the OFAC lists it uses (the SDN List and the non-SDN lists named in PRC-AML-006), plus country rules for comprehensively sanctioned jurisdictions and regions.

| What is screened | When | Owner |
|---|---|---|
| **Customers** (name, date of birth, address country) | At onboarding, before the account opens; full base again after every list update | Onboarding Operations; Compliance Systems |
| **Peer-to-peer payments** (counterparty name, memo) | Real time, before the money moves | Payments Operations |
| **Saltmarsh payouts** (beneficiary name, country, bank) | Real time, before the payout file goes to Saltmarsh | Payments Operations |

| Role | Responsibility |
|---|---|
| **Sanctions Compliance Manager** | Owns PRC-AML-006, list management, threshold settings, the good-guy list, and OFAC reports |
| **Sanctions Screening Lead** | Runs the alert team; clears or escalates alerts |
| **Director, Compliance Systems** | Owns the screening tool, data feeds, and record settings |
| **Compliance Testing (second line)** | Runs this review; does not clear alerts or change settings |
| **Partner Oversight** | Holds new corridors until screening is ready (Project 08) |

**Recent changes this review checked:** the Syria country rule moved from block to high-risk review after **Executive Order 14312** (Project 07, RC-25-07), and sham transaction red flags were added to ownership reviews after OFAC's **March 31, 2026 advisory** (Project 07, RC-26-03). Both were working as designed in the sample.

## 3. Why Screening Is Tested This Way

OFAC's **Framework for OFAC Compliance Commitments** lists five components: management commitment, risk assessment, internal controls, testing and auditing, and training. Its list of common root causes of violations includes **"Sanctions Screening Software or Filter Faults"**, such as failing to update screening software for list changes, missing bank identifiers like SWIFT BICs, and missing alternative spellings. Its own examples are "Habana instead of Havana, Kuba instead of Cuba, Soudan instead of Sudan."

That root cause shaped this review. A tool can be installed, licensed, and running and still miss a payment because a field is blank, a list is a day old, or a threshold is set too high.

The **Wolfsberg Guidance on Sanctions Screening** (2019) describes screening as "the comparison of one string of text against another to detect similarities which would suggest a possible match." That is why the threshold test in Section 8 uses real name variations, and why Section 9 checks that each string actually reaches the tool.

Sanctions violations are **strict liability**, so a risk-based program still has to show its settings are deliberate and tested. The Framework also expects testing to be **"independent of the audited activities and functions"**, which is why Compliance Testing runs this review and does not clear alerts or change settings.

## 4. Review Scope, Period, and Method

- **Period:** September 1 to November 30, 2026. OFAC reports from June 1 so the annual report is included.
- **Sample sizes:** **45** for high-risk controls (customer, payment, and alert samples), from the OCC sampling table with zero expected errors (same as Project 05). Small populations are **tested in full**: every list update, every OFAC report, all 120 good-guy list entries.
- **Populations:** reconciled before sampling, for example customer counts in the screening tool against the customer master on 6 rescreen days.
- **Threshold test:** 40 strings built from 8 **fictional test list entries**, run in the test environment against the current setting (85) and a proposed one (82). Section 8.
- **Data completeness:** 9 fields across 4 feeds, measured on November data and a 5,000-record test file for the new corridors. Section 9.
- **Evidence:** screenshots of settings, load logs, alert records, filed reports, and the scripts used, saved with the workbook.

## 5. Rating Rules

| Rule | How it works |
|---|---|
| **Control conclusion** | 0 exceptions Effective; 1 or 2 Needs improvement; 3 or more Ineffective (same as Project 05) |
| **Override** | Allowed with a written reason, for example when one exception shows a control is missing. Approved by the Compliance Testing Lead |
| **Finding rating** | Likelihood (1 to 5) x Impact (1 to 5). 15 or more Critical, 10 to 14 High, 5 to 9 Moderate, 4 or less Low |
| **Due date limits** | 30 days from issue for Critical, 90 for High, 180 for Moderate, 365 for Low |
| **Overall rating** | Unsatisfactory if any Critical or 3 or more High; Needs improvement if any High or 3 or more Moderate; otherwise Satisfactory |

## 6. Results by Control

| ID | Control | Tested | Exc. | Finding | Conclusion |
|---|---|---|---|---|---|
| SC-01 | Sanctions risk assessment yearly and before new corridors | 1 of 1 | 0 |  | 🟩 Effective |
| SC-02 | List updates live within 24 hours | 11 of 11 | 1 | SF-05 | 🟨 Needs improvement |
| SC-03 | New customers screened before the account opens | 45 | 0 |  | 🟩 Effective |
| SC-04 | Full rescreen after list updates, counts reconciled | 6 of 6 | 0 |  | 🟩 Effective |
| SC-05 | Payments screened in real time before release | 45 | 0 |  | 🟩 Effective |
| SC-06 | Fields needed for screening are populated | 9 of 9 | 2 | SF-01, SF-06 | 🟥 Ineffective (override) |
| SC-07 | Threshold and rules catch common variations | 40 of 40 | 4 | SF-02 | 🟥 Ineffective |
| SC-08 | Cleared alerts record the identifier that rules out the match | 45 | 1 | SF-04 | 🟨 Needs improvement |
| SC-09 | Payment alerts decided the same business day | 45 | 0 |  | 🟩 Effective |
| SC-10 | Good-guy list reviewed yearly and on data changes | 120 of 120 | 2 | SF-03 | 🟨 Needs improvement |
| SC-11 | OFAC reports within 10 business days; annual report | 5 of 5 | 0 |  | 🟩 Effective |
| SC-12 | Screening records kept at least 10 years | 1 of 1 | 1 | SF-07 | 🟨 Needs improvement |

**Override on SC-06:** two exceptions would normally give Needs improvement. I rated it Ineffective because there was **no completeness check at all** for the Saltmarsh payout fields, so the control was missing for that feed, not just imperfect.

**SC-01 note:** the 2026 assessment is current, but the country ratings for the three new corridors are past due in the Regulatory Change Tracker (Project 07, A-12). The go-live hold covers the gap, so I did not raise a second finding here.

## 7. Findings

| ID | Finding | Rating | Owner | Status |
|---|---|---|---|---|
| **SF-01** | **Beneficiary country blank on 2.6% of Saltmarsh payouts** (3,864 of 148,620 in November), so country rules never ran on them | 🟧 12 High (L3 x I4) | Director, Compliance Systems | Open, due Jan 8, 2027 |
| **SF-02** | **Current threshold misses 4 of 40** common name variations | 🟧 10 High (L2 x I5) | Sanctions Compliance Manager | Open, due Feb 26, 2027 |
| **SF-03** | **2 good-guy list entries** not re-reviewed after customer data changed | 🟨 6 Moderate (L2 x I3) | Sanctions Compliance Manager | Open, due Jan 29, 2027 |
| **SF-04** | **1 alert cleared on name only**, with no identifier recorded | 🟨 6 Moderate (L2 x I3) | Sanctions Screening Lead | Open, due Jan 15, 2027 |
| **SF-05** | **September SDN update live after 50 hours** (same issue as Project 08, F-04) | 🟨 8 Moderate (L2 x I4) | Sanctions Compliance Manager | 🟩 Closed Dec 1 |
| **SF-06** | **New corridor test file has no beneficiary bank BIC** | 🟨 8 Moderate (L2 x I4) | Director, Compliance Systems | Open, due Dec 18 |
| **SF-07** | **Screening tool purges records after 5 years**; OFAC now requires 10 | 🟨 6 Moderate (L2 x I3) | Director, Compliance Systems | Open, due Jan 29, 2027 |

**Root causes:**

- **SF-01 and SF-06:** the Saltmarsh file specification treats beneficiary country and bank details as optional, and nothing checks field population before screening. This is the same gap behind the dropped returned-payout code in Project 08 (F-01): **partner data is trusted, not checked.**
- **SF-02:** the threshold was set at 85 when the tool was installed and never tested against name order changes or transliterations.
- **SF-07:** POL-REC-001 was updated for OFAC's 10-year rule, but the **tool setting was never on the action list**. I logged it in the Regulatory Change Tracker (Project 07) as a late-found gap so the fix is tracked to closure.

**Why SF-02 is High with a likelihood of 2:** a true match on a changed name order is uncommon, but a missed SDN payment is the worst outcome this control can have, so impact is 5.

## 8. Worked Example: Threshold Testing

**What I tested:** whether the matching threshold catches the kinds of variation the OFAC Framework and the Wolfsberg guidance describe. I built **8 fictional test list entries** (4 people, 3 companies, and the Cuba country rule) and **5 variations** of each, loaded them into a test list in the test environment, and recorded the tool's match score for each string.

| Test | Variation | Test string | Score | At 85 | At 82 |
|---|---|---|---|---|---|
| T-01 | Exact | Aldric Venn Marlo | 100 | 🟩 Hit | 🟩 Hit |
| T-03 | Name order changed | Marlo Aldric Venn | 83 | 🟥 Miss | 🟩 Hit |
| T-08 | Name order changed | Raye Selka Dunmore | 79 | 🟥 Miss | 🟥 Miss |
| T-10 | Transliteration | Selca Dunmor Rai | 84 | 🟥 Miss | 🟩 Hit |
| T-15 | Spacing or joined words | Corvin Ashtalbot | 83 | 🟥 Miss | 🟩 Hit |
| T-37 | Country spelling | Habana | 88 | 🟩 Hit | 🟩 Hit |
| T-38 | Country spelling | Kuba | 90 | 🟩 Hit | 🟩 Hit |
| **All 40** |  |  |  | **4 misses** | **1 miss** |

**What it shows:**

- **At 85, 4 of 40 strings miss**: two name order changes, one transliteration, and one pair of joined words. The country spellings from the Framework (Habana, Kuba) all hit.
- **At 82, only T-08 misses.** Its score (79) is too low for any sensible threshold, so the fix is a **name order rule** (compare tokens in any order), not a lower number.
- **The cost:** I replayed 30 days of production screening (Oct 15 to Nov 13). Alerts rise from **4,212 to 4,970 (+18.0%)**. There were no confirmed matches in that period at either setting, so the extra alerts are workload, not new hits.

**Recommendation:** lower the individual name threshold to 82 only after the Sanctions Screening Lead confirms staffing for the extra 758 alerts a month, add the name order rule, then **rerun all 40 strings and the replay** before switching production. Company names stay at 85 because all 15 company strings hit.

**Lesson for the program:** threshold changes are logged in the Regulatory Change Tracker style (Project 07): who approved, why, the test evidence, and the date it went live.

## 9. Data Completeness

A blank field cannot be screened. I counted records sent and records with each field populated, against a threshold of 99.5%.

| Feed | Field | Records | Populated | Result |
|---|---|---|---|---|
| **Customer master** | Full name | 1,812,440 | 100.00% | 🟩 Pass |
| **Customer master** | Date of birth | 1,812,440 | 100.00% | 🟩 Pass |
| **Customer master** | Country of residence | 1,812,440 | 99.97% | 🟩 Pass |
| **Peer-to-peer payments** (Nov) | Counterparty name | 3,214,560 | 100.00% | 🟩 Pass |
| **Saltmarsh payouts** (Nov) | Beneficiary name | 148,620 | 100.00% | 🟩 Pass |
| **Saltmarsh payouts** (Nov) | Beneficiary country | 148,620 | 97.40% | 🟥 Fail (SF-01) |
| **Saltmarsh payouts** (Nov) | Beneficiary bank name | 148,620 | 99.98% | 🟩 Pass |
| **New corridor test file** | Beneficiary bank BIC | 5,000 | 0.00% | 🟥 Fail (SF-06) |
| **New corridor test file** | Beneficiary country | 5,000 | 100.00% | 🟩 Pass |

**Look-back for SF-01:** the 3,864 November payouts without a country were rescreened on Dec 3 using the country from Saltmarsh's own records. **No hits.** The same look-back is running for September and October and is due Dec 11.

**Why BIC matters:** the OFAC Framework names missing SWIFT BICs as a screening fault. A payout to a sanctioned bank can carry a harmless-looking bank name, so the identifier has to be screened too.

## 10. List Updates

Every OFAC list update in the period was checked from publication to the time it was live in screening.

- **10 of 11 updates live within 24 hours**, most within 5 to 7 hours.
- **One late load:** the September 18 update went live after **50.4 hours** because the scheduled job failed on a Saturday and nothing alerted anyone. This is the same issue Partner Oversight found (Project 08, F-04).
- **Fixed and validated:** a failure alert was added on Nov 20 and the analyst on duty now confirms each load the same day. I checked the 5 loads since then; all were on time, so SF-05 closed on Dec 1.
- **Rescreening:** after each update the full customer base is rescreened. I reconciled record counts on 6 rescreen days with **no differences**.

## 11. Alert Handling and the Good-Guy List

**Alert QA:** I sampled 45 cleared alerts (customer, payment, and payout) and checked four things: the decision was right, the record shows the **identifier that rules out the match** (date of birth, country, or registration number), the decision was made the same business day, and possible matches had a second review. **44 of 45 passed (97.8%).**

- **The exception (SF-04):** one payment alert was cleared on name alone. I re-reviewed it on Nov 30 with the customer's date of birth and country: **not a match.** The fix is to make the identifier field mandatory before an alert can be cleared, the same approach as the required fields in Project 09.

**Good-guy list:** 120 entries let known customers pass without repeat alerts. I compared every entry with current customer data. **2 entries** were for customers whose address country had changed since the entry was approved, and neither had been re-reviewed (SF-03). Both were re-reviewed on Dec 3 and remain valid, but the list needs an **automatic trigger** when key customer fields change.

**Payment holds:** in the same 45 alerts, no held payment was released before a decision.

## 12. OFAC Reports and Records

| Report | What happened | Event | Filed | On time |
|---|---|---|---|---|
| **R-26-07** Rejected | Payout to an address in the Crimea region of Ukraine | Jun 22 | Jul 1 | 🟩 Yes |
| **R-26-08** Rejected | Payout to an address in Iran (spelled "Teheran") | Sep 8 | Sep 17 | 🟩 Yes |
| **B-26-02** Blocked | Incoming transfer to a customer confirmed as an SDN; funds moved to a blocked account | Oct 14 | Oct 23 | 🟩 Yes |
| **R-26-09** Rejected | Transfer to a customer whose address changed to Sevastopol, Crimea | Nov 20 | Dec 2 | 🟩 Yes |
| **Annual** | Blocked property held as of June 30, 2026 | Jun 30 | Sep 18 | 🟩 Yes |

- **Deadlines:** reports of blocked property and of rejected transactions are due **within 10 business days** (31 CFR 501.603 and 501.604). The annual report of blocked property held on June 30 is due by **September 30**. The workbook calculates due dates with the federal holiday list, so R-26-09 is due Dec 7 because of Thanksgiving.
- **Bank escalation:** B-26-02 was escalated to Lakeshore within 24 hours, as the program agreement requires (Project 08, O-06).
- **Records (SF-07):** OFAC extended its recordkeeping requirement to **10 years** (31 CFR 501.601, effective March 12, 2025). POL-REC-001 says 10 years, but the screening tool still purges alert records after 5. The tool went live in March 2022, so no record has reached 5 years and **nothing has been lost yet**, but the setting must change before the first purge in March 2027. I will confirm with the purge log that nothing has run.

## 13. Heat Map of Open Findings

Open findings by likelihood and impact. SF-05 is closed and not shown.

| **Likelihood / Impact** | **1 Minimal** | **2 Minor** | **3 Moderate** | **4 Major** | **5 Severe** |
|---|---|---|---|---|---|
| **5 Almost certain** | 🟨 5 | 🟧 10 | 🟥 15 | 🟥 20 | 🟥 25 |
| **4 Likely** | 🟩 4 | 🟨 8 | 🟧 12 | 🟥 16 | 🟥 20 |
| **3 Possible** | 🟩 3 | 🟨 6 | 🟨 9 | 🟧 12: **SF-01** | 🟥 15 |
| **2 Unlikely** | 🟩 2 | 🟩 4 | 🟨 6: **SF-03, SF-04, SF-07** | 🟨 8: **SF-06** | 🟧 10: **SF-02** |
| **1 Rare** | 🟩 1 | 🟩 2 | 🟩 3 | 🟩 4 | 🟨 5 |

## 14. Remediation, Interim Controls, and Validation

The OFAC Framework expects a company that finds a weakness to "take immediate and effective action, to the extent possible, to identify and implement compensating controls" until the root cause is fixed. Each open High finding has one.

| Finding | Interim control (in place now) | Validation planned |
|---|---|---|
| **SF-01** | Daily look-back on payouts without a country, using Saltmarsh's records; started Dec 3 | Test file with blank countries must be rejected; reconcile December feeds |
| **SF-02** | Weekly manual run of the 4 missed patterns against the full customer base and payout beneficiaries | Rerun all 40 strings and the 30-day replay after the change |
| **SF-06** | No new corridor payouts until BIC is screened (go-live hold, Project 08) | Test file with BICs; confirm list identifiers hit |
| **SF-05** | Failure alert and same-day check | 🟩 Closed Dec 1 after 5 loads checked |

- **Owner proposes, Compliance Testing validates.** A finding closes only after I check the evidence myself.
- **Due date limits:** a target past the limit for the rating (Section 5) needs Chief Compliance Officer approval.
- **Shared with the bank:** Lakeshore gets the finding list and dates through the monthly partner report (Project 08).

## 15. KRIs and Reporting

| KRI | Amber at | Red at | Dec 4, 2026 |
|---|---|---|---|
| **Controls rated Ineffective** | 1 | 3 | 🟨 2 |
| **Open High or Critical findings** | 1 | 3 | 🟨 2 |
| **Longest hours to live for a list update** | 20 | 24 | 🟥 50.4 (Sep; fixed) |
| **Fields below completeness threshold** | 1 | 2 | 🟥 2 |
| **Threshold test misses at current setting** | 1 | 3 | 🟥 4 |
| **Alert QA pass rate** | Under 98% | Under 95% | 🟨 97.8% |
| **Past-due findings** | 1 | 2 | 🟩 0 |

**Three red KRIs:** list timeliness is red for the period but the cause is fixed; it should turn green in the next quarter if the alert keeps working. The other two are red because of SF-01, SF-02, and SF-06, which is why they are the top actions.

| Audience | Frequency | Content |
|---|---|---|
| **Finding owners** | Weekly | Their open actions and due dates |
| **Chief Compliance Officer** | Monthly | Dashboard, KRIs, list loads, interim controls |
| **Lakeshore National Bank** | Monthly, through Partner Oversight | Findings, dates, and corridor readiness |
| **Compliance Committee** | Quarterly | Overall rating, heat map, High findings, threshold decisions |
| **Internal Audit** | On request | Workbook, test list, scripts, and evidence |

## 16. Risk Register

Risks to sanctions screening itself, on the same 5x5 scale.

| ID | Risk | Inherent | Main controls | Residual |
|---|---|---|---|---|
| **S1** | **A sanctioned party is missed** because of a name variation | 🟥 15 Critical (L3 x I5) | Tested threshold, name order rule, yearly threshold test | 🟨 5 Moderate |
| **S2** | **Incomplete partner data** passes screening unchecked | 🟥 16 Critical (L4 x I4) | Mandatory fields; daily completeness check; file specification in the contract | 🟨 6 Moderate |
| **S3** | **A list update is not live** when a payment is screened | 🟧 12 High (L3 x I4) | Load alert; same-day check; full rescreen | 🟩 4 Low |
| **S4** | **Alert fatigue** leads to weak clearing | 🟧 12 High (L4 x I3) | Identifier field required; QA sample; staffing tied to threshold changes | 🟨 6 Moderate |
| **S5** | **Late or missed OFAC report** | 🟧 10 High (L2 x I5) | Report log with calculated due dates; monthly check | 🟨 5 Moderate |
| **S6** | **Self-review**: testing settings the reviewer helped choose | 🟨 9 Moderate (L3 x I3) | Compliance Testing does not set thresholds; Internal Audit reviews the method | 🟩 3 Low |

## 17. Standards Alignment

### 17.1 How I Used These Standards

I checked this review against the **OFAC Framework for Compliance Commitments**, the **Wolfsberg Guidance on Sanctions Screening**, the **OFAC reporting and recordkeeping rules** (31 CFR 501.601, 501.603, and 501.604), the **DOJ Criminal Division's Evaluation of Corporate Compliance Programs (ECCP)**, and **ISACA CRISC** and **COBIT 2019**.

- This is my own **self-assessment crosswalk**. It is not a certification, an audit opinion, or a claim that the program is "compliant with" any of these documents.
- The ECCP is guidance that prosecutors use when evaluating a company's compliance program. It is not a checklist. I use it here as a **benchmark for program design**.
- The Wolfsberg guidance is industry guidance, not a rule. I use it for **how** to test screening, not as a legal requirement.

### 17.2 Crosswalk

| Standard and reference | What it says | Where this review covers it |
|---|---|---|
| **OFAC Framework, components** | Management commitment, risk assessment, internal controls, testing and auditing, training | Sections 2, 4, and 6 |
| **OFAC Framework, testing and auditing** | Testing "independent of the audited activities and functions" | Sections 2 and 3 |
| **OFAC Framework, root cause VI** | Screening software or filter faults: list updates, BICs, alternative spellings | Sections 8, 9, and 10 |
| **OFAC Framework, testing and auditing** | "take immediate and effective action, to the extent possible, to identify and implement compensating controls" | Section 14 |
| **Wolfsberg Guidance on Sanctions Screening** | Screening compares strings for similarity; calibration, data quality, list management, alert handling, testing | Sections 8 to 11 |
| **31 CFR 501.603 and 501.604** | Blocked and rejected reports within 10 business days; annual blocked property report | Section 12 |
| **31 CFR 501.601** | Records kept for at least 10 years | Section 12 (SF-07) |
| **DOJ ECCP III.A Control Testing** | "How are the results reported and action items tracked?" | Sections 6, 7, and 14 |
| **DOJ ECCP II.B Data Resources and Access** | "sufficient direct or indirect access to relevant sources of data to allow for timely and effective monitoring" | Section 9 |
| **ISACA CRISC Domains 3B and 3C** | Control testing, KRIs, and reporting | Sections 6 and 15 |
| **COBIT 2019 MEA02** Managed system of internal control | Monitor and review controls; report control deficiencies | Sections 6, 7, and 14 |

### 17.3 Self-Assessment and Gaps Fixed

I graded my first outline of this review against a 12-point rubric built from the sources above (0 = missing, 1 = partial, 2 = covered), then fixed the gaps before finishing.

| Rubric criterion | Main sources | Before | After |
|---|---|---|---|
| R1 Risk-based scope and sample sizes | ECCP III.A; OCC sampling handbook | 1 | 2 |
| R2 Independence of the tester | OFAC Framework (testing and auditing); IIA Three Lines Model | 1 | 2 |
| R3 Documented method and conclusion rules | ECCP III.A | 2 | 2 |
| R4 List update timeliness | OFAC Framework root cause VI; Wolfsberg (list management) | 2 | 2 |
| R5 Threshold and fuzzy matching tested | Wolfsberg (calibration, testing); OFAC root cause VI | 0 | 2 |
| R6 Data completeness of screened fields | OFAC root cause VI; ECCP II.B | 0 | 2 |
| R7 Alert handling quality | Wolfsberg (alert handling) | 1 | 2 |
| R8 Good-guy list governance | Wolfsberg | 0 | 2 |
| R9 OFAC reporting and records | 31 CFR 501.601, 501.603, 501.604 | 1 | 2 |
| R10 Findings, root cause, interim controls | OFAC Framework; CRISC Domain 3B | 1 | 2 |
| R11 Metrics and KRIs | CRISC Domain 3C; ECCP III.A | 1 | 2 |
| R12 Reporting to governance and the bank | COBIT MEA02 | 1 | 2 |
| **Total** |  | **11 / 24** | **24 / 24** |

**Gaps I fixed:**

- **The threshold was taken on trust.** Added the 40-string test with a replay of alert volumes, which is how SF-02 was found (Section 8).
- **Field completeness was not tested.** Added counts for every screened field, which found SF-01 and SF-06 (Section 9).
- **The good-guy list was out of scope.** Added a full comparison with customer data (Section 11).
- **Records were checked against policy, not the tool.** Added a check of the tool's purge setting, which found SF-07 (Section 12).
- **Findings had no interim controls.** Added compensating controls for each High finding (Section 14).

**Limit of this grade:** it measures whether the **design** covers each area. The screening data, test results, and metrics for Harborline are fictional.

## 18. References

- OFAC, [A Framework for OFAC Compliance Commitments (May 2019)](https://ofac.treasury.gov/media/16331/download?inline).
- The Wolfsberg Group, [Wolfsberg Guidance on Sanctions Screening (January 2019)](https://wolfsberg-group.org/resources/guidances-principles-standards-and-faqs/53).
- [31 CFR 501.601](https://www.ecfr.gov/current/title-31/section-501.601), records and recordkeeping requirements (10 years, as amended at 89 FR 74832, September 13, 2024).
- [31 CFR 501.603](https://www.ecfr.gov/current/title-31/section-501.603), reports of blocked property, including the annual report.
- [31 CFR 501.604](https://www.ecfr.gov/current/title-31/section-501.604), reports of rejected transactions.
- [Executive Order 14312, Providing for the Revocation of Syria Sanctions, 90 FR 29395 (July 3, 2025)](https://www.federalregister.gov/documents/2025/07/03/2025-12506/providing-for-the-revocation-of-syria-sanctions).
- OFAC, [Guidance on Sham Transactions and Sanctions Evasion (March 31, 2026)](https://ofac.treasury.gov/system/files/2026-03/20260331_sham_transactions_advisory.pdf).
- U.S. Department of Justice, Criminal Division, [Evaluation of Corporate Compliance Programs (Updated September 2024)](https://www.justice.gov/criminal/criminal-fraud/page/file/937501/dl), Sections II.B and III.A.
- OCC, [Comptroller's Handbook, Sampling Methodologies, Version 1.0, May 2020](https://www.occ.treas.gov/publications-and-resources/publications/comptrollers-handbook/files/sampling-methodologies/pub-ch-sampling-methodologies.pdf).
- IIA, [The IIA's Three Lines Model (2020)](https://www.theiia.org/globalassets/site/communication/2020/three-lines-model-updated.pdf).
- ISACA, [CRISC Exam Content Outline](https://www.isaca.org/credentialing/crisc/crisc-exam-content-outline); [Defining Target Capability Levels in COBIT 2019](https://www.isaca.org/resources/news-and-trends/industry-news/2019/defining-target-capability-levels-in-cobit-2019-a-proposal-for-refinement) (MEA02 name).
