# Portfolio Sample: Vendor Privacy & Security Risk Review (NIST C-SCRM)

*Prepared by Alexandra Sanchez | November 2026 | Version 4*

**Portfolio sample notice:** This is a **portfolio sample using a fictional company and a fictional vendor**. Harborline Financial, Inc., Tidewell Software, Inc., and all names, figures, findings, and dates below are invented for illustration. Any resemblance to real organizations is coincidental. This document is not legal advice.

## Executive Summary

**Purpose:** decide whether Harborline can sign with Tidewell Software for **Tidewell Desk**, its new support ticketing platform, and on what terms.

**Scope:** Tidewell Desk Enterprise (about 450 seats, including the Manila outsourced team), US and Irish customer data, and six subprocessors. Assessed against NIST SP 1326, 11 CCR 7051, GDPR Art. 28, and the GLBA Safeguards Rule.

**Key findings:**

- **Card numbers, SSNs, and ID images** sit unredacted in tickets (R1).
- Template terms allow use of our data for **"service improvement"** (R2).
- **No fixed breach notice** and no subprocessor change notice (R5, R8).
- **No SCCs** yet for EU data reaching the US and Manila (R7).
- **Two SOC 2 access review exceptions**; vendor access not time-limited (R3).

| Risk posture | Before treatment | After treatment |
|---|---|---|
| **Overall rating** | 🟥 **16 Critical** | 🟨 **8 Moderate** |
| **Risks outside tolerance** | 6 of 9 (2 outside appetite) | **0 of 9** |

**Decision:** **Approve with conditions.** Sign after A1 to A3. Go live after A5 to A9, A12 to A14, and A16.

**Top actions:**

1. **DPA** with no-training and 48-hour breach terms (Privacy Counsel, Dec 18, 2026).
2. **SCCs** with Tidewell and Northbay (EU DPO, Dec 18, 2026 and Jan 22, 2027).
3. **Auto-redaction** of card numbers and SSNs (Support Ops Manager, Jan 22, 2027).

## Contents

*Select any section below to jump to it.*

