# How I decide whether an operations change worked

Three changes needed three different tests. A backup age check needs the right interval. A model request needs evidence of where it ran. Two health reports need a common observation window.

## Architecture and inventory by role

| Role | Responsibility | Evidence used for a decision |
| --- | --- | --- |
| Hypervisor node A | Hosts guests with daily backups. | Guest identity, expected frequency and latest recovery point. |
| Hypervisor node B | Hosts a guest with a weekly backup. | Its own recovery schedule, not the daily default. |
| Monitoring virtual machine | Presents service observations. | Check name, state and time of observation. |
| Local language model server | Handles selected background tasks. | Requested model, actual destination and usable output. |

These are functional labels, not a device list. The backup age check runs separately from the dashboard. A successful local test says what the check calculated, not what another system displayed.

## Set backup age limits by schedule

A weekly backup can be two days old and still be on schedule. A shared 36-hour critical limit would have marked it late for much of every week. Giving every guest a weekly limit would have hidden missed daily runs.

| Expected interval | Warning age | Critical age |
| --- | ---: | ---: |
| Daily | 26 hours | 36 hours |
| Weekly | 170 hours | 180 hours |

Both policies allow two extra hours before warning and twelve before critical. I used the same tolerance but changed the interval it follows. The agent ran 24 tests before installing the local check. The first run completed successfully and reported all 21 evaluated states healthy. That result describes one observation, not a guarantee of future recoverability.

The [nightly GitHub backup case](nightly-backup.md) explains why the receiver’s time zone matters even when the job runs on time.

## Follow a model request to its destination

Background tasks appeared to work after a model server was retired. The logs showed the hidden failure: scheduled requests tried the old destination and attempted a fallback. Title generation and conversation compression retried against the primary route. A returned title alone would not have told me which server answered.

The provider setting selected the destination. Changing just the model name would still have sent the request to the retired server. I authorized a change to both settings for those three functions, with a configuration backup and an eight-minute automatic rollback. The primary model stayed unchanged.

| Test | Acceptance evidence |
| --- | --- |
| Scheduled model selection | An isolated job selected the intended route and a test request returned the exact expected response. |
| Title generation | The result was a relevant five-word title. |
| Conversation compression | Two samples shrank while retaining both identifiers, a restriction and the next action. |

The short compression sample initially grew. After the agent adjusted only the compression settings, that sample went from 8,431 to 4,913 characters. Four staged and four live tests each made one request to the local destination without falling back. The agent then disarmed the timer.

A later scheduled check selected the model but stopped because its input had not changed. It used zero tokens. I counted that as evidence of routing, not a completed model call.

## Compare restricted and privileged collectors fairly

I kept the existing collector running while testing a restricted alternative. The first comparison used a morning report and an evening report. It could tell me which checks each one covered, but it could not establish that a difference was caused by the collector.

| Initial comparison across 84 distinct check names | Count |
| --- | ---: |
| Same status in both reports | 26 |
| Present in both, with different statuses | 5 |
| Only in the existing report | 31 |
| Only in the candidate report | 22 |

For the next comparison, I required four things:

1. Match each report to exactly one scheduled execution. Reject stale or duplicate evidence.
2. Compare actual start and finish times. The later start must precede the earlier finish. Matching schedules alone are insufficient.
3. Compare the union of check names, keeping section names when labels repeat. Distinguish a missing check from one that ran and returned an unknown result.
4. List every difference and explain how the candidate would preserve the decisions the original supported. Keep the original until the evidence supports replacement.

The first comparison justified another test, not a cutover.
