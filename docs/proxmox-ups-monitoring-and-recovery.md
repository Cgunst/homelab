# Proxmox UPS monitoring and automated shutdown

I configured a remote Proxmox VE homelab server to request a graceful shutdown after five continuous minutes on UPS battery power. It runs three VMs and three Linux containers, including the UPS dashboard. I kept the shutdown logic on the Debian host so it doesn't depend on the dashboard container or the LAN.

**Validation status:** Live telemetry and firewall filtering were verified. I exercised a short test timer, simulated power restoration, ran a non-actuating shutdown dry run and read back the firmware recovery setting. A controlled power outage has not yet verified guest shutdown, UPS output cycling or unattended recovery.

## Keep shutdown local and limit dashboard access

```mermaid
flowchart TD
    UPS["USB-connected UPS"] -->|"USB HID"| DRIVER["usbhid-ups driver"]
    DRIVER --> NUT["Loopback-only NUT server"]
    NUT --> MON["upsmon and upssched"]
    MON --> HANDLER["Timed shutdown handler"]
    HANDLER -->|"Shutdown request"| PVE["Proxmox guest and host shutdown"]
    DASH["PeaNUT dashboard in unprivileged LXC"] -->|"TCP 3493"| FW["nftables source allowlist"]
    FW --> PROXY["systemd socket proxy"]
    PROXY --> NUT
```

Network UPS Tools (NUT) listens on loopback. A separate systemd socket proxies approved LAN queries, with the dedicated nftables ruleset loaded before the listener opens. I added the dashboard path without restarting the USB driver or changing remote administration access. PeaNUT reads telemetry without the privileged credentials used by the local shutdown monitor. I allowed the dashboard, reserved access for a second monitoring client and tested denial from an unlisted container.

## Set the shutdown budget and audit recovery

1. When the UPS switches to battery, `upssched` starts a 300-second timer. If utility power returns before expiry, NUT cancels the timer.
2. At expiry, the Bash handler queries the UPS again and requests shutdown only if the unit still reports that it's on battery. If the status is unreadable, the handler logs it and skips the timed request. NUT's native critical-battery monitoring remains active independently of the timer.
3. I configured startup order, automatic startup and individual shutdown timeouts for all six guests. The UPS estimated **19 minutes** at full charge. Subtracting the five-minute delay and nine minutes of guest timeouts, if consumed sequentially, leaves about five minutes for host shutdown and uncertainty. That's a planning estimate, not a measured shutdown margin. Battery age, workload and discharge behavior can change it.
4. I read the server's firmware settings through Linux's `think_lmi` interface. **After Power Loss** was already set to **Power On**, keyboardless operation was enabled and no firmware change was pending. That setting only helps if the server actually loses and regains AC input. If utility power returns during shutdown and the UPS keeps its output energized, the host could stay off. I still need to test that case separately.

## Troubleshooting

| Symptom | Evidence | Resolution |
| --- | --- | --- |
| NUT listed the UPS, but the driver kept failing | The systemd journal reported insufficient HID permissions; the USB device belonged to the root group. | I reapplied the packaged udev rules to the matching device. Its group changed to `nut`, the driver started and live readings appeared. |
| PeaNUT's container had a network address but no web listener | The kernel recorded an out-of-memory (OOM) kill at the container's 512 MiB limit. The build directory and systemd unit were missing. | I temporarily allocated 4 GiB and two cores, resumed the build in place and registered the service. I then reduced the running container to 1 GiB and one core. |
| PeaNUT showed UPS load as unavailable | The local NUT query also lacked the load variable. | I kept the working USB driver and documented the missing metric. Charge and estimated runtime were still available. |

## Validation evidence

| Check | Observed result |
| --- | --- |
| Live local and remote telemetry | The dashboard matched the host's online status, 100% charge and 1,140-second runtime estimate. |
| Allowed client | The dashboard container returned `OL` (online). The nftables accept counter rose from 107 to 115 packets during the test. |
| Unlisted client | The connection timed out after five seconds. The drop counter rose from zero to five packets. |
| Scheduler simulation | A separate 10-second test timer logged expiry. Simulated restoration after three seconds produced no expiry entry, consistent with cancellation. |
| Shutdown dry run | The controller selected the intended USB driver in test mode. No power command was sent. |

## Attended outage test still required

- [ ] Confirm battery service history, backups, maintenance coverage and access for local recovery.
- [ ] Verify that utility power returning during a brief outage cancels the configured timer and leaves the guests running.
- [ ] During a sustained outage, measure shutdown duration and remaining battery runtime. After restart, check the previous boot's logs for guest timeouts or forced stops.
- [ ] Verify that UPS output cycles, the host starts without intervention and required applications respond after power returns.
- [ ] Repeat with utility power returning during shutdown and check whether the host recovers without intervention.
- [ ] After recovery, recheck the dashboard and confirm the firewall still denies an unlisted client.
