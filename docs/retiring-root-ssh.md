# Comparing two health collectors before cutover

A parallel run matched **25 of 25 shared check statuses**. That answered one question: did the replacement agree with the baseline on the checks they shared? It did not show that the two collectors covered the same conditions or that scheduled delivery worked.

## Fix the measurement first

A denied connection could leave a healthy result in the report. We changed the collector to return `UNKNOWN` instead of `OK` when the connection failed. A command that actually ran and returned an error kept its own result. Seven regression tests covered denied connections, command errors and the normal path.

## Separate comparison from approval

The replacement used the [credential broker](credential-brokering.md). We compared like-for-like results and reviewed added and omitted checks separately. An incomplete response had to remain visible rather than count as a pass.

**Unverified:** the record does not establish a successful scheduled trial or final cutover. Before approving a switch, the operator needs to inspect the scheduled output and confirm alert delivery through the normal channel. A manual comparison cannot substitute for either check.
