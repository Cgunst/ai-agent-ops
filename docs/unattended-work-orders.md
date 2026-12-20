# Running an AI agent through unattended work orders

I asked an artificial intelligence (AI) agent to confirm an overnight backup. It found a green status and declined to sign off. The receipt was from Saturday evening. The run I had asked about was due early Sunday morning.

That distinction shaped how I managed five batches of work. I set the scope and decided which changes to authorize. The agent carried out the approved steps and recorded what it observed. I wanted to be able to review a decision without reconstructing the conversation that led to it.

## What I put in the work order

I gave each assignment a question, a limit and a test for completion. The [autonomy tiers](autonomy-tiers.md) determined what could happen while I was away.

| Decision | Example from the work | Required record |
| --- | --- | --- |
| Proceed within scope | Compare saved run times with the expected schedule. | Source, observation time and time zone. |
| Make a named, reversible change | Correct model selection for three background functions without changing the primary model. | Before-state, rollback deadline and a separate test for each function. |
| Hold for my decision | Replace an existing data collector with a candidate. | Differences, what the comparison cannot prove and the next test. |

After each assignment, the agent saved a checkpoint: **observed result, supporting record, remaining uncertainty and next permitted action**. A later session could resume from that checkpoint without repeating a change. A plan, a previous success or my statement that something was done did not count as verification.

I also specified an access fallback. Use an existing, approved way to perform the task. If none is available, stop that assignment and prepare one operator procedure that previews the change, asks once for confirmation, verifies the result and includes an undo option. Continue independent work. At closeout, group the remaining decisions into one numbered list so I can answer them together.

## What passed, and what I kept on hold

**A restore rehearsal passed.** The agent loaded fictional records into a disposable database and restored the backup into a second, empty one. It compared the expected tables and row counts from the same database snapshot and checked the fingerprints of three recovered files. The counts and fingerprints matched. That answered whether the rehearsal worked, not whether a live application could recover within a deadline.

**A routing change passed its functional tests.** A short sample grew instead of shrinking on the first compression tests. After a change limited to compression, both sample sizes shrank and retained the required facts. The agent tested the other functions separately, checked that the primary model had not changed and disarmed the rollback timer only after verification.

**A collector replacement stayed on hold.** The two reports covered different time windows. Even a matching status could describe different events. I kept the original collector in place and required overlapping observations before considering a switch.

## Four changes I made to the process

1. **Save the order before doing the work.** An earlier order was lost between sessions. Step Zero now requires the agent to save the complete text, read it back and confirm the last sentence. On resume, it reads the saved order first.
2. **Check the end, not just the file size.** One intake stopped mid-assignment at about 5,000 bytes. I split the text and supplied the remainder starting at the incomplete line. The agent checked the joined copies against each other and the expected ending. That was one observed truncation, not a universal size limit.
3. **Check the clock before the result.** I sent follow-ups before the scheduled evidence existed. The agent compared both clocks in the job’s time zone and marked the work pending rather than substituting an older result or starting another run.
4. **Treat my update as a claim to check.** I said I had set a 90-minute grace period on an hourly check. The live settings showed 30 minutes there and 90 minutes on the nightly check. The order allowed inspection only, so the agent reported the discrepancy without changing either setting.

## Example work order: verify a scheduled backup

```text
Owner: service owner                 Mode: read only
Goal: determine whether the scheduled backup covered the expected set.

Step Zero: Save this order. Confirm the final line before starting.
1. Record the expected run date, local time and time zone.
2. Find the corresponding scheduled execution and completion record.
3. Compare the expected inventory with the saved backup inventory.
4. Match the receiver timestamp to this execution, not an earlier one.

Stop: If the run is not due, mark it pending. Do not start it.
If evidence is unavailable, identify the exact record the owner must supply.
Checkpoint: Save source, time, result and next permitted action after each step.
Closeout: Separate verified outcomes from open decisions. Number the decisions.
End of order: report only. Do not change the schedule.
```

For a change rather than a read-only check, use the [full work-order template](../templates/work-order-template.md) to specify authorization and recovery steps.
