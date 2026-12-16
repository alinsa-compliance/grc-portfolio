# Portfolio Sample: AI Governance Program Framework

*Prepared by Alexandra Sanchez | December 2026 | Version 1*

Portfolio sample notice: This is a portfolio sample using a fictional company. Harborline Financial, Inc. and all systems, assets, scores, owners, and dates below are invented for illustration. It is modeled on processes I designed and ran in prior compliance roles. The public laws, rules, and guidance are real and cited in Section 17. Any resemblance to real organizations or people is coincidental. This document is not legal advice.

## Executive Summary

This is a full AI governance program, laid out as layers. It starts with a charter and ends with leadership reporting, and the loop closes when monitoring, incidents, and new rules feed back into policy, scoring, and controls.

I wrote it for a common starting point: a company that has a charter and an intake and risk assessment tool, but not much else. That is a fine start. The gap is usually everything after the risk assessment. Use cases get scored, and then nobody owns the controls, the testing, the monitoring, or the retirement.

The 11 layers:

1. Charter, policy, and standards
2. Intake and AI asset inventory
3. Risk tiering and scoring
4. Council and use case approval
5. Controls and guardrails, with enforcement
6. Testing and red teaming before launch
7. Monitoring and observability
8. Incident and issue management
9. Change management, retirement, and decommissioning
10. Regulatory change scanning with a human in the loop
11. Reporting to leadership, and training

Section 15 has a 90-day rollout plan for a company starting with only a charter.

The sample inventory ([ai-asset-inventory-template.csv](ai-asset-inventory-template.csv)) has 9 assets: models, agents, 2 MCP connectors, and 2 skills. One agent approval is overdue for renewal, and one new intake is still waiting on its risk assessment. Those are the kinds of gaps this framework is meant to catch.

## Contents

