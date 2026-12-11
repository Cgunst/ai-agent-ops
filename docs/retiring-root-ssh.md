# Retiring an agent's root SSH

A scheduled health collector used root SSH to read two standalone Proxmox VE hosts. I wanted to replace that access without losing signals the operator used to make maintenance decisions. Revoking the key first would have made one existing bug worse: the collector could report a host reachable and its services healthy even when it had been denied a login.

## Fix the measurement before changing the transport

We changed the collector so a failed SSH connection produces `UNKNOWN`, not `OK`. Errors from commands that actually ran on the host kept their existing meanings. Seven regression tests covered denied connections, remote-command errors and the normal path. The fix landed before the API migration.

The replacement uses read-only API tokens through the [credential broker](credential-brokering.md). Read calls worked on both hosts, and permission checks denied an out-of-role write on each. When a source is unavailable or returns incomplete data, the API collector reports the affected check as unknown rather than assuming it passed.

| Destination | What happened to the check |
| --- | --- |
| Scoped API | Host reachability and guest state, host memory and root filesystem, container root filesystem usage, ZFS pool and dataset readings, SMART health, and pending reboots. Backup coverage ultimately reads PBS directly so a namespaced store isn't mistaken for an empty one. |
| Checkmk or an existing TLS probe | Failed systemd units and Proxmox processes, detailed filesystem checks including the recording disk, and certificate expiry. These signals did not justify keeping SSH in the collector. |
| Deliberately dropped | ECC counters, ZFS scrub age, and thin-volume allocation detail. I accepted those gaps rather than keep a root helper just to reproduce all the old rows. |

## Shadow, then canary, then operator-only key removal

A shadow run matched the scheduled SSH baseline on **25 of 25 shared check statuses**, with no mismatches. The API run also added two host-root-filesystem rows. The two modes agreed on real warnings about backup coverage and pending reboots. This was agreement on the common checks, not proof that the two collectors had identical coverage.

The separate scheduled canary was set up, but the work record has no completed scheduled canary or key removal. The gate is to read back the scheduled result, confirm the alert path, and have the operator approve cutover. Only then does the operator remove the verified legacy login on both consoles, preserving unrelated access, and confirm the collector still works without it. A failed canary holds the cutover; it does not authorize a new SSH fallback.
