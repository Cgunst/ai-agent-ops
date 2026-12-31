# Agent operations guide

Start with the decision you need to make. These are case studies and reusable forms, not a record of current system access.

| Question | Read | Evidence to look for |
| --- | --- | --- |
| Can the agent propose a change without merging it? | [Limiting GitHub access](limiting-github-access.md) | An opened request and a refused merge |
| What can proceed while the owner is away? | [Unattended work orders](unattended-work-orders.md) | Decision log, acceptance tests and a sample order |
| Who can authorize this phase? | [Autonomy tiers](autonomy-tiers.md) and [guardrails](guardrails.md) | Named owner, scope and stop conditions |
| Can another operator resume the work? | [Work-order method](work-order-method.md) | Last verified result and next permitted action |
| Is the proposed design safe to approve? | [Credential brokering](credential-brokering.md) and [independent review](privilege-boundary-review.md) | Rejected inputs and a match between reviewed and installed builds |
| Can a new collector replace the old one? | [Collector comparison](retiring-root-ssh.md) | Shared checks, missing checks and the scheduled comparison |

## Forms

Define the [work order](../templates/work-order-template.md), update [phase status](../templates/status-template.md) at each handoff and record each change in the [ledger](../templates/change-ledger-template.md).
