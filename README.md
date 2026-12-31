# Homelab recovery and operations

A health audit found no scheduled guest backups on the storage it checked. I moved backup management to Proxmox Backup Server. On December 30, 2026, the agent checked the backup ages for 22 monitored guests across three hosts. All 22 were within their warning limits.

Start with the [backup and disaster recovery case](docs/backup-and-dr.md). It explains how duplicate guest identifiers caused a collision and why checking the backup server directly gave a better answer than reading a job status.

## What the tests established

| Decision | Evidence | Still unverified in these records |
| --- | --- | --- |
| Separate backups by source host | The agent matched groups to guests and checked backup ages. An isolated restore passed a service health check. | Recovery of every application and a switch to the restored service |
| Keep power-loss handling independent of the dashboard | [Timer, cancellation and shutdown dry run](docs/proxmox-ups-monitoring-and-recovery.md) | A physical outage and unattended recovery |
| Spread Kubernetes across three hosts | [Virtual machine outages, workload movement and replacement](docs/decisions.md#14-one-kubernetes-control-plane-across-three-hosts) | Physical host failure and full cluster recovery |

## What changed after the prototype

The [prototype](docs/decisions.md#8-kubernetes-proof-of-concept) could be rebuilt from code, but every control plane member ran on one physical host. I chose one virtual machine per host. The agent stopped each in turn, checked that a test workload kept its data after moving, and rebuilt one member. The physical hosts stayed up. The test didn’t require a full cluster restore.

## Two design questions

- [How do you establish trust in an internal certificate authority?](docs/decisions.md#1-internal-certificate-authority-ca-with-a-name-constrained-intermediate)
- [What should a dashboard be able to see but not change?](docs/decisions.md#2-separate-monitoring-from-administration)

## Where to look

- [Nightly GitHub backup repair](docs/nightly-backup.md): how the agent checked all six commit histories and matched the December 20 run to a receipt.
- [Operations evidence](docs/operations-evidence.md): age limits, local model routing and a side-by-side collector comparison.
- [Documentation index](docs/README.md): operating checks, decision records and lessons from failures.
- [AI agent operations](https://github.com/Cgunst/ai-agent-ops): how I scope work, review proposed changes and separate test results from approval.
- [Read-only camera tools](https://github.com/Cgunst/camera-readonly-mcp): a Model Context Protocol server that accepts device aliases and fixed read operations instead of arbitrary commands. It supports ONVIF and certificate-pinned HTTPS.

These are project records, not a live inventory. The prototype is historical.