- [1. Author Note](#1-author-note)
- [2. Background and Overall Rating](#2-background-and-overall-rating)
- [3. Scope and Method](#3-scope-and-method)
  - [3.1 Engagement Context](#31-engagement-context)
  - [3.2 Method and Sources](#32-method-and-sources)
- [4. Vendor Profile and Data Flows](#4-vendor-profile-and-data-flows)
  - [4.1 Data the Vendor Will Handle](#41-data-the-vendor-will-handle)
  - [4.2 How Data Is Accessed](#42-how-data-is-accessed)
  - [4.3 Subprocessors](#43-subprocessors)
- [5. NIST C-SCRM Due Diligence Findings](#5-nist-c-scrm-due-diligence-findings)
- [6. Risk Assessment](#6-risk-assessment)
  - [6.1 Methodology](#61-methodology)
  - [6.2 Risk Register](#62-risk-register)
  - [6.3 Risk Heat Map](#63-risk-heat-map)
  - [6.4 Overall Rating](#64-overall-rating)
- [7. Risk Appetite and Tolerance](#7-risk-appetite-and-tolerance)
  - [7.1 Appetite Statement](#71-appetite-statement)
  - [7.2 Tolerance Thresholds and Approval Authority](#72-tolerance-thresholds-and-approval-authority)
  - [7.3 Risks Against Tolerance and Treatment Decisions](#73-risks-against-tolerance-and-treatment-decisions)
- [8. Evidence Gaps and Questions for the Vendor](#8-evidence-gaps-and-questions-for-the-vendor)
  - [8.1 Evidence Reviewed and Gaps](#81-evidence-reviewed-and-gaps)
  - [8.2 Questions for the Vendor](#82-questions-for-the-vendor)
- [9. Contract Safeguards](#9-contract-safeguards)
  - [9.1 Required Terms](#91-required-terms)
  - [9.2 Negotiation Fallback Positions](#92-negotiation-fallback-positions)
- [10. Ongoing Monitoring and Triggers](#10-ongoing-monitoring-and-triggers)
  - [10.1 Triggers](#101-triggers)
  - [10.2 Key Risk Indicators](#102-key-risk-indicators)
  - [10.3 Control Validation Before Go-Live](#103-control-validation-before-go-live)
- [11. Framework and Legal Mapping](#11-framework-and-legal-mapping)
- [12. Owners and Follow-Up Actions](#12-owners-and-follow-up-actions)
- [13. Scenario Testing](#13-scenario-testing)
- [14. Recommendation](#14-recommendation)
- [15. Standards Alignment](#15-standards-alignment)
  - [15.1 How I Used These Standards](#151-how-i-used-these-standards)
  - [15.2 Crosswalk](#152-crosswalk)
  - [15.3 Gaps Found and Fixed in Version 4](#153-gaps-found-and-fixed-in-version-4)
- [16. References](#16-references)

## 1. Author Note

This review shows how I run a **vendor privacy and security assessment from intake to decision**. I used a fictional company so I can show every step.

My background is in **compliance program work, Trust & Safety, AML, and legal operations**. So I start with the data. I test the vendor's claims against evidence. Then I turn findings into **contract terms and actions with owners** that someone can track.

I structured the due diligence around NIST SP 1326, **NIST Cybersecurity Supply Chain Risk Management: Due Diligence Assessment Quick-Start Guide** (final, July 2026), and mapped the privacy findings to the CCPA/CPRA, GDPR Article 28, and the GLBA Safeguards Rule.

I tested the process against **four realistic scenarios** (Section 13) and checked every citation against the primary source. Version 4 maps the review to **IAPP and ISACA** domains (Section 15) and adds key risk indicators, control testing before go-live, and lines of defense.

The questionnaire and scoring workbook I use for this kind of review is here: [Vendor Due Diligence Questionnaire and Scoring template](https://docs.google.com/spreadsheets/d/19WzvBcDLakVGSMFDHd2FjtxeV9tpiNxpnI6-tTYQoYM/edit). It uses the same scoring, bands, and heat map as this document.

## 2. Background and Overall Rating

**Harborline Financial, Inc.** ("Harborline") is a fictional US consumer fintech. It offers a budgeting app, peer-to-peer payments, and a debit card issued through a partner bank. It has about **1.8 million US customers** and about **40,000 customers in Ireland** served by its EU affiliate, Harborline Europe Ltd.

Harborline's Customer Support team wants to replace its legacy help desk with **Tidewell Desk**, a SaaS ticketing platform from fictional vendor **Tidewell Software, Inc.** ("Tidewell"). Tidewell would store **every support conversation**, which often includes account details, transaction disputes, and identity documents.

**Overall inherent risk: Critical (score 16 of 25).** The main drivers are sensitive data in free-text tickets, an optional reply-suggestion feature that sends ticket text to a third-party language model provider, and a template DPA with no fixed breach-notice deadline. Two risks sit **outside Harborline's risk appetite** before treatment.

**Recommendation: Approve with conditions.** Contract signature should wait for the safeguards in Section 9, and **go-live is gated** on the pre-launch actions in Section 12. With those in place, every risk falls **within tolerance**, and I expect overall residual risk of **Moderate (score 8)**, accepted by the business owner.

## 3. Scope and Method

### 3.1 Engagement Context

- **Requesting team:** Customer Support (business owner: Director of Customer Support).
- **Service:** Tidewell Desk, Enterprise tier, with email, chat, and in-app messaging channels.
- **Contract value and term:** three-year subscription, about 450 agent seats.
- **Criticality:** **Tier 1 (critical)** under Harborline's vendor tiering, because the vendor will hold customer personal and financial information at scale.
- **Out of scope:** Tidewell's separate marketing analytics product, which Harborline will not purchase.

### 3.2 Method and Sources

I followed the **basic due diligence** approach in NIST SP 1326, which uses **publicly available information** first, then added vendor-supplied evidence for a fuller supplier review. NIST describes due diligence as the minimum reasonable research an acquirer should do on a supplier, prioritized by criticality, before a more thorough review.

I organized the research into the guide's **five research categories**:

1. **Foreign Ownership, Control, or Influence (FOCI)**
2. **Provenance**
3. **Resilience**
4. **Foundational Cyber Practices**
5. **Supply Chain Tiers**

The guide asks each organization to **define its own levels of concern** based on its risk tolerance. I used Low, Medium, and High, and I validated key claims against more than one source where possible, as the guide recommends.

**Evidence sources used (all fictional for this sample):**

- Tidewell's public security and trust page, subprocessor list, and privacy policy.
- Tidewell's **SOC 2 Type II report** and **ISO/IEC 27001 certificate** (shared under NDA).
- Tidewell's completed security questionnaire and template Data Processing Addendum (DPA).
- Screening against the US International Trade Administration Consolidated Screening List and SAM.gov exclusions, as suggested in the guide's pre-checks.
- Public news and breach-disclosure searches.

## 4. Vendor Profile and Data Flows

**Tidewell Software, Inc.** is a privately held Delaware corporation headquartered in San Francisco, founded in 2017, with about 600 employees. It has engineering staff in the US and in Kraków, Poland. Tidewell Desk is hosted on a major US cloud infrastructure provider with **US and EU hosting regions**.

### 4.1 Data the Vendor Will Handle

| Data category | Examples | Source | Sensitivity |
|---|---|---|---|
| Customer identifiers | Name, email, phone, Harborline customer ID | Harborline app and email | **Moderate** |
| Account and transaction details | Last four digits of card, transaction amounts, merchant names, dispute details | Agent lookups and customer messages | **High** (GLBA nonpublic personal information) |
| Identity documents | Photo ID images and selfies sent during account recovery | Customer attachments | **High** (government ID, possible biometric data) |
| Free-text ticket content | Anything a customer types, which can include full card numbers or Social Security numbers | Customer messages | **High** (unpredictable) |
| Support agent data | Agent names, work emails, performance metrics | Harborline and its outsourced support partner | **Low to Moderate** |
| Technical metadata | IP address, device type, browser, chat transcripts and timestamps | Tidewell widgets | **Moderate** |

**Classification:** under Harborline's data classification scheme, identity documents, account details, and free-text tickets are **Restricted**; identifiers and technical metadata are **Confidential**; agent data is **Internal**. Restricted data drives the controls in Section 9.

**Data subjects:** US customers (CCPA and GLBA), Irish customers (GDPR), and support agents (employee and contractor data).

**Retention requested by Harborline:** ticket data kept for **25 months**, then deleted, unless a legal hold applies.

### 4.2 How Data Is Accessed

- **Harborline agents** (about 300 in-house) sign in through Harborline's **single sign-on (SSO) with MFA**.
- **Outsourced support partner** (fictional Northbay Support Services, about 150 agents in Manila, Philippines) also signs in through Harborline SSO. This creates **cross-border access** to US and EU customer data, so Northbay needs its own processor terms and a GDPR transfer mechanism.
- **Integration:** an API connection shows account summaries from Harborline's internal customer service tool inside each ticket. The proposed OAuth scope currently includes **read access to full transaction history**, which is broader than agents need.
- **Tidewell personnel:** Tidewell support engineers can access tenant data for troubleshooting. Their questionnaire says access is "role-based and logged" but does not say whether it is **customer-approved or time-limited**.
- **Reply suggestions:** an optional feature sends ticket text to a **third-party large language model provider** to draft agent replies.

### 4.3 Subprocessors

| Subprocessor (fictional or generic) | Function | Data location | Data accessed | Initial concern |
|---|---|---|---|---|
| Major US cloud infrastructure provider | Hosting, storage, backups | US and EU regions | All ticket data (encrypted) | **Low** |
| Third-party language model provider | Reply suggestions (optional feature) | United States | Ticket text sent in prompts | **High** until no-training and zero-retention terms are confirmed |
| Email delivery service | Outbound ticket emails | United States | Email addresses, message content | **Medium** |
| Chat and messaging gateway | In-app and SMS channels | United States | Phone numbers, messages | **Medium** |
| Error-monitoring service | Application diagnostics | United States | Possible snippets of ticket data in error logs | **Medium** |
| Tidewell Sp. z o.o. (Poland affiliate) | Engineering and tier-3 support | Poland (EU) | Tenant data on approved support access | **Low** |

**All six subprocessors are fourth parties** to Harborline: Harborline has no direct contract with them, so its protection depends on Tidewell's flow-down terms. Two of them, the language model provider and the error-monitoring service, receive ticket content in ways that are easy to miss. NIST SP 1326 covers this under **Supply Chain Tiers**: risk does not stop at the direct supplier.

## 5. NIST C-SCRM Due Diligence Findings

| NIST SP 1326 category | What I checked | Finding (fictional) | Level of concern |
|---|---|---|---|
| **FOCI** | Ownership, investors, leadership ties, laws in countries of operation | US venture-backed private company. No foreign government ownership or leadership ties found. Poland affiliate operates under EU law. | **Low** |
| **Provenance** | Where the software is built and hosted | Built in the US and Poland. Hosted on a major US cloud provider. EU region available for Irish customer data. | **Low** |
| **Resilience** | Financial health, operating history, screening lists, continuity | Operating since 2017, recent funding round, no matches on the ITA Consolidated Screening List or SAM.gov exclusions. Single-region deployment by default; multi-region failover is an add-on. | **Medium** |
| **Foundational Cyber Practices** | Breach history, exposed credentials, security posture | A 2024 public disclosure described **credential-stuffing attacks on customer admin accounts**; no platform compromise reported. Tidewell now enforces MFA for admins. SOC 2 Type II shows **two exceptions in quarterly access reviews**. | **Medium** |
| **Supply Chain Tiers** | Subprocessors and fourth parties | Six subprocessors, including a language model provider and an error-monitoring tool that may receive ticket data. | **High** |

## 6. Risk Assessment

### 6.1 Methodology

I used a four-step risk assessment cycle, followed by ongoing monitoring (Section 10).

1. **Identify:** list risks from the data flow review (Section 4), the NIST due diligence categories (Section 5), the security questionnaire, the SOC 2 report, and the template contract.
2. **Analyze:** rate each risk for **likelihood** and **impact** on a 1 to 5 scale and multiply them (**score = likelihood x impact**, range 1 to 25).
3. **Evaluate:** compare each score with Harborline's **risk tolerance thresholds** (Section 7) to decide whether the risk is within tolerance and who can accept it.
4. **Treat:** choose one or more treatments for every risk outside tolerance, then re-score to get the **residual** risk.

**Rating scales:**

- **Likelihood:** 1 = rare, 2 = unlikely, 3 = possible, 4 = likely, 5 = almost certain within the contract term.
- **Impact:** 1 = negligible, 2 = minor, 3 = moderate (limited customers, contained), 4 = major (many customers or regulated data, notification likely), 5 = severe (large-scale exposure, regulatory action, significant customer harm).

**Score bands (used in the register, heat map, and tolerance table):**

- **1 to 4 = Low (green)**
- **5 to 9 = Moderate (yellow)**
- **10 to 14 = High (orange)**
- **15 to 25 = Critical (red)**

**Treatment options:**

- **Accept:** keep the risk as is, with a named owner and documented approval.
- **Mitigate:** reduce likelihood or impact through controls or contract terms.
- **Transfer:** shift part of the financial impact, for example through indemnities or cyber insurance. Regulatory accountability stays with Harborline.
- **Avoid:** remove the activity that creates the risk, for example by not enabling a feature or not using the vendor.

### 6.2 Risk Register

Ratings are **inherent** (before treatment) and **residual** (after the treatments in Section 7.3). Residual scores show their likelihood and impact factors so they can be plotted on the heat map.

| ID | Risk | Likelihood | Impact | Inherent score | Rationale | Residual score |
|---|---|---|---|---|---|---|
| R1 | **Sensitive data over-collected in free-text tickets** (full card numbers, SSNs, ID images) | 4 | 4 | **16 Critical** | Customers routinely paste sensitive data. A breach would likely trigger notification duties. | 8 Moderate (L2 x I4) |
| R2 | **Ticket data used for vendor product improvement or model training** | 3 | 5 | **15 Critical** | Template terms allow "service improvement." This conflicts with CCPA service provider limits and GDPR processor instructions. | 4 Low (L1 x I4) |
| R3 | **Excessive or unmonitored privileged access** by Tidewell staff and the outsourced support partner | 3 | 4 | **12 High** | SOC 2 access-review exceptions; no customer approval for vendor support access. | 8 Moderate (L2 x I4) |
| R4 | **Over-broad API scope** exposing full transaction history | 3 | 4 | **12 High** | Agents only need recent transactions and dispute status. | 4 Low (L2 x I2) |
| R5 | **Slow or vague breach notification** | 2 | 5 | **10 High** | DPA says "without undue delay" with no hours. Harborline has a **72-hour GDPR clock** and an FTC Safeguards Rule notice duty. | 5 Moderate (L1 x I5) |
| R6 | **Retention and deletion gaps** (default indefinite retention, unclear deletion in backups and logs) | 4 | 3 | **12 High** | Hard to honor deletion requests and the 25-month retention schedule. | 6 Moderate (L2 x I3) |
| R7 | **International transfers of EU data** without a valid mechanism | 3 | 3 | **9 Moderate** | Tidewell says EU-US Data Privacy Framework certification is "in progress." Manila agents access EU data. | 3 Low (L1 x I3) |
| R8 | **Subprocessor changes without notice** | 3 | 3 | **9 Moderate** | Template offers website updates only, no advance notice or objection right. | 3 Low (L1 x I3) |
| R9 | **Service outage affecting customer support** | 2 | 3 | **6 Moderate** | Single region by default; support can fall back to email. | 4 Low (L2 x I2) |

### 6.3 Risk Heat Map

Each cell shows the **score** (likelihood x impact) and the **risk IDs** in that cell. Rows are likelihood (5 at the top), columns are impact. Colors follow the score bands in Section 6.1.

**Inherent risk (before treatment)**

| **Likelihood / Impact** | **1 Negligible** | **2 Minor** | **3 Moderate** | **4 Major** | **5 Severe** |
|---|---|---|---|---|---|
| **5 Almost certain** | 🟨 5 | 🟧 10 | 🟥 15 | 🟥 20 | 🟥 25 |
| **4 Likely** | 🟩 4 | 🟨 8 | 🟧 12: **R6** | 🟥 16: **R1** | 🟥 20 |
| **3 Possible** | 🟩 3 | 🟨 6 | 🟨 9: **R7, R8** | 🟧 12: **R3, R4** | 🟥 15: **R2** |
| **2 Unlikely** | 🟩 2 | 🟩 4 | 🟨 6: **R9** | 🟨 8 | 🟧 10: **R5** |
| **1 Rare** | 🟩 1 | 🟩 2 | 🟩 3 | 🟩 4 | 🟨 5 |

**Residual risk (after treatment)**

| **Likelihood / Impact** | **1 Negligible** | **2 Minor** | **3 Moderate** | **4 Major** | **5 Severe** |
|---|---|---|---|---|---|
| **5 Almost certain** | 🟨 5 | 🟧 10 | 🟥 15 | 🟥 20 | 🟥 25 |
| **4 Likely** | 🟩 4 | 🟨 8 | 🟧 12 | 🟥 16 | 🟥 20 |
| **3 Possible** | 🟩 3 | 🟨 6 | 🟨 9 | 🟧 12 | 🟥 15 |
| **2 Unlikely** | 🟩 2 | 🟩 4: **R4, R9** | 🟨 6: **R6** | 🟨 8: **R1, R3** | 🟧 10 |
| **1 Rare** | 🟩 1 | 🟩 2 | 🟩 3: **R7, R8** | 🟩 4: **R2** | 🟨 5: **R5** |

**Legend:** **Green 1 to 4 = Low**, **Yellow 5 to 9 = Moderate**, **Orange 10 to 14 = High**, **Red 15 to 25 = Critical**. Before treatment, two risks are red and four are orange. After treatment, **none are orange or red**.

### 6.4 Overall Rating

**Overall inherent risk: Critical (16)**, driven by R1 and R2. I set the overall rating at the level of the highest individual risk, because one untreated Critical risk can drive the outcome on its own.

**Overall residual risk: Moderate (8)** once the contract safeguards and pre-launch actions are complete. R1 and R3 stay at 8 because some customers will always share sensitive data in chat, and privileged access can be reduced but not removed.

## 7. Risk Appetite and Tolerance

### 7.1 Appetite Statement

Harborline has a **low appetite** for risks that could expose customer financial or identity data, breach privacy law, or harm customer trust. It accepts **moderate** risk where a vendor delivers clear customer or operational value and the risk is owned, monitored, and reversible. Harborline **does not accept** vendor terms that allow customer data to be sold, shared, or used for the vendor's own purposes.

### 7.2 Tolerance Thresholds and Approval Authority

| Score band | Tolerance | Required action | Approval authority |
|---|---|---|---|
| 🟩 **1 to 4 Low** | **Within tolerance** | Accept; record in the vendor risk register | Risk owner (manager level) |
| 🟨 **5 to 9 Moderate** | **Within tolerance** | Accept with a **named owner** and monitoring | Risk owner (director level), recorded in the register |
| 🟧 **10 to 14 High** | **Outside tolerance** | **Mitigate** to 9 or below before go-live; if that is not possible, residual acceptance needs written sign-off | **VP** of the business owner's function, with Privacy and Security consulted |
| 🟥 **15 to 25 Critical** | **Outside appetite** | **Not acceptable.** Treat or reject the vendor. Only a time-limited exception (maximum 6 months) with a remediation plan | **CISO and Chief Privacy Officer (CPO)** jointly; otherwise reject |

**Review cadence:**

- **Vendor risk register:** reviewed **quarterly** by the Third-Party Risk Committee.
- **Tier 1 vendors such as Tidewell:** full reassessment **every 12 months**.
- **Appetite statement and thresholds:** reviewed **annually** by the Risk Committee.
- **Event-driven review:** any trigger in Section 10, such as a breach or a new subprocessor.

### 7.3 Risks Against Tolerance and Treatment Decisions

| ID | Risk | Inherent | Inherent vs tolerance | Treatment decision | Residual | Residual vs tolerance and approver |
|---|---|---|---|---|---|---|
| R1 | Sensitive data in tickets | 16 Critical | **Outside appetite** | **Mitigate:** auto-redaction, 30-day ID image retention (A5) | 8 Moderate | **Within**; accepted by Director of Customer Support |
| R2 | Vendor use or model training | 15 Critical | **Outside appetite** | **Avoid** (feature off until approved) and **mitigate** (no-training clause) (A1, A4) | 4 Low | **Within**; risk owner |
| R3 | Privileged access | 12 High | **Outside tolerance** | **Mitigate:** SSO, MFA, approved and time-limited vendor access, quarterly reviews (A7) | 8 Moderate | **Within**; accepted by Director of Customer Support |
| R4 | Over-broad API scope | 12 High | **Outside tolerance** | **Mitigate:** least-privilege scope (A6) | 4 Low | **Within**; risk owner |
| R5 | Slow breach notice | 10 High | **Outside tolerance** | **Mitigate:** 48-hour notice clause (A1); **transfer:** breach indemnity and cyber insurance | 5 Moderate | **Within**; Privacy Counsel |
| R6 | Retention and deletion gaps | 12 High | **Outside tolerance** | **Mitigate:** 25-month retention, tested deletion, backup purge terms (A8) | 6 Moderate | **Within**; Privacy Operations Lead |
| R7 | EU data transfers | 9 Moderate | **Within** | **Mitigate** anyway, because a transfer mechanism is a legal requirement: SCCs for Tidewell and Northbay (A2, A12) | 3 Low | **Within**; EU DPO |
| R8 | Subprocessor changes | 9 Moderate | **Within** | **Mitigate:** 30-day notice and objection right (A1) | 3 Low | **Within**; Vendor Risk Analyst |
| R9 | Service outage | 6 Moderate | **Within** | **Accept with owner**, plus a documented email fallback (A13) | 4 Low | **Within**; Support Operations Manager |

**Result:** before treatment, **six risks are outside tolerance** (two outside appetite). After treatment, **all nine are within tolerance**, so no CISO and CPO exception is needed.

## 8. Evidence Gaps and Questions for the Vendor

### 8.1 Evidence Reviewed and Gaps

| Evidence | Status | Gap |
|---|---|---|
| SOC 2 Type II report | Received | Report period ended **seven months ago**; need a **bridge letter** and remediation proof for the two access-review exceptions. |
| ISO/IEC 27001 certificate | Received | Need the **Statement of Applicability** and certificate scope to confirm the support platform is covered. |
| Penetration test summary | Not received | Need an executive summary from the last 12 months and remediation status of high findings. |
| Subprocessor list | Received (public page) | No contractual notice period; no detail on the error-monitoring tool's data exposure. |
| Language model provider terms | Not received | Need written confirmation of **no training on customer data** and **zero or limited retention**. |
| Data deletion procedure | Partial | Backup purge timeline and log retention not stated. |
| Incident response plan summary | Not received | Need notification workflow and timeline commitments. |
| Data Privacy Framework status | Claimed "in progress" | Not listed as certified; **SCCs needed** in the meantime. |

**Evidence rule:** a **SOC 2 Type I** report only shows that controls were designed at a point in time. It does not show they **operated effectively** over a period, which is what a Type II report tests. For a Tier 1 vendor I accept Type I only as an interim measure (see Scenario S3 in Section 13).

### 8.2 Questions for the Vendor

1. Can you enable **automatic redaction** of card numbers, SSNs, and bank account numbers in messages and attachments before storage?
2. Does any Tidewell entity or subprocessor use Harborline data to **train or improve models** or products for anyone other than Harborline? Please confirm in writing.
3. For the reply-suggestion feature, what is the language model provider's **data retention period**, and is the data used for training?
4. How is Tidewell staff access to tenant data **approved, time-limited, and logged**, and can Harborline review those logs?
5. What corrective actions closed the **two SOC 2 access-review exceptions**, and when?
6. Can you commit to **breach notification within 48 hours** of becoming aware of an incident affecting Harborline data?
7. How many days of **advance notice** will you give before adding or replacing a subprocessor, and can Harborline object?
8. How long after deletion does data remain in **backups and logs**?
9. Can Harborline's EU customer data be **pinned to the EU region**, including backups and support access?
10. Does the error-monitoring subprocessor receive ticket content? If so, can it be **scrubbed before transmission**?
11. Can the API integration support **field-level scopes** so agents see only the last 90 days of transactions?
12. What is your contracted **recovery time objective (RTO)** and **recovery point objective (RPO)**?

## 9. Contract Safeguards

### 9.1 Required Terms

These are the terms I would require in the Master Services Agreement and **Data Processing Addendum (DPA)** before signature. CCPA citations follow the regulation numbering in effect from January 1, 2026.

| Safeguard | Required term | Basis |
|---|---|---|
| **Data Processing Addendum** | Defines Tidewell as Harborline's **service provider** (CCPA) and **processor** (GDPR); lists data categories, data subjects, and the specific business purposes. | Civ. Code 1798.100(d) and 1798.140(ag); 11 CCR 7051(a)(2); GDPR Art. 28(3) |
| **Purpose limitation and no sale or sharing** | Tidewell may process data **only to provide the support service** specified in the contract; no selling, sharing, combining, or use outside the direct business relationship. | 11 CCR 7051(a)(1) to (4); GDPR Art. 28(3)(a) |
| **No training on Harborline data** | Prohibit using Harborline data to train or improve models or products for other customers; flow down to the language model provider with zero or limited retention. | 11 CCR 7051(a)(3) and (4); GDPR Art. 28(3)(a) and 28(4) |
| **Security exhibit** | Encryption in transit and at rest, SSO and MFA, least-privilege and time-limited vendor access, quarterly access reviews, logging, vulnerability management. | 11 CCR 7051(a)(5); GDPR Art. 28(3)(c) and Art. 32; GLBA Safeguards Rule 16 CFR 314.4(f) |
| **Breach notification** | Notify Harborline **without undue delay and no later than 48 hours** after becoming aware of a security incident affecting Harborline data, with details, ongoing updates, and cooperation. | GDPR Art. 28(3)(f) and 33(2); supports Harborline's Art. 33 72-hour clock, Art. 34, state breach laws, and the FTC notice duty in 16 CFR 314.4(j) |
| **Audit and assessment rights** | Annual **SOC 2 Type II** report plus bridge letters, current **ISO/IEC 27001** certificate and Statement of Applicability, annual pen test summary, and a right to audit after an incident or regulator request. | 11 CCR 7051(a)(6) and 7051(c); GDPR Art. 28(3)(h) |
| **Subprocessor notice** | Written notice at least **30 days before** adding or replacing a subprocessor, with a right to object; same data protection terms flowed down. | GDPR Art. 28(2) and 28(4); 11 CCR 7051(b) |
| **International transfers** | **EU Standard Contractual Clauses (Module 2, controller to processor)** under Commission Implementing Decision (EU) 2021/914, plus a transfer risk assessment, until Tidewell is certified under the EU-US Data Privacy Framework. Separate SCCs with Northbay for Philippines access. | GDPR Art. 44 to 46 |
| **Data subject request support** | Tools or assistance to find, export, correct, and delete a customer's data within **10 business days** of Harborline's request. | 11 CCR 7051(a)(9); GDPR Art. 28(3)(e) |
| **Deletion and return** | At Harborline's choice, return or delete all data within **30 days** of termination, purge backups within **90 days**, and provide a **certificate of deletion**. | GDPR Art. 28(3)(g); supports Civ. Code 1798.105(c) deletion obligations |
| **Compliance notice and remediation** | Tidewell must notify Harborline if it can no longer meet its CCPA obligations; Harborline may stop and remediate unauthorized use. | 11 CCR 7051(a)(7) and (8) |
| **Data residency** | EU customer data hosted in the EU region, including backups. | Harborline transfer strategy; GDPR Chapter V |
| **Liability, indemnity, and insurance** | Separate higher liability cap and indemnity for data protection breaches; cyber insurance with a stated minimum. | Harborline contracting standard (risk transfer for R5) |
| **Termination for cause** | Right to terminate without penalty after a material security breach, repeated SLA failure, or an unresolved subprocessor objection. | Harborline contracting standard |

### 9.2 Negotiation Fallback Positions

Vendors often push back on template terms. These are my **pre-agreed fallbacks**, so the negotiator knows where the line is.

| Term | Preferred position | Acceptable fallback | Walk-away point |
|---|---|---|---|
| **Audit rights** | On-site or remote audit right, plus annual reports | Annual SOC 2 Type II, ISO 27001 certificate, pen test summary, annual questionnaire, and an audit right **only after an incident or regulator request** | No assessment right of any kind, because 11 CCR 7051(a)(6) requires one and 7051(c) ties due diligence to Harborline's defenses |
| **Breach notice** | 24 hours | **48 hours** with initial facts, then updates | No fixed deadline |
| **No training** | Absolute prohibition | Prohibition plus vendor-wide opt-out confirmed in writing | Any use of Harborline data to improve products for others |
| **Subprocessor notice** | 60 days with objection right | **30 days** with objection right and termination if unresolved | Website updates only |
| **Deletion** | 30 days, backups 30 days | 30 days, backups **90 days** | No deletion certificate |

If Tidewell reaches a walk-away point, I escalate to the **CISO and CPO** with a recommendation to reject or select an alternative vendor.

## 10. Ongoing Monitoring and Triggers

Approval is not the end of the review. These **triggers** reopen the assessment, each with an owner and a deadline.

### 10.1 Triggers

| Trigger | Required response | Owner | Timeline |
|---|---|---|---|
| **New or changed subprocessor notice** | Check location, data accessed, and security evidence; confirm transfer mechanism (SCCs if outside the EU or an adequate country) and CCPA flow-down terms; re-score R7 and R8; object in writing if outside tolerance | Vendor Risk Analyst, EU DPO | Triage in **5 business days**; decision before the 30-day notice ends |
| **Security incident at Tidewell** | Open a Harborline incident; treat Tidewell's notice as the point Harborline is generally considered aware for GDPR; assess Art. 33 and 34, state law, partner bank, and FTC notice duties; request a root-cause report; re-score all risks | Security Incident Lead, Privacy Counsel | Same day; GDPR assessment within 72 hours |
| **Qualified SOC 2 opinion or new exceptions** | Request remediation plan and compensating evidence; re-score R3 | Vendor Risk Analyst | 30 days |
| **Feature changes** (for example, enabling reply suggestions) | Privacy review before enablement; update the data flow | Privacy Counsel, Security Engineering | Before enablement |
| **Annual reassessment** | Refresh NIST due diligence, evidence, and register | Vendor Risk Analyst | Every 12 months |
| **Quarterly service review** | Review SLA and uptime, incidents, help with DSRs (10 business day term), access review results, open actions, and KRIs (Section 10.2) | Vendor Risk Analyst, Support Operations Manager | Every quarter |
| **Change in law or regulator guidance** (for example, a court ruling on the EU-US Data Privacy Framework or new CPPA rules) | Check whether contract terms, transfer mechanism, or ratings need to change; update Section 11 | Privacy Counsel | Within 30 days |

### 10.2 Key Risk Indicators

These KRIs tell us early when a risk is moving back toward tolerance. A **red** reading means the risk is re-scored and reported to the Third-Party Risk Committee at its next meeting, or within 5 business days if it affects R1 or R3.

| KRI | Risk | Amber | Red | Source and frequency | Control owner |
|---|---|---|---|---|---|
| Sampled tickets with a full card number or SSN still visible | R1 | Over 0.5% | Over 2% | Sample of 200 tickets, monthly | Support Operations Manager |
| Vendor access sessions without approval or past their time limit | R3 | 1 | More than 1, or any unlogged session | Tidewell access log, monthly | IT, Identity and Access Management |
| SOC 2 exceptions past their remediation date | R3 | 1 | 2 or more | Bridge letters and SOC 2 report | Vendor Risk Analyst |
| API calls returning data older than 90 days | R4 | Any | Repeat after a fix | API logs, monthly | IT, Identity and Access Management |
| Tickets past 25 months not deleted | R6 | Any | Over 100 | Retention report, monthly | Privacy Operations Lead |
| Vendor help with DSRs (business days) | R6 | Over 7 | Over 10 | DSR tracker, monthly | Privacy Operations Lead |
| Notice given for subprocessor changes (days) | R8 | Under 45 | Under 30 | Subprocessor notices | Vendor Risk Analyst |
| Monthly uptime | R9 | Under 99.9% | Under 99.5% | Tidewell status reports | Support Operations Manager |

### 10.3 Control Validation Before Go-Live

A control is not done when it is configured. It is done when **someone other than the control owner** has tested it and filed the evidence (action A16).

| Control (action) | Test | Evidence | Tester |
|---|---|---|---|
| Redaction (A5) | Send 50 test tickets with dummy card numbers, SSNs, and bank account numbers through each channel; confirm all are masked before storage | Test log and screenshots | Privacy Operations Analyst |
| API scope (A6) | Call the integration with an agent token and confirm only 90 days of transactions and dispute status come back | API test record | Security Engineering |
| Access (A7) | Confirm Northbay agents can sign in only through SSO with MFA; request Tidewell support access without approval and confirm it is blocked | Access test record | Security Engineering |
| Retention and deletion (A8) | Run an end-to-end deletion of a test customer, including attachments, and get the backup purge date in writing | Deletion confirmation and certificate | Vendor Risk Analyst |
| EU region (A9) | Confirm EU tenant data, backups, and logs sit in the EU region | Tidewell configuration report | EU DPO office |
| Email fallback (A13) | Tabletop exercise: Tidewell is down for 6 hours on a Monday | Exercise notes and runbook updates | Vendor Risk Analyst (observer) |

The Director of Customer Support signs go-live only after the Vendor Risk Analyst confirms every test in this table passed.

## 11. Framework and Legal Mapping

| Finding or control area | Framework or law | How it applies |
|---|---|---|
| Supplier due diligence (Section 5) | **NIST SP 1326**; NIST SP 800-161r1 (SR-6 Supplier Assessments and Reviews; RA-3(1) Supply Chain Risk Assessment) | NIST positions due diligence as a precursor to SR-6 supplier reviews and, in many cases, a foundation for the threat and vulnerability parts of an RA-3(1) assessment. |
| Supply chain governance | **NIST Cybersecurity Framework 2.0, GV.SC** (Cybersecurity Supply Chain Risk Management) | Supplier criticality tiering, contract requirements, and ongoing monitoring. |
| Service provider contract terms (Section 9) | **CCPA/CPRA**: Civ. Code 1798.100(d), 1798.140(ag); 11 CCR 7051 | Required contract terms for service providers. Under 7051(c), never enforcing or auditing a vendor can weaken a business's defense if the vendor misuses data. |
| GLBA-covered data | **GLBA Safeguards Rule**, 16 CFR 314.4(f) | Harborline must select capable service providers, require safeguards by contract, and periodically assess them. The CCPA does not apply to data collected or processed subject to the GLBA (Civ. Code 1798.145(e)), but not all ticket data falls in that category, so both regimes apply. |
| EU customer data | **GDPR Art. 28** (processor terms), **Art. 32** (security), **Art. 33 and 34** (breach notification), **Art. 44 to 46** (transfers) | Applies to Irish customer tickets processed by Tidewell and accessed from the Philippines. |
| Breach notification timelines | GDPR Art. 33; US state breach notification laws; FTC Safeguards Rule 16 CFR 314.4(j) (notice to the FTC within 30 days of discovery for events involving 500 or more consumers) | A contractual 48-hour vendor notice gives Harborline time to meet its own deadlines. |

## 12. Owners and Follow-Up Actions

| ID | Action | Owner | Due | Gate | Linked risk |
|---|---|---|---|---|---|
| A1 | Negotiate DPA with CCPA service provider terms, GDPR Art. 28 terms, **no-training clause**, 48-hour breach notice, and subprocessor notice | Privacy Counsel | Dec 18, 2026 | **Before signature** | R2, R5, R8 |
| A2 | Execute **SCCs Module 2** with Tidewell and complete transfer risk assessment | EU Data Protection Officer | Dec 18, 2026 | **Before signature** | R7 |
| A3 | Obtain SOC 2 bridge letter, ISO 27001 Statement of Applicability, and pen test summary | Vendor Risk Analyst (author) | Dec 11, 2026 | **Before signature** | R3 |
| A4 | Confirm language model provider terms; keep reply suggestions **off** until approved | Security Engineering, Third-Party Security | Jan 15, 2027 | **Before feature enablement** | R2 |
| A5 | Configure **automatic redaction** and 30-day attachment retention for ID images | Support Operations Manager | Jan 22, 2027 | **Before go-live** | R1 |
| A6 | Reduce API scope to last 90 days of transactions and dispute status | IT, Identity and Access Management | Jan 22, 2027 | **Before go-live** | R4 |
| A7 | Set up SSO, MFA, role-based access, approved and time-limited vendor access, and quarterly access reviews (including outsourced agents) | IT, Identity and Access Management | Jan 22, 2027 | **Before go-live** | R3 |
| A8 | Configure **25-month retention** and test an end-to-end deletion request | Privacy Operations Lead | Jan 29, 2027 | **Before go-live** | R6 |
| A9 | Pin EU customer data to the EU region | Support Operations Manager | Jan 29, 2027 | **Before go-live** | R7 |
| A10 | Add Tidewell to the vendor inventory, data map, and records of processing | Vendor Risk Analyst (author) | Feb 5, 2027 | After go-live | All |
| A11 | Schedule **annual reassessment** and monitor subprocessor notices (Section 10) | Vendor Risk Analyst (author) | Recurring, every 12 months | Ongoing | R8 |
| A12 | Confirm processor terms and **SCCs with Northbay** for Philippines access to EU data | EU Data Protection Officer | Jan 22, 2027 | **Before go-live** | R7 |
| A13 | Confirm RTO and RPO in the contract and document the email fallback runbook | Support Operations Manager | Jan 22, 2027 | **Before go-live** | R9 |
| A14 | **Train support agents**, including Northbay, on redaction, not asking for full card numbers, and spotting privacy requests | Support Operations Manager | Jan 22, 2027 | **Before go-live** | R1 |
| A15 | Write an **exit plan**: data export format, deletion steps, and who does what at contract end | Vendor Risk Analyst (author) | Feb 26, 2027 | After go-live | R6 |
| A16 | Run the **control validation tests** in Section 10.3 and file the evidence | Vendor Risk Analyst (author) | Jan 29, 2027 | **Before go-live** | R1, R3, R4, R6, R7, R9 |

**Accountable executive:** Director of Customer Support (business owner). Risk acceptance follows the approval authority in Section 7.2.

**Lines of defense:**

- **First line:** Customer Support owns these risks and runs the day-to-day controls (redaction, access reviews, retention).
- **Second line:** Vendor Risk, Privacy, and Security set the standards, challenge the ratings, and monitor the KRIs.
- **Third line:** Internal Audit can test the vendor program independently. Tidewell should be in scope for the next third-party risk audit.

**Reporting:** the Vendor Risk Analyst reports the register, KRIs, and open actions to the **Third-Party Risk Committee** every quarter. Any High or Critical residual risk for a Tier 1 vendor also goes on the **enterprise risk register** reviewed by the Risk Committee.

## 13. Scenario Testing

I tested this review against four realistic situations to see whether the process gives a clear answer. Where it did not, I fixed the process and noted the fix.

| Scenario | How the process handles it | Result | Fix made in Version 2 |
|---|---|---|---|
| **S1. Tidewell refuses audit rights** and offers only its SOC 2 report | Negotiator uses the fallback in Section 9.2: SOC 2 Type II, ISO certificate, pen test summary, annual questionnaire, and an audit right after an incident or regulator request. Refusing every assessment right is a walk-away point. | **Pass after fix** | Version 1 required audit rights but gave no fallback or walk-away point. I added Section 9.2 and corrected the CCPA citation to 11 CCR 7051(a)(6). |
| **S2. Tidewell gives notice of a new offshore subprocessor** (a contractor in India for tier-2 support with tenant data access) | Section 10 trigger: triage in 5 business days, confirm SCCs for the onward transfer (no EU adequacy decision for India) and CCPA flow-down under 7051(b), re-score R7 and R8, and object within the 30-day window if outside tolerance. | **Pass after fix** | Version 1 had the 30-day notice term but no internal owner, timeline, or review steps. I added Section 10. |
| **S3. Tidewell can only provide a SOC 2 Type I** | Evidence rule in Section 8.1: Type I tests design only. R3 likelihood rises from 3 to 4, so R3 becomes **16 Critical**, outside appetite. Options: CISO and CPO time-limited exception with compensating evidence (ISO certificate, pen test, control walkthrough) and a contract commitment to deliver Type II within 12 months, or delay signature. | **Pass after fix** | Version 1 assumed a Type II report. I added the evidence rule and the tolerance framework that decides who can approve. |
| **S4. Breach mid-contract:** Tidewell reports at hour 30 that an attacker accessed ticket attachments | The 48-hour contract term is met. Section 10 trigger opens a Harborline incident; Privacy Counsel assesses GDPR Art. 33 notice to the Irish Data Protection Commission within 72 hours, Art. 34 customer notice if high risk, California and other state notices, partner bank notice, and FTC notice within 30 days if 500 or more consumers are affected. | **Pass after fix** | Version 1 covered vendor notice only. I added incident steps, re-scoring, and a termination-for-cause right. |

**What the testing showed:** the original review was strong on findings but weak on **what happens next** when a vendor pushes back or something changes. Version 2 closes those gaps with fallback positions, monitoring triggers, and clear approval authority.

## 14. Recommendation

**Approve Tidewell Desk with conditions.** The service meets a real business need and the vendor shows a reasonable security baseline, but the template terms and default settings are not acceptable for Harborline's data.

- **Do not sign** until actions A1 to A3 are complete.
- **Do not go live** until actions A5 to A9, A12 to A14, and A16 are complete.
- **Do not enable reply suggestions** until action A4 is complete.

If Tidewell reaches any walk-away point in Section 9.2, I recommend escalating to the **CISO and CPO** and evaluating an alternative vendor.

## 15. Standards Alignment

### 15.1 How I Used These Standards

After Version 3, I checked this review against the published domains of two professional associations, **IAPP** (privacy) and **ISACA** (IT risk and governance), alongside the NIST and legal mappings in Section 11.

- This is my own **self-assessment crosswalk**. It is not a certification, an audit opinion, or a claim that the review is "compliant with" any association standard.
- IAPP and CRISC items come from the **public bodies of knowledge and exam outlines**. COBIT 2019 practice names come from ISACA's published outlines. The full COBIT 2019 and Risk IT texts, and ISO 31000, are paid publications, so I did not rely on their detailed wording.

### 15.2 Crosswalk

| Standard and domain | What it covers | Where this review covers it |
|---|---|---|
| **IAPP CIPM III.A** Document data governance systems | Map data inventories and flows; gap analysis against laws and standards | Sections 4.1 to 4.3, 5, and 11 |
| **IAPP CIPM III.B** Evaluate processors and third-party vendors | Risks of outsourcing personal data, contract requirements, international transfer rules | Sections 4.3, 8, and 9; risks R2, R7, R8 |
| **IAPP CIPM III.D** Evaluate technical controls | Limits on use and retention; location of data and cross-border flows | Risks R4, R6, R7; actions A6, A8, A9 |
| **IAPP CIPM IV.A and IV.C** Protecting personal data | Classify data; access controls; check that safeguards such as vendor contracts are applied | Section 4.1 classification; Section 9.1; Section 10.3 tests |
| **IAPP CIPM II.D** Training and awareness | Targeted training for employees and contractors | Action A14 (in-house and Northbay agents) |
| **IAPP CIPM V.B and V.C** Audit and continuous assessment | Compliance monitoring through audits; ongoing risk assessments | Sections 7.2 (review cadence), 10, and 12 (third line) |
| **IAPP CIPM VI.B** Incident handling | Incident procedures and stakeholder communication | Section 10.1 incident trigger; Scenario S4 |
| **IAPP CIPP/US I.C** Information management | Vendor risk management, data processing agreements, incident response, SCCs and the Data Privacy Framework | Sections 9 and 10 |
| **ISACA CRISC Domain 1B** Risk governance | Lines of defense; risk profile; risk appetite and tolerance; legal and contractual requirements | Sections 7, 11, and 12 |
| **ISACA CRISC Domain 2** Risk assessment | Risk scenarios, risk register, analysis methods, inherent and residual risk | Sections 6 and 13 |
| **ISACA CRISC Domain 3A** Risk response | Response options; risk and control ownership; vendor and supply chain risk; exceptions | Sections 6.1, 7.2, 7.3, 9.2, and 10.2 |
| **ISACA CRISC Domain 3B** Control design and implementation | Control design and selection; control testing methods | Sections 9.1 and 10.3 |
| **ISACA CRISC Domain 3C** Risk monitoring and reporting | Action plans; KRIs, KCIs, and KPIs; heat maps and dashboards | Sections 6.3, 10.2, and 12 |
| **COBIT 2019 APO10** Managed Vendors | APO10.01 identify and evaluate vendor relationships and contracts; APO10.03 manage vendor relationships and contracts; APO10.04 manage vendor risk; APO10.05 monitor vendor performance and compliance | Section 3.1 (tiering), Sections 6 to 9, Section 10.1 quarterly review, action A15 exit plan |
| **COBIT 2019 APO12** Managed Risk | APO12.01 collect data; APO12.02 analyze risk; APO12.03 maintain a risk profile; APO12.04 articulate risk; APO12.05 define a risk management action portfolio; APO12.06 respond to risk | Sections 5, 6, 7, 12, and 13 |
| **COBIT 2019 MEA03** Managed Compliance With External Requirements | Identify external requirements, respond to them, and confirm compliance | Sections 9.1 and 11; Section 10.1 change-in-law trigger |
| **ISO 31000:2018** Risk management guidelines | Identify, analyze, evaluate, treat, monitor, and communicate risk | Section 6.1 cycle, Section 10, and Section 12 reporting |

**COBIT note:** APO10.02 (select vendors) is out of scope. Procurement had already chosen Tidewell before this review.

### 15.3 Gaps Found and Fixed in Version 4

| Gap found | Standard | Fix |
|---|---|---|
| No key risk indicators | CRISC 3C; COBIT APO12.04 | Section 10.2 KRIs with amber and red thresholds and control owners |
| Controls not tested before go-live | CRISC 3B (control testing) | Section 10.3 tests by someone other than the control owner; action A16 |
| No lines of defense or reporting path | CRISC 1B | Section 12 lines of defense and reporting |
| No regular vendor performance review | COBIT APO10.05 | Quarterly service review trigger (Section 10.1) |
| No check for changes in law | CIPM II.C; COBIT MEA03 | Change-in-law trigger (Section 10.1) |
| No training for agents | CIPM II.D | Action A14 |
| No exit plan | COBIT APO10.03 | Action A15 |
| Data sensitivity not tied to a classification scheme | CIPM IV.A | Classification note in Section 4.1 |

## 16. References

- [NIST SP 1326, NIST Cybersecurity Supply Chain Risk Management: Due Diligence Assessment Quick-Start Guide (final, July 8, 2026)](https://csrc.nist.gov/pubs/sp/1326/final)
- [NIST SP 1326 PDF (DOI 10.6028/NIST.SP.1326)](https://doi.org/10.6028/NIST.SP.1326)
- [NIST SP 800-161 Rev. 1, Cybersecurity Supply Chain Risk Management Practices for Systems and Organizations](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final)
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
- [California Privacy Protection Agency, CCPA regulations (effective January 1, 2026)](https://cppa.ca.gov/regulations/)
- [California Civil Code 1798.145 (CCPA exemptions)](https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CIV&sectionNum=1798.145)
- [GDPR full text (Regulation (EU) 2016/679)](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- [European Commission, Standard Contractual Clauses (Decision (EU) 2021/914)](https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/standard-contractual-clauses-scc_en)
- [FTC Safeguards Rule (16 CFR Part 314)](https://www.ecfr.gov/current/title-16/chapter-I/subchapter-C/part-314)
- [IAPP CIPM Body of Knowledge and Exam Blueprint, version 4.2.0 (effective September 1, 2025)](https://assets.contentstack.io/v3/assets/bltd4dd5b2d705252bc/blt39d7942c0a9a9f0f/CIPM_BoK_EBP.pdf)
- [IAPP CIPP/US Body of Knowledge, version 2.6.1 (effective September 1, 2025)](https://assets.contentstack.io/v3/assets/bltd4dd5b2d705252bc/blt5ce0594463e20917/IAPP_Training-CIPPUS_BOK.pdf)
- [ISACA CRISC Exam Content Outline](https://www.isaca.org/credentialing/crisc/crisc-exam-content-outline)
- [ISACA, Evaluating Business Service Continuity and Availability Using COBIT 2019 (lists APO10 and APO12 practices)](https://www.isaca.org/resources/news-and-trends/industry-news/2020/evaluating-business-service-continuity-and-availability-using-cobit-2019)
- [ISACA, Defining Target Capability Levels in COBIT 2019 (lists all 40 objectives, including MEA03)](https://www.isaca.org/resources/news-and-trends/industry-news/2019/defining-target-capability-levels-in-cobit-2019-a-proposal-for-refinement)
- [ISO 31000:2018 Risk management, Guidelines (ISO overview page)](https://www.iso.org/standard/65694.html)
