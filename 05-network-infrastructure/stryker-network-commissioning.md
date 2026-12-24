# Stryker — Network infrastructure commissioning

**Scope approved:** 2026-12-19  
**Checkpoint:** 2026-12-22 (local session; logs use UTC)  
**Status:** Initial Ubuntu network and secure remote-access commissioning passed, including reboot persistence. Switch backup and upgrade maintenance completed on 2026-12-23; broader physical/network qualification remains in progress.

## Entry baseline

The recovered Stryker desktop has been migrated to the MUSETEX Y6 chassis. Offline Ubuntu Server deployment, LVM verification and automatic UEFI warm reboot passed. A follow-up cold start after disconnecting AC and manually powering on reached Ubuntu with supplemental enclosure power and data connected. Automatic AC-loss restart and sustained operation remain unqualified. See the [Ubuntu deployment record](../04-physical-deployment/striker-rebuild/ubuntu-bare-metal-deployment.md) and [physical migration record](../04-physical-deployment/striker-rebuild/musetex-y6-migration.md).

## Acceptance criteria and evidence

| Step | Result | Status |
| --- | --- | --- |
| Physical topology | Gateway, Windows administration laptop and Stryker connected to managed switch; rack photographed with switch powered on a shelf | Partial: final cabling and mounting acceptance pending |
| Switch commissioning | MikroTik CRS310-8G+2S+IN, RouterOS 7.21.5 long-term, WinBox 4.5; bridge mode; MAC then IPv4 management verified | Initial management passed |
| Ubuntu wired network | Wired interface UP at 1 Gbps full duplex; persistent DHCPv4 and IPv6 addresses observed | Initial endpoint passed |
| Routing, DNS and service health | Switch DHCP lease, default route, DNS and NTP confirmed; Ubuntu gateway, external IPv4 and DNS resolution verified; wait-online/service audit pending | Connectivity passed |
| Security and remote administration | Named switch administrator tested; default account disabled; unused TCP services disabled; WinBox positive and Telnet/SSH negative tests | Initial switch hardening passed; Ubuntu dedicated key-only SSH and local-subnet UFW policy persisted |
| Document and verify | This checkpoint, command reference and plain-English guide; original default configuration copy reported by owner | Partial: commissioned backup and final verification pending |

## Physical link troubleshooting

- Laptop's gigabit NIC initially negotiated 10 Mbps half duplex. Windows and RouterOS agreed, and Windows Speed & Duplex showed Auto Negotiation (registry value 0, not a disabled-duplex setting).
- RouterOS offered speeds through 2.5 Gbps, but the partner advertisement only showed 10 Mbps half duplex at the failing checkpoint.
- Replacement cables from the same pack repeatedly reproduced the slow link. A cable borrowed from Stryker on the same laptop switch port produced 1 Gbps full duplex, verified by Windows and RouterOS. No registry, driver, or forced duplex changes were needed.
- The comparison supports a cable/connector problem rather than an inherent laptop or tested switch-port speed limitation. It does not establish a manufacturing root cause or certify every cable in the batch. Several suspect cables were set aside; not all were tested.
- Stryker was returned to its original connection per owner report. Replacement laptop cable is ordered; its final speed/duplex and all deployed links will be verified when it arrives. Link speed is not measured application or Internet throughput.

## Switch management and addressing

- Initial WinBox IP connection timed out; the switch was visible in neighbor discovery. MAC-based connection succeeded. The factory management subnet differed from the active gateway LAN, with no switch DHCP client, default route or DNS configured initially.
- During first terminal access the default password was inadvertently changed. An existing GUI session enabled creation of a named full-access administrator; fresh login was validated before disabling the default administrator account. The latter was marked expired and disabled. No factory reset was needed.
- Added a DHCP client on the bridge, using the gateway as DHCP server and DNS provider, with default route enabled and peer NTP disabled. A bound lease, connected route and active default route were verified. The original factory management address was retained for now.
- Windows TCP test to WinBox port 8291 succeeded; a separate authenticated IPv4 WinBox session also succeeded and was visible in active users. Gateway continues routing; the switch remains a bridge. No new VLAN, NAT or DHCP server configuration was performed.
- Management lease reservation and cleanup of the factory address are deferred until recovery access and backup are established.

