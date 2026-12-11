# Guardrails: what the agent may and may not do

A work order defines what is permitted for that run. The [autonomy tiers](autonomy-tiers.md) explain who owns each decision.

## Within the order

- Read only the fields and systems in scope, through the approved interfaces. A read-only method is not permission to fetch an entire configuration or backup.
- Write only where the order authorizes a change. Record the before-state, what changed, and the readback that proves it. Use only an explicitly approved recovery procedure if it fails.
- Mark a blocked phase in the status file. Continue independent work already in scope, but never use a different identity or access route to get around a denial.
- Resume from the checkpoint and verify actual artifacts if a session or subagent stops. Proposed output and a clean exit code aren't substitutes for readback.

## Owned by the human

- Creating or widening privilege, changing trust or integrity checks, destructive work, and credential enrollment or rotation are ask-first. A prepared command is not authorization to run it.
- Public publication requires its own explicit approval for the reviewed change and destination. Only the owner changes repository visibility. Approved private Git work still requires a visibility check, exact-path review and an outgoing-range scan.
- Release upgrades and changes that remove packages are not part of unattended patching. Review their impact before proceeding.

## Technical boundaries

- Keep secret values out of agent prompts, transcripts, output and commits. Scoped launchers and root-owned wrappers fetch what a consumer needs at run time; do not print even part of a credential in a report.
- Make changes to code-managed systems in their source, not as live patches that disappear on the next rebuild. Run the CI checks locally before publication.
- Stream large artifacts instead of buffering them in the agent's memory. Treat resource and scope limits as stop conditions, not suggestions.
