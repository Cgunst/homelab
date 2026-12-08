# Homelab — architecture and decisions

A two-node Proxmox VE lab behind an OPNsense firewall, used as a real operations
environment: services that have to stay up, monitored, patched on a defined process,
and documented well enough to hand over. This repo describes the architecture, the
decisions behind it, the lessons from things that broke, and operations.

All addresses here are documentation ranges (RFC 5737 / generic example space), and
hosts are named by role, not by hostname.

## What the lab is for

- Practice network and systems administration end to end: virtualization, firewalling,
  DNS, PKI, monitoring, backups, patch management.

- Operate an AI agent under change control (see the companion `ai-agent-ops` repo).

## Architecture

```mermaid
flowchart TB
    ISP[ISP / WAN] --> FW[OPNsense firewall<br/>no WAN port forwards]
    FW --> SW[Managed PoE switch]
    TS[Tailscale<br/>remote access only] --- FW
    SW --> N1[Proxmox node pve-main<br/>20-core Xeon, 251 GiB RAM, AMD workstation GPU]
    SW --> N2[Proxmox node pve-mini<br/>8-core Ryzen, 62 GiB RAM, iGPU + Coral TPU]
    subgraph G1 [guests on pve-main]
        LLM1[LLM endpoint, GPU<br/>main inference]

        EMB[embeddings endpoint]
        GENAI[CPU-only LLM endpoint<br/>NVR event descriptions]
        K8S[Kubernetes PoC<br/>3 × Talos control-plane VMs]
    end
    subgraph G2 [guests on pve-mini]
        NVR[NVR — object detection<br/>Coral TPU + iGPU]
        DNS[DNS: Pi-hole + Unbound]
        CA[internal ACME CA — step-ca]
        RP[reverse proxy — Caddy<br/>one wildcard HTTPS site,<br/>per-service matchers, LAN-only bind]
        MON[monitoring VM — Checkmk + dashboard]
        AGENT[automation/agent container]
        HOME[home automation VM]
        MEDIA[media server]
        WLC[wireless controller]
    end
    N1 --- G1
    N2 --- G2
    TS --- OFF[Off-site Proxmox node<br/>separate site, tailnet only]
    subgraph G3 [guests off-site]
        SEC[secrets manager — Infisical]
        JUMP[jump box VM]
    end
    OFF --- G3

```

The home LAN does not currently use VLAN segmentation. Intrusion detection is
disabled; segmentation and further network work remain in progress.

## Hardware summary (generic)

| Node | CPU | RAM | Accelerators | Storage | Role |
|---|---|---|---|---|---|
| pve-main | 20-core Xeon (E5 v4-class) | 251 GiB | AMD workstation GPU (Radeon-class), display-only Quadro | LVM-thin | GPU inference guests, Kubernetes PoC |
| pve-mini | 8-core Ryzen U-series | 62 GiB | AMD iGPU + Google Coral Edge TPU (PCIe) | ZFS | most services, NVR, monitoring, agent |
| off-site | — | — | — | — | secrets manager + jump box, separate failure domain |

Plus: OPNsense on a small x86 box, a managed PoE+ switch, and a second switch.

## Services by role

| Role | What runs it | Notes |
|---|---|---|
| Firewall / gateway / DHCP | OPNsense | LAN bridge, single NAT, dnsmasq DHCP, zero WAN port forwards |
| DNS chain | Pi-hole → Unbound (DoT upstream) | split DNS: internal-only records on both resolvers; the public zone carries DNSSEC and CAA |
| Virtualization | Proxmox VE on both nodes | separate installs; not clustered |
| PKI | step-ca as an internal ACME server, plus a publicly trusted Let's Encrypt wildcard for a lab subdomain via DNS-01 | private CA for internal names; the registrar API key is held only in the secrets manager |
| Reverse proxy | Caddy in an unprivileged container | LAN-only bind; per-service host matchers inside one wildcard site; default 403 for anything unmatched; strict backend certificate verification (homelab CA, or a pinned leaf for the one self-signed backend); HSTS; HTTP→HTTPS redirect |
| Monitoring | Checkmk + dashboard in Docker on a dedicated VM | PVE API tokens scoped to an auditor role, SNMPv3 to the switch; per-collector machine identities; certificate and HTTPS checks for every proxied name |
| Media | open-source media server | iGPU transcode |
| Home automation | Home Assistant OS VM | USB radio passthrough |
| Wireless | UniFi controller guest + APs | |
| LLM inference | llama.cpp-class servers in LXC; main endpoint on GPU via a loader that puts MoE experts in system RAM; a separate CPU-only endpoint serves the NVR so it never contends with the GPU | fully local |
| Automation agent | Hermes agent in an unprivileged LXC (16 GiB) | writes most of the lab docs; operates under work orders; local model by default, cloud models available for harder work |
| Secrets manager | self-hosted Infisical on a VM at the off-site node | deployed and restore-drilled; credential migration done for every MCP server, monitoring collector and the reverse proxy — each uses its own machine identity, and a small launcher fetches its secrets into process memory at start. The only credential at rest for each is its own owner-readable bootstrap identity; the last legacy credential files are being retired |
| Kubernetes (proof of concept) | 3-node Talos Linux cluster on pve-main, built with OpenTofu, managed by Flux GitOps | rebuildable from the repo with no manual steps; still a PoC, no production workloads |

## Remote access

No services are exposed to the internet. Remote access rides a Tailscale tailnet; the
firewall has zero WAN port forwards (verified through the API). The only automatic
rules are OPNsense's anti-lockout rules, which sit on the LAN interface and keep the
management UI reachable from inside — nothing on WAN.

## Docs in this repo

- [docs/decisions.md](docs/decisions.md) — decision records.
- [docs/lessons.md](docs/lessons.md) — real failures and fixes.
- [docs/operations.md](docs/operations.md) — operations documentation.

Last updated: December 7, 2026.
