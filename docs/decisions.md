# Decision records

These decisions describe the constraints at the time of each project. They are not a current inventory. The first Kubernetes prototype is historical; the current inference configuration and resolver policy are unverified here.

## 1. Internal certificate authority (CA) with a name-constrained intermediate

**Context.** Every internal service (firewall UI, hypervisor APIs, dashboards) was
serving self-signed certs. Browsers and API clients needed pinning or exemptions, and
certificate drift went unnoticed.

**Decision.** Run step-ca as an Automatic Certificate Management Environment (ACME) server on a dedicated Linux container.
The issuing intermediate is constrained to the lab's Domain Name System (DNS) namespace and address space
and cannot delegate to another CA. The private CA does not issue wildcards. Services
enroll via ACME with individual names.

**Why.** Clients that validate the constraints will reject certificates outside the
permitted namespace. That limits what the intermediate can issue. Automated renewal
reduces manual certificate handling.

**Trade-off.** The CA is a dependency for issuance and renewal. In a later isolated
restore test, the recovered CA responded successfully to its health check. That test
did not exercise a production cutover.

## 2. Separate monitoring from administration

**Decision.** Treat observation and control as separate needs. A dashboard that shows service health does not need to reconfigure the service.

**Verification.** Test an expected read and an expected denial separately. See the [credential-brokering case](https://github.com/Cgunst/ai-agent-ops/blob/main/docs/credential-brokering.md).

## 3. Supervise inference as a service

**Context.** An earlier model needed more memory than the graphics processor provided. Splitting the workload across graphics and system memory made it possible to run locally.

**Decision.** Replace an interactive session with a systemd service so startup and failure handling did not depend on an open terminal. This describes the earlier workload, not a current model recommendation.

## 4. Choose isolation by workload

**Decision.** Use Linux containers for lightweight services that can share a kernel. Use a virtual machine (VM) when the workload needs its own kernel or an appliance operating system.

**Trade-off.** Containers reduce overhead but tie kernel maintenance to the host. Device requirements can change the choice.

## 5. Private administration

**Decision.** Keep administrative services private rather than publishing each one separately.

**Trade-off.** Remote administration then depends on the access method. A recovery plan must account for losing that access.

## 6. Manage three hypervisors separately

**Decision.** When I added a third host, I kept all three Proxmox Virtual Environment installations separate. One reports a single-member cluster. The hosts don’t share a Proxmox cluster.

**Why.** I didn’t need live migration between hosts. Keeping them separate lets me manage one host without depending on the others for a vote. The [Kubernetes cluster](#14-one-kubernetes-control-plane-across-three-hosts) runs inside virtual machines and has its own voting members.

**Trade-off.** Moving a guest takes a manual step. Guest numbers can repeat, so the agent checks the source host and guest type as well as the number. Proxmox Backup Server uses [separate namespaces](backup-and-dr.md) for the same reason.

## 7. Runtime secrets with a separate identity per consumer

**Context.** Unattended services should not need shared plaintext credential files.

**Decision.** Use self-hosted Infisical and separate machine identities for the
services covered by the migration. A launcher fetches their runtime credentials;
root-owned wrappers broker specific infrastructure API requests without returning
credentials to the caller.

**Verification.** An isolated restore drill confirmed a dummy secret on the restored
copy. The restore was checked separately from production.

## 8. Kubernetes proof of concept

**Historical decision.** Test whether the prototype could be rebuilt from version control. OpenTofu created the virtual machines and applied the operating system configuration. Flux reconciled the workloads.

**Acceptance test.** The prototype was destroyed and rebuilt from the repository without manual setup. The [load-balancer fix](lessons.md#4-out-of-band-fixes-break-rebuild-from-code) illustrates why a manual correction would invalidate that test.

**Limit.** Rebuilding the prototype did not demonstrate recovery from losing its underlying host or restoring application data. It does not establish recovery of a later deployment.

## 9. One wildcard certificate instead of per-service certificates

**Context.** A per-service public certificate publishes every service name, forever, in
Certificate Transparency logs — a free enumeration of what exists.

**Decision.** Use a wildcard certificate for private service names. This keeps individual names out of that certificate's public log entry.

**Trade-off.** A shared certificate creates a common renewal dependency. Check renewal separately from service availability.

## 10. Automate certificate validation

**Decision.** Use a DNS challenge for wildcard issuance. Fetch the registrar credential at runtime rather than distributing copies with the proxy configuration.

**Trade-off.** A credential that can change zone records may grant more than the single challenge requires. Review its scope independently of the certificate request.

## 11. Private name resolution

**Historical decision.** Maintain local records alongside a signed public zone. This avoided relying on unsigned answers from a forwarded zone in the original design.

**Trade-off.** Duplicate records can drift. Read back each change and test resolution from clients. The earlier design does not establish the current resolver exceptions.

## 12. Consolidate administrative web access

**Decision.** Standardize certificate validation through a reverse proxy instead of accumulating individual trust exceptions.

**Trade-off.** A common entry point concentrates failures. Review recovery access and test each application before adding it.

## 13. Retry startup instead of failing open when the secrets manager is unreachable

**Context.** The reverse proxy cannot start without its secrets — fail-closed by
design. If its dependency is unreachable during a reboot, a one-shot start attempt
would leave the service down even after connectivity returned.

**Decision.** Keep fail-closed semantics and add self-healing retries: the service
retries its secret fetch every 30 seconds indefinitely (start-rate limiting disabled).
The proxy never runs without its secrets — it just keeps trying until the fetch
succeeds, then comes up on its own.

**Trade-off.** The service stays unavailable while the dependency is down. Test recovery after connectivity returns rather than treating the retry policy as proof.

## 14. One Kubernetes control plane across three hosts

**Decision.** I replaced the [single-host prototype](#8-kubernetes-proof-of-concept) with three control plane virtual machines, one on each physical host. Rebuilding the prototype from code worked, but losing its host would have taken every member offline. The Kubernetes state store, etcd, needs two of its three members to agree on changes. That majority is called a quorum.

### What the agent tested on December 17, 2026

- It stopped and restarted each virtual machine in turn. The remaining pair kept quorum and the Kubernetes application programming interface stayed reachable during the checks.
- When the Kubernetes service address moved to another node, all 70 connection checks succeeded. A check every second can miss a shorter interruption.
- It moved a test workload to another node and read back the same marker from the same persistent volume.
- It rebuilt one virtual machine. The replacement joined as a new member, and a new test volume had a replica on each node.

### What I traded for that design

I have three hosts to maintain, and extra replicas use storage. The test volume had three copies, but I kept two for the monitoring volumes. I wouldn’t apply the test result to every workload or treat a replica as a backup.

Stopping a virtual machine leaves the physical host and its other services running. These tests didn’t simulate a physical host failure, a shared power or network outage, or a full cluster restore after losing quorum.
