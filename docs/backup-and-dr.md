# Homelab backup and disaster recovery

The December health audit found **zero scheduled guest-backup artifacts** on the backup-capable storage it checked across two standalone Proxmox Virtual Environment (VE) hosts. Proxmox Backup Server (PBS) did not yet have a datastore. This was a gap in scheduled recovery coverage, not a claim that no one had ever made a manual copy.

## Put backup ownership on the backup server

I set up a dedicated PBS datastore on a **ZFS mirror**. When the first backups from the two hosts landed in the same namespace, overlapping guest IDs collided. The hosts are not clustered, so the same ID can identify an unrelated guest on each. Separate host namespaces fixed that ambiguity. The coverage check read PBS directly: the hypervisor's storage listing did not return the namespaced backup groups.

The backup clients use a backup-only role that can write recovery points but cannot prune or delete them. PBS owns retention, pruning, garbage collection and integrity verification. That separation is ransomware-resistant against compromise of a backup client's credential: writing a bad new backup does not give the client permission to erase older points. A ZFS mirror helps with disk failure; it is not an independent second copy, and the design does not protect against compromise of the backup server itself. The review did not establish protection against site loss.

## Check coverage, then restore something

The initial December coverage check confirmed **17 in-scope guest backup groups across two hosts**. Current job coverage is unverified here. The coverage check looks for expected guests in their namespace rather than treating one successful job as proof that every guest has a backup. Guest-disk archives exclude host-mounted data. The earlier Kubernetes proof of concept used [rebuild from code](decisions.md#8-kubernetes-proof-of-concept) instead of guest backups. That historical exclusion does not define the scope of later deployments.

I restored one container to a temporary guest and verified its configuration against the original. The restore changed the virtual adapter identity but retained the original network address. Keep it isolated, change its address, or make sure the original is down before attaching it. The drill proved the archive could be restored and its configuration read back. It did not test application recovery.

## Maintenance readiness

- **Check the recovery point.** Compare the expected workload list with the backup groups and record deliberate exclusions. A successful job can still omit a guest.
- **Start by dependency.** Check effective startup settings, then test service availability. A default value from a failed read is not evidence. The [power-loss case study](proxmox-ups-monitoring-and-recovery.md) separates shutdown tests from restart checks.
- **Check the target kernel.** Confirm matching headers and required driver modules before maintenance. Verify device and service availability afterward.
- **Check name resolution.** A host needs a way to resolve names while a guest providing that service is starting.