## Time synchronization

The initial switch clock was incorrect. Configured the intended local time zone and corrected date/time; gateway connectivity enabled a cloud time correction. Added four public NTP pool hostnames and enabled the NTP client. The client reported synchronized, stratum 2, with a 6.806 ms point-in-time system offset. All configured names resolved; this is not independent validation of every server. Earlier log timestamps are not reliable evidence of actual event times.

## Initial service hardening

Disabled unused FTP, Telnet, HTTP, SSH and both API services; HTTPS was already disabled. WinBox remained enabled, as did relevant dynamic infrastructure services (DHCP client, discovery and NTP). Windows verification:

| Test | Observed |
| --- | --- |
| TCP 8291 (WinBox) | Success |
| TCP 23 (Telnet) | Failed as intended; ping succeeded |
| TCP 22 (switch SSH) | Failed as intended; ping succeeded |

Other disabled management services were verified in configuration, not individually port-tested. This reduces unnecessary listening services but does not establish comprehensive security, firewall policy or management-network isolation. Switch SSH is separate from Ubuntu SSH, independently commissioned on 2026-12-22.

## Ubuntu endpoint commissioning — 2026-12-22

### Network diagnosis and persistent configuration

- Startup reproduced the earlier IPv6-only condition: no IPv4 address or main IPv4 route. Netplan contained an Ethernet identity match and interface name but no DHCPv4 or static IPv4 settings. systemd-networkd reported a Realtek interface at 1 Gbps/full duplex with automatic negotiation and a MikroTik LLDP neighbor. No switch setting was changed.
- Copied the installer YAML to a .bak file; both 173-byte files were observed with root ownership and mode 600. Enabled only DHCPv4, validated with Netplan generation, applied using a timed trial and checked the lease/default route from a second local console before accepting.
- Gateway and external IPv4 pings each returned four replies, zero loss; mean latencies approximately 1.10 and 17.16 ms respectively. The external test used a mistyped but resolving hostname, proving DNS resolution and IPv4 reachability, not an HTTP redirect. Reboot restored the DHCP lease and default route; existing IPv6 addresses remained. No static IPv4 was assigned.

### Secure remote administration

- OpenSSH was already installed and socket-activated on TCP 22. Verified server ED25519 fingerprint against the laptop prompt and established initial password-based SSH. UFW was initially inactive with no user rules and IPv6 support configured.
- Staged default deny inbound/allow outbound and a single local IPv4 subnet SSH allowance. Verified staged rules, enabled UFW, checked its active policy and established a fresh independent SSH session. No broad IPv6 SSH exception was added.
- Generated a dedicated passphrase-protected ED25519 key, preserving the separate Lab 03 key. Transferred only its public key and verified authorized_keys ownership, file mode 600 and directory mode 700. Server logs confirmed matching public-key authentication.
- Created a separate early-sorted SSH configuration drop-in; left cloud-init and the original configuration intact. Syntax and effective configuration checks passed before reload: public key enabled and required, password and keyboard-interactive disabled, direct root login disabled. Key login succeeded and password-only login was refused.
- Rebooted; login without designated key failed, explicit key login succeeded. Final output verified IPv4/routing, active UFW and all five effective SSH settings. A local SSH alias was then tested successfully with the private key passphrase. Alias still depends on the DHCP lease.

### Checkpoint disposition and remaining actions

Initial endpoint networking and secure remote administration are operational and reboot-tested. Keep physical console recovery available. UFW is host-level protection, not a replacement for the planned network firewall. Off-subnet rejection, upstream exposure and IPv6 Internet reachability have not been independently tested; do not infer comprehensive security.

- Review failed units and the earlier network wait-online issue (not rechecked). Review the 60 reported pending Ubuntu updates in a separately approved maintenance activity; no updates performed.
- DHCP reservation/stable management identity and controlled firewall rejection tests remain pending.

