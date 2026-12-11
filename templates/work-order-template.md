# Work order <id>: <one-line goal>

**Owner:** <human>
**Executor:** <agent and approved runtime>
**Mode:** <autonomous / autonomous with rollback / ask-first by phase>
**Scope:** <systems, interfaces, allowed writes, exclusions>
**Run folder:** <private evidence location outside publishable repos>

## Ground rules

1. Only make changes that this order authorizes. Stop the affected phase at any stated limit or approval gate; continue independent in-scope work.
2. Never print, log or commit a secret, including a partial value. If an operation is denied, do not use alternate access.
3. Record each phase and supporting evidence in `STATUS.md`. Record scope changes in its amendment log, with the decision and who authorized it.
4. Record mutations in the change ledger. Report an applied change only after checking the exact target. Keep working and documented changelog copies in sync when both exist.
5. When identities can collide, state the host together with the object type and ID. Never infer a target from a shared label.

## Phase <N>: <name>

- **Allowed actions:** <read-only or the exact change; state who performs it>
- **Before state and limits:** <baseline, dependencies, stop conditions>
- **Acceptance checks:** <command or observation, expected result, evidence location>
- **Recovery:** <pre-authorized rollback and its verification, or hold for the owner>
- **Gate:** <who decides whether the next phase may start>

## Close-out

- List verified outcomes, deviations, and anything deferred or waiting for the owner.
- If a commit is authorized, scan the exact diff with Gitleaks and added-line credential-pattern checks, then verify the commit's paths. If pushing is separately authorized, check the destination and visibility, scan the outgoing range, use the configured hook, and read back the target ref.
- Leave drafts local when publication is held. See the [status template](status-template.md) and [change ledger](change-ledger-template.md).
