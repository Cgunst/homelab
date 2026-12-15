# Homelab architecture and operations

Two standalone Proxmox VE hosts run this practice environment behind an OPNsense firewall. Proxmox Backup Server (PBS) holds guest recovery points independently of the two hypervisors. I use the lab to practice recovery, infrastructure change control, and running an AI agent with limited access.

## Architecture

```mermaid
flowchart LR
    LAN["Home network"] --- FW["OPNsense and managed switching"]
    FW --- MAIN["Compute host: inference and Kubernetes PoC"]
    FW --- MINI["Shared services host: shared services and development"]
    MAIN -->|"Guest backups"| PBS["PBS: ZFS mirror"]
    MINI -->|"Guest backups"| PBS
```

The two Proxmox installs are not a cluster. Their guest IDs can repeat, so backups use a separate PBS namespace for each host. The Kubernetes proof of concept is a workload on one host, not hypervisor or cross-host high availability.

## Services by role

| Role | What runs it |
| --- | --- |
| Network and DNS | OPNsense provides the gateway and DHCP; Pi-hole and Unbound provide filtering and resolution. The hypervisor hosts have resolver fallbacks that do not depend on a guest being up. |
| TLS and reverse proxy | step-ca provides internal certificate issuance. Caddy routes private web services and uses a publicly trusted wildcard issued via DNS-01. Public certificate trust does not mean the services are publicly reachable. |
| Monitoring | Checkmk, a services dashboard, HTTP health probes and scheduled-job heartbeats. The health collector's read-only API replacement is at the [canary gate](https://github.com/Cgunst/ai-agent-ops/blob/main/docs/retiring-root-ssh.md). |
| Backup and recovery | Dedicated PBS with mirrored storage, per-host guest namespaces and server-side retention. Initial coverage and a container restore were verified. |
| Compute host | GPU-backed and CPU-only model inference, an embeddings service, and a Talos Kubernetes proof of concept built with OpenTofu and managed with Flux. |
| Shared services host | Home Assistant, media, UniFi network management, a Frigate NVR with Coral TPU and hardware decode, and development workloads, alongside DNS, TLS and monitoring. |
| Agent and credentials | Hermes Agent runs in an unprivileged Linux container under written work orders. Self-hosted Infisical supplies runtime credentials to covered consumers through their own machine identities. |

## Operations notes

- [Backup and disaster recovery](docs/backup-and-dr.md): coverage, a restore test, boot ordering and reboot gates.
- [Proxmox UPS monitoring and automated shutdown](docs/proxmox-ups-monitoring-and-recovery.md): host-level shutdown policy for six guests, restricted telemetry and a pending physical-outage test.
- [Decision records](docs/decisions.md), [lessons](docs/lessons.md), and [operations](docs/operations.md).
- [AI agent operations](https://github.com/Cgunst/ai-agent-ops): credential brokering, human review and approval boundaries.
