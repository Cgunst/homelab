# Operations and recovery index

Start with [operations](operations.md) for routine checks. The case studies below distinguish observed results from tests that still need an operator.

## Runbooks and checklists

- [Nightly GitHub backup](nightly-backup.md): compare histories without disturbing an editing checkout.
- [Operations evidence](operations-evidence.md): match a test to the change it is meant to verify.
- [Backup coverage and restore checks](backup-and-dr.md#check-coverage-then-restore-something): compare expected guests with recovery points, then isolate a test restore.
- [Maintenance readiness](backup-and-dr.md#maintenance-readiness): review dependencies, drivers and recovery evidence.
- [Power-loss troubleshooting](proxmox-ups-monitoring-and-recovery.md#troubleshooting) and [attended outage checklist](proxmox-ups-monitoring-and-recovery.md#attended-outage-test-still-required): distinguish simulations from physical tests.
- [Alert delivery](operations.md#alerting): verify the scheduled path, not just the job result.

## Background

[Decision records](decisions.md) explain why the design changed. [Lessons learned](lessons.md) pair failure symptoms with the checks that exposed them.
