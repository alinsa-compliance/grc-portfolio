# Portfolio Sample: Privacy & AI Risk Impact Assessment: AI-Assisted Fraud Detection Feature

*Prepared by Alexandra Sanchez | November 2026 | Version 2*

**Portfolio sample notice:** This is a **portfolio sample using a fictional company and fictional vendors**. Harborline Financial, Inc., Harborline Europe Ltd, Clearmark Analytics, Inc., and all names, figures, findings, and dates below are invented. Any resemblance to real organizations is coincidental. This document is not legal advice.

## Executive Summary

**Purpose:** decide whether Harborline can launch **Harborline Shield**, an AI fraud model for payments and sign-ins, and on what conditions.

**Scope:** a **Clearmark Analytics** model scores payments. High scores trigger a step-up or a **payment hold**. Assessed against CCPA ADMT rules, GDPR Art. 22 and 35, the BSA, and NIST AI RMF 1.0.

**Key findings:**

- Holds delay **transmitting funds**, so I treat Shield as **ADMT for a significant decision** (AI5).
- Human review isn't real yet: **no training, override logs, or time limit** (AI4).
- **No fairness testing** by customer segment, and proxies are likely (AI1).
- The vendor wants our data for a **consortium model** (AI7).
- Fraud alerts are not linked to the **30-day SAR clock** (AI10).

| Risk posture | Before treatment | After treatment |
|---|---|---|
| **Overall rating** | 🟥 **16 Critical** | 🟨 **8 Moderate** |
| **Risks outside tolerance** | 8 of 10 (2 outside appetite) | **0 of 10** |

**Decision:** **Approve with conditions.** Train after B4. Launch after shadow mode, B1 to B12, B14, and B15.

**Top actions:**

1. **Clearmark DPA**, no consortium use of EU data (Privacy Counsel, Dec 11, 2026).
2. **Human appeal path** in the app (Head of Fraud Ops, Feb 15, 2027).
3. **Fairness tests** by segment in validation (Model Risk Manager, Feb 19, 2027).

## Contents

*Select any section below to jump to it.*

