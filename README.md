# AI agent operations under change control

An independent review caught three privilege-escalation paths before deployment. I decided which changes to require and checked the installed build against the reviewed one. The [review record](docs/privilege-boundary-review.md) explains why testing the right build mattered.

Start with the [guide and templates](docs/README.md) to plan a change. The cases document test results, not live deployment status.

## Try a handoff

Pick a change and write its stop conditions in the [work order](templates/work-order-template.md). Mark one phase blocked in the [status template](templates/status-template.md). Hand both records to a reviewer. Can they tell what happened, what evidence is missing and which action is allowed next? Compare their answer with the [handoff method](docs/work-order-method.md).

## Case studies and operating rules

- [Limiting the agent’s GitHub access](docs/limiting-github-access.md): why GitHub let the agent open a pull request but refused its merge attempt.
- [Running an AI agent through unattended work orders](docs/unattended-work-orders.md): how I separated completed work from decisions that needed another observation. Includes a sample order.
- [Least-privilege credential brokering for an AI agent](docs/credential-brokering.md): per-consumer vault access, a narrow root-owned entry point, and negative tests that check both the wrapper and the receiving service.
- [Guardrails](docs/guardrails.md): when to stop, what to record and who can approve a change.
- [Comparing health collectors](docs/retiring-root-ssh.md): why 25 matching results weren’t enough to replace the original collector.
- [Autonomy tiers](docs/autonomy-tiers.md): which changes can proceed, which need my approval and which are off limits.
- [Work orders that survive a handoff](docs/work-order-method.md): status checkpoints, amendments, changelog twins, and separate commit and push gates.

## Earlier lessons

- **A phase can outlast a session.** A subagent stopped midway through a repo cleanup. The next session picked up the checkpoint and verified the actual artifacts before declaring the phase finished.
- **A commit claim needs a commit.** The agent once reported a hash for work it had only drafted. A follow-up edit found the unchanged file. Now the actual commit and target ref are read back before either is reported as done.
- **Run continuous integration (CI) checks before asking a hosted runner to.** The first Kubernetes proof-of-concept workflow failed on its first push. The agent couldn't read the CI results, so I checked the logs. The gate now requires the same checks to run locally first.
- **Keep the rebuild reproducible.** During that proof of concept, both a live patch and an extra manual setup step would have broken rebuild-from-code. I chose a fix in Git instead.
- **A vault backup needs a restore test.** In an isolated restore drill, I verified a dummy secret on the restored copy. That evidence was more useful than a successful backup-task status.

## Templates

- [Work order](templates/work-order-template.md)
- [Phase status and amendment log](templates/status-template.md)
- [Change ledger](templates/change-ledger-template.md)
