# Autonomy tiers

I decide what an agent may do before it starts a work order. The test is what the action can change, how I would verify it, and who bears the cost if it's wrong. Existing access to a tool does not count as approval to use it.

| Tier | Decision rule | Examples |
| --- | --- | --- |
| Autonomous | Stay within a defined scope. Use approved read-only interfaces and disposable working files. Record the result and stop if the evidence is missing or the scope changes. | Run an approved health read, compare two reports, or draft a document without publishing it. |
| Autonomous with rollback | A named change is pre-authorized. Its affected systems, before-state, success check, and reversible recovery step are written down. If the check fails, use only the approved recovery step and read back the result. | Apply an approved low-risk documentation or monitoring change with a recorded way to restore the prior behavior. |
| Ask-first | The human approves the exact change or performs it. There is no implied approval from an earlier phase, a timeout, or the existence of a rollback. | Create or widen privilege; make destructive changes; alter an integrity guard; create, expose, rotate or move secrets; publish to a public destination. |

An agent shouldn't widen its own access to finish a job, nor change a guard that is supposed to check its work. Deletion can remove the recovery point itself. Secret disclosure can't be undone by reverting a commit. Those actions stay ask-first because the person authorizing them must be independent of the agent executing them.

A blocked phase gets a specific reason and a decision or operator action in `STATUS.md`. The agent can continue independent work already in scope. It cannot switch identities, weaken validation or use a different route to finish the blocked step. The [SSH migration](retiring-root-ssh.md) shows the split: the agent could compare results; a human owned cutover and key removal.
