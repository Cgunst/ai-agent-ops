# Least-privilege credential brokering for an AI agent

A health check needs an answer, not a copy of the credential. The design separates three decisions: how a service authenticates, which requests the wrapper accepts and how the application programming interface (API) handles each request.

## Keep the three permissions separate

| Boundary | What it allows |
| --- | --- |
| Infisical machine identity | Each consumer has its own identity and dedicated project. On the free self-hosted edition I used, custom project roles were unavailable, so built-in Viewer access is bounded by project membership. A folder inside a shared project would not have provided that same boundary. |
| Local `sudo` | The human installs a root-owned wrapper and permits that entry point, not a general root shell. Bootstrap credentials and trust inputs are root-owned and protected from agent writes. |
| Target API | Test both a valid observation and an operation expected to fail. A successful read alone does not test enforcement. |

## Validate before making a request

The wrapper checks the operation, endpoint path and permitted data arguments before network activity, including the vault login. Where it serves more than one host, it accepts a fixed list of host selectors. It builds the network request itself rather than handing the caller's options to the HTTP client.

For an accepted request, the wrapper authenticates to Infisical, fetches the credential for that consumer at run time and uses it inside the privileged process. A missing or blank value is a failure even if the vault command-line interface exits successfully. A mismatch in the server's Transport Layer Security (TLS) identity also stops the request; neither error warrants a broader credential or a less strict connection.

The operator enrolls the machine identities and supplies the bootstrap credentials outside the agent session. The agent sees the allowed API result or an error, never the credentials the wrapper used. That keeps secret values out of prompts, chat, logs and commits without claiming that no bootstrap credential exists on disk.

## What the checks proved

The backup wrapper rejected all three malformed inputs before a network call. Valid observations worked after the operator corrected the trust setting. A separate write test returned a denial. The first test checked input handling; the second checked enforcement by the receiving service.

See [what changed in human review](privilege-boundary-review.md) and [how we tested the replacement collector](retiring-root-ssh.md).
