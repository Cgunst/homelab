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

## 6. Two separate hypervisor installs, deliberately not clustered

**Context.** Two nodes, each with its own Proxmox install (distinct cluster CA
identities — discovered, not assumed).

**Decision.** Keep them unclustered: independent APIs, independent auth, guests
migrated only manually. Every operational doc must name the node with any guest identifier.

**Why.** A cluster joins failure domains (quorum, shared auth, correlated updates).
The two nodes don't need live migration; the workload fits each node.

**Trade-off.** Guest IDs repeat between hosts. Tooling and docs carry the host, guest
type and ID together. Proxmox Backup Server uses [per-host namespaces](backup-and-dr.md) for the same
reason.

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
