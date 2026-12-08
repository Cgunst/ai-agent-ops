# Guardrails: what the agent may and may not do

Every rule here exists because of a specific failure mode we hit or designed around.
"May" and "may not" are written into the ground-rules section of every work order; this
is the reasoning behind them.

## The agent may

- **Read anything in scope, through read-only interfaces.** API GETs, `pct config`,
  `ss`, package queries, agent output. Discovery is free; that's where most of the
  agent's value was (a 70-minute read-only order produced the first complete,
  discrepancy-flagged inventory of 31 assets).
- **Write where the order says, and only there.** One phase, one blast radius.

- **Stop and record.** "Needs Cody" with the exact command is a successful outcome,
  not a failure. A logged blocker beats an unauthorized workaround every time.
- **Finish another subagent's phase** if that subagent dies — from the checkpoint file
  and verification, not from trusting the dead agent's intentions.

## The agent may not


- **Do release upgrades or removal-class changes at all.** `upgrade` yes,
  `full-upgrade`/`dist-upgrade` never in an automated pass; anything whose simulation
  says "will remove N packages" goes to the human with the simulation attached.
- **Touch credentials, firewall rules, or keys.** Rotate-when-compromised is a human
  incident process. Where read-only scope exists it is enforced with scoped,
  auditor-role tokens and per-service machine identities delivered at start by a
  launcher; anything still outside that pattern goes to the human with the exact
  command, never improvised.
- **Push to remotes or publish anything.** The GitHub work order's own rule: nothing
  becomes public by the agent's action. Repos are created private by the human; a human
  flips visibility after reading every line.

- **Change a code-managed system out of band.** If OpenTofu, Talos config, or Flux owns
  it, the fix goes into the repo. A hand patch creates drift and breaks the
  rebuild-from-code test, even when it "works".
- **Push a CI check it hasn't run locally.** Every CI step passes locally, at the same
  versions, before the first push.
- **Buffer large files in memory.** Anything over 1 GiB is streamed. The agent's own
  container has limits too.
- **Go past its stop conditions.** Orders that touch a hypervisor set a resource pool,
  a VMID range, and a free-RAM floor; hitting any of them is a stop, not a judgment call.
- **Print a secret, ever.** Mask format: first 4 chars then `…`. Keys are fetched
  at start into process memory by a small per-consumer launcher (only an
  owner-readable bootstrap identity sits on disk) and never appear in output,
  commits, or this documentation.