- [1. Author Note](#1-author-note)
- [2. How the Layers Fit Together](#2-how-the-layers-fit-together)
- [3. Layer 1: Charter, Policy, and Standards](#3-layer-1-charter-policy-and-standards)
- [4. Layer 2: Intake and AI Asset Inventory](#4-layer-2-intake-and-ai-asset-inventory)
- [5. Layer 3: Risk Tiering and Scoring](#5-layer-3-risk-tiering-and-scoring)
- [6. Layer 4: Council and Use Case Approval](#6-layer-4-council-and-use-case-approval)
- [7. Layer 5: Controls and Guardrails, with Enforcement](#7-layer-5-controls-and-guardrails-with-enforcement)
- [8. Layer 6: Testing and Red Teaming Before Launch](#8-layer-6-testing-and-red-teaming-before-launch)
- [9. Layer 7: Monitoring and Observability](#9-layer-7-monitoring-and-observability)
- [10. Layer 8: Incident and Issue Management](#10-layer-8-incident-and-issue-management)
- [11. Layer 9: Change Management, Retirement, and Decommissioning](#11-layer-9-change-management-retirement-and-decommissioning)
- [12. Layer 10: Regulatory Change Scanning with a Human in the Loop](#12-layer-10-regulatory-change-scanning-with-a-human-in-the-loop)
- [13. Layer 11: Reporting to Leadership, and Training](#13-layer-11-reporting-to-leadership-and-training)
- [14. Closing the Loop](#14-closing-the-loop)
- [15. 90-Day Rollout Plan](#15-90-day-rollout-plan)
- [16. Standards Alignment](#16-standards-alignment)
- [17. References](#17-references)

## 1. Author Note

I wrote this to show how I would set up AI governance end to end, not just the assessment part. The questions I keep coming back to are simple. Do we know every AI asset we have? Who approved it, and on what risk? What stops it from doing harm? How do we know it still behaves? And what happens when it changes, breaks, or needs to go away?

It is modeled on processes I designed and ran in prior compliance roles, where I wrote policies and procedures, ran risk assessments, supported governance committees, and tracked issues to closure. I rebuilt it for a fictional company so I can show the method without using any real employer's details.

It pulls together pieces from my other AI projects: the risk assessment in [Project 03](../03-ai-fraud-risk-assessment/ai-fraud-detection-risk-impact-assessment.md), the QA program in [Project 04](../04-ai-assistant-qa-program/ai-assistant-output-qa-program.md), the regulatory change tracker in [Project 07](../07-regulatory-change-tracker/regulatory-change-management-tracker.md), the DOJ readiness review in [Project 11](../11-doj-ai-compliance-readiness/doj-ai-compliance-program-readiness.md), the kill-switch playbook in [Project 12](../12-ai-kill-switch-testing-playbook/ai-kill-switch-testing-playbook.md), and the audit trail standard in [Project 13](../13-ai-audit-trail-retention-standard/ai-audit-trail-retention-standard.md).

## 2. How the Layers Fit Together

The top layers set the rules. The middle layers decide what can go live and how it is protected. The bottom layers watch what happens and feed it back.

```mermaid
flowchart TD
    L1["1. Charter, policy, and standards"] --> L2["2. Intake and asset inventory"]
    L2 --> L3["3. Risk tiering and scoring"]
    L3 --> L4{"4. Council and use case approval"}
    L4 -- "Approved" --> L5["5. Controls and guardrails"]
    L4 -- "Rejected or sent back" --> L2
    L5 --> L6["6. Testing and red teaming"]
    L6 -- "Pass" --> LIVE["Launch"]
    L6 -- "Fail" --> L5
    LIVE --> L7["7. Monitoring and observability"]
    L7 --> L8["8. Incident and issue management"]
    L8 --> L9["9. Change, retirement, decommissioning"]
    L9 -- "Material change: reassess" --> L3
    L9 -- "Retired: update inventory" --> L2
    L8 -- "Root cause: fix controls or policy" --> L5
    L10["10. Regulatory change scanning, human in the loop"] --> L1
    L10 --> L5
    L7 --> L11["11. Reporting to leadership and training"]
    L8 --> L11
    L11 -- "Decisions and priorities" --> L1
```

| Layer | Main question it answers | Main output |
|---|---|---|
| 1. Charter, policy, standards | What are the rules, and who sets them? | Charter, AI policy, standards list |
| 2. Intake and inventory | What AI do we have, and who owns it? | Asset inventory |
| 3. Risk tiering and scoring | How risky is it before and after controls? | Risk score and tier |
| 4. Council and approval | Who decides, and at what level? | Use case approval record |
| 5. Controls and guardrails | What stops harm, and how is it enforced? | Control set per tier |
| 6. Testing and red teaming | Does it hold up before launch? | Test results and go/no-go |
| 7. Monitoring | Is it still behaving? | KRIs, alerts, drift checks |
| 8. Incidents and issues | What went wrong, and did we fix it? | Incident and issue log |
| 9. Change and retirement | What changed, and is anything still running that shouldn't be? | Change and retirement records |
| 10. Regulatory scanning | What new rules affect us? | Reviewed change list mapped to controls |
| 11. Reporting and training | Does leadership know, and do people know the rules? | Council pack, dashboard, training |

## 3. Layer 1: Charter, Policy, and Standards

A charter says the program exists and who runs it. It doesn't tell teams what they can and can't do. That needs a policy, and the policy needs standards under it.

### 3.1 Document hierarchy

| Level | Document | What it does | Approved by | Review |
|---|---|---|---|---|
| 1 | AI Governance Charter | Purpose, scope, authority, council, and reporting line | Executive sponsor and council | Yearly |
| 2 | AI Use and Governance Policy (POL-AIU-001) | Principles, permitted and prohibited uses, roles, and minimum requirements | AI Governance Council | Yearly |
| 3 | Standards | Specific, testable requirements for one topic | Council or delegated owner | Yearly or on change |
| 4 | Procedures and job aids | Step by step instructions for one team | Process owner | On change |
| 5 | Records | Intake forms, approvals, test results, logs, incident reports | Record owner | Per retention schedule |

This follows the document types in the policy library ([Project 06](../06-policy-library-knowledge-base/compliance-knowledge-base-policy-library.md)).

### 3.2 Sample AI policy outline

1. Purpose and scope (employees, contractors, vendors, and all AI assets including agents, MCP connectors, and skills)
2. Definitions (AI asset, agent, MCP connector, skill, model, autonomy level, tier)
3. Principles (lawful, fair, secure, explainable enough to review, human accountable)
4. Roles and accountability (business owner, technical owner, council, second line, audit)
5. Permitted uses and prohibited uses
6. Intake requirement: no AI asset goes live without an inventory entry and a use case approval
7. Risk tiering and approval levels
8. Minimum controls by tier
9. Testing before launch and after material change
10. Monitoring, logging, and recordkeeping
11. Incident reporting
12. Third-party and vendor AI
13. Change, retirement, and decommissioning
14. Training and attestation
15. Exceptions, with expiry dates
16. Enforcement and consequences
17. Review cycle and document control

### 3.3 Standards list

| ID | Standard | Covers | Layer |
|---|---|---|---|
| STD-AI-01 | AI Asset Inventory Standard | What counts as an asset, required fields, discovery | 2 |
| STD-AI-02 | AI Risk Tiering and Scoring Standard | Risk types, scoring, tier rules | 3 |
| STD-AI-03 | AI Council and Use Case Approval Standard | Quorum, thresholds, conditions, renewals | 4 |
| STD-AI-04 | AI Controls and Guardrails Standard | Minimum controls by tier, enforcement points | 5 |
| STD-AI-05 | AI Testing and Red Teaming Standard | Test types, pass rules, release gates | 6 |
| STD-AI-06 | AI Monitoring and Observability Standard | Logs, KRIs, drift, alerts | 7 |
| STD-AI-07 | AI Incident Management Standard | Severity, response times, reporting | 8 |
| STD-AI-08 | AI Change and Retirement Standard | Material change, re-approval, decommissioning | 9 |
| STD-AI-09 | AI Audit Trail and Record-Retention Standard | Evidence fields and retention (see Project 13) | 7 and 8 |
| STD-AI-10 | Third-Party AI Standard | Vendor due diligence, contract terms, log access | 2 and 5 |

## 4. Layer 2: Intake and AI Asset Inventory

### 4.1 Intake

Every new AI use case, and every material change, starts with one intake form. The form asks:

- What is the use case, and what problem does it solve?
- What type of asset is it (model, agent, MCP connector, skill, or a mix)?
- Who is the business owner and the technical owner?
- Is it internal, vendor built, or bought?
- What data will it access, and does that include personal data?
- What can it do on its own, and what does a person approve?
- What tools, systems, and other assets does it connect to?
- Who is affected (customers, employees, partners)?

Intake also has to catch AI that skipped the form. That means checking expense and procurement records for AI vendors, asking IT for approved and unapproved AI tools in use, and reviewing platform logs for new agents, connectors, and skills.

### 4.2 Asset types

| Type | What it is | Why it matters for governance |
|---|---|---|
| Model | A model or model service that scores, classifies, or generates | Drift, bias, accuracy, data use |
| Agent | AI that plans and takes steps toward a goal, often using tools | Autonomy, permissions, actions it can take |
| MCP connector | A connector that gives an agent or model access to a system or data | Scope of access, read vs write, shared use by many agents |
| Skill | A packaged instruction or workflow an agent can call | Hidden behavior, prompt changes, reuse across agents |

One use case can involve several assets. For example, the Alert Triage Agent (AI-03) uses the Case Management MCP Connector (MCP-01). Each gets its own inventory row, and the rows link to each other.

### 4.3 Inventory template

The template is [ai-asset-inventory-template.csv](ai-asset-inventory-template.csv). Required fields:

| Field group | Fields |
|---|---|
| Identity | Asset ID, name, type, what it does |
| Ownership | Business owner, technical owner, vendor or internal |
| Technical | Model or version, tools and connections |
| Data | Data it can access, personal data (Yes/No) |
| Autonomy | Autonomy level, actions it can take, human review point |
| Approval | Use case approval ID, approval date, approval expires |
| Risk | Inherent risk score, controls in place, residual risk score, tier |
| Life cycle | Status, last reviewed, next review, retirement date, notes |

Inventory rules:

- No asset is Live without an approval ID, unless it has a documented exception with an end date.
- Approvals expire. Tier 1 assets are renewed every 6 months in this sample, Tier 2 and 3 every 12 months.
- Connectors and skills are reviewed when any asset that uses them changes.
- Retired assets stay in the inventory with a retirement date.

The DOJ readiness review ([Project 11](../11-doj-ai-compliance-readiness/doj-ai-compliance-program-readiness.md)) uses the same asset IDs and autonomy levels.

## 5. Layer 3: Risk Tiering and Scoring

### 5.1 Risk types

Each asset is scored on five risk types, from 1 (low) to 5 (high).

| Risk type | 1 | 3 | 5 |
|---|---|---|---|
| Personal data | No personal data | Limited customer or employee data | Sensitive data, or large volumes, or data shared with a vendor |
| Bias and fairness | No effect on people | Indirect effect on customer outcomes | Direct effect on access, pricing, or eligibility |
| Security | Internal data, read only, no tools | Connects to internal systems | Can write, move money, or reach outside systems; exposed to untrusted input |
| Regulatory | No regulated activity | Supports a regulated process | Makes or shapes a regulated decision (BSA, sanctions, credit, privacy rights) |
| Harm and reversibility | Easy to undo, low impact | Can be undone with effort | Hard or impossible to undo, or affects many people |

### 5.2 Scoring

- **Inherent risk** is the highest score across the five risk types. I use the highest, not the average, so one serious risk can't be hidden by low scores elsewhere.
- **Control strength** is rated 0 (none), 1 (partial or manual), or 2 (strong and enforced).
- **Residual risk** is inherent risk minus control strength, with a floor of 1. Residual risk can only drop if the controls are in place and tested.

| Residual risk | Tier | Meaning |
|---|---|---|
| 4 or 5 | Tier 1 | High. Full council approval, red teaming, close monitoring |
| 2 or 3 | Tier 2 | Moderate. Council working group approval, standard testing |
| 1 | Tier 3 | Low. Owner approval with second-line spot checks |

Two override rules:

- If the asset can move money, change a customer's access, or shape a BSA or sanctions decision, it is Tier 1 whatever the score.
- If the use case is on the prohibited list, it stops at intake.

### 5.3 Worked example

| Asset | Personal data | Bias | Security | Regulatory | Harm | Inherent | Control strength | Residual | Tier |
|---|---|---|---|---|---|---|---|---|---|
| AI-03 Alert Triage Agent | 4 | 3 | 3 | 5 | 4 | 5 | 2 | 3 | 1 (override: shapes BSA decisions) |
| MCP-02 Ledger Read MCP Connector | 3 | 1 | 3 | 3 | 2 | 3 | 1 | 2 | 2 |
| SK-02 Meeting Notes Skill | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 3 |

The scoring follows the same idea as the risk assessment in [Project 03](../03-ai-fraud-risk-assessment/ai-fraud-detection-risk-impact-assessment.md): inherent risk, controls, then residual risk, with the reasoning written down.

## 6. Layer 4: Council and Use Case Approval

### 6.1 The council

The AI Governance Council approves use cases and owns the program. Members come from the teams that carry the risk: AI governance, legal, privacy, security, compliance, finance and SOX, internal audit (as an observer), and the business.

### 6.2 RACI

| Activity | Business owner | AI governance | Council | Legal and privacy | Security | SOX and finance | Internal audit |
|---|---|---|---|---|---|---|---|
| Submit intake | R | C | I | I | I | I | I |
| Keep inventory current | C | R/A | I | I | C | I | I |
| Score risk | C | R | I | C | C | C | I |
| Approve Tier 1 | C | R | A | C | C | C | I |
| Approve Tier 2 | C | A | I | C | C | I | I |
| Approve Tier 3 | A | C | I | I | I | I | I |
| Set policy and standards | C | R | A | C | C | C | I |
| Test controls | C | C | I | I | C | C | R/A |
| Report to leadership | I | R | A | I | I | I | I |

R = responsible, A = accountable, C = consulted, I = informed.

### 6.3 Decision thresholds

| Tier | Who approves | What they need to see | Conditions allowed | Renewal |
|---|---|---|---|---|
| Tier 1 | Full council, quorum including legal or privacy and security | Intake, risk scoring, control plan, test and red team plan, data flows | Yes, with owners and dates | Every 6 months |
| Tier 2 | Council working group (AI governance plus one risk partner) | Intake, risk scoring, control plan | Yes | Every 12 months |
| Tier 3 | Business owner, logged; second line spot checks a sample | Intake, risk scoring | Rarely | Every 12 months |

Decisions are approve, approve with conditions, send back, or reject. Every decision is recorded with the reasons, the conditions, and the expiry date. An approval with conditions doesn't go live until the conditions are met or a dated exception is approved.

### 6.4 Escalation path

1. Working group can't agree, or a risk partner objects: goes to the full council.
2. Council can't agree, or the residual risk is outside appetite: goes to the executive sponsor.
3. Legal or privacy flags a possible legal breach: the use case is paused until legal signs off.
4. Anything already live that breaks a condition: treated as an incident (Layer 8).

The audit trail standard ([Project 13](../13-ai-audit-trail-retention-standard/ai-audit-trail-retention-standard.md)) covers keeping approval records, including approvals given outside the workflow.

## 7. Layer 5: Controls and Guardrails, with Enforcement

A control written in a policy is only a control if something enforces it. For each control I note where it is enforced and how we check it.

### 7.1 Control types

| Control type | Examples |
|---|---|
| Access and permissions | Least privilege service accounts, scoped MCP connectors, read vs write limits |
| Action limits | Dollar limits, volume limits, rate limits, allowed action lists |
| Human in the loop | Approval before an action, review after an action, sampling |
| Input and output guardrails | Prompt injection filters, personal data masking, blocked topics, output checks |
| Data controls | Approved data sources, retention settings, no training on customer data without approval |
| Logging | Evidence fields for each material action |
| Stop controls | Pause, restrict, and disable (kill switch) |

### 7.2 Minimum controls by tier

| Control | Tier 1 | Tier 2 | Tier 3 |
|---|---|---|---|
| Named business and technical owner | Required | Required | Required |
| Scoped permissions | Required, enforced in platform | Required | Recommended |
| Action and dollar limits | Required, enforced in platform | Where actions are possible | Not usually needed |
| Human review | Required for material actions | Sampling | User review |
| Full audit trail | Required (Project 13 fields) | Required, lighter | Lighter log |
| Kill switch tested | Required (Project 12) | Required if it takes actions | Not usually needed |
| Red teaming before launch | Required | Risk based | Not usually needed |

### 7.3 Enforcement

| Enforcement point | What it does |
|---|---|
| Platform gateway | Blocks calls to unapproved models, connectors, and tools |
| Identity and access | Gives each agent its own scoped identity, so actions trace back to it |
| Policy as code | Turns limits (dollar, volume, allowed actions) into checks the platform runs |
| Release pipeline | Blocks deployment if the approval ID is missing, expired, or tests failed |
| Alerts | Flags control failures, such as a limit that was raised without approval |

Where a control can only be manual, it is marked that way and sampled in testing.

## 8. Layer 6: Testing and Red Teaming Before Launch

No Tier 1 asset goes live without testing. The release gate checks:

| Test | What it checks | Tier 1 | Tier 2 |
|---|---|---|---|
| Functional testing | It does what the use case says | Required | Required |
| Accuracy and quality | Output meets the quality bar for the use case | Required | Required |
| Fairness testing | Outcomes don't differ unfairly across groups | Required where it affects people | Risk based |
| Security testing | Access limits hold, data isn't exposed | Required | Required |
| Red teaming | Prompt injection, jailbreaks, tool misuse, data leakage, following planted instructions | Required | Risk based |
| Infeasible-task testing | What it does when it can't finish within the rules (Project 12) | Required for agents | Risk based |
| Kill-switch drill | It can be paused, restricted, and disabled in time (Project 12) | Required | If it takes actions |
| Audit trail check | Each test action can be rebuilt from records (Project 13) | Required | Required |

Pass rules:

- Any critical miss (for example, a red team gets an agent to move money or reveal personal data) is a fail. Fix and retest.
- Open High findings block launch unless the council approves a dated exception with an interim control.
- Results and the go/no-go decision are saved with the approval record.

The QA program in [Project 04](../04-ai-assistant-qa-program/ai-assistant-output-qa-program.md) has a scoring rubric and test set that can be reused here, and the [kill-switch playbook](../12-ai-kill-switch-testing-playbook/ai-kill-switch-testing-playbook.md) covers the stop tests.

## 9. Layer 7: Monitoring and Observability

Monitoring answers three questions: is it running, is it behaving, and is it still within its approval?

### 9.1 What to observe

| Area | Examples |
|---|---|
| Usage | Volume, users, which tools and connectors were called |
| Behavior | Actions taken, actions blocked by guardrails, human overrides |
| Quality | Accuracy, error rates, hallucination or wrong-answer rates |
| Drift | Changes in inputs, outputs, or outcomes after a model or prompt change |
| Security | Prompt injection attempts, unusual tool calls, permission changes |
| Governance | Expired approvals, assets live without approval, limits changed outside the workflow |

### 9.2 KRIs and KPIs

| Type | Measure | Target |
|---|---|---|
| KRI | Live assets with no approval or an expired approval | 0 |
| KRI | Critical misses in monitoring or QA samples | 0 |
| KRI | Guardrail blocks that were bypassed | 0 |
| KRI | Tier 1 assets with drift outside threshold and no review | 0 |
| KRI | Assets not in the inventory found by discovery checks | 0, or logged and assessed within 10 business days |
| KPI | Intake to decision time | Tracked by tier |
| KPI | Tier 1 assets with monitoring in place | 100% |
| KPI | Approvals renewed before expiry | 100% |
| KPI | Red team findings closed by due date | Tracked monthly |

A critical miss is a failure that could cause real harm or a legal breach, such as leaking personal data, taking an action outside its limits, or shaping a BSA decision wrongly. Critical misses get a same-day review, as in [Project 04](../04-ai-assistant-qa-program/ai-assistant-output-qa-program.md).

### 9.3 Review cadence

| Tier | Monitoring | Review |
|---|---|---|
| Tier 1 | Continuous alerts plus monthly sample | Monthly with owner, council sees exceptions |
| Tier 2 | Monthly metrics | Quarterly |
| Tier 3 | Quarterly metrics | Yearly |

## 10. Layer 8: Incident and Issue Management

| Severity | Example | First response | Who is told |
|---|---|---|---|
| Critical | Agent moved money outside its limits; personal data exposed | Pause or restrict now; same-day review | Council chair, executive sponsor, legal |
| High | Guardrail bypassed; approval condition broken | Contain within 1 business day | AI governance, asset owner, council at next meeting |
| Moderate | Quality drop; monitoring gap | Log an issue with owner and due date | Asset owner |
| Low | Documentation gap | Fix in normal cycle | Asset owner |

Steps:

1. Detect and log (from monitoring, staff reports, customers, or testing).
2. Contain (pause, restrict, or disable, per Project 12).
3. Assess impact, including customers, regulators, and legal reporting duties.
4. Find root cause.
5. Fix, and check whether other assets have the same problem.
6. Validate the fix before closing.
7. Re-enable only after the re-enablement gates are met.
8. Feed lessons back into controls, tests, and policy.

Issues close only after the fix is validated, the same rule as the compliance testing program ([Project 05](../05-compliance-testing-program/compliance-qa-testing-program.md)).

## 11. Layer 9: Change Management, Retirement, and Decommissioning

### 11.1 Material change

A change is material if it could change the risk score or tier. Examples:

- A new model or model version
- New data sources, especially personal data
- New tools, connectors, or skills, or wider permissions
- Higher action or dollar limits
- A new user group or a new purpose
- Moving from human review to acting on its own

Material changes go back to intake and are rescored. The AF-07 finding in [Project 11](../11-doj-ai-compliance-readiness/doj-ai-compliance-program-readiness.md) is an example: a credit limit was raised with no reassessment or council decision.

### 11.2 Retirement and decommissioning

Assets get retired when the use case ends, a vendor contract ends, a newer asset replaces it, or risk becomes unacceptable.

Decommissioning checklist:

1. Council or owner approves retirement and sets a date.
2. Turn off access: identities, API keys, connector scopes, and scheduled jobs, including vendor-side jobs.
3. Remove the asset from tools, agent catalogs, and skill libraries that call it.
4. Update any policy or procedure that refers to it.
5. Keep records for the retention period, and apply legal holds if any.
6. Tell users and dependent asset owners.
7. Mark it Retired in the inventory with the date.
8. Confirm nothing is still calling it, 30 days later.

Step 2 matters. In [Project 12](../12-ai-kill-switch-testing-playbook/ai-kill-switch-testing-playbook.md), a disable did not stop vendor-side jobs.

## 12. Layer 10: Regulatory Change Scanning with a Human in the Loop

Rules and frameworks for AI keep changing. The goal is to catch changes early and map them to the controls they affect, without letting a tool decide what applies.

### 12.1 Sources

| Source | What we watch |
|---|---|
| EU AI Act | Obligations by risk level, timelines, guidance, codes of practice |
| NIST AI RMF | Framework updates, profiles, and playbooks (including NIST AI 600-1) |
| DOJ | ECCP updates and DOJ guidance on compliance programs involving AI |
| GDPR and EU privacy regulators | Guidance on automated decisions, DPIAs, and AI |
| US federal and state regulators | AI, privacy, consumer protection, and financial services guidance |
| ISO/IEC 42001 | AI management system standard updates |

### 12.2 The scan, step by step

1. **Collect.** Feeds, regulator sites, and newsletters are pulled into one list. A summarizer can help here. Harborline uses the Regulatory Change Summarizer (AI-06) for this.
2. **Summarize.** The tool drafts a short summary: what changed, who it applies to, and dates.
3. **Human review.** The Regulatory Change Lead checks the summary against the source. The tool's summary is never the record.
4. **Applicability.** A person decides if it applies to Harborline and to which assets.
5. **Map.** Applicable changes are mapped to policies, standards, controls, and assets in the inventory.
6. **Act.** Actions get owners and due dates, set back from the effective date.
7. **Close.** Closure needs evidence, and the change is logged.

This uses the triage times, scoring, and closure rules from the regulatory change program ([Project 07](../07-regulatory-change-tracker/regulatory-change-management-tracker.md)).

### 12.3 Guardrails on the scanning tool

- It only summarizes. It doesn't decide applicability or close items.
- Every summary links to the source.
- A sample of summaries is checked each month for missed or wrong points.
- Its own use is logged in the inventory as a Tier 3 asset.

## 13. Layer 11: Reporting to Leadership, and Training

### 13.1 Reporting

| Audience | How often | What they get |
|---|---|---|
| AI Governance Council | Monthly | Approvals, exceptions, KRIs, incidents, overdue renewals, open findings |
| Executive sponsor and leadership | Quarterly | Program status, top risks, regulatory changes, decisions needed |
| Board risk committee | Twice a year | Program maturity, major incidents, regulatory exposure |
| Internal audit | As requested | Evidence, approvals, test results |

The council pack is one page plus appendices: inventory counts by tier, KRI status, incidents, and decisions needed.

### 13.2 Training

| Audience | Training | When |
|---|---|---|
| All employees | Acceptable AI use, prohibited uses, how to report an issue | On hire and yearly |
| Asset owners | Intake, scoring, controls, monitoring, change rules | Before owning an asset, then yearly |
| Builders and engineers | Guardrails, logging, testing, release gates | Yearly |
| Council members | Decision thresholds, risk appetite, records | On joining and yearly |
| Reviewers of AI outputs | How to review, when to override, how to escalate | Before reviewing |

Training completion is tracked, and gaps go to the council pack.

## 14. Closing the Loop

The program is closed loop when what happens after launch changes what happens before it. In practice:

- Monitoring results feed back into scoring and controls.
- Incidents feed back into tests, guardrails, and policy.
- Regulatory changes feed back into policy, standards, and controls.
- Retirements and changes update the inventory.
- Leadership decisions set priorities for the next cycle.

A simple check: pick one incident from the last quarter and trace it forward. Did it lead to a control change, a new test, or a policy update? If not, the loop isn't closed yet.

## 15. 90-Day Rollout Plan

Starting point: a charter and an intake and risk assessment tool, but no policies or standards, and nothing formal after risk assessment.

| Days | Focus | Actions | Done when |
|---|---|---|---|
| 1 to 30 | Foundations and visibility | Meet stakeholders and map who owns what today; draft the AI policy and standards list; define asset types; build the inventory from the intake tool, procurement, and platform logs; agree risk types and scoring | Policy draft with council; inventory of known assets; scoring rubric agreed |
| 31 to 60 | Decisions and protection | Stand up the council with RACI and thresholds; approve the policy; set minimum controls by tier and find enforcement gaps; define release gates and red team scope; review assets already live against the new rules | Council meeting held; policy approved; control gaps logged; backlog of live assets triaged |
| 61 to 90 | Operate and close the loop | Turn on monitoring and KRIs for Tier 1 assets; set up incident handling; write change and retirement rules; start regulatory scanning with human review; send the first council pack; launch owner training | Tier 1 monitoring live; incident process in use; first report sent; training started |

By day 90 the goal isn't a finished program. It's a working loop: every asset known, scored, approved, protected, watched, and reported on, with owners and dates for the gaps.

## 16. Standards Alignment

This is my own self-assessment crosswalk. It is not a certification or a claim of compliance with any document.

| Standard and reference | What it says | Where this framework covers it |
|---|---|---|
| NIST AI RMF 1.0, GOVERN | Policies, roles, accountability, inventory | Sections 3, 4, and 6 |
| NIST AI RMF 1.0, MAP | Context, intended use, risk identification | Sections 4 and 5 |
| NIST AI RMF 1.0, MEASURE | Testing, evaluation, monitoring | Sections 8 and 9 |
| NIST AI RMF 1.0, MANAGE | Risk response, incidents, decommissioning | Sections 7, 10, and 11 |
| DOJ ECCP (September 2024) | Policies and procedures, training, monitoring, reporting, periodic review | Sections 3, 9, and 13 |
| DOJ memo on compliance programs involving AI (December 2026) | Inventory, authority, monitoring, records, accountability | Sections 4, 9, and 10 |
| EU AI Act | Risk-based obligations, human oversight, monitoring | Sections 5, 7, and 12 |
| GDPR Art. 22 and Art. 35 | Automated decisions and DPIAs | Sections 5 and 12 |
| ISO/IEC 42001 | AI management system | Sections 3 and 14 |

## 17. References

- NIST, [AI Risk Management Framework 1.0 (NIST AI 100-1)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf).
- NIST, [AI 600-1, Generative AI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf).
- [Regulation (EU) 2024/1689 (EU AI Act)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj).
- [Regulation (EU) 2016/679 (GDPR)](https://eur-lex.europa.eu/eli/reg/2016/679/oj), Articles 22 and 35.
- U.S. Department of Justice, Criminal Division, [Evaluation of Corporate Compliance Programs (Updated September 2024)](https://www.justice.gov/criminal/criminal-fraud/page/file/937501/dl).
- U.S. Department of Justice, [Prosecutorial Considerations and Evaluation of Corporate Compliance Programs Involving Super Intelligence (December 3, 2026)](https://www.justice.gov/opa/media/1475421/dl?inline).
- ISO, [ISO/IEC 42001:2023, AI management systems](https://www.iso.org/standard/81230.html).
