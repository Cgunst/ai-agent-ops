# AI agent operations under change control

I use an AI agent for infrastructure discovery, routine checks and change preparation. I own the scope, the approval gates and the decision to proceed when a change affects access or recovery. These notes show what we tested and what stayed held.

## Try a handoff

Pick a change and write its stop conditions in the [work order](templates/work-order-template.md). Mark one phase blocked in the [status template](templates/status-template.md). Hand both records to a reviewer. Can they tell what happened, what evidence is missing and which action is allowed next? Compare their answer with the [handoff method](docs/work-order-method.md).

## Case studies and operating rules

- [Least-privilege credential brokering for an AI agent](docs/credential-brokering.md): per-consumer vault access, a narrow root-owned entry point, and negative tests that check both the wrapper and the API role.
- [Two-layer review caught three privilege-escalation paths](docs/privilege-boundary-review.md): an independent AI reviewer flagged the paths; the human approved and applied the privileged changes.
- [Retiring an agent's root SSH](docs/retiring-root-ssh.md): fix false-green reporting first, compare 25 shared checks, then hold key removal until the scheduled canary is verified.
- [Autonomy tiers](docs/autonomy-tiers.md): what the agent can do on its own, what needs a rollback plan, and what goes to a human every time.
- [Work orders that survive a handoff](docs/work-order-method.md): status checkpoints, amendments, changelog twins, and separate commit and push gates.

## Earlier lessons

- **A phase can outlast a session.** A subagent stopped midway through a repo cleanup. The next session picked up the checkpoint and verified the actual artifacts before declaring the phase finished.
- **A commit claim needs a commit.** The agent once reported a hash for work it had only drafted. A follow-up edit found the unchanged file. Now the actual commit and target ref are read back before either is reported as done.
- **Run CI before asking a hosted runner to.** The first Kubernetes proof-of-concept workflow failed on its first push. The agent couldn't read the CI results, so I checked the logs. The gate now requires the same checks to run locally first.
- **Keep the rebuild reproducible.** During that proof of concept, both a live patch and an extra manual setup step would have broken rebuild-from-code. I chose a fix in Git instead.
- **A vault backup needs a restore test.** In an isolated restore drill, I verified a dummy secret on the restored copy. That evidence was more useful than a successful backup-task status.

## Templates

- [Work order](templates/work-order-template.md)
- [Phase status and amendment log](templates/status-template.md)
- [Change ledger](templates/change-ledger-template.md)
- [Guardrails](docs/guardrails.md)
