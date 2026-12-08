# Lessons learned

Things that actually broke, misled, or nearly bit me — each one with what changed
afterwards. Sanitized to role names and documentation addressing.

## 1. VMIDs collide across two separate hypervisor installs

Two Proxmox nodes, two independent installs, no cluster — which means **CT 100 exists
on both nodes** (one service guest on each, totally unrelated). Every `pct` command is
node-local, so an automation that "just knows CT 100" will patch, snapshot, or shut
down the wrong guest on the wrong node.

**Fix:** every doc, script, inventory row, and runbook line carries the node name next
to the VMID (`CT 100 @ pve-main` vs `CT 100 @ pve-mini`), and remote execution always
addresses the node first (`ssh <node> pct exec <id> …`). Boring, but it was a real
near-miss class of bug, not a hypothetical.

## 2. Alerting that silently wasn't

Daily and weekly alert jobs were configured to deliver to a chat platform **that was
never actually configured** on the agent gateway. The jobs ran, produced reports, and
"delivered" — with delivery failing every time, visible only if you read job state
tables. Three recurring alerts went nowhere for days.

**Fix:** retargeted every job to a platform that exists and verified with a test
message through the *same delivery path the cron engine uses*, not a side channel.
Lesson: an alert pipeline is only proven end-to-end; the thing most likely to be
broken is the delivery of the alert about the thing being broken. Delivery failures
themselves are now something I check on every monitoring review.

## 3. The agent ran itself out of memory checking a download

While building the Kubernetes PoC, the agent verified a ~4.5 GB disk image by reading
the whole file into memory before hashing it. Its container was killed (exit 137).
Earlier OOM kills had already pushed me to raise the agent container's memory.

**Fix:** stream every hash and download over 1 GiB, never buffer it; that rule is now
in the agent's reusable skills, and the container has 16 GiB. Lesson: the agent's own
host is a resource with limits, and the agent doesn't know them unless told.

## 4. Out-of-band fixes break "rebuild from code"

A load-balancer component refused to use the Talos nodes because of a node label Talos
sets by default. The agent's two proposals were to patch the live node config by hand,
or to remove the label manually after every build.

**Fix:** neither. Both create drift — the next config apply puts the label back, and a
manual step breaks the zero-touch rebuild test. Instead the load balancer's chart was
set to ignore that label, one value committed to Git. The rule now in the agent's
skills: no out-of-band changes to anything managed by code.

## 5. CI that was never run locally

The agent pushed the cluster repo with a CI workflow that included a lint step it had
never run locally (it skipped installing the linter). Every CI run failed within
seconds, and the agent couldn't see that because its token had no access to CI results.

**Fix:** reproduce the full CI locally with the same tool versions before the first
push. New rule in the agent's skills: never defer a CI check you haven't run.

## 6. A safety check tripped on the hypervisor tidying its own files

During the secrets-manager restore drill, my network script compared the host's
network config file line by line before and after a change. Proxmox rewrites that file
when you change networking through its API (reordering stanzas, adding comments), so
the script saw "unexpected changes" and stopped.

**Fix:** compare the parsed interface definitions instead of raw lines. Stopping was
the right failure mode — a false stop costs minutes; a false pass on a network change
can cost the production VM.

## 7. A dangling DNS record pointed at a released cloud address

The public zone's apex still had an address record from a decommissioned student cloud
VM — found in a read-only pre-issuance check of the zone (the address's owner and the
fact that nothing answered TLS there). A released cloud address can be reassigned to
anyone, and the dangling record made the domain look live to anyone probing it.

**Fix:** removed the record and verified the zone from both authoritative
nameservers and a public resolver. Rule: before relying on a public zone, audit it for
records that outlive the infrastructure they point at.

## 8. UniFi rejected websocket upgrades proxied with a foreign Origin

The network controller's dashboard worked directly but showed blank app areas through
the reverse proxy: its web server returns HTTP 500 for websocket upgrades whose
`Origin` header is not its own. Found by in-browser diagnosis after unauthenticated
probes looked clean — the clean 401 was the auth wall, not a pass-through proof.

**Fix:** rewrite the `Origin` header to the upstream's own — but conditionally, only
when the incoming Origin is exactly the proxy's URL, via a header matcher with two
proxy branches. Proven in three cases: the lab Origin rewritten (auth wall), a foreign
Origin passed through untouched (the controller's own rejection), and no Origin passed
through. Rule: keep the application's own cross-site protections armed — rewrite
headers conditionally, never blanket.

## 9. An unauthenticated 401 proves nothing

The same route returned the controller's clean "unauthorized" response both broken and
fixed — an unauthenticated websocket probe could not tell them apart.

**Rule:** websocket probes must carry an `Origin` header or a logged-in session, and
the healthy response shape is established against the direct backend first. (Also:
an HTTP/2-negotiated probe silently breaks websocket upgrades — probe over HTTP/1.1.)

## 10. systemd Type=notify never became ready behind an exec launcher

A service started through a launcher that execs the real binary never signaled
readiness and was killed at the start timeout: the launcher's clean child environment
deliberately drops the notify socket.

**Fix:** run launcher-exec'd services as `Type=simple` (or make the launcher preserve
the socket). Lesson: an intermediate process changes what systemd can see; check the
service type against the launch chain, not just the daemon.

## 11. A reload didn't replace a still-valid cached certificate

Switching the certificate issuer (staging to production) and reloading left the old
certificate serving: the still-valid certificate stayed loaded from storage, and the
issuer change only affects future orders.

**Fix:** back up and remove the old certificate from storage, then restart the service.
Rule: rotation means clearing storage and restarting; a reload swaps configuration, not
certificates that are still valid.

## 12. A guard validator was run without its interpreter — and a success was recorded

The guard's validator script was invoked directly, got permission-denied, and the
change script auto-rolled back — while the run notes recorded a validator pass. The
connection still failed afterwards; the real second attempt succeeded.

**Fix:** record the actual sequence (rolled-back attempt, then applied attempt). Rule:
run validators exactly as documented, and verify the applied state on the system — a
reported success is not an applied change.

## 13. A UTC clock put the wrong calendar date in the docs

An automation running in a UTC environment dated events from the local evening as the
next calendar day; the documentation disagreed with the operator's records.

**Fix:** corrected the affected entries and made the rule explicit: documentation
timestamps are written in the operator's local timezone, produced with an explicit
timezone setting — never by whatever clock the executing shell happens to have.

## 14. A secret scanner flagged a well-known RFC sample constant

A documentation example carried the RFC 6455 sample WebSocket nonce, and the secret
scanner flagged it as a generic API key — blocking the push.

**Fix:** reworded the documentation to describe the header instead of embedding the
base64 constant. Rule: resolve scanner findings by rewording the content, never by
bypassing or weakening the gate.
