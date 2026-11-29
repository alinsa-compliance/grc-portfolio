# Portfolio Sample: Data Subject Rights Operating Model

*Prepared by Alexandra Sanchez | November 2026 | Version 4*

**Portfolio sample notice:** This is a **portfolio sample using a fictional company**. Harborline Financial, Inc. and all names, systems, volumes, and targets below are invented for illustration. Any resemblance to real organizations is coincidental. This document is not legal advice.

## Executive Summary

**Purpose:** how Harborline handles **CCPA and GDPR** requests on time, with evidence.

**Scope:** California and Irish customers and site visitors. Seven channels, eight systems.

**Key decisions:**

- The clock starts when **any channel** gets the request. 24-hour routing target.
- **GLBA exemption review** on every CCPA request. No blanket denials.
- Verification matches the risk: **none for opt-outs**, more for specific pieces.
- **The CCPA clock never pauses.** GDPR pauses only while we wait on details.
- AML retention under the **BSA** (US) and **Irish AML law** (EU). Partial deletion over denial.

| Main risk | Control | Residual risk |
|---|---|---|
| Missed deadline from late routing | Keyword routing, tracker flags, playbook | 🟨 Moderate |
| Account takeover via a fake request | Step-up MFA for high-risk requests | 🟨 Moderate |
| Over-disclosure in a response | Redaction rules, Counsel review | 🟩 Low |
| Wrong legal basis for keeping data | Decision table, Counsel sign-off | 🟩 Low |

**Decision:** **Adopt this model** and run every request through the DSR tracker.

**Top actions:**

1. **Privacy Center form** and support routing macro (Privacy Ops Lead, Jan 15, 2027).
2. **Train support agents** to spot and route requests (Support Ops Manager, Jan 29, 2027).
3. **Confirm ADMT scope** for the fraud model (Privacy Counsel, Dec 18, 2026).

## Contents

*Select any section below to jump to it.*

