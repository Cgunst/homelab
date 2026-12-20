# A nightly GitHub backup that leaves the checkout alone

One of six repositories failed its nightly backup. The job tried to update a working directory before sending local commits to GitHub. Two untracked files occupied paths the incoming commits would have written. Git stopped rather than overwrite them.

The local files had the same fingerprints as the incoming versions. That helped explain the collision, but deleting them would have solved only that night’s problem. The backup job needed to answer a narrower question: **Does GitHub already contain the local commit history?**

## Compare history before moving anything

I approved a change to the affected repository’s backup step. It fetches the remote history without merging into the editing checkout. The agent tested the change and applied it after approval.

| Relationship after a successful fetch | Action | Reason |
| --- | --- | --- |
| Both tips are identical, or the remote includes the local tip | Record the history as covered. | Sending the same commits again adds nothing. |
| The local tip includes the remote tip and has newer commits | Use the existing push and disclosure checks. | The remote can advance without discarding history. |
| Each side has commits the other lacks | Stop and preserve both histories for review. | Choosing a winner would be a separate decision. |
| The fetch fails or ancestry cannot be established | Report the failure. | A stale view of the remote cannot prove coverage. |

This protects committed history only. A file that has never been committed is outside that test, even if it happens to match a file on GitHub.

## What I accepted as evidence

**Repair installed:** The agent preserved the original script, checked the candidate before applying it, read back the installed file and verified that the patch could be reversed. Five tests covered the follow-up decision logic. An early verification attempt correctly returned “not due.”

**Scheduled run pending:** Verification requires a separate acceptance test. Match the scheduled execution to the intended date and time, require successful completion, then compare the local and remote histories of all six repositories. Finally, check that the receiver recorded a success for that run. The next scheduled run had not happened at the time of this review, so I did not count it as a pass.

**Rollback:** A confirmed failure in the approved review window can trigger restoration of the saved script. The installed version must still match the reviewed change, the saved copy must match the original, and no other writer may be active. Verify the restored file against the original. If the evidence is ambiguous or either file has changed, stop for review. Rolling back the script does not rewrite repository history.

## Why a green check can still be early

The backup ran on Central time, but Healthchecks expected the same clock reading in Coordinated Universal Time. In winter, the receiver expected a check-in six hours before the job was scheduled to start. A healthy nightly schedule could produce a false alarm before the job was due.

The owner corrected the receiver’s time zone. A separate read confirmed that the next expected time matched the scheduler. The receiver also showed a success from the previous evening. It was too early to belong to the next run. I treated the time-zone correction as verified and the backup outcome as pending.

For a different timing problem, see [how backup age limits follow the recovery schedule](operations-evidence.md).
