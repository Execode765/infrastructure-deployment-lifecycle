# How Do You Turn a Managed Switch Into a Working Network?

*Infrastructure Deployment Lifecycle — Concepts Explained*

**Companion checkpoint:** [Stryker network commissioning](stryker-network-commissioning.md) · 2026-12-22. Initial switch and secure Linux remote access verified; broader qualification remains outstanding.

## 1. The big question

A switch lets wired devices communicate. A managed switch also lets an administrator inspect each connection, change settings and help diagnose failures. How can we tell that the equipment is actually working, rather than just seeing a green light?

Think of a network as a building. The switch is the hallway between rooms; the gateway is the route out of the building. The laptop is the administration workstation, and Stryker is the Linux server being brought online. The gateway still manages Internet routing and address assignment. We did not replace it with the switch.

## 2. A connected cable does not guarantee full speed

The laptop and switch were connected, but both reported only 10 Mbps and half duplex. The laptop adapter supports gigabit Ethernet.

- **Link speed** is the negotiated rate of the physical connection, not a measured download speed.
- **Full duplex** means both ends can send and receive at the same time.
- **Auto-negotiation** lets the endpoints agree on a supported mode. The Windows registry value of zero meant automatic negotiation, not that duplex was switched off.

We tried cables and eventually borrowed a known-good one from Stryker. Keeping the same laptop and switch port, the link reached 1 Gbps full duplex. That was strong evidence to suspect the cables or their connectors rather than change driver or switch settings. The replacement cable still needs its own test.

**Lesson:** Change one variable at a time. A light can indicate a connection while concealing a large performance problem.

## 3. Finding the switch versus reaching its management address

WinBox discovered the switch even when the IP connection timed out. A MAC address identifies a network interface on the local link; an IP address identifies a network-layer location. In this case the switch's factory IP configuration was on a different subnet from the laptop.

Using locally discovered MAC-based management got us into the switch. Then a DHCP client on the switch's bridge let the gateway supply an appropriate address, gateway and DNS settings.

Think of DHCP as a receptionist assigning you a room number and telling you how to find the exit. DNS is the directory that translates names into addresses. A default route tells the switch where to send traffic destined beyond its own local networks.

We verified that the laptop could reach the WinBox TCP port, then independently signed in via IP. A port test and a successful login prove different things.

## 4. Protecting the administrative entrance

During initial setup an unintended password change made the default account unusable. We still had an authenticated GUI session, so we created and tested a separate administrator rather than immediately resetting the switch. Only after that access worked did we disable the original account.

We also turned off unused management services such as Telnet and FTP, and verified that WinBox continued to work while switch Telnet and SSH port tests failed. This reduced unnecessary ways to administer the device without shutting down the switching function.

**Lesson:** Never remove your working access path until the replacement has been tested. Disabling unused services is a useful first step, not proof of total security. The Linux server's own SSH service is separate.

## 5. Making timestamps useful

The switch clock initially showed an incorrect date. We corrected the time zone and clock, then enabled NTP, which is a protocol for synchronizing time over a network. The switch reported successful synchronization with a small measured offset.

Accurate time matters because logs from multiple devices need to be compared during troubleshooting. Earlier timestamps remain unreliable even after the clock is corrected.

## 6. Using the terminal as a troubleshooting tool

| Environment | Useful command | Question answered |
| --- | --- | --- |
| Windows PowerShell | `Get-NetAdapter` | Is the adapter connected and at what rate? |
| Windows PowerShell | `Test-NetConnection` | Can I reach a particular TCP service? |
| MikroTik terminal | `/interface ethernet monitor` | What did the physical link negotiate? |
| MikroTik terminal | `/ip dhcp-client print detail` | Did the switch obtain management settings? |
| MikroTik terminal | `/ip service print` | Which administration services are enabled? |
| Ubuntu console | `ip -br address` | Which interfaces are up, and what addresses do they have? |

The [command reference](stryker-network-command-reference.md) has runnable examples, context and safety labels. These commands let us inspect the same network from different perspectives without guessing from the GUI alone.

## 7. Where we stopped — and how to start again

If rebuilding later, start by locating the equipment, checking power and labels, confirming the correct cables and interfaces, then inspecting links with automatic negotiation. Preserve an authenticated recovery path before changing accounts or addresses. Establish management access, verify time and services, and test each change independently. Use the command reference selectively rather than blindly replaying commands. Once available, a verified private backup is the preferred recovery resource for the actual site configuration.

On December 22, Stryker had a healthy cable connection but Linux wasn't requesting an IPv4 address. Enabling automatic IPv4 assignment resolved the issue, and the settings survived reboot. This was a software configuration problem, not evidence of a broken switch. The replacement cable still needs verification. Switch backup and firmware upgrades were deferred at that checkpoint and completed on December 23; see section 10.

## 8. Secure remote access

SSH is an encrypted way to administer a computer from another computer. We verified the server's identity and tested access before changing anything. A host firewall works like a door policy: approved local IPv4 traffic can reach SSH; other unsolicited inbound traffic is denied by default. A dedicated key pair allows the server to recognize the laptop while its private key stays protected by a passphrase. We tested the replacement login before removing password access, kept the recovery console, confirmed password-only access was refused and rebooted to check persistence. A short laptop alias selects the server and key automatically. It depends on the DHCP address until a stable address is reserved.

Stryker is now remotely manageable on the local network. That is not proof that every possible access path is secure or that the system is ready for unattended AI workloads. Linux updates, stable addressing and independent firewall rejection tests remain outstanding.

## 9. What this exercise taught us

Physical connectivity, address configuration, working services, secure access and documented recovery are separate milestones. A problem at one layer does not automatically mean another layer has failed. The value of this exercise was learning to use evidence from both ends of a connection, protect management access and validate each change before moving forward.

## 10. Switch maintenance — December 23, 2026

Updating a managed switch is like servicing the building's central hallway: a mistake can temporarily disconnect every room. We first recorded the working state and saved two recovery files away from the switch. A binary backup is a device-oriented configuration snapshot; an RSC export is a readable recipe for rebuilding settings. Neither is a copy of the installed operating system, and neither has been restore-tested here.

The installed software was already a long-term release, but future updates were set to the stable channel. We chose the long-term channel deliberately to favor a conservative maintenance policy, reviewed the release, and moved from 7.21.5 to 7.24.8. RouterOS is the operating system; RouterBOOT is the bootloader that starts it. We updated them separately, verified each reboot and confirmed their versions matched.

Afterward, the connected ports were active, all ports still belonged to the bridge, and a new SSH session reached Stryker. That is evidence that the local network and remote administration still worked, not proof of every service or Internet path. A second set of private recovery files captured the new configuration without overwriting the earlier set.

**Lesson:** A successful upgrade is more than a newer version number. Preserve a recovery option, choose a release intentionally, validate the real service after the change, and document what was and was not tested. The original roadmap and other pending infrastructure work remain unchanged.

See the [engineering checkpoint](stryker-network-commissioning.md#switch-maintenance-checkpoint--2026-12-23) and [commands](stryker-network-command-reference.md#l-switch-maintenance--2026-12-23).

**Build → Test → Understand → Document → Verify.**
