# Least-privilege credential brokering for an AI agent

The agent needs answers such as whether a host is reachable or whether a backup is present. It doesn't need the credential that makes the answer possible. I set up the Proxmox VE and Proxmox Backup Server (PBS) checks so the agent can request those answers without holding the API tokens.

## Keep the three permissions separate

| Boundary | What it allows |
| --- | --- |
| Infisical machine identity | Each consumer has its own identity and dedicated project. On the free self-hosted edition I used, custom project roles were unavailable, so built-in Viewer access is bounded by project membership. A folder inside a shared project would not have provided that same boundary. |
| Local `sudo` | The human installs a root-owned wrapper and permits that entry point, not a general root shell. Bootstrap credentials and trust inputs are root-owned and protected from agent writes. |
| Target API | The wrappers use audit-role API tokens. Vault access does not grant API write permission. A readback showed the expected access, and test requests for out-of-role writes were denied. |

## Validate before making a request

The wrapper checks the operation, endpoint path and permitted data arguments before network activity, including the vault login. Where it serves more than one host, it accepts a fixed list of host selectors. It builds the network request itself rather than handing the caller's options to the HTTP client.

For an accepted request, the wrapper authenticates to Infisical, fetches the credential for that consumer at run time and uses it inside the privileged process. A missing or blank value is a failure even if the vault CLI exits successfully. A mismatch in the server's TLS identity also stops the request; neither error warrants a broader credential or a less strict connection.

The operator enrolls the machine identities and supplies the bootstrap credentials outside the agent session. The agent sees the allowed API result or an error, never the credentials the wrapper used. That keeps secret values out of prompts, chat, logs and commits without claiming that no bootstrap credential exists on disk.

## What the checks proved

The backup wrapper rejected all three malformed-input test cases locally, before a network call. Valid observations worked after the operator corrected the configured TLS trust value. Permission tests also rejected an out-of-role write on PBS and on each virtualization host. Those tests cover different things: the wrapper restricts what the caller can ask for, and the API role restricts what the credential can do.

See [what changed in human review](privilege-boundary-review.md) and [how we tested the replacement collector](retiring-root-ssh.md).
