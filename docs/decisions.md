# Decision records

Short records of real choices in this lab.
Sanitized: role names instead of hostnames, documentation address space.

## 1. Internal ACME CA with a name-constrained intermediate

**Context.** Every internal service (firewall UI, hypervisor APIs, dashboards) was
serving self-signed certs. Browsers and API clients needed pinning or exemptions, and
certificate drift went unnoticed.

**Decision.** Run step-ca as an ACME server on a dedicated unprivileged LXC guest
(`ca.internal`). Keep the root CA offline-grade and issue a **constrained intermediate**:
the intermediate may only sign names under the `internal` DNS suffix and addresses in
the lab's documentation-style `10.10.0.0/16`-equivalent range, `pathlen: 0`. Wildcard
issuance is disallowed by policy. Services enroll via ACME with their own
`*.internal` name.

**Why.** Name constraints mean a leaked leaf or even a compromised ACME account can
never mint a certificate for a real internet domain — the policy limits the blast
radius cryptographically, not just procedurally. Automated renewal removes the manual
renewal treadmill.

**Trade-off.** The CA is now a critical dependency: loss stops all renewals. My backup
and restore procedure for it is still draft and untested, which I track as a known gap.
One service (the firewall GUI) stayed on a manually issued long-lived certificate after
I assessed the ACME plugin's challenge options — the plugin could alter firewall rules
during HTTP-01, which I judged worse than a manual renewal I can monitor for expiry.

## 2. Monitoring access to the hypervisor via an auditor-scoped API token

**Context.** Checkmk and the dashboard both need hypervisor data. The simplest setup —
root credentials — would hand a monitoring VM full control of both nodes.

**Decision.** Create a dedicated API user on each node with the built-in
**PVEAuditor role at `/`** (read-only), token-based, secrets stored 600 on-host and
mirrored only in protected stores.

**Why.** Monitoring is the service that gets breached first in a lot of attack paths.
Read-only at the API-role level means a compromised monitoring VM cannot start, stop,
or reconfigure anything.

## 3. Big-model inference: GPU + system-RAM expert offload behind a systemd service

**Context.** The main LLM endpoint is a Mixture-of-Experts model whose weights are far
larger than the workstation GPU's VRAM — the service loads on the order of 88 GB into a
guest with 161 GiB of RAM, keeping the hot path on GPU and the MoE experts in system RAM.

**Decision.** Run it as `systemd` service (`Restart=on-failure`, `TimeoutStartSec=0`,
`LimitMEMLOCK=infinity`, env-file for the API key) that starts at boot, replacing the
previous pattern of an interactive tmux session. `LimitMEMLOCK=infinity` is required
for pinned memory in the GPU stack inside an LXC container.

## 4. LXC for service guests, VMs where the kernel is part of the job

**Context.** Proxmox offers both. Almost everything historically went to LXC.

**Decision.** Keep single-service Linux guests (DNS, CA, inference endpoints, NVR,
media) as LXC containers — cheap, snapshot-friendly, share the host kernel. Put anything
that needs its own kernel or emulates an appliance into a KVM VM: the monitoring stack
(Docker + its own kernel expectations) and Home Assistant OS are VMs. The NVR stays a
(privileged) LXC because it needs raw device passthrough (iGPU render node, Coral TPU)
which is simpler from a container.

**Why.** Containers are the right default for overhead; the exceptions are exactly the
places where kernel isolation or device access dominate the decision.

## 5. No WAN port forwards; remote access only over the tailnet

**Context.** I want remote access to dashboards, the firewall UI, and services.

**Decision.** Zero port forwards on the WAN interface, verified read-only through the
firewall API. (The only automatic rules are OPNsense's anti-lockout rules, which are
LAN-side and unrelated to WAN exposure.) All remote access
rides a Tailscale tailnet.

**Why.** Nothing listening on the public internet is the best vulnerability
management. Every exposure decision gets made once, at the tailnet boundary, instead of
per-service.

**Trade-off.** No guest-passes-egress-from-anywhere — if the tailnet app is missing or
broken (phone swap, laptop dead), I'm locked out and need someone on-site. Accepted.

## 6. Two separate hypervisor installs, deliberately not clustered

**Context.** Two nodes, each with its own Proxmox install (distinct cluster CA
identities — discovered, not assumed).

**Decision.** Keep them unclustered: independent APIs, independent auth, guests
migrated only manually. Every operational doc must name the node with any VMID.

**Why.** A cluster joins failure domains (quorum, shared auth, correlated updates).
The two nodes don't need live migration; the workload fits each node.

**Trade-off.** VMIDs collide between nodes — CT 100 exists on **both** — which has
already caused near-miss automation mistakes, so tooling and docs carry the node name
everywhere (see [lessons.md](lessons.md)).

## 7. Secrets manager on a separate, off-site host

**Context.** The automation agent was being handed credentials in clear text, which is
the opposite of what unattended work needs. I wanted a self-hosted secrets manager the
agent fetches from at run time instead.

**Decision.** Run Infisical (self-hosted) as a VM on a third Proxmox node at a
different site, reached only over the tailnet — not on either home node.

**Why.** The agent has privileged access to both home nodes. A secrets manager on a
host the agent can administer protects nothing from the agent's own mistakes, so
placement follows the agent's privileges, not just which box has spare RAM. Being
off-site also takes it out of the home failure domain.

**Proof, not assumption.** Before trusting it, I ran a restore drill: restored a backup
of the VM as a clone, moved the clone and a jump box onto an isolated bridge with no
uplink, signed in, and confirmed a dummy test secret matched. Firewall packet counters
(not just the web page loading) proved the traffic reached the clone, not production.
Production's config hash was checked unchanged at every step, then everything was
rolled back.

**Status.** Deployed and drilled. Wiring the agent to it and moving real credentials
in are the next work order.

## 8. Kubernetes proof of concept: Talos, everything from code

**Context.** I wanted hands-on Kubernetes without a cluster I'd have to babysit or
rebuild by hand.

**Decision.** Three Talos Linux VMs on pve-main, all control-plane nodes that also run
workloads, so etcd quorum and the shared API address fail over for real even on one
host. OpenTofu builds the VMs and applies Talos config; Flux reconciles everything
inside the cluster from a Git repo. The agent built it under a work order with three
human gates (hypervisor access, GitHub access, sign-off).

**Why.** Talos has no SSH and no shell, so the only way to change a node is through
its API and config — which pushes everything into code. The acceptance test that
mattered: destroy the whole cluster and rebuild it from the repo with no manual steps.
That runs in about three minutes.

**Guardrails.** The agent's hypervisor token is scoped to one resource pool and a fixed
VMID range; it must stop if host free RAM would drop below a set floor. The Talos VMs
get lower CPU priority than the inference containers on the same host. Cluster secrets
stay outside the repo; anything that must be in Git is SOPS-encrypted.

**Trade-off.** One host means no protection against losing that host. Accepted for a
PoC; spreading nodes across hosts waits on clustering them.
