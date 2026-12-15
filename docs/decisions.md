# Decision records

Short records of real choices in this lab.
Sanitized: role names and general descriptions rather than internal identifiers.

## 1. Internal ACME CA with a name-constrained intermediate

**Context.** Every internal service (firewall UI, hypervisor APIs, dashboards) was
serving self-signed certs. Browsers and API clients needed pinning or exemptions, and
certificate drift went unnoticed.

**Decision.** Run step-ca as an ACME server on a dedicated unprivileged LXC guest.
The issuing intermediate is constrained to the lab's DNS namespace and address space
and cannot delegate to another CA. The private CA does not issue wildcards. Services
enroll via ACME with individual names.

**Why.** Clients that validate the constraints will reject certificates outside the
permitted namespace. That limits what the intermediate can issue. Automated renewal
reduces manual certificate handling.

**Trade-off.** The CA is a dependency for issuance and renewal. In a later isolated
restore test, the recovered CA responded successfully to its health check. That test
did not exercise a production cutover.
One service (the firewall GUI) stayed on a manually issued long-lived certificate after
I assessed the ACME plugin's challenge options — the plugin could alter firewall rules
during HTTP-01, which I judged worse than a manual renewal I can monitor for expiry.

## 2. Monitoring access to the hypervisor via an auditor-scoped API token

**Context.** Checkmk and the dashboard both need hypervisor data. The simplest setup —
root credentials — would hand a monitoring VM full control of both nodes.

**Decision.** Use dedicated audit-role API tokens for hypervisor monitoring. See the
[credential-brokering design](https://github.com/Cgunst/ai-agent-ops/blob/main/docs/credential-brokering.md)
for how the separate agent collector gets limited API access.

**Why.** Read access for monitoring should not provide permission to start, stop, or
reconfigure the monitored hosts and guests.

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

**Trade-off.** Guest IDs repeat between hosts. Tooling and docs carry the host, guest
type and ID together. PBS uses [per-host namespaces](backup-and-dr.md) for the same
reason.

## 7. Runtime secrets with a separate identity per consumer

**Context.** Unattended services should not need shared plaintext credential files.

**Decision.** Use self-hosted Infisical and separate machine identities for the
services covered by the migration. A launcher fetches their runtime credentials;
root-owned wrappers broker specific infrastructure API requests without returning
credentials to the caller.

**Verification.** An isolated restore drill confirmed a dummy secret on the restored
copy. The restore was checked separately from production.

## 8. Kubernetes proof of concept: Talos, everything from code

**Context.** I wanted hands-on Kubernetes without a cluster I'd have to babysit or
rebuild by hand.

**Decision.** Three Talos Linux VMs on the compute host, all control-plane nodes that also run
workloads, so etcd quorum and the shared API address fail over for real even on one
host. OpenTofu builds the VMs and applies Talos config; Flux reconciles everything
inside the cluster from a Git repo. The agent built it under a work order with three
human gates (hypervisor access, GitHub access, sign-off).

**Why.** Talos has no SSH and no shell, so the only way to change a node is through
its API and config — which pushes everything into code. The acceptance test that
mattered: destroy the whole cluster and rebuild it from the repo with no manual steps.
That runs in about three minutes.

**Guardrails.** The work order set an explicit resource scope and a minimum free-memory
reserve. The Talos VMs get lower CPU priority than the inference containers. Raw cluster
secrets stay out of Git.

**Trade-off.** One host means no protection against losing that host. Accepted for a
PoC; spreading nodes across hosts waits on clustering them.

## 9. One wildcard certificate instead of per-service certificates

**Context.** A per-service public certificate publishes every service name, forever, in
Certificate Transparency logs — a free enumeration of what exists.

**Decision.** Issue a single Let's Encrypt wildcard for a lab subdomain and route every
service by host matcher inside one proxy site. Only the wildcard identity is ever
public; service names live only in internal DNS.

**Why.** Certificate Transparency is a public record you cannot opt out of. A wildcard
makes that public record constant while the service list stays private — and adding a
service is a config line, not a new certificate.

**Trade-off.** One certificate is one renewal dependency for every name behind it.
Mitigated by monitoring: per-name HTTPS checks catch a dead route, expiry checks catch
a stuck renewal.

## 10. DNS-01 through the registrar API, with the key held only in the secrets manager

**Context.** A wildcard requires DNS-01, which means programmatic writes to the public
DNS zone.

**Decision.** The proxy's certificate module talks to the registrar's DNS API. The API
key lives only in the secrets manager and is delivered into the proxy's process
environment at start by the launcher — never written to a file where the proxy runs
(the proxy's only credential at rest is its own bootstrap identity for the secrets
manager). API access is enabled for that one domain only.

**Why.** No challenge ports open and no manual DNS records, while the zone-editing
credential gets the same treatment as every other secret: one holder, fetched at
runtime, out of the process environment only.

**Trade-off.** A registrar API key can modify any record in the zone — registrars don't
scope keys by record type. Accepted: the secrets manager is the single holder and
rotation is a two-minute operation.

## 11. Local DNS records on both resolvers, and never a forward for the subdomain

**Context.** The public zone is DNSSEC-signed. A validating resolver that forwards the
subdomain to an internal resolver serving unsigned local data would judge every answer
bogus (SERVFAIL) — the signed parent zone proves the delegation should have signatures.

**Decision.** Publish the lab names as local records on both internal resolvers (the
filtering resolver's local DNS and the recursive resolver's host overrides) and
deliberately create no forward for the subdomain.

**Why.** Local records are answered by each resolver itself and bypass downstream
DNSSEC validation entirely, so resolution works regardless of either resolver's
validation settings — without weakening the signed public zone.

**Trade-off.** Two records per name must stay in sync; every change adds both as an
audited pair (identifier recorded, read back, resolution proven from several hosts).

## 12. Admin pages behind one LAN-only proxy, with break-glass direct access

**Context.** Each infrastructure admin UI — hypervisors, the network controller, DNS
filtering, monitoring — has its own certificate and address. Consolidation improves
consistency but concentrates the administrative path.

**Decision.** Serve the admin pages through the single LAN-only reverse proxy under the
wildcard, keep every direct address working as a break-glass path, and treat enabling
two-factor authentication on the hypervisors as the planned compensating control (a
decision to make, not yet scheduled).

**Why.** One hardened TLS entry point with strict backend certificate verification
replaces a pile of self-signed trust exceptions, while the break-glass paths keep a
proxy failure from becoming an administrative lockout.

**Trade-off.** The proxy is now part of the admin path for four services. Accepted while
it stays LAN-bound; each page gets its own risk review before joining (the firewall's
admin page waits until the service itself is prepared for a proxy in front of it).

## 13. Retry startup instead of failing open when the secrets manager is unreachable

**Context.** The reverse proxy cannot start without its secrets — fail-closed by
design. If its dependency is unreachable during a reboot, a one-shot start attempt
would leave the service down even after connectivity returned.

**Decision.** Keep fail-closed semantics and add self-healing retries: the service
retries its secret fetch every 30 seconds indefinitely (start-rate limiting disabled).
The proxy never runs without its secrets — it just keeps trying until the fetch
succeeds, then comes up on its own.

**Why.** Recovery needs no operator action and no weakened credential handling. Issued
certificates keep their full validity in storage, so recovery needs no new certificate
orders.

**Trade-off.** During the outage the proxied names are down. That is the monitoring
system's job to announce: the service check and the per-name HTTPS checks turn the
outage into an alert, not a mystery.