- Replacement cable: verify negotiated link speed and duplex on both endpoints; retain suspect cables separately.
- Switch backup: user reported capturing the original default configuration; its format and restore test have not been verified. At the 2026-12-22 checkpoint, commissioned backup was deferred; superseded by the 2026-12-23 maintenance record below. Preserve an encrypted binary backup and a reviewed non-secret export off the switch; verify integrity and record recovery procedure privately.
- RouterOS and RouterBOOT updates: deferred until backup and a stable baseline are established, then require explicit approval. No update was performed at the 2026-12-22 checkpoint; superseded by the 2026-12-23 maintenance record below.
- Finalize switch management addressing and access policy only after recovery is established; review stable endpoint management addressing and outstanding network verification independently.
- No sustained/unattended operation, new hardware procurement, PKCP storage changes, or numbered Lab 04 work is authorized by this record. The original storage migration, cooling, GPU and legacy backup boundaries remain.

## Switch maintenance checkpoint — 2026-12-23

**Disposition:** RouterOS and RouterBOOT upgrades completed; switch-side inspection and end-to-end Stryker SSH reachability passed. Pre- and post-upgrade recovery files were saved off-device.

| Item | Before | After |
| --- | --- | --- |
| RouterOS | 7.21.5 (long-term release) | 7.24.8 (long-term release) |
| Configured update channel | Stable | Long-term |
| RouterBOOT | 7.21.5 | 7.24.8 |
| Free memory | 195.5 MiB | 198.4 MiB after OS reboot |
| Free storage | 18.6 MiB | 18.6 MiB after OS reboot |

- Captured baseline and verified the single installed RouterOS package. Created binary configuration backup and text configuration export before any upgrade; both copied to private off-device NVMe storage.
- Checked the stable channel (7.25.3 offered), deliberately selected long-term (7.24.8 offered), and reviewed the [vendor release announcement](https://forum.mikrotik.com/t/7-24-8-long-term-is-released/274979), including security and spanning tree fixes.
- Installed RouterOS, reconnected after its automatic reboot, confirmed the new OS version, then separately updated RouterBOOT and rebooted. Running and offered bootloader versions both reported 7.24.8.
- Post-upgrade inspection showed three active Ethernet links, all ten ports retained in the bridge, hardware offloading enabled, and both static and DHCP-assigned management addresses present. The displayed log showed an NTP clock correction, not a firmware failure.
- Owner confirmed successful SSH access to Stryker; screenshot showed an authenticated Linux shell. External Internet connectivity was not separately demonstrated after the upgrade.
- Created new binary and RSC recovery files and verified both nonempty files on private storage via owner screenshot. Neither generation has been restore-tested; full configuration comparison and independent integrity hashes were not performed.

**Remaining work:** replacement cable link validation, stable addressing, independent security tests, Ubuntu service-health and update review, external connectivity recheck, and other already scheduled work. No new topology, acquisition, or numbered lab experiment is implied. Preserve both backup generations privately; never publish raw files, credentials, serials, MACs or live addresses.

See the [maintenance commands](stryker-network-command-reference.md#l-switch-maintenance--2026-12-23) and [plain-English explanation](stryker-network-commissioning-explained.md#10-switch-maintenance--december-23-2026).

## Companion learning resources

- [Command reference — PowerShell, RouterOS and Ubuntu](stryker-network-command-reference.md)
- [Concepts explained — commissioning in plain English](stryker-network-commissioning-explained.md)

Evidence: owner-reported cabling, recovery and cold-start observations; screenshots of Windows, RouterOS and Ubuntu diagnostics. Private network addresses, MACs, SSIDs, account identifiers, credentials, raw configuration and screenshots are intentionally omitted. No further tests or live configuration changes were made by this documentation update.

**Build → Test → Understand → Document → Verify.** Evidence over assumption; one variable at a time.


## Stryker endpoint follow-up — 2026-12-23

After the switch maintenance, the physical Ubuntu server completed its own package upgrade and controlled reboot. Fresh SSH login, wired DHCP/routing, active host firewall policy, DNS/external IPv4 connectivity (four replies, zero loss), zero failed units and no remaining package upgrades were observed. See the [Ubuntu maintenance engineering record](../08-maintenance-and-troubleshooting/2026-12-23-stryker-ubuntu-maintenance.md). This supersedes the earlier endpoint connectivity and update recheck items; switch restore testing, cable qualification and broader security testing remain unverified.
