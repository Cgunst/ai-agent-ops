# Comparing two health collectors before cutover

On December 10, 2026, the replacement matched **25 of 25 shared check statuses**. I kept the original collector. That fraction left out checks that appeared in only one report.

## What the first comparison counted

A denied connection could leave a healthy result in the report. The agent changed the collector to return `UNKNOWN` instead of `OK` when the connection failed. A command that ran and returned an error kept its own result. Seven regression tests covered denied connections, command errors and the normal path.

The replacement used the [credential broker](credential-brokering.md). The agent compared its evening results with the morning baseline for two hosts. Of the 25 check names in both sets, 21 were healthy in both and four were warnings in both. Those four warnings counted as matches, not passes.

## What the scheduled trials recorded

| Date in 2026 | Replacement report | Comparison with the original |
| --- | --- | --- |
| December 11 | 28 healthy, one critical | The comparison job couldn’t find the baseline. |
| December 12 | All 29 healthy | The baseline was again unavailable to the job. |

Both runs produced reports. Neither produced a difference count. A missing comparison doesn’t mean zero differences.

## Why the later comparison counted 84

On December 19 the agent compared a broader candidate with the original, again at different times. The [homelab comparison](https://github.com/Cgunst/homelab/blob/main/docs/operations-evidence.md#compare-restricted-and-privileged-collectors-fairly) counted every distinct name in **either** report. Of 84 names, 31 appeared in both: 26 statuses matched and five differed. Another 31 appeared only in the original and 22 only in the candidate. The earlier 25 counted only shared names in a narrower test.

I wanted to rule out changes between morning and evening, so I required the next measurements to overlap. On December 20 they overlapped for 17.6 seconds. The counts were the same, and the candidate had no counterpart for four observations the original marked critical. The comparison job saved the table, then failed while updating its log. The agent checked the table against both reports rather than treating the job as a success.

The December 30 scheduled run still used the original collector. Before switching, I need to know how the replacement will cover the missing checks and whether its alerts reach me.
