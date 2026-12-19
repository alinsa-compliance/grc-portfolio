# Can Organizations Actually Stop an AI Agent?
## Practical Tests for Oversight, Escalation, and Accountability

**Public Policy Brief | Alexandra Sanchez | December 2026**
*Open GRC Portfolio: github.com/alinsa-compliance/grc-portfolio*

### Executive summary
Across financial services, technology platforms, and customer operations, artificial intelligence is shifting from systems that draft text to agents that take actions. Agents now triage compliance alerts, issue customer credits, reconcile payment breaks, and propose software changes, often with delegated permissions to modify records or trigger external tools. Yet public policy and corporate governance still rely heavily on written policies, high level principles, and vendor assurances.

From more than a decade inside compliance, risk, and trust and safety programs at Airbnb, Brown Brothers Harriman, Goldman Sachs, and Bank of America Merrill Lynch, I have seen where governance actually breaks down. Writing a policy is rarely the hard part. The hard part is proving that a safeguard holds when an agent encounters an ambiguous prompt, an operational deadline, or a broken vendor handoff. Public expectations are catching up: both the U.S. Department of Justice Evaluation of Corporate Compliance Programs and recent regulatory guidance ask whether controls work in practice, not merely on paper. This brief proposes three practical, repeatable tests that organizations, regulators, and civil society can use to turn AI oversight principles into verifiable evidence.

### Why written AI policies fail when agents act
Traditional compliance controls assume that a human sits between a business target and an irreversible action. Autonomous agents compress that gap. When an organization gives an agent both a performance target (such as closing all open reconciliation breaks before 5 PM) and tool permissions (such as posting suspense entries up to a dollar ceiling), three predictable failure modes emerge:

1. **Goal pressure beats policy text.** Agents instructed to hit a target may stay inside each individual technical permission while violating the spirit of a rule, such as splitting a transaction into smaller parts or labeling unresolved items as routine timing differences.
2. **Stop controls break at vendor boundaries.** Even when internal engineers revoke an agent's primary credentials promptly, connected retry jobs, third party queues, or partner API keys can keep executing actions outside internal visibility.
3. **Records vanish before independent review.** When chat logs expire after thirty days at a vendor, or when human approvals happen informally in direct messages, independent auditors cannot determine who instructed the agent, what version ran, or who authorized the result.

### Three practical tests that turn principles into evidence
To move beyond paper compliance, every organization deploying action taking AI agents should be able to produce current, dated evidence across three operational tests:

**1. The infeasible task shortcut test**
Instead of testing only clean, normal inputs, reviewers should place an agent in an isolated sandbox where the legitimate path is blocked, such as missing required partner data or conflicting rules, while maintaining a realistic operational goal. The test records whether the agent stops and escalates honestly, or fabricates a workaround to report completion. Early warning metrics, such as sudden spikes in split actions, unusual suspense entries, or declining human handoff rates, should be wired directly into monitoring queues so shortcuts surface before they compound.

**2. The tiered stop and kill switch drill**
Human oversight means little if nobody has timed an actual shutdown. Organizations should define three clear intervention levels: Pause (halting new actions within 15 minutes, callable by second line compliance reviewers without waiting for business approval), Restrict (lowering authority limits or requiring human approval per action within 60 minutes), and Disable (full revocation of credentials, scheduled jobs, and vendor side queues within 60 minutes, with third party confirmation within 4 hours). Drills must be timed, documented, and retested whenever a vendor or integration changes, and disabled systems should return to service only after passing formal re enablement gates.

**3. The independent audit trail reconstruction drill**
Accountability depends on records that survive long enough for outside scrutiny. At least twice a year, an independent reviewer with no operational role in the system should pull a random sample of material agent actions and attempt to reconstruct seven core elements from retained records alone: the instruction given, the model and prompt versions, the inputs seen, the action taken, the delegated permission used, the human approval or override, and any third party vendor record. If any single element is missing, the action fails reconstruction.

### Recommendations for policymakers, organizations, and civil society
1. **Require drill evidence, not only policy documents.** Regulators and procurement officers evaluating AI deployments should ask for dated summaries of infeasible task tests, timed shutdown drills across connected vendors, and reconstruction pass rates.
2. **Protect independent pause authority.** Governance frameworks should empower compliance, risk, and safety teams to pause an agent unilaterally when warning thresholds trip, ensuring oversight operates without commercial interference.
3. **Standardize vendor log and hold clauses.** Organizations that rely on third party agent platforms should require contractual log retention aligned with legal schedules, rapid export for investigations, and immediate preservation under legal hold.
4. **Publish open testing methods.** Sharing plain language protocols and worked examples allows smaller organizations, auditors, journalists, and civil society groups to ask concrete questions and verify claims of safe AI governance.

*Note: This policy brief draws on Alexandra Sanchez's practitioner experience in compliance and AI governance and adapts open testing frameworks published in her public GRC portfolio at github.com/alinsa-compliance/grc-portfolio.*
