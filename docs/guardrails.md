# Guardrails: what the agent may and may not do

I decide which systems and actions are in scope. The [autonomy tiers](autonomy-tiers.md) apply within that boundary. A narrower work order, an access restriction or a stop condition takes precedence.

## Before a change

- Use the approved interface and request only the fields needed. Permission to inspect backup metadata doesn’t include downloading a backup.
- Keep excluded systems off limits. Never switch identities to get around a denial, expose a secret in chat or logs, bypass integrity or secret checks, weaken a safety rule or force a Git push.
- For changes to a running system, including guest configuration and routine service restarts, I require the designated primary model. If the agent falls back to another model, it has to ask first. Any stricter limits on that model still apply.

## When I need to decide

These actions require my explicit approval, even if the agent has the tools to perform them:

- Reconfigure the network or change how a host boots, stores data, joins a cluster or filters traffic. Host kernel and package changes also need approval. A maintenance order covers only the work it names.
- Restore a backup, change backup timing or retention, prune or permanently delete data, or make a change without a retained copy.
- Create, rotate or revoke credentials, widen access, or change the agent’s permissions, operating rules, launchers or integrity controls. The agent may propose changes to its safeguards but cannot approve them.
- Install software from a source I haven’t approved, spend money, post publicly, contact other people or change a public repository or website. A branch in a public repository is public before I merge it.

I handle merges and repository settings. My standing permission for specific private documentation and reviewed procedure updates doesn’t extend to public work. For an authorized Git change, the agent verifies the destination and visibility, reviews only the intended paths, scans the staged change and outgoing commits, and reads the exact remote branch back.

## How I check the result

For a Tier A rollout, the agent changes one system and verifies it before moving on. At the first failed check it stops, restores the prior state on that system and tests again. It reports what happened and stops even if recovery succeeds. It logs each change and reversal with the local time, time zone, system and specific recovery step.

A handoff records the last verified result, the reason for any hold and the next permitted action. The agent can continue independent work that’s already in scope. After unattended work I expect one report covering changes, reversals, recovery and decisions still waiting for me. A successful command alone isn’t evidence of the outcome. The [collector comparison](retiring-root-ssh.md) shows why.

## Technical controls

Scoped launchers and root-owned wrappers fetch credentials for the consumer at run time. Keep the values out of prompts, output and commits. Change code-managed systems in their source, test locally before publication, and stream large files rather than buffering them in memory.
