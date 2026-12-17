# Two-layer review caught three privilege-escalation paths

The credential broker was meant to let an AI agent request narrow infrastructure observations. Before approving it for deployment, I had an independent AI reviewer trace what the proposed wrappers would read or accept as root. The reviewer flagged the three paths below. I decided which changes were required and applied the privileged changes. A separate agent prepared the revisions and ran the verification. These were review findings, not evidence of a compromise.

| Review finding | What changed |
| --- | --- |
| A root wrapper sourced an environment file the agent could write. A shell-sourced file can contain instructions, not just settings. | The operator moved the bootstrap file into protected root-owned storage. The agent can neither edit nor read it. |
| Caller-supplied arguments were forwarded to `curl` running as root. Flags such as `-o` and `-K`, or a second URL, could change what the privileged client writes, which configuration it reads, or where it sends a request. | The wrapper now accepts only its documented arguments and builds the request itself. Unexpected options and destinations are rejected before any network call. |
| A caller could replace the certificate authority (CA) file used to verify a server. A caller-controlled trust anchor makes the identity check unreliable. | The operator installed a verified root-owned CA file for certificate chain and hostname checks. |

**Rule: every file a root-run wrapper reads must be root-owned.** Protect those files and their directories against replacement by the caller. The rule includes trust anchors and implicit configuration, such as what a command-line tool loads from its home directory, not only files that contain secrets.

I required the installed wrapper to match the reviewed build before accepting the test results. One setup run had installed an earlier build, so verification stopped until I installed the corrected wrapper. The independent review found the flaws; checking the installed build and testing both permitted and denied requests showed that the fixes were in place.

See the [credential-brokering design](credential-brokering.md) and the [approval tiers](autonomy-tiers.md).