- [1. Author Note](#1-author-note)
- [2. Purpose and Scope](#2-purpose-and-scope)
- [3. Legal Requirements at a Glance](#3-legal-requirements-at-a-glance)
- [4. Request Intake Channels](#4-request-intake-channels)
- [5. Identity Verification and Scope Clarification](#5-identity-verification-and-scope-clarification)
  - [5.1 Verification Standards](#51-verification-standards)
  - [5.2 Authorized Agents](#52-authorized-agents)
  - [5.3 Scope Clarification](#53-scope-clarification)
- [6. Roles and Responsibilities (RACI)](#6-roles-and-responsibilities-raci)
- [7. Deadline Tracking](#7-deadline-tracking)
  - [7.1 Clocks and Internal Targets](#71-clocks-and-internal-targets)
  - [7.2 When the Clock Pauses](#72-when-the-clock-pauses)
  - [7.3 Missed Deadline Playbook](#73-missed-deadline-playbook)
- [8. Finding Relevant Data: System Inventory](#8-finding-relevant-data-system-inventory)
- [9. Coordinating the Response](#9-coordinating-the-response)
- [10. Process Flow](#10-process-flow)
- [11. Decisions, Exceptions, and Denials](#11-decisions-exceptions-and-denials)
- [12. Completion Evidence and Recordkeeping](#12-completion-evidence-and-recordkeeping)
- [13. Metrics, KRIs, and Reporting](#13-metrics-kris-and-reporting)
  - [13.1 Key Performance Indicators](#131-key-performance-indicators)
  - [13.2 Key Risk Indicators](#132-key-risk-indicators)
- [14. Process Risk Assessment](#14-process-risk-assessment)
- [15. Program Governance and Assurance](#15-program-governance-and-assurance)
  - [15.1 Lines of Defense and Reporting](#151-lines-of-defense-and-reporting)
  - [15.2 Training](#152-training)
  - [15.3 Quality Assurance and Testing](#153-quality-assurance-and-testing)
  - [15.4 Complaints and Incidents](#154-complaints-and-incidents)
  - [15.5 Regulatory Change and Notice Alignment](#155-regulatory-change-and-notice-alignment)
- [16. Scenario Testing](#16-scenario-testing)
- [17. Standards Alignment](#17-standards-alignment)
  - [17.1 How I Used These Standards](#171-how-i-used-these-standards)
  - [17.2 Crosswalk](#172-crosswalk)
  - [17.3 Gaps Found and Fixed in Version 4](#173-gaps-found-and-fixed-in-version-4)
- [18. Building This Model Further](#18-building-this-model-further)
- [19. References](#19-references)

## 1. Author Note

This operating model shows how I would **design and run a data subject rights (DSR) program**. It has to be repeatable, easy to audit, and realistic for the teams doing the work.

My background in **compliance operations, Trust & Safety, AML, and legal operations** taught me that programs succeed or fail on intake, ownership, and evidence. This model focuses on those three things.

The company is the same fictional fintech from my vendor risk review sample, **Harborline Financial, Inc.**, so the two samples connect: the support platform assessed there appears here as one of the systems that DSRs must reach.

I ran **four realistic requests through the process** (Section 16) and checked every citation against the primary source. Version 4 maps the model to **IAPP and ISACA** domains (Section 17) and adds a scored risk register, KRIs, training, quality checks, complaints handling, and regulatory change steps.

Two working tools go with this model: the [DSR Request Tracker template](https://docs.google.com/spreadsheets/d/19B_av32rdwCk5YAaD09-U90qVH3_b23bq96VRJvhu9c/edit), which calculates every deadline in Section 7, and my sample request letters (deletion partial denial and GDPR identity request).

## 2. Purpose and Scope

**Harborline Financial, Inc.** ("Harborline") is a fictional US consumer fintech with a budgeting app, peer-to-peer payments, and a debit card issued through a partner bank. It serves about **1.8 million US customers** and about **40,000 customers in Ireland** through its EU affiliate, Harborline Europe Ltd.

This model covers requests from **customers, former customers, and website visitors** under:

- **California Consumer Privacy Act, as amended by the CPRA (CCPA):** right to know and access, delete, correct, opt out of sale or sharing, and limit use of sensitive personal information.
- **EU General Data Protection Regulation (GDPR):** rights of access (Art. 15), rectification (Art. 16), erasure (Art. 17), restriction (Art. 18), portability (Art. 20), and objection (Art. 21).

**Important scoping point for a fintech:** the CCPA does not apply to personal information collected, processed, sold, or disclosed subject to the **Gramm-Leach-Bliley Act (GLBA)** (Civ. Code 1798.145(e)). Much of Harborline's account and transaction data is GLBA-covered, but marketing, website, and device data often is not. Every CCPA request therefore gets a **GLBA exemption review** instead of a blanket denial.

**Out of scope:** employee and job applicant requests (separate HR procedure). The CCPA's new **automated decisionmaking technology (ADMT)** request rights apply to businesses using ADMT for significant decisions, with compliance required by **January 1, 2027**. Harborline's AI-assisted fraud model is the likely candidate. My separate privacy and AI risk assessment covers it. If it is in scope, ADMT access, opt-out, and appeal requests join this workflow.

## 3. Legal Requirements at a Glance

| Requirement | CCPA (California) | GDPR (EU) |
|---|---|---|
| **Acknowledge receipt** | Within **10 business days** for requests to know, delete, or correct, describing the verification process and expected timing (11 CCR 7021(a)) | No separate deadline; Harborline acknowledges within 3 business days as good practice |
| **Response deadline** | **45 calendar days** from receipt. The clock starts on receipt, even while verification is pending (11 CCR 7021(b)) | **One month** from receipt (Art. 12(3)) |
| **Extension** | Up to **45 more days** (90 total) when necessary, with notice and reasons **within the first 45 days** (Civ. Code 1798.130(a)(2)(A), 1798.145(h)(1); 11 CCR 7021(b)) | Up to **two further months** where necessary, given complexity and number of requests, with notice and reasons **within the first month** (Art. 12(3)) |
| **Not acting on a request** | Tell the consumer the reasons without delay and within the response period (Civ. Code 1798.145(h)(2)) | Tell the person the reasons within one month, plus the right to complain to a supervisory authority and seek a judicial remedy (Art. 12(4)) |
| **Opt-out of sale or sharing; limit sensitive PI** | Act as soon as feasibly possible and **no later than 15 business days**; verification is not required (11 CCR 7026, 7027) | Objection to direct marketing must be honored (Art. 21(3)) |
| **Opt-out preference signals** | Treat a valid signal such as **Global Privacy Control** as an opt-out of sale or sharing (11 CCR 7025) | Not applicable |
| **Identity verification** | Reasonable degree of certainty for categories; **reasonably high degree** for specific pieces (11 CCR 7060 to 7062) | May request additional information only when there is **reasonable doubt** about identity (Art. 12(6)) |
| **Authorized agents** | Permitted; business may require signed permission and may ask the consumer to verify identity or confirm the agent directly (11 CCR 7063) | Permitted where the third party shows appropriate authorization (EDPB Guidelines 01/2022) |
| **Fees** | Free. If requests are **manifestly unfounded or excessive**, the business may charge a reasonable fee or refuse, and bears the burden of proof (Civ. Code 1798.145(h)(3)) | Free, unless **manifestly unfounded or excessive** (Art. 12(5)) |
| **Recordkeeping** | Keep request and response records for **at least 24 months** (11 CCR 7101) | Demonstrate compliance under the accountability principle (Art. 5(2)) |
| **Look-back period** | 12 months by default; consumer may ask for older data collected **on or after January 1, 2022** (Civ. Code 1798.130(a)(2)(B); 11 CCR 7020) | All personal data held |

## 4. Request Intake Channels

Harborline operates exclusively online and has a direct relationship with its customers, so under 11 CCR 7020(a) it is only required to provide an **email address** for CCPA requests to know, delete, or correct. I recommend **offering more channels** because customers already contact Harborline in several ways, and the regulations ask businesses to consider how they primarily interact with consumers.

| Channel | Who monitors | How it routes |
|---|---|---|
| **Privacy Center web form** (in app and on website), the primary channel | Privacy Operations | Creates a DSR case automatically with request type, jurisdiction, and requester details |
| **privacy@ email address** | Privacy Operations | Analyst logs a case within 1 business day |
| **Customer support chat and tickets** | Customer Support agents | Agents tag "Privacy Request" and transfer to the DSR queue using a macro; an automated rule also flags privacy keywords |
| **Toll-free phone line** (offered voluntarily) | Customer Support, tier 2 | Agent completes the intake form during the call |
| **Authorized agent submissions** via the web form or email | Privacy Operations | Triggers the agent verification steps in Section 5.2 |
| **Global Privacy Control browser signal** | Automated (Web Engineering) | Applied as an opt-out of sale or sharing for that browser and, if known, the signed-in account |
| **Postal mail** to Harborline's legal address | Legal Operations | Scanned and logged within 2 business days |

**Key rule: the clock starts when any Harborline channel receives the request**, not when Privacy Operations sees it. Each case records the **original receipt date**, which is why support agent training and fast routing matter.

## 5. Identity Verification and Scope Clarification

### 5.1 Verification Standards

| Request type | Legal standard | Harborline method |
|---|---|---|
| Opt-out of sale or sharing; limit sensitive PI | **No verification required** (CCPA) | Process directly; ask only for information needed to locate the record |
| Know categories of personal information | **Reasonable degree of certainty**, for example matching two data points (CCPA) | Signed-in account session, or match of email plus phone number |
| Know specific pieces (access copy) | **Reasonably high degree of certainty**, for example three data points plus a signed declaration under penalty of perjury (CCPA) | Signed-in session with step-up MFA, or three data points plus signed declaration |
| Delete or correct | Reasonable or reasonably high, based on **sensitivity and risk of harm** (CCPA) | Step-up MFA for deletion of an account with a balance; reasonable degree for marketing data |
| Any GDPR right | Proportionate; extra information only where there is **reasonable doubt** (Art. 12(6)) | Signed-in session, or match of account email plus one account detail. A copy of an ID document is **not** requested by default. |

**Guardrails:**

- Ask only for information **needed to verify**. Never request a full Social Security number by email.
- Use verification data **only for verification** and delete it after the case closes, apart from what the case record requires (for example, signed declarations kept under 11 CCR 7062).
- If a CCPA requester **cannot be verified**, explain why. Treat a failed request for specific pieces as a request for **categories** (11 CCR 7024(a)). A failed deletion request may be denied with an explanation (11 CCR 7022(a)).

### 5.2 Authorized Agents

Under **11 CCR 7063**, when an authorized agent submits a request to know, delete, or correct, Harborline may:

1. Require **proof of the consumer's signed permission** for the agent.
2. Ask the consumer to **verify their own identity** directly with Harborline, or
3. Ask the consumer to **directly confirm** that they gave the agent permission.

These steps do not apply when the agent holds a **power of attorney** under California Probate Code sections 4121 to 4130, and Harborline **may not require** a power of attorney. Agent submissions are tracked with an "Authorized Agent" flag so letters go to the right party. If the consumer does not respond to a verification or confirmation request before the deadline, the case closes as **unverified**, with an explanation to both the agent and the consumer.

### 5.3 Scope Clarification

Clarify scope early, within the acknowledgement window, so the team does not over-search or miss something.

- **Which right?** Many requests say "delete everything" when the person only wants to stop marketing emails. Offer the narrower option, but process what they ask for.
- **Which accounts?** Confirm all emails and phone numbers the person has used.
- **Which period?** For CCPA access requests, offer the option to request data older than 12 months (collected on or after January 1, 2022).
- **Which jurisdiction?** Record California resident, EU resident, or other state. Other US state laws can run through the same workflow with their own deadlines.

**Clarifying scope never pauses the CCPA clock.** For GDPR, see Section 7.2.

## 6. Roles and Responsibilities (RACI)

**R** = Responsible, **A** = Accountable, **C** = Consulted, **I** = Informed.

| Activity | Privacy Ops Lead | Privacy Ops Analyst | Privacy Counsel | Support | System Owners | Security | EU DPO |
|---|---|---|---|---|---|---|---|
| Intake and logging | A | R | I | R (routing) |  |  | I |
| Identity verification | A | R | C | C |  | C |  |
| Scope clarification | A | R | C |  |  |  | C (EU) |
| GLBA and exemption review | C | R | **A** |  |  |  | C (EU) |
| Data search and collection | A | R |  |  | **R** |  |  |
| Deletion or correction | A | C |  |  | **R** |  |  |
| Vendor notification | A | R | C |  | C |  |  |
| Extension decision | C | R | **A** |  |  |  | C (EU) |
| Response review and approval | C | R | **A** |  |  |  | C (EU) |
| Secure delivery to requester | A | R |  |  |  | C |  |
| Denials and exceptions | C | R | **A** |  |  |  | C (EU) |
| Missed deadline incident | **A** | R | C | C | C |  | C (EU) |
| Metrics and reporting | **A** | R | I | I | I |  | I |
| Complaints | **A** | R | C | C |  |  | C (EU) |
| QA sampling | **A** | R | I |  |  |  | I |
| Annual review | R | C | **A** | C | C | C | C |

**One accountable owner per activity.** The Privacy Ops Lead owns the program day to day. Privacy Counsel is accountable for legal judgments. "Support" means Customer Support. "System Owners" means the Engineering and Data teams for each system in Section 8. QA sampling is done by an analyst who did not work the case.

## 7. Deadline Tracking

### 7.1 Clocks and Internal Targets

Each case records **received date**, **jurisdiction**, and **request type**. The [DSR Request Tracker](https://docs.google.com/spreadsheets/d/19B_av32rdwCk5YAaD09-U90qVH3_b23bq96VRJvhu9c/edit) calculates every clock and flags cases as on track, due within 7 days, or overdue.

| Clock | CCPA | GDPR | Internal target |
|---|---|---|---|
| Acknowledge | 10 business days | Not specified | **3 business days** |
| Opt-out or limit | 15 business days | Without undue delay | **5 business days** |
| Respond (know, delete, correct; GDPR rights) | 45 calendar days | One month | **30 calendar days** (CCPA); **21 days** (GDPR) |
| Extension decision | By day 35 | By day 21 | Counsel approval required |
| Extended deadline | Day 90 maximum | Up to two further months | Only with a documented reason sent to the requester in time |

**Escalation rules:**

- **Amber** at 50% of the legal deadline with no data collected: Privacy Ops Lead follows up with system owners.
- **Red** at 75%: escalate to Privacy Counsel and decide on an extension while it can still be sent on time.
- A **missed deadline** follows the playbook in Section 7.3.

**GDPR month counting:** following European Data Protection Board (EDPB) Guidelines 01/2022, the month runs from the day of receipt to the same date in the next month (for example, 5 March to 5 April). If there is no such date, the last day of the month applies. If the deadline falls on a weekend or public holiday, it moves to the next working day.

### 7.2 When the Clock Pauses

- **CCPA:** the 45-day period runs from receipt **regardless of time needed to verify** (11 CCR 7021(b)). Nothing pauses it. If the consumer cannot be verified within the period, the request may be denied.
- **GDPR:** the EDPB says that when a controller has reasonable doubts about identity and **asks for additional information without undue delay**, the time limit can be **suspended until that information arrives**. The same applies when Harborline holds a large amount of data and asks the person to specify what they want (Recital 63). The days already used still count.
- **Rule for analysts:** send any GDPR identity or clarification request **within 2 business days** of receipt, record the pause start and end dates in the case, and never pause a CCPA case.

### 7.3 Missed Deadline Playbook

If a request passes its legal deadline, or an extension notice was not sent in time:

1. **Respond as fast as possible.** A late extension notice is not valid, so the goal becomes completing the request immediately.
2. **Tell the requester** about the delay, apologize, and give a firm completion date.
3. **Log a compliance incident** with the root cause (for example, late routing from support).
4. **Privacy Counsel assesses** regulatory exposure and whether any further steps are needed.
5. **Fix the cause** (training, routing rule, or tracker change) and track it to closure in the monthly metrics review.

## 8. Finding Relevant Data: System Inventory

The DSR workflow relies on Harborline's **data map**, which lists each system that holds customer personal data, its owner, and how to search, export, correct, or delete within it.

| System | Data held | Owner | Search key | Access export | Deletion approach | Notes |
|---|---|---|---|---|---|---|
| **Core app database** | Profile, contacts, settings | Platform Engineering | Customer ID | Automated script | Delete or anonymize | Primary record |
| **Payments and ledger** (with partner bank) | Transactions, balances | Payments Engineering | Customer ID | Report from ledger | **Retain** for legal obligations | Largely **GLBA-covered**; retention required |
| **KYC and fraud vendor** | ID documents, risk scores | Risk and Compliance | Customer ID | Vendor portal | Retain per **AML** recordkeeping | Exemption review required |
| **Support platform** (Tidewell Desk) | Tickets, chats, attachments | Support Operations | Email, customer ID | Vendor API | Vendor API delete | Assessed in my vendor review sample |
| **Marketing email platform** | Email, preferences, engagement | Growth Marketing | Email | Platform export | Delete; keep **suppression record** | Keep suppression so emails stop |
| **Product analytics** | Device IDs, events | Data Engineering | Customer ID, device ID | Query | Delete user profile | Usually not GLBA-covered |
| **Data warehouse** | Copies of most of the above | Data Engineering | Customer ID | Query | Delete or anonymize | Must follow source deletions |
| **Backups** | Snapshots | Infrastructure | Not searchable | Not exported | Expire on normal schedule | Restored data must be re-deleted |

**Service providers and recipients** must be told about deletions and corrections where required. Under Civ. Code 1798.105(c), a business must notify its service providers and contractors to delete the consumer's personal information, unless an exception applies. Under GDPR Art. 19, Harborline must tell each recipient about any rectification, erasure, or restriction, unless this is impossible or involves disproportionate effort.

## 9. Coordinating the Response

1. The **Privacy Ops Analyst** opens one case per requester and links duplicate submissions.
2. The analyst sends **system tasks** to each owner in Section 8, with the due date set to the internal target.
3. System owners **upload exports or confirm actions** in the case, not by email.
4. The analyst **compiles** the response and removes data that must not be disclosed. Under 11 CCR 7024(d), a response to a CCPA request to know must not include a Social Security number, government ID number, financial account number, health insurance or medical ID number, account password, security questions and answers, or unique biometric data. The response says that this type of data is collected without disclosing it.
5. The analyst **redacts other people's data** (GDPR Art. 15(4)).
6. **Privacy Counsel** reviews any partial denial, exemption, or extension.
7. The response goes out through the **secure Privacy Center inbox** or an encrypted download link that expires after 14 days.
8. The analyst **checks the delivery address** against the verified record before sending. A response sent to the wrong person is a privacy incident (Section 15.4).

## 10. Process Flow

| Step | What happens | Owner | Output |
|---|---|---|---|
| 1 | Request arrives through any channel | Customer Support or Privacy Ops | Case created, **clock starts** on original receipt date |
| 2 | Log request type, jurisdiction, channel, agent flag. **Opt-out and limit requests take the fast path:** apply within the internal target and go to step 13 | Privacy Ops Analyst | Completed intake record |
| 3 | Send acknowledgement with verification steps and timing | Privacy Ops Analyst | Acknowledgement sent |
| 4 | Verify identity (and agent authority if used). For GDPR, record any pause | Privacy Ops Analyst | Verification result recorded |
| 5 | Clarify scope if needed | Privacy Ops Analyst | Scope note |
| 6 | Run GLBA and exemption review | Privacy Counsel | Exemption decision |
| 7 | Send system tasks to owners | Privacy Ops Analyst | Task list with due dates |
| 8 | Collect data or complete deletion or correction | System Owners | Exports or action confirmations |
| 9 | Notify service providers and recipients where required | Privacy Ops Analyst | Vendor confirmations |
| 10 | Compile and redact the response; if the deadline is at risk, Counsel decides on an extension and the notice goes out in time | Privacy Ops Analyst, Privacy Counsel | Draft response or extension notice |
| 11 | Legal review for denials, exemptions, or extensions | Privacy Counsel | Approval |
| 12 | Deliver securely to requester or agent | Privacy Ops Analyst | Delivery record |
| 13 | Close case with evidence and decision log | Privacy Ops Analyst | **Closed case record** |

## 11. Decisions, Exceptions, and Denials

Every decision is recorded with the **legal basis**, the **approver**, and the **date**. Partial compliance is preferred over full denial.

| Situation | Decision | Basis |
|---|---|---|
| Data covered by GLBA (CCPA request) | Exclude that data from the CCPA response and explain the exemption in plain language | Civ. Code 1798.145(e) |
| AML records for a **US customer** (KYC, transactions) | Retain those records and delete the rest | CCPA deletion exception for compliance with a legal obligation (Civ. Code 1798.105(d)); Bank Secrecy Act recordkeeping, for example 31 CFR 1010.430 (five years) |
| AML records for an **EU customer** | Retain those records and delete the rest | GDPR Art. 17(3)(b), which requires a **Union or Member State** legal obligation, here Ireland's Criminal Justice (Money Laundering and Terrorist Financing) Act 2010. US law alone is not a valid Art. 17(3)(b) basis. |
| Data needed to detect fraud or security incidents | Retain only what is needed, with a documented reason | CCPA: Civ. Code 1798.105(d). GDPR: erasure only applies where an Art. 17(1) ground exists; data still necessary for fraud prevention under legitimate interests (Art. 6(1)(f)) can be kept after a documented balancing test, and Art. 17(3)(e) covers legal claims |
| Open account with a balance or pending transaction | Delay account deletion until the balance is resolved; delete marketing data now | Civ. Code 1798.105(d)(1) (completing the transaction) |
| Requester cannot be verified | Deny the unverified part and explain why; treat a specific-pieces request as a categories request | 11 CCR 7022(a), 7024(a); GDPR Art. 12(6) and 12(4) |
| Manifestly unfounded or excessive request | Charge a reasonable fee or refuse, with reasons; Harborline must be able to show why | Civ. Code 1798.145(h)(3); GDPR Art. 12(5) |
| Request covers another person's data | Redact third-party data | GDPR Art. 15(4) |

**CCPA deletion denials** must give a **detailed explanation** of the basis and delete any data not covered by the exception (11 CCR 7022(f)). If Harborline sells or shares personal information and the consumer has not opted out, it must also **ask whether they want to opt out** (11 CCR 7022(g)).

**GDPR denials** explain the right to **lodge a complaint** with a supervisory authority and seek a judicial remedy (Art. 12(4)).

## 12. Completion Evidence and Recordkeeping

Each closed case must contain:

- **Request record:** date received, channel, request type, jurisdiction, and agent flag.
- **Verification record:** method used and outcome (and signed declarations where used).
- **Clock record:** acknowledgement date, any GDPR pause dates, extension notice date, and response date.
- **Search evidence:** list of systems checked and each owner's confirmation.
- **Action evidence:** exports delivered, or deletion and correction confirmations, including vendor confirmations.
- **Decision log:** exemptions, denials, extensions, approver, and legal basis.
- **Response record:** date and nature of the response, and the delivery method.

Records are kept for **at least 24 months** (11 CCR 7101), in a ticket or log format, with access limited to Privacy Operations and Legal. Record data is **not used for any other purpose** except reviewing and improving the DSR process.

## 13. Metrics, KRIs, and Reporting

### 13.1 Key Performance Indicators

| Metric | Definition | Target |
|---|---|---|
| **On-time completion rate** | Cases closed within the legal deadline divided by total closed | **100%** |
| **Internal target met** | Cases closed within the internal target | 90% or higher |
| **Median days to complete** | By request type and jurisdiction | Under 20 days |
| **Acknowledgement time** | Business days from receipt to acknowledgement | 3 days or fewer |
| **Extension rate** | Cases using an extension | Under 5% |
| **Verification failure rate** | Requests closed as unverifiable | Tracked monthly for trends |
| **Denial and partial denial rate** | By reason (GLBA, legal obligation, unverifiable) | Tracked monthly |
| **Routing time from support** | Hours from support ticket to DSR case | Under 24 hours |
| **System task overdue rate** | System tasks past due date | Under 10% |
| **Missed deadline incidents** | Count and root cause | Zero; every incident reviewed |
| **QA pass rate** | Sampled cases that pass the QA checklist (Section 15.3) | 95% or higher |
| **Complaints** | Complaints about our handling, by reason | Tracked monthly; each one reviewed |

### 13.2 Key Risk Indicators

KPIs show how we did. **KRIs** warn that a risk in Section 14 is getting worse. A red reading goes to Privacy Counsel within 2 business days.

| KRI | Risk | Amber | Red | Response |
|---|---|---|---|---|
| Open cases within 5 days of the legal deadline | D1 | 3 | 5 or more | Reassign work; decide on extensions while still valid |
| Support tickets routed after 24 hours (per month) | D1 | 2 | 5 or more | Retrain the team involved; check the keyword rule |
| High-risk requests failing step-up verification (per month) | D2 | 3 | 6 or more | Security reviews for a pattern of attacks |
| QA failures on disclosure or redaction | D3, D5 | 1 | 2 or more | Pause the analyst's releases pending review |
| Responses sent to the wrong person | D5 | Not used | Any | Incident steps in Section 15.4 |
| System tasks overdue | D6 | Over 10% | Over 20% | Privacy Ops Lead escalates to system owner's manager |

**Reporting:** see Section 15.1.

Businesses that handle the personal information of **10,000,000 or more consumers** in a calendar year must compile and publish annual request metrics under 11 CCR 7102. Harborline is below that threshold, but I designed these metrics so the same data can be reported if it grows.

## 14. Process Risk Assessment

I scored the main risks in this process with the **same 5x5 method, bands, and tolerance** as my vendor risk review: **score = likelihood x impact**, with **1 to 4 Low**, **5 to 9 Moderate**, **10 to 14 High** (outside tolerance), and **15 to 25 Critical** (outside appetite). The one-page summary shows the residual results.

| ID | Risk | Inherent | Main controls | Residual | Risk owner |
|---|---|---|---|---|---|
| D1 | **Missed deadline** from late routing | 🟧 12 High (L4 x I3) | Keyword routing, tracker flags, amber and red escalation, playbook (Sections 4, 7) | 🟨 6 Moderate (L2 x I3) | Privacy Ops Lead |
| D2 | **Account takeover** through a fake request | 🟥 15 Critical (L3 x I5) | Verification standards, step-up MFA for high-risk requests, agent checks (Section 5) | 🟨 8 Moderate (L2 x I4) | Privacy Ops Lead, with Security |
| D3 | **Over-disclosure** in a response | 🟧 12 High (L3 x I4) | 7024(d) exclusions, third-party redaction, Counsel review (Section 9) | 🟩 4 Low (L1 x I4) | Privacy Counsel |
| D4 | **Wrong legal basis** for keeping data | 🟧 12 High (L3 x I4) | Decision table and Counsel sign-off (Section 11) | 🟩 4 Low (L1 x I4) | Privacy Counsel |
| D5 | **Response sent to the wrong person** | 🟨 8 Moderate (L2 x I4) | Secure inbox or expiring link; delivery check; incident steps (Sections 9, 15.4) | 🟩 4 Low (L1 x I4) | Privacy Ops Lead |
| D6 | **Deletion not finished** in a system or at a vendor | 🟨 9 Moderate (L3 x I3) | System tasks with due dates, owner confirmation, vendor confirmations (Sections 8, 12) | 🟨 6 Moderate (L2 x I3) | Privacy Ops Lead, System Owners |

**Result:** before controls, **four risks are outside tolerance** (D2 outside appetite). With the controls in this model, **all six are within tolerance**. Each Moderate residual risk has a named owner and a KRI in Section 13.2.

## 15. Program Governance and Assurance

### 15.1 Lines of Defense and Reporting

- **First line:** Privacy Operations, Customer Support, and system owners run the process every day.
- **Second line:** Privacy Counsel and the EU DPO set the rules, approve exceptions, and review the KRIs.
- **Third line:** Internal Audit, or an outside reviewer, tests the program once a year.

**Reporting:** the Privacy Ops Lead sends a **monthly dashboard** (KPIs, KRIs, overdue cases, incidents) to Privacy Counsel. A **quarterly summary** goes to the Privacy Steering Committee and, for any risk above Moderate, to the Risk Committee.

### 15.2 Training

| Who | What they learn | When |
|---|---|---|
| **Customer Support agents** (including outsourced agents) | How to spot a privacy request in any form, tag and route it the same day, and never promise a deadline | At onboarding and once a year |
| **Privacy Ops Analysts** | Verification, GLBA and AML exemptions, clock rules, letter templates, secure delivery | At onboarding, then quarterly refreshers on changes |
| **System Owners** | Search, export, and deletion runbooks for their system | Once a year, and when a system changes |
| **Privacy Counsel and EU DPO** | Changes in law and guidance (Section 15.5) | As changes happen |

### 15.3 Quality Assurance and Testing

- **Monthly sample:** an analyst who did not work the case reviews **10% of closed cases** (at least five) against a checklist: clock dates, verification, systems searched, decision basis, letter content, and delivery.
- **Target:** 95% of sampled cases pass. A failed case gets a root cause and a fix, tracked in the monthly review.
- **Annual review:** the third line tests a sample of cases end to end and checks that the RACI, templates, and tracker still match the law.
- The DSR tracker records **QA sampled** and **QA result** for each case.

### 15.4 Complaints and Incidents

- **Complaints:** if a requester is unhappy with our response, the Privacy Ops Lead reviews the case within **5 business days** and replies in writing. Every complaint is logged in the tracker.
- **Regulators:** the EU DPO handles any contact from the Irish Data Protection Commission. Privacy Counsel handles any contact from the California Privacy Protection Agency or the Attorney General.
- **Incidents:** a response sent to the wrong person, or data disclosed that should not have been, is a **privacy incident**. It goes to the incident response plan the same day, and Privacy Counsel assesses breach notice duties, including GDPR Art. 33 and 34 for EU data.

### 15.5 Regulatory Change and Notice Alignment

- **Watch list:** Privacy Counsel checks for new CPPA regulations, new state privacy laws, and new EDPB guidelines **every month**.
- **Updates:** any change to this model, the tracker, or the letters is made within **30 days** of the change being confirmed, and before its effective date where possible. The ADMT request rights (compliance by January 1, 2027) are the next known change.
- **Privacy notices:** the online privacy policy must describe how to submit requests and how we verify them (11 CCR 7011). The EU privacy notice must list the GDPR rights (Art. 13(2)(b)). Privacy Ops checks both against this model **once a year**.

## 16. Scenario Testing

I ran four realistic requests through the first version of this model to see where it gave a clear answer and where it broke. Each fix is now built into the sections above.

| Scenario | How the process handles it | Result | Fix made in Version 2 |
|---|---|---|---|
| **S1. Authorized agent deletion (CCPA):** a privacy service submits a deletion request for a California customer with a signed permission letter | Intake flags the agent (Section 4). Under 11 CCR 7063, Harborline checks the signed permission and asks the customer to confirm directly. GLBA and AML review (step 6) keeps transaction and KYC records; marketing, analytics, and support data are deleted and Tidewell is told to delete. Letters go to the agent and the customer. | **Pass, minor fix** | Added what happens if the customer never confirms (close as unverified with an explanation) and the 7022(f) and 7022(g) denial content. |
| **S2. GDPR access request with incomplete identity:** an Irish customer emails from an address not on file and gives a name that only partly matches | Reasonable doubt exists, so the analyst asks for one account detail within 2 business days, without demanding an ID copy. The clock is suspended until the reply. If nothing arrives, Harborline explains within the month why it cannot act and gives complaint rights (Art. 12(4)). | **Pass after fix** | Version 1 said clarifying questions never stop the clock. That is right for the CCPA but too strict for the GDPR under EDPB guidance. Added Section 7.2. |
| **S3. Deletion that conflicts with AML and GLBA retention:** a customer closes their account and asks to "delete everything," including KYC records | Partial deletion. US customer: GLBA exemption plus the CCPA legal-obligation exception and BSA recordkeeping keep KYC and transaction records. EU customer: Irish AML law under Art. 17(3)(b). All other data is deleted, and the letter explains what was kept and why. | **Pass after fix** | Version 1 cited US law as the basis for keeping EU customer data, which does not meet Art. 17(3)(b). It also cited Art. 17(3) for fraud data. Both corrected in Section 11. |
| **S4. Request misses the 45-day clock:** a California customer asked for access in a support chat; the ticket was not routed and was found on day 50 | No extension is possible, because notice had to be sent within 45 days. The missed deadline playbook applies: complete the request at once, tell the customer, log an incident, have Counsel assess exposure, and fix routing. | **Pass after fix** | Version 1 only said to log an incident. Added Section 7.3, an automated privacy-keyword routing rule, and a missed-deadline KPI. |

**What the testing showed:** the model handled routine requests well, but edge cases exposed two accuracy errors (GDPR clock pauses and the EU legal basis for AML retention) and one gap (no recovery plan for a missed deadline). All three are fixed.

## 17. Standards Alignment

### 17.1 How I Used These Standards

I checked this model against the published domains of **IAPP** and **ISACA**, alongside the legal requirements in Section 3.

- This is my own **self-assessment crosswalk**. It is not a certification, an audit opinion, or a claim that the model is "compliant with" any association standard.
- IAPP and CRISC items come from the **public bodies of knowledge and exam outlines**. COBIT 2019 names come from ISACA's published outlines; the full COBIT text is a paid publication.

### 17.2 Crosswalk

| Standard and domain | What it covers | Where this model covers it |
|---|---|---|
| **IAPP CIPM VI.A** Respond to data subject access requests and privacy rights | Transparent notices that explain rights; handling access, rectification, objection, consent withdrawal, and complaints under global laws | Sections 3 to 12; Section 15.4 complaints; Section 15.5 notice check |
| **IAPP CIPM II.A** Policies and processes | Plans for complaint procedures and data subject rights processes; retention and disposal | Sections 7, 11, 12, and 15.4 |
| **IAPP CIPM II.B** Roles and responsibilities | Roles of the privacy team and stakeholders | Section 6 (RACI) |
| **IAPP CIPM II.C** Metrics, audits, and tracking law changes | Metrics per audience; audits; monitoring changes in privacy law across jurisdictions | Sections 13, 15.1, 15.3, and 15.5 |
| **IAPP CIPM II.D** Training and awareness | Targeted training for employees, managers, and contractors | Section 15.2 |
| **IAPP CIPM III.A** Data governance | Data inventories, data flows, system integrations | Section 8 |
| **IAPP CIPM V.A and V.B** Metrics and auditing | Metrics such as rights request response rates; compliance monitoring through audits | Sections 13 and 15.3 |
| **IAPP CIPM VI.B** Incident handling | Incident procedures and records | Sections 7.3 and 15.4 |
| **IAPP CIPP/US Domain V** State privacy laws | Data subject rights, exemptions, privacy notices | Sections 2, 3, 11, and 15.5 |
| **IAPP CIPP/E II.C** Data subjects' rights | Access, rectification, erasure, restriction, objection, portability, and limits on rights | Sections 3, 7.2, and 11 |
| **ISACA CRISC Domain 1** Governance | Roles and responsibilities; lines of defense; risk appetite and tolerance; legal requirements | Sections 3, 6, 14, and 15.1 |
| **ISACA CRISC Domain 2** Risk assessment | Risk scenarios, risk register, inherent and residual risk | Sections 14 and 16 |
| **ISACA CRISC Domain 3** Risk response and reporting | Risk and control ownership; control testing; KRIs and KPIs; dashboards | Sections 13, 14, and 15.3 |
| **ISACA CRISC Domain 4B** Information security principles | Security and risk awareness training; data privacy and data protection principles | Sections 5, 9, and 15.2 |
| **COBIT 2019 APO12** Managed Risk | Collect data, analyze risk, maintain a risk profile, articulate risk, and respond to risk | Sections 13 and 14 |
| **COBIT 2019 MEA03** Managed Compliance With External Requirements | Identify external requirements, respond to them, and confirm compliance | Sections 3, 15.3, and 15.5 |

### 17.3 Gaps Found and Fixed in Version 4

| Gap found | Standard | Fix |
|---|---|---|
| Risks named but not scored | CRISC Domain 2; COBIT APO12.02 | Section 14 risk register on the same 5x5 scale |
| KPIs but no KRIs | CRISC Domain 3C | Section 13.2 |
| No complaint procedure | CIPM II.A and VI.A | Section 15.4; complaints KPI; RACI row |
| No ongoing quality checks | CIPM V.B; CRISC Domain 3B | Section 15.3; QA columns in the tracker |
| Training mentioned but not planned | CIPM II.D | Section 15.2 |
| No check for changes in law | CIPM II.C; COBIT MEA03 | Section 15.5 |
| Wrong-recipient response not linked to incident steps | CIPM VI.B | Section 9 step 8 and Section 15.4 |
| No lines of defense or reporting path | CRISC Domain 1B | Section 15.1 |

## 18. Building This Model Further

My next step is to turn Section 8 into a full data map and Section 10 into a swimlane diagram. **[GRC Lab](https://grclab.io)** has hands-on project labs for this kind of work, such as data-flow maps and risk registers.

## 19. References

- [California Privacy Protection Agency, CCPA regulations (effective January 1, 2026)](https://cppa.ca.gov/regulations/)
- [California Civil Code 1798.145 (CCPA exemptions, extensions, and fees)](https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CIV&sectionNum=1798.145)
- [California Civil Code 1798.105 (right to delete)](https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CIV&sectionNum=1798.105)
- [California Civil Code 1798.130 (response timelines)](https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CIV&sectionNum=1798.130)
- [GDPR full text (Regulation (EU) 2016/679)](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- [EDPB Guidelines 01/2022 on data subject rights: right of access](https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-012022-data-subject-rights-right-access_en)
- [31 CFR 1010.430 (Bank Secrecy Act record retention)](https://www.ecfr.gov/current/title-31/subtitle-B/chapter-X/part-1010/subpart-D/section-1010.430)
- [Global Privacy Control](https://globalprivacycontrol.org)
- [GRC Lab](https://grclab.io)
- [IAPP CIPM Body of Knowledge and Exam Blueprint, version 4.2.0 (effective September 1, 2025)](https://assets.contentstack.io/v3/assets/bltd4dd5b2d705252bc/blt39d7942c0a9a9f0f/CIPM_BoK_EBP.pdf)
- [IAPP CIPP/US Body of Knowledge, version 2.6.1 (effective September 1, 2025)](https://assets.contentstack.io/v3/assets/bltd4dd5b2d705252bc/blt5ce0594463e20917/IAPP_Training-CIPPUS_BOK.pdf)
- [IAPP CIPP/E Body of Knowledge, version 1.3.3 (effective September 1, 2025)](https://assets.contentstack.io/v3/assets/bltd4dd5b2d705252bc/blte39ae9567661b3d2/IAPP_Training-CIPPE_BOK.pdf)
- [ISACA CRISC Exam Content Outline](https://www.isaca.org/credentialing/crisc/crisc-exam-content-outline)
- [ISACA, Evaluating Business Service Continuity and Availability Using COBIT 2019 (lists APO12 practices)](https://www.isaca.org/resources/news-and-trends/industry-news/2020/evaluating-business-service-continuity-and-availability-using-cobit-2019)
- [ISACA, Defining Target Capability Levels in COBIT 2019 (lists all 40 objectives, including MEA03)](https://www.isaca.org/resources/news-and-trends/industry-news/2019/defining-target-capability-levels-in-cobit-2019-a-proposal-for-refinement)
