# Operations

Use these checks alongside the [recovery checklists](README.md). They describe how to verify a service, not its live status.

## Monitoring

- The services dashboard is a view, not an availability test. Where an integration couldn't use a narrow read credential, the tile was removed rather than granting wider access.
- Check both the user-facing secure web route and the service behind it. Check certificate expiry and actual renewal; the first catches an expired certificate, the second catches a stuck renewer before expiry.
- Track accepted gaps as gaps. A failed or incomplete observation should not turn into green status. See the [health collector migration](https://github.com/Cgunst/ai-agent-ops/blob/main/docs/retiring-root-ssh.md) for the regression test and the verification sequence.
- Keep uninterruptible power supply (UPS) shutdown decisions on the host so a dashboard outage does not stop local monitoring. The [UPS case study](proxmox-ups-monitoring-and-recovery.md) covers timer validation and the unverified outage test.

## Alerting

- Test the same notification path the schedule uses, then read back the first scheduled run. See [Alerting that silently wasn't](lessons.md#2-alerting-that-silently-wasnt).
- Review the job exit state and delivery state separately. A successful report does not prove that anyone received it.

## Backups and maintenance

Use the [backup and disaster recovery case study](backup-and-dr.md) for initial coverage, retention ownership, the container restore test and the reboot gates. Application-level copies and Kubernetes rebuild assets serve different needs from Proxmox Backup Server guest archives. A mirror, a passing job and a tested restore are three separate pieces of evidence.
