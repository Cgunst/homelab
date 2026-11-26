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