- [1. Author Note](#1-author-note)
- [2. System Description](#2-system-description)
  - [2.1 What Shield Does](#21-what-shield-does)
  - [2.2 Decision Thresholds](#22-decision-thresholds)
  - [2.3 Data Flows](#23-data-flows)
- [3. Lawful Basis and Notice](#3-lawful-basis-and-notice)
  - [3.1 United States](#31-united-states)
  - [3.2 European Union](#32-european-union)
- [4. Data Minimization and Retention](#4-data-minimization-and-retention)
- [5. Automated Decisionmaking](#5-automated-decisionmaking)
  - [5.1 CCPA ADMT Rules](#51-ccpa-admt-rules)
  - [5.2 GDPR Article 22](#52-gdpr-article-22)
  - [5.3 What Harborline Will Do](#53-what-harborline-will-do)
- [6. Fairness, Explainability, and Human Review](#6-fairness-explainability-and-human-review)
  - [6.1 Bias and Fairness](#61-bias-and-fairness)
  - [6.2 Explainability](#62-explainability)
  - [6.3 Human Review That Counts](#63-human-review-that-counts)
- [7. Vendor and Model Risk](#7-vendor-and-model-risk)
- [8. AML and Fraud Program Alignment](#8-aml-and-fraud-program-alignment)
- [9. NIST AI RMF 1.0 Mapping](#9-nist-ai-rmf-10-mapping)
- [10. Risk Assessment](#10-risk-assessment)
  - [10.1 Method and Tolerance](#101-method-and-tolerance)
  - [10.2 Risk Register](#102-risk-register)
  - [10.3 Risk Heat Map](#103-risk-heat-map)
  - [10.4 Risks Against Tolerance](#104-risks-against-tolerance)
- [11. Mitigations, Owners, and Actions](#11-mitigations-owners-and-actions)
- [12. Monitoring](#12-monitoring)
  - [12.1 Key Risk Indicators](#121-key-risk-indicators)
  - [12.2 Key Control Indicators](#122-key-control-indicators)
  - [12.3 Reporting and Lines of Defense](#123-reporting-and-lines-of-defense)
  - [12.4 AI Incident Response and Shutdown](#124-ai-incident-response-and-shutdown)
  - [12.5 Regulatory Change](#125-regulatory-change)
- [13. Scenario Testing](#13-scenario-testing)
- [14. Recommendation](#14-recommendation)
- [15. Standards Alignment](#15-standards-alignment)
  - [15.1 How I Used These Standards](#151-how-i-used-these-standards)
  - [15.2 Crosswalk](#152-crosswalk)
  - [15.3 Gaps Found and Fixed in Version 2](#153-gaps-found-and-fixed-in-version-2)
- [16. References](#16-references)

## 1. Author Note

This assessment shows how I review an **AI feature that makes or shapes decisions about customers**. I picked fraud detection on purpose. It sits where privacy, AI governance, and AML meet.

My background is in **AML compliance and Trust & Safety**, so I know fraud and AML alert work from the operations side. A model is only as good as the review process, the escalation paths, and the records around it. My **AI architecture certification** helps me read model documentation, ask vendors the right technical questions, and spot where a design choice creates a compliance problem.

I used the **same scoring, heat map, and tolerance thresholds** as my vendor risk review, so a risk committee can compare results across reviews. Version 2 maps the assessment to **IAPP and ISACA** domains (Section 15) and adds data lineage, use limits, control indicators, lines of defense, and AI incident steps.

## 2. System Description

### 2.1 What Shield Does

**Harborline Shield** scores payments and sign-ins for fraud risk in real time. It targets three problems:

- **Account takeover:** someone else signs in and sends money out.
- **Authorized push payment scams:** the customer is tricked into sending money.
- **Card fraud:** stolen card details used at merchants.

The score comes from a **gradient-boosted model** built and hosted by fictional vendor **Clearmark Analytics, Inc.** Harborline sends features through an API and gets back a score from 0 to 999 and the **top three reason codes**. Harborline's own decision engine applies the thresholds below.

**Out of scope for this version:** credit decisions (Harborline offers no credit), generative AI case summaries for analysts (planned for later, needs its own review), and employee monitoring.

### 2.2 Decision Thresholds

| Score | What happens | Who decides | Customer sees |
|---|---|---|---|
| 0 to 599 | Payment goes through | Automatic | Nothing |
| 600 to 849 | **Step-up check:** one-time code or in-app confirmation; scam warning for new payees | Automatic | A security check and a warning |
| 850 to 999 | **Payment held** for up to 24 hours | **Fraud analyst** reviews and releases or declines | Hold notice, reason in general terms, and a **"Ask for a human review"** link |
| Any score | Account restriction or closure | **Always a person** (Fraud Ops, with AML input) | Notice with the appeal route |

The model **never declines a payment on its own**. But a hold delays the customer's money, so I treat the hold itself as a decision (Section 5).

### 2.3 Data Flows

| # | Step | Data | From and to | Location |
|---|---|---|---|---|
| 1 | Customer starts a payment or signs in | Transaction details, device and session data | App to Harborline event stream | US; EU for Irish customers |
| 2 | Feature service builds features | Velocity counts, payee history, device and login signals; **pseudonymous customer ID** | Harborline internal | Same as above |
| 3 | Scoring request | Features only. No name, email, or SSN | Harborline to **Clearmark API** | Clearmark US region; **EU region** for Irish customers |
| 4 | Score and reason codes returned | Score 0 to 999, top three reasons | Clearmark to decision engine | Same as above |
| 5 | Hold and analyst review | Score, reasons, case history | Decision engine to fraud case tool | US; EU cases reviewed by Dublin team |
| 6 | Escalation to AML | Case file | Fraud case tool to AML investigations | US or EU |
| 7 | Feedback for retraining | Analyst outcome, confirmed fraud labels | Harborline to Clearmark (monthly) | Same region as source data |

## 3. Lawful Basis and Notice

### 3.1 United States

- **GLBA:** transaction and account data is nonpublic personal information. Using it to protect against fraud is a permitted use. The privacy notice already lists fraud prevention.
- **CCPA:** the CCPA does not apply to data collected under the GLBA (Civ. Code 1798.145(e)). But device, IP, and app session data may fall outside that exemption. I **treat Shield as in scope** for the CCPA. That is the safer reading, and the ADMT rules are hard to retrofit.
- **Notice at collection:** add fraud detection and the use of ADMT. Shield uses **account log-in data**, which is sensitive personal information. Using it to resist fraud is a permitted purpose, so **no right-to-limit link** is needed for this use (11 CCR 7027(m)(3)).

### 3.2 European Union

- **Lawful basis:** **legal obligation** (Art. 6(1)(c)) for payment transaction monitoring under PSD2 rules. **Legitimate interests** (Art. 6(1)(f)) for wider fraud prevention. Recital 47 says fraud prevention that is strictly necessary is a legitimate interest. The balancing test is attached to the DPIA.
- **Transparency:** the privacy notice must give **meaningful information about the logic** involved and the likely effects (Art. 13(2)(f) and 14(2)(g)).
- **DPIA:** required, because Shield is a systematic and extensive evaluation based on automated processing (Art. 35(3)(a)). This document is the base for it. The EU DPO signs off.
- **EU AI Act:** AI used to **detect financial fraud** is carved out of the high-risk category for creditworthiness (Annex III, point 5(b)). Shield is not a high-risk system under the Act. I still apply the same controls.

## 4. Data Minimization and Retention

The test for each feature: **does it help catch fraud enough to justify using it?**

| Data | Used? | Reason | Control |
|---|---|---|---|
| Transaction amount, time, payee, frequency | **Yes** | Core fraud signals | None needed |
| Payee account age and history | **Yes** | New payees drive scam losses | None needed |
| Device ID, operating system, app version, IP address | **Yes** | Account takeover signals | Hashed device ID |
| City-level location from IP | **Yes** | Impossible-travel checks | **No precise GPS** |
| Log-in events, failed attempts, password and phone changes | **Yes** | Account takeover signals | Sensitive PI; fraud purpose only |
| Account age, KYC status | **Yes** | Risk context | Watch for age proxy effects |
| Date of birth, gender, ethnicity, ZIP code | **No** | Not needed; bias risk | Date of birth used **only** by Model Risk for fairness testing |
| Payment memo text | **No** (this version) | Useful for scams but privacy-heavy | Review in 12 months |
| Contacts list, support tickets | **No** | Not needed | Blocked in the feature service |

**Retention:**

- **Scores and reason codes on held payments:** 5 years, as part of the transaction and case record (31 CFR 1010.430(d)).
- **Raw device and session signals:** 24 months.
- **Training data snapshots:** life of the model plus 2 years, so validation results can be reproduced.
- **Clearmark:** deletes request data after 30 days, except labeled training data under the DPA.

**Data lineage and quality:** Data Science keeps a **lineage record** for each training set: sources, date ranges, label rules, and who approved it. Each quarter it checks a sample of **500 confirmed-fraud labels** against case outcomes (B14). Bad labels teach the model the wrong thing.

**Use limits:** Shield scores are used **only for fraud decisions**. They are not used for credit, marketing, pricing, or closing accounts without a separate review and a new assessment.

## 5. Automated Decisionmaking

### 5.1 CCPA ADMT Rules

The CCPA regulations define ADMT as technology that processes personal information and **replaces or substantially replaces human decisionmaking** (11 CCR 7001(e)). A decision has **"human involvement"** only if the reviewer:

1. Knows how to **interpret and use** the output.
2. **Reviews and analyzes** the output and other relevant information.
3. Has the **authority to make or change** the decision.

A **significant decision** includes the provision or denial of **financial or lending services**, which covers **transmitting or exchanging funds** and deposit accounts.

**My reading:** the step-up and the hold happen with no person involved, and a hold delays a money transfer. So I treat Shield as **ADMT used for a significant decision**. Counsel may conclude otherwise for step-ups. I would rather build the controls than argue the point later.

**What that triggers:**

| Requirement | What it means for Shield | Source |
|---|---|---|
| **Compliance date** | ADMT used before 2027 must comply by **Jan 1, 2027**. Shield launches in 2027, so it must comply **from day one**. | 11 CCR 7200(b) |
| **Pre-use notice** | Plain-language purpose, opt-out or appeal rights, how the logic works. Need not include information that would compromise fraud prevention. | 11 CCR 7220 |
| **Opt-out or appeal** | No opt-out needed if customers can **appeal to a human reviewer** who can overturn the decision | 11 CCR 7221(b)(1) |
| **Access to ADMT** | Explain the purpose, logic, and outcome for that customer. Fraud-sensitive details can be withheld. | 11 CCR 7222 |
| **Risk assessment** | Required **before** using ADMT for significant decisions and before using personal information to **train** it | 11 CCR 7150(b)(3), (b)(6) |
| **Review and submission** | Review at least every 3 years; update within 45 days of a material change. Submit summary information to the CPPA by **April 1, 2028** for 2026 and 2027 assessments. | 11 CCR 7155, 7157 |

### 5.2 GDPR Article 22

Article 22 gives people the right **not to be subject to a decision based solely on automated processing** that has legal or similarly significant effects. A held payment could have that effect.

- **Basis:** Recital 71 names fraud monitoring under Union or Member State law as an example of permitted automated decisions. Harborline will rely on **Art. 22(2)(b)**, supported by the PSD2 transaction monitoring rules, with **Art. 22(2)(a)** (necessary for the payment contract) as a fallback. **Privacy Counsel and the EU DPO must confirm this.**
- **Safeguards (Art. 22(3)):** the right to obtain **human intervention**, to **give their view**, and to **contest** the decision. The appeal path in Section 5.3 covers all three.
- **Not solely automated:** account restrictions and closures always involve a person, so Art. 22 does not apply to them. The review must be real, not a rubber stamp.

### 5.3 What Harborline Will Do

- One **pre-use notice** for US and EU customers, in the app and the privacy policy.
- An **"Ask for a human review"** link on every hold and step-up failure. Reviewed within **one business day** by an analyst who did not make the first call.
- An **ADMT access** request type added to the DSR process and tracker. Same 45-day CCPA clock.
- Customer explanations in **general terms**, with no detail that helps fraudsters and no hint of any SAR (Section 8).

## 6. Fairness, Explainability, and Human Review

### 6.1 Bias and Fairness

Shield does not use protected characteristics. That doesn't make it fair. **Proxies** can creep in through account age, device type, language setting, or payment patterns.

**Testing plan:**

- Compare **hold rates and false positive rates** across segments: age band (from date of birth, held by Model Risk only), state or country, language setting, device type, and new versus established customers.
- **Trigger for review:** any segment with a false positive rate more than **1.25 times** the overall rate, or a release-without-issue ratio below **0.8** of the best segment.
- These triggers are **internal review points**, not legal standards. Counsel decides on any legal exposure.
- Run before launch, then **monthly** for the first six months, then quarterly.

### 6.2 Explainability

| Audience | What they get | Limit |
|---|---|---|
| **Fraud analyst** | Score, **top three reason codes**, and the customer's recent activity | Must document why they agree or disagree |
| **Customer** | Why we check payments, that a person reviews holds, and how to appeal | No reason codes that would help someone get around the model |
| **Regulator or partner bank** | Model documentation, validation report, monitoring results | Shared under confidentiality |
| **ADMT access request** | Purpose, how the logic works in general, and the outcome for them | Fraud-sensitive detail withheld (11 CCR 7222) |

### 6.3 Human Review That Counts

**Automation bias** is the main risk here. If analysts approve whatever the model says, the human review is not real. Then Shield becomes fully automated in practice, and the legal analysis in Section 5 falls apart.

- **Training:** analysts learn what each reason code means and the model's known weak spots, **before** they get queue access.
- **Override logging:** every agree or disagree decision needs a reason.
- **Watch the override rate.** Under 2% suggests rubber-stamping. Over 25% suggests the model is off. Both trigger a review.
- **Authority:** analysts can release any hold without a manager's approval.
- **Workload:** a queue target of **4 business hours**, with a surge plan (Scenario S4).

## 7. Vendor and Model Risk

Clearmark is a **Tier 1 vendor**. It gets the full due diligence process from my vendor review, plus model-specific checks.

| Area | Finding (fictional) | Required treatment |
|---|---|---|
| **Consortium model** | Clearmark's standard terms let it use client data to train a shared model for all clients | CCPA allows service provider use to prevent fraud (11 CCR 7050(a)(4)). For **EU data**, Clearmark would act as a separate controller, so that use is **off** unless a separate agreement is approved. |
| **Model documentation** | Model card received. No segment-level performance data | Require segment results and validation support in the contract |
| **Change notice** | Model updates pushed with 7 days' notice | **30 days' notice** for material changes and a Harborline right to stay on the prior version during validation |
| **Hosting and transfers** | EU region available; US support staff can access EU logs | SCCs (Module 2) for support access; EU scoring stays in the EU region |
| **Outage** | Single API endpoint per region | **Fallback to Harborline's rules engine** if the API fails; tested quarterly |
| **Security** | SOC 2 Type II, clean opinion | Add model-specific tests: score probing and input tampering |

**Model risk management:** Harborline is not a bank. But its **partner bank** may expect third-party models to meet the interagency model risk guidance (**SR 26-2 / OCC Bulletin 2026-13**, April 2026, which replaced SR 11-7). I apply its core ideas: **independent validation, ongoing monitoring, and clear ownership**. It is guidance, not a rule, and it does not cover generative AI.

## 8. AML and Fraud Program Alignment

Fraud and AML share data, people, and deadlines. Shield has to fit the **BSA program**, not sit next to it.

- **AML program:** Harborline is a money services business. Its AML program must be **risk-based and reasonably designed** (31 CFR 1022.210). Shield becomes part of transaction monitoring, so the BSA Officer approves its role and thresholds.
- **SAR clock:** an MSB files a SAR within **30 calendar days of initial detection** of facts that may require one, for transactions of $2,000 or more (31 CFR 1022.320). A Shield alert that a person confirms as suspicious **starts that clock**. Cases route to AML investigations within **2 business days**.
- **SAR confidentiality:** Harborline cannot reveal whether a SAR exists (31 CFR 1022.320(d)). Customer explanations, appeal answers, and ADMT access responses are **scripted** and reviewed by Counsel to avoid tipping off.
- **Records:** case files and scores on held payments are kept for **5 years** (31 CFR 1010.430(d)).
- **Innovation:** FinCEN and the federal banking agencies' **2018 joint statement** encourages innovative approaches to AML compliance, including AI. Running Shield in **shadow mode** next to existing monitoring before relying on it fits that approach.
- **Partner bank:** the partner bank gets the validation report and monthly monitoring results.

## 9. NIST AI RMF 1.0 Mapping

NIST AI RMF 1.0 (NIST AI 100-1, January 2023) is voluntary. I use it to check that nothing is missing. NIST says a revision is in progress.

| AI RMF subcategory | What it asks | Where Shield covers it |
|---|---|---|
| **Govern 1.1** | Legal and regulatory requirements understood and documented | Sections 3, 5, 8 |
| **Govern 2.1** | Roles and responsibilities are clear | Section 11 owners |
| **Govern 6.1** | Policies cover third-party AI risks | Section 7; vendor review process |
| **Map 1.1** | Intended purpose and context documented | Section 2 |
| **Map 1.5** | Risk tolerance documented | Section 10.1 |
| **Map 3.5** | Human oversight processes defined | Section 6.3 |
| **Map 4.1** | Legal risks of components, including third-party data and software, mapped | Sections 4 and 7 |
| **Measure 2.5** | System shown to be valid and reliable | Independent validation (B5); shadow mode (B6) |
| **Measure 2.9** | Model explained and output interpreted in context | Section 6.2 |
| **Measure 2.10** | Privacy risk examined | Sections 3 and 4 |
| **Measure 2.11** | Fairness and bias evaluated | Section 6.1 |
| **Measure 3.3** | Feedback and appeal processes for affected people | Appeal path (B2) |
| **Manage 2.4** | Ways to supersede or deactivate the system | Kill switch and rules fallback (B10) |
| **Manage 3.1** | Third-party AI risks monitored | Section 7; quarterly vendor review |
| **Manage 4.1** | Post-deployment monitoring, appeal, override, incident response | Section 12 |

## 10. Risk Assessment

### 10.1 Method and Tolerance

I use the same method as my vendor risk review. **Score = likelihood x impact**, each on a 1 to 5 scale.

| Score band | Tolerance | Required action | Approval authority |
|---|---|---|---|
| 🟩 **1 to 4 Low** | **Within tolerance** | Accept and record | Risk owner (manager) |
| 🟨 **5 to 9 Moderate** | **Within tolerance** | Accept with a **named owner** and monitoring | Risk owner (director) |
| 🟧 **10 to 14 High** | **Outside tolerance** | **Mitigate** to 9 or below, or get written sign-off | **VP** of the business owner's function |
| 🟥 **15 to 25 Critical** | **Outside appetite** | Treat or stop. Only a time-limited exception (6 months max) | **CISO and CPO** jointly |

**Appetite for this feature:** Harborline has a **low appetite** for customer harm from wrong fraud decisions and for any gap in AML obligations. It accepts **moderate** residual risk where controls are tested and monitored.

### 10.2 Risk Register

| ID | Risk | L | I | Inherent | Main cause | Residual |
|---|---|---|---|---|---|---|
| AI1 | **Unfair outcomes:** some customer groups get more holds through proxy features | 3 | 4 | 🟧 **12 High** | Proxy features; no segment testing | 🟨 6 Moderate (L2 x I3) |
| AI2 | **False positives** delay legitimate payments and cause customer harm | 4 | 3 | 🟧 **12 High** | High hold threshold not yet tuned | 🟨 6 Moderate (L2 x I3) |
| AI3 | **Missed fraud or drift:** scam patterns change and the model falls behind | 3 | 4 | 🟧 **12 High** | No drift monitoring; monthly retraining only | 🟨 8 Moderate (L2 x I4) |
| AI4 | **Automation bias:** analysts rubber-stamp scores, so human review is not real | 4 | 4 | 🟥 **16 Critical** | No training, override logging, or review time limit | 🟨 8 Moderate (L2 x I4) |
| AI5 | **ADMT and Art. 22 gaps:** no pre-use notice, appeal path, or access process at launch | 3 | 5 | 🟥 **15 Critical** | Rules are new; launch date in 2027 | 🟩 4 Low (L1 x I4) |
| AI6 | **Over-collection** of data the model doesn't need | 3 | 3 | 🟨 **9 Moderate** | Vendor asks for every available field | 🟩 3 Low (L1 x I3) |
| AI7 | **Vendor reuse** of Harborline data in a consortium model | 3 | 4 | 🟧 **12 High** | Standard vendor terms | 🟨 6 Moderate (L2 x I3) |
| AI8 | **Explainability gap**, or explanations that tip off a SAR | 3 | 4 | 🟧 **12 High** | No scripts or access response process | 🟩 4 Low (L1 x I4) |
| AI9 | **Model security and outage:** score probing, input tampering, API failure | 2 | 4 | 🟨 **8 Moderate** | Single endpoint; no fallback tested | 🟨 6 Moderate (L2 x I3) |
| AI10 | **AML handoff gap:** confirmed fraud not routed in time for the 30-day SAR clock | 2 | 5 | 🟧 **10 High** | Fraud and AML queues not linked | 🟨 5 Moderate (L1 x I5) |

### 10.3 Risk Heat Map

**Inherent risk (before treatment)**

| **Likelihood / Impact** | **1 Negligible** | **2 Minor** | **3 Moderate** | **4 Major** | **5 Severe** |
|---|---|---|---|---|---|
| **5 Almost certain** | 🟨 5 | 🟧 10 | 🟥 15 | 🟥 20 | 🟥 25 |
| **4 Likely** | 🟩 4 | 🟨 8 | 🟧 12: **AI2** | 🟥 16: **AI4** | 🟥 20 |
| **3 Possible** | 🟩 3 | 🟨 6 | 🟨 9: **AI6** | 🟧 12: **AI1, AI3, AI7, AI8** | 🟥 15: **AI5** |
| **2 Unlikely** | 🟩 2 | 🟩 4 | 🟨 6 | 🟨 8: **AI9** | 🟧 10: **AI10** |
| **1 Rare** | 🟩 1 | 🟩 2 | 🟩 3 | 🟩 4 | 🟨 5 |

**Residual risk (after treatment)**

| **Likelihood / Impact** | **1 Negligible** | **2 Minor** | **3 Moderate** | **4 Major** | **5 Severe** |
|---|---|---|---|---|---|
| **5 Almost certain** | 🟨 5 | 🟧 10 | 🟥 15 | 🟥 20 | 🟥 25 |
| **4 Likely** | 🟩 4 | 🟨 8 | 🟧 12 | 🟥 16 | 🟥 20 |
| **3 Possible** | 🟩 3 | 🟨 6 | 🟨 9 | 🟧 12 | 🟥 15 |
| **2 Unlikely** | 🟩 2 | 🟩 4 | 🟨 6: **AI1, AI2, AI7, AI9** | 🟨 8: **AI3, AI4** | 🟧 10 |
| **1 Rare** | 🟩 1 | 🟩 2 | 🟩 3: **AI6** | 🟩 4: **AI5, AI8** | 🟨 5: **AI10** |

**Legend:** **Green 1 to 4 = Low**, **Yellow 5 to 9 = Moderate**, **Orange 10 to 14 = High**, **Red 15 to 25 = Critical**. Before treatment, two risks are red and six are orange. After treatment, **none are orange or red**.

### 10.4 Risks Against Tolerance

| ID | Treatment | Inherent | Main controls (actions) | Residual and approver |
|---|---|---|---|---|
| AI1 | **Mitigate** | 12 High: **Outside tolerance** | Fairness tests before launch and monthly; feature review (B5, B8) | 6 Moderate: **Within**; Director, Fraud Ops |
| AI2 | **Mitigate** | 12 High: **Outside tolerance** | Shadow mode tuning; appeal path; review time target (B2, B6) | 6 Moderate: **Within**; Director, Fraud Ops |
| AI3 | **Mitigate** | 12 High: **Outside tolerance** | Drift monitoring; validation; rules fallback (B5, B8, B10) | 8 Moderate: **Within**; Head of Fraud Ops |
| AI4 | **Mitigate** | 16 Critical: **Outside appetite** | Training; override logging; override rate watch (B7, B8) | 8 Moderate: **Within**; Head of Fraud Ops |
| AI5 | **Mitigate** | 15 Critical: **Outside appetite** | Pre-use notice; appeal path; ADMT access process (B1, B2, B12) | 4 Low: **Within**; Privacy Counsel (manager level) |
| AI6 | **Avoid** | 9 Moderate: Within | Feature allow-list; blocked fields (Section 4) | 3 Low: **Within**; Data Science Lead |
| AI7 | **Avoid and mitigate** | 12 High: **Outside tolerance** | DPA terms; EU data excluded from consortium use (B4) | 6 Moderate: **Within**; Director, Vendor Risk |
| AI8 | **Mitigate** | 12 High: **Outside tolerance** | Reason codes for analysts; reviewed customer scripts (B11) | 4 Low: **Within**; Privacy Counsel (manager level) |
| AI9 | **Mitigate and transfer** | 8 Moderate: Within | Model security tests; kill switch; vendor SLA credits (B10) | 6 Moderate: **Within**; Director, Security |
| AI10 | **Mitigate** | 10 High: **Outside tolerance** | Routing within 2 business days; SAR clock tracked (B9) | 5 Moderate: **Within**; BSA/AML Officer (director) |

**Result:** before treatment, **eight of ten risks are outside tolerance**. After treatment, **all ten are within tolerance**. The highest residual risks are AI3 and AI4 (8 Moderate), owned by the Head of Fraud Operations.

## 11. Mitigations, Owners, and Actions

| ID | Action | Owner | Due | Gate |
|---|---|---|---|---|
| B1 | **Pre-use notice** and updated privacy notices (US and EU) | Privacy Counsel | Feb 1, 2027 | **Before launch** |
| B2 | **Human appeal path** in the app; one-business-day review by a second analyst | Head of Fraud Operations | Feb 15, 2027 | **Before launch** |
| B3 | DPIA signed off, including the Art. 22 basis and balancing test | EU DPO | Jan 29, 2027 | **Before launch** |
| B4 | Clearmark DPA: CCPA service provider terms, GDPR Art. 28 terms, **no consortium use of EU data**, 30-day model change notice, SCCs | Privacy Counsel, EU DPO | Dec 11, 2026 | **Before training** |
| B5 | **Independent validation**, including fairness tests by segment | Model Risk Manager | Feb 19, 2027 | **Before launch** |
| B6 | **Shadow mode** for 8 weeks next to current monitoring | Data Science Lead | Jan 4 to Feb 26, 2027 | **Before launch** |
| B7 | Analyst training; override reasons required in the case tool | Fraud Ops Training Lead | Feb 15, 2027 | **Before launch** |
| B8 | Monitoring dashboard (Section 12) | Data Science Lead | Feb 26, 2027 | **Before launch** |
| B9 | Fraud-to-AML routing within 2 business days; SAR clock tracked from detection | BSA/AML Officer | Feb 15, 2027 | **Before launch** |
| B10 | **Kill switch** and fallback to the rules engine, tested | CISO, Payments Engineering | Feb 19, 2027 | **Before launch** |
| B11 | Customer scripts reviewed for SAR confidentiality | Head of Fraud Ops, Privacy Counsel | Feb 1, 2027 | **Before launch** |
| B12 | ADMT access request type added to the DSR process and tracker | Privacy Ops Lead | Feb 1, 2027 | **Before launch** |
| B13 | Log this assessment for the CPPA submission due April 1, 2028 | Privacy Counsel | Mar 31, 2027 | After launch |
| B14 | **Data lineage record** and quarterly label quality check (Section 4) | Data Science Lead | Jan 29, 2027 | **Before launch** |
| B15 | **AI incident runbook** and pre-approved customer messages (Section 12.4) | Head of Fraud Ops, Privacy Counsel | Feb 15, 2027 | **Before launch** |
| B16 | **90-day post-launch review:** confirm controls run as designed, re-score AI1 to AI10, report to the Risk Committee | Model Risk Manager | 90 days after launch | After launch |

**Accountable executive:** Head of Fraud Operations (business owner). Risk acceptance follows Section 10.1.

## 12. Monitoring

### 12.1 Key Risk Indicators

These are the feature's **key risk indicators (KRIs)**. Each one has a trigger that opens a review.

| Metric | Why it matters | Trigger for review |
|---|---|---|
| **Hold rate** | Customer friction | Up or down more than 30% month over month |
| **False positive rate** (holds released with no fraud) | Customer harm | Over 70% of holds |
| **False positive rate by segment** | Fairness | Any segment over 1.25 times the overall rate |
| **Fraud loss rate** | Is it working? | Above the pre-launch baseline for 2 months |
| **Score drift** (population stability index) | Data or behavior has changed | PSI over 0.25 |
| **Analyst override rate** | Real human review | Under 2% or over 25% |
| **Appeals and overturn rate** | Customer fairness | Overturns over 20% of appeals |
| **Hold review time** | Customer harm | Median over 4 business hours |
| **Fraud-to-AML handoff time** | SAR deadline | Any case over 2 business days |

### 12.2 Key Control Indicators

These show whether the controls themselves are running.

| Control indicator | Target | Owner |
|---|---|---|
| Analysts trained before queue access | **100%** | Fraud Ops Training Lead |
| Hold decisions with an override reason recorded | **100%** | Head of Fraud Operations |
| Kill switch and rules engine fallback test | Passed **every quarter** | CISO, Payments Engineering |
| Fairness tests run on schedule (Section 6.1) | **100%** | Model Risk Manager |
| Label quality check (B14) | Over 95% of sampled labels confirmed | Data Science Lead |

### 12.3 Reporting and Lines of Defense

- **First line:** Fraud Operations and Data Science run Shield and its controls.
- **Second line:** Model Risk, Privacy, and AML Compliance set standards, challenge results, and own validation.
- **Third line:** Internal Audit includes Shield in its next model risk or fraud program audit.

**Reviews:** monthly Fraud Model Committee (Fraud Ops, Data Science, Model Risk, Privacy, AML). Quarterly report to the Risk Committee and the partner bank. **Material change** (new model version, new data, new threshold) means the risk assessment is updated within 45 days (11 CCR 7155) and the DPIA is reviewed.

### 12.4 AI Incident Response and Shutdown

An **AI incident** is any event where Shield causes or could cause real harm at scale. Examples: hold rate up more than 50% in a day, a confirmed fairness trigger, Clearmark reporting a data breach, or scores that stop making sense after a model update.

1. **Declare:** the Head of Fraud Operations declares the incident and opens a record in the incident register.
2. **Investigate:** Data Science reports the likely cause within **4 hours**.
3. **Decide on shutdown:** the Head of Fraud Operations and the CISO decide whether to use the **kill switch** and fall back to the rules engine (B10).
4. **Protect customers:** release wrongly held payments first. Customer messages use pre-approved templates that Counsel has checked for SAR confidentiality.
5. **Privacy check:** Privacy Counsel assesses breach notice duties, including GDPR Art. 33 and 34 for EU data.
6. **Learn:** post-incident review within **10 business days**, with updates to the risk register, thresholds, or training.

### 12.5 Regulatory Change

Privacy Counsel and the BSA/AML Officer check for new CPPA rules, EDPB guidance, EU AI Act guidance, and FinCEN or partner bank expectations **every month**. Any change that affects Shield is a **material change** for the risk assessment update above.

## 13. Scenario Testing

I ran four situations through the first draft of this assessment. Where it did not give a clear answer, I fixed it.

| Scenario | How the process handles it | Result | Fix made |
|---|---|---|---|
| **S1. A California customer's $1,200 rent payment is held.** She asks why, and asks to opt out of "the AI." | The appeal link sends the case to a second analyst, who releases it in 3 hours. She has no opt-out, because the appeal path meets 11 CCR 7221(b)(1), and the notice says so. Her ADMT access request gets a general logic description within 45 days, with fraud-sensitive detail withheld. | **Pass after fix** | The first draft had no appeal link, which meant an opt-out was required. Added B2 and the ADMT access request type (B12). |
| **S2. Monthly fairness report:** customers 65 and older have a false positive rate 1.6 times the overall rate. | Over the 1.25 trigger. The Fraud Model Committee reviews features. "New payee" plus "new device" weighs heavily for older customers who change phones. Threshold adjusted for that pattern and retested. AI1 re-scored. | **Pass after fix** | The first draft only tracked overall false positives, which hid this. Added segment-level monitoring. |
| **S3. Clearmark announces a new model version** trained on consortium data, including EU data. | Material change: 30-day notice, Harborline stays on the current version until validation is done. Privacy Counsel confirms EU data was not used, per B4. Risk assessment updated within 45 days; DPIA reviewed. | **Pass after fix** | The first draft had no change-notice term or version hold right. Added both to Section 7. |
| **S4. Holiday surge:** 3,000 holds in one weekend, and the review queue reaches 30 hours. | Surge plan: raise the hold threshold temporarily with BSA Officer approval, prioritize by amount and customer impact, add trained staff. Holds are **never auto-declined**. Customers get a status update. | **Partial pass** | Staffing for surges is not yet agreed. This is still open (see Section 14). |

**What the testing showed:** the legal analysis held up. The weak points were **operational**: appeals, segment monitoring, vendor change control, and surge staffing. The first three are fixed. Surge staffing is still open.

## 14. Recommendation

**Approve Harborline Shield with conditions.**

- **Do not start training** until B4 is signed.
- **Do not launch** until B1 to B12, B14, and B15 are complete and shadow mode results are reviewed by the Fraud Model Committee.
- **Open item:** Fraud Operations to agree a surge staffing plan before the first holiday season after launch.

If validation shows fairness or accuracy problems that can't be fixed before launch, I recommend launching with **step-ups only and no holds**, which lowers the impact of AI2 and AI4.

## 15. Standards Alignment

### 15.1 How I Used These Standards

I checked this assessment against the published domains of **IAPP** (privacy and AI governance) and **ISACA** (IT risk and governance), alongside the legal analysis and the NIST AI RMF mapping in Section 9.

- This is my own **self-assessment crosswalk**. It is not a certification, an audit opinion, or a claim that the assessment is "compliant with" any association standard.
- IAPP and CRISC items come from the **public bodies of knowledge and exam outlines**. COBIT 2019 names come from ISACA's published outlines; the full COBIT text is a paid publication.

### 15.2 Crosswalk

| Standard and domain | What it covers | Where this assessment covers it |
|---|---|---|
| **IAPP AIGP III.A and IV.B** Impact assessment and design | Define the business context and use case; perform or review an impact assessment; review vendor or licensing terms | Sections 2, 5, 7, and 10 |
| **IAPP AIGP III.B** Data for training and testing | Lawful rights to use data; data quality; lineage and provenance; bias and validation testing | Sections 3, 4, and 6.1; actions B5, B6, B14 |
| **IAPP AIGP III.C and IV.C** Release, monitoring, and use | Continuous monitoring; audits and security testing; incident management; external communication; controls to deactivate the system; limits on secondary uses | Sections 4 (use limits), 7, 12, and actions B10, B15 |
| **IAPP AIGP II.A and II.C** Privacy and AI laws | Automated decision making, impact assessments, and risk classification under AI laws such as the EU AI Act | Sections 3 and 5 |
| **IAPP AIGP II.D** Standards and tools | NIST AI Risk Management Framework core functions, categories, and subcategories | Section 9 |
| **IAPP CIPM V.C** Continuous assessment | Purpose and life cycle of each assessment type (for example PIA, DPIA, TIA) | This assessment; Section 12 (45-day update after material change) |
| **IAPP CIPM IV.B** Privacy by design | Integrate privacy into the system development life cycle | Section 4 (data minimization); action B6 shadow mode |
| **IAPP CIPP/US Domain V** State privacy laws | Risk assessments and automated decision-making rules, including California | Sections 3.1 and 5.1 |
| **IAPP CIPP/E II.C and IV.B** GDPR | Rights related to automated decision making; DPIAs | Sections 5.2 and 11 (B3) |
| **ISACA CRISC Domain 1B** Risk governance | Lines of defense; risk appetite and tolerance; legal requirements | Sections 8, 10.1, and 12.3 |
| **ISACA CRISC Domain 2** Risk assessment | Risk scenarios, risk register, inherent and residual risk | Sections 10 and 13 |
| **ISACA CRISC Domain 3** Risk response and reporting | Response options; vendor risk; control testing; KRIs, KCIs, and KPIs; heat maps | Sections 7, 10.4, 11, 12.1, and 12.2 |
| **ISACA CRISC Domain 4A** Technology | System development life cycle; data life cycle management; emerging technologies | Sections 2, 4, and 11 |
| **COBIT 2019 APO12** Managed Risk | Collect data, analyze risk, maintain a risk profile, articulate risk, action portfolio, and respond to risk | Sections 10 to 12 |
| **COBIT 2019 APO10** Managed Vendors | Manage vendor contracts and vendor risk; monitor vendor performance and compliance | Section 7; action B4 |
| **COBIT 2019 MEA03** Managed Compliance With External Requirements | Identify external requirements, respond to them, and confirm compliance | Sections 3, 5, 8, and 12.5 |

### 15.3 Gaps Found and Fixed in Version 2

| Gap found | Standard | Fix |
|---|---|---|
| No data lineage or label quality check | AIGP III.B | Section 4; action B14 |
| No limit on other uses of Shield scores | AIGP IV.C | Use limits in Section 4 |
| No AI incident steps or customer messages | AIGP III.C and IV.C; CIPM VI.B | Section 12.4; action B15 |
| Metrics not split into KRIs and control indicators | CRISC Domain 3C | Sections 12.1 and 12.2 |
| No lines of defense | CRISC Domain 1B | Section 12.3 |
| No check that controls work after launch | CRISC Domain 3B | Action B16 (90-day review) |
| No regulatory change check | CIPM II.C; COBIT MEA03 | Section 12.5 |

## 16. References

- [CCPA regulations, including ADMT and risk assessment rules (effective January 1, 2026)](https://cppa.ca.gov/regulations/)
- [California Civil Code 1798.145 (exemptions)](https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CIV&sectionNum=1798.145)
- [GDPR full text (Regulation (EU) 2016/679)](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- [EU AI Act (Regulation (EU) 2024/1689)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
- [NIST AI Risk Management Framework 1.0 (NIST AI 100-1)](https://www.nist.gov/itl/ai-risk-management-framework)
- [NIST AI RMF Core (subcategories)](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/)
- [31 CFR 1022.210 (MSB AML programs)](https://www.ecfr.gov/current/title-31/subtitle-B/chapter-X/part-1022/subpart-B/section-1022.210)
- [31 CFR 1022.320 (MSB suspicious activity reports)](https://www.ecfr.gov/current/title-31/subtitle-B/chapter-X/part-1022/subpart-C/section-1022.320)
- [31 CFR 1010.430 (BSA record retention)](https://www.ecfr.gov/current/title-31/subtitle-B/chapter-X/part-1010/subpart-D/section-1010.430)
- [FinCEN and federal agencies, Joint Statement on Innovative Efforts to Combat Money Laundering and Terrorist Financing (December 3, 2018)](https://www.fincen.gov/news/news-releases/treasurys-fincen-and-federal-banking-agencies-issue-joint-statement-encouraging)
- [Federal Reserve SR 26-2, interagency model risk management guidance](https://www.federalreserve.gov/supervisionreg/srletters/srletters.htm)
- [IAPP AIGP Body of Knowledge, version 2.1 (effective February 2, 2026)](https://assets.contentstack.io/v3/assets/bltd4dd5b2d705252bc/blt0d33152fd20bc134/AIGP_Cert%20BOK.pdf)
- [IAPP CIPM Body of Knowledge and Exam Blueprint, version 4.2.0 (effective September 1, 2025)](https://assets.contentstack.io/v3/assets/bltd4dd5b2d705252bc/blt39d7942c0a9a9f0f/CIPM_BoK_EBP.pdf)
- [ISACA CRISC Exam Content Outline](https://www.isaca.org/credentialing/crisc/crisc-exam-content-outline)
- [ISACA, Evaluating Business Service Continuity and Availability Using COBIT 2019 (lists APO10 and APO12 practices)](https://www.isaca.org/resources/news-and-trends/industry-news/2020/evaluating-business-service-continuity-and-availability-using-cobit-2019)
- [ISACA, Defining Target Capability Levels in COBIT 2019 (lists all 40 objectives, including MEA03)](https://www.isaca.org/resources/news-and-trends/industry-news/2019/defining-target-capability-levels-in-cobit-2019-a-proposal-for-refinement)
