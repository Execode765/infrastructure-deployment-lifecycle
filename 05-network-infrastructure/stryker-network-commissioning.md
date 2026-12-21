# Stryker — Network infrastructure commissioning

**Scope approved:** 2026-12-19  
**Checkpoint:** 2026-12-20 (local session)  
**Status:** In progress — management and initial switch hardening verified; Ubuntu IPv4, backup and final link verification outstanding.

## Entry baseline

The recovered Stryker desktop has been migrated to the MUSETEX Y6 chassis. Offline Ubuntu Server deployment, LVM verification and automatic UEFI warm reboot passed. A follow-up cold start after disconnecting AC and manually powering on reached Ubuntu with supplemental enclosure power and data connected. Automatic AC-loss restart and sustained operation remain unqualified. See the [Ubuntu deployment record](../04-physical-deployment/striker-rebuild/ubuntu-bare-metal-deployment.md) and [physical migration record](../04-physical-deployment/striker-rebuild/musetex-y6-migration.md).

## Acceptance criteria and evidence

| Step | Result | Status |
| --- | --- | --- |
| Physical topology | Gateway, Windows administration laptop and Stryker connected to managed switch; rack photographed with switch powered on a shelf | Partial: final cabling and mounting acceptance pending |
| Switch commissioning | MikroTik CRS310-8G+2S+IN, RouterOS 7.21.5 long-term, WinBox 4.5; bridge mode; MAC then IPv4 management verified | Initial management passed |
| Ubuntu wired network | Console shows wired interface UP with IPv6; no IPv4 shown | Partial |
| Routing, DNS and service health | Switch DHCP lease, default route, DNS and NTP confirmed; Ubuntu equivalents and wait-online not rechecked | Partial |
| Security and remote administration | Named switch administrator tested; default account disabled; unused TCP services disabled; WinBox positive and Telnet/SSH negative tests | Initial switch hardening passed; Ubuntu SSH and management access policy pending |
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

Other disabled management services were verified in configuration, not individually port-tested. This reduces unnecessary listening services but does not establish comprehensive security, firewall policy or management-network isolation. Switch SSH is separate from Ubuntu SSH, which has not yet been tested.

## Ubuntu endpoint and remaining actions

The local console on Ubuntu Server 26.04.1 LTS showed a wired interface UP with global and link-local IPv6 but no IPv4 address using `ip -br address`. IPv4 DHCP configuration, routing, DNS, end-to-end connectivity, wait-online and SSH remain unverified. Diagnose with read-only checks before making changes; do not assume the cause of missing IPv4.

- Replacement cable: verify negotiated link speed and duplex on both endpoints; retain suspect cables separately.
- Switch backup: user reported capturing the original default configuration; its format and restore test have not been verified. Commissioned backup is deferred until dedicated storage arrives. Preserve an encrypted binary backup and a reviewed non-secret export off the switch; verify integrity and record recovery procedure privately.
- RouterOS and RouterBOOT updates: deferred until backup and a stable baseline are established, then require explicit approval. No update performed. The displayed available release was not independently reviewed.
- Finalize switch management addressing and access policy only after recovery is established; verify Ubuntu networking and SSH independently.
- No sustained/unattended operation, new hardware procurement, PKCP storage changes, or numbered Lab 04 work is authorized by this record. The original storage migration, cooling, GPU and legacy backup boundaries remain.

## Companion learning resources

- [Command reference — PowerShell, RouterOS and Ubuntu](stryker-network-command-reference.md)
- [Concepts explained — commissioning in plain English](stryker-network-commissioning-explained.md)

Evidence: owner-reported cabling, recovery and cold-start observations; screenshots of Windows, RouterOS and Ubuntu diagnostics. Private network addresses, MACs, SSIDs, account identifiers, credentials, raw configuration and screenshots are intentionally omitted. No further tests or live configuration changes were made by this documentation update.

**Build → Test → Understand → Document → Verify.** Evidence over assumption; one variable at a time.
