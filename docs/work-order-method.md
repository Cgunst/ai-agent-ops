# Work orders that survive a handoff

I split changes into phases so the next person can tell what was approved, what actually happened, and what evidence is still missing. A work order names the owner and executor, the systems and interfaces in scope, the stop conditions, and the test that will count as success.

## Records with different jobs

| Record | What goes in it |
| --- | --- |
| `STATUS.md` | A resumable checkpoint: done, partial, blocked or not started; evidence for each phase; the next permitted action and any decision owed by the owner. |
| Amendment log | Dated decisions that change the work order. Keep the original claim and label its correction when later evidence disproves it. Don't silently edit the original plan to make it look right in hindsight. |
| Change ledger | What moved from before to after and what the readback showed. A zero exit status is not proof that a system accepted the change. |
| Changelog twins | The standing change record has a working copy and a documentation copy. Apply the same amendment to both and compare them byte-for-byte, so the next sync doesn't undo the correction. |

## Git is a separate gate

1. Review the exact diff and destination. Verify repository visibility separately from access. A key that works does not prove the repo is private, and permission to commit does not authorize public publication.
2. Scan the intended change with Gitleaks and a literal token-shape grep of **added lines**. The literal check catches known credential formats that a scanner may miss. For public docs, also look for real names, addresses and other identifiers that aren't secrets but still identify a system. Report findings by file and line without repeating the values.
3. Check the actual commit and its changed paths. Before an authorized push, scan the exact outgoing range and let the configured hook run. Read back the target ref after pushing; a draft diff, a proposed hash and a successful push command alone aren't proof of remote state.

A green scan ends the mechanical check. It doesn't replace owner review of privilege changes or public wording. If the applicable approval hasn't arrived, mark the phase held and leave the reviewed artifact ready for a decision.

Start with the [work-order template](../templates/work-order-template.md), [status template](../templates/status-template.md), and [change ledger](../templates/change-ledger-template.md). See [autonomy tiers](autonomy-tiers.md) for how I set the gates.
