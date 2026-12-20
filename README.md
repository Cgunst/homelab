# Homelab recovery and operations

A health audit found no scheduled guest backups on the storage it checked. After moving backup management to Proxmox Backup Server, the initial check confirmed **17 guest backup groups across two standalone hosts**. A test restore verified one container's configuration. It did not prove that the application could recover.

Start with the [backup and disaster recovery case](docs/backup-and-dr.md). It explains how duplicate guest identifiers caused a collision and why checking the backup server directly gave a better answer than reading a job status.

## What the tests established

| Decision | Evidence | Still unverified in these records |
| --- | --- | --- |
| Separate backup groups by source host | Initial coverage check and restored container configuration | Current coverage and application recovery |
| Keep power-loss handling independent of the dashboard | [Timer, cancellation and shutdown dry run](docs/proxmox-ups-monitoring-and-recovery.md) | A physical outage and unattended recovery |
| Make the first Kubernetes prototype reproducible | [Rebuild from version-controlled configuration](docs/decisions.md#8-kubernetes-proof-of-concept) | Full recovery after loss of quorum |

## What changed after the prototype

For the next Kubernetes deployment, I separated two questions: could the service survive losing one node, and could I replace that node? I took one virtual machine offline at a time and checked that workloads could move without losing test data. I then rebuilt one node and verified that its replacement joined the control plane and could store data again. Those results cover a single guest failure, not a physical host outage or a restore after losing quorum.

## Two design questions

- [How do you establish trust in an internal certificate authority?](docs/decisions.md#1-internal-certificate-authority-ca-with-a-name-constrained-intermediate)
- [What should a dashboard be able to see but not change?](docs/decisions.md#2-separate-monitoring-from-administration)

## Where to look

- [Nightly GitHub backup repair](docs/nightly-backup.md): why the backup stopped, what changed and when to roll back.
- [Operations evidence](docs/operations-evidence.md): age limits, local model routing and a side-by-side collector comparison.
- [Documentation index](docs/README.md): operating checks, decision records and lessons from failures.
- [AI agent operations](https://github.com/Cgunst/ai-agent-ops): how I scope work, review proposed changes and separate test results from approval.
- [Read-only camera tools](https://github.com/Cgunst/camera-readonly-mcp): a Model Context Protocol server that accepts device aliases and fixed read operations instead of arbitrary commands. It supports ONVIF and certificate-pinned HTTPS.

These are project records, not a live inventory. The prototype is historical.
