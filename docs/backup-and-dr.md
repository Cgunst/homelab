# Homelab backup and disaster recovery

The December health audit found **zero scheduled guest-backup artifacts** on the backup-capable storage it checked across two standalone Proxmox Virtual Environment (VE) hosts. Proxmox Backup Server (PBS) did not yet have a datastore. This was a gap in scheduled recovery coverage, not a claim that no one had ever made a manual copy.

## Put backup ownership on the backup server

I set up a dedicated datastore on a **ZFS mirror**. When two hosts sent backups to the same namespace, their guest numbers collided. The hosts don’t share a Proxmox cluster, so the same number can identify a different guest on each. I gave each host its own namespace. The agent checked the backup server directly because the hypervisor’s storage list didn’t show those groups.

The backup clients use a backup-only role that can write recovery points but cannot prune or delete them. PBS owns retention, pruning, garbage collection and integrity verification. That separation is ransomware-resistant against compromise of a backup client's credential: writing a bad new backup does not give the client permission to erase older points. A ZFS mirror helps with disk failure; it is not an independent second copy, and the design does not protect against compromise of the backup server itself. The review did not establish protection against site loss.

## Check coverage, then restore something

The initial December coverage check confirmed **17 in-scope guest backup groups across two hosts**. I wanted to know whether the backups were recent enough for each guest’s schedule, not just whether a group existed.

On December 30, 2026, the agent matched **22 monitored guests across three hosts** to nonempty groups on the backup server. It checked each source host, guest type and guest number. All 22 were below their [warning ages](operations-evidence.md#set-backup-age-limits-by-schedule) at the morning check. The monitor checks a defined list. It doesn’t discover every guest or test the data inside an archive.

Guest-disk archives exclude host-mounted data. The [Kubernetes prototype](decisions.md#8-kubernetes-proof-of-concept) used rebuilds from code instead of guest backups. That earlier choice doesn’t define the backup scope of the [three-host design](decisions.md#14-one-kubernetes-control-plane-across-three-hosts).

## What the restores proved

On December 7, a separate drill used a manual backup of the certificate authority. The restored service loaded its configuration and answered a local health check in isolation. The test didn’t cover issuing a certificate or switching clients to the restored service.

On December 11, the agent restored a container and compared its configuration with the original. The virtual adapter identity changed, but the network address didn’t. That’s why I keep a test copy isolated. This drill verified configuration, not application recovery.

## Test the warning and the receiver separately

The agent used sample data to test the daily warning at 26 hours and the critical state at 36 hours. A missing backup group also triggered an alert in that test.

On December 24, the agent sent a controlled failure and then a recovery signal. Healthchecks showed the check down and then clear. That verified the receiver without waiting for a backup to go stale. I don’t have evidence that a notification reached a person.

## Maintenance readiness

- **Check the recovery point.** Compare the expected workload list with the backup groups and record deliberate exclusions. A successful job can still omit a guest.
- **Start by dependency.** Check effective startup settings, then test service availability. A default value from a failed read is not evidence. The [power-loss case study](proxmox-ups-monitoring-and-recovery.md) separates shutdown tests from restart checks.
- **Check the target kernel.** Confirm matching headers and required driver modules before maintenance. Verify device and service availability afterward.
- **Check name resolution.** A host needs a way to resolve names while a guest providing that service is starting.
