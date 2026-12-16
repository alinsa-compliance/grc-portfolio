# 14. AI Governance Program Framework

*Prepared by Alexandra Sanchez | December 2026*

A closed-loop AI governance program for Harborline Financial, Inc., laid out as 11 layers, from charter to leadership reporting. It is written for a company that has a charter and an intake and risk assessment tool, but no policies or standards yet, and nothing formal after the risk assessment. Modeled on processes I designed and ran in prior compliance roles.

## The layers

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

## Files

| File | What it is |
|---|---|
| [ai-governance-program-framework.md](ai-governance-program-framework.md) | The full framework: all 11 layers, a sample AI policy outline, standards list, scoring rubric, council RACI and thresholds, KRIs and KPIs, and a 90-day rollout plan |
| [ai-asset-inventory-template.csv](ai-asset-inventory-template.csv) | AI asset inventory template with sample rows for models, agents, MCP connectors, and skills |

## Related projects

- [03. Privacy and AI Risk Impact Assessment](../03-ai-fraud-risk-assessment/ai-fraud-detection-risk-impact-assessment.md)
- [04. AI Assistant Output QA Program](../04-ai-assistant-qa-program/ai-assistant-output-qa-program.md)
- [07. Regulatory Change Management Program and Tracker](../07-regulatory-change-tracker/regulatory-change-management-tracker.md)
- [11. DOJ AI Compliance Program Readiness and Auditability Assessment](../11-doj-ai-compliance-readiness/doj-ai-compliance-program-readiness.md)
- [12. AI Kill-Switch, Escalation, and Infeasible-Task Testing Playbook](../12-ai-kill-switch-testing-playbook/ai-kill-switch-testing-playbook.md)
- [13. AI Audit Trail and Record-Retention Standard](../13-ai-audit-trail-retention-standard/ai-audit-trail-retention-standard.md)

Portfolio sample notice: fictional company, invented names, figures, and dates. Not legal advice.
