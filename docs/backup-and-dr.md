# Homelab backup and disaster recovery

The December health audit found **zero scheduled guest-backup artifacts** on the backup-capable storage it checked across two standalone Proxmox VE hosts. Proxmox Backup Server (PBS) did not yet have a datastore. This was a gap in scheduled recovery coverage, not a claim that no one had ever made a manual copy.

## Put backup ownership on the backup server

I set up a dedicated PBS datastore on a **ZFS mirror**. When the first backups from the two hosts landed in the same namespace, overlapping guest IDs collided. The hosts are not clustered, so the same ID can identify an unrelated guest on each. Separate host namespaces fixed that ambiguity. Backup monitoring now reads PBS directly: the hypervisor's storage listing did not return the namespaced backup groups.

The backup clients use a backup-only role that can write recovery points but cannot prune or delete them. PBS owns retention, pruning, garbage collection and integrity verification. That separation is ransomware-resistant against compromise of a backup client's credential: writing a bad new backup does not give the client permission to erase older points. A ZFS mirror helps with disk failure; it is not an independent second copy, and the design does not protect against compromise of the backup server itself. There is no off-site copy yet, so the design does not cover site loss.

## Check coverage, then restore something

The initial December coverage check confirmed **17 in-scope guest backup groups across two hosts**: 3 on the compute host and 14 on the services host. The coverage check looks for expected guests in their namespace rather than treating one successful job as proof that every guest has a backup. Guest-disk archives do not include host-mounted media and recordings. The Kubernetes proof of concept was deliberately outside the required VM-backup scope, with rebuild from code as its recovery plan.

I restored one container to a temporary guest and verified its configuration against the original. The restore generated a different MAC address but kept the source's static IP. A new virtual NIC identity doesn't make a clone safe to boot on the same network. Keep it isolated, change its address, or make sure the original is down before attaching it. The drill proved the archive could be restored and its configuration read back. It did not test application recovery.

## A recovery point comes before the reboot

- **Start by dependency.** The service host starts DNS first, then the certificate authority and reverse proxy, then services, and development workloads last. Confirm the effective guest configuration and check service availability after boot; a default value from a failed read is not evidence. See the [UPS monitoring and automated shutdown case study](proxmox-ups-monitoring-and-recovery.md) for the separate power-loss and restart checks.
- **Check drivers against the target kernel.** A reboot exposed missing target-kernel headers: the Coral TPU's DKMS modules hadn't been built for the new kernel, and the NVR container couldn't start. The reboot gate now requires the matching headers and installed modules for the kernel that will boot, followed by a hardware and service check after boot.
- **Give hosts an independent DNS fallback.** A host can't rely solely on a DNS guest while that guest is still starting. Host resolver fallbacks are in place; resilient client-side DNS is a separate gap.

The change gate is to verify recovery points for the agreed workload list, record deliberate exclusions, and check startup dependencies before maintenance. A successful backup task is only one piece of that decision.
