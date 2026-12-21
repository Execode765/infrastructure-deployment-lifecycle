# Stryker — Network commissioning command reference

**Checkpoint:** 2026-12-20 · Companion to the [engineering record](stryker-network-commissioning.md).

A study and recovery reference, **not a script to execute all at once**. Run one command at a time in the correct environment. Read the result before deciding what to change. Commands are selected from the session; pending checks are explicitly identified.

| Label | Meaning |
| --- | --- |
| READ | Inspect current configuration or state |
| TEST | Verify expected behavior |
| CHANGE | Alters settings; confirm prerequisites and recovery access |
| PENDING | Not yet performed at this checkpoint |

All device addresses, account names, secrets, MACs and private outputs are omitted. Placeholders require locally verified values. Do not publish command outputs unreviewed.

## A. Windows PowerShell — laptop diagnostics

**[READ]** Inspect the physical adapter, not the VirtualBox host-only adapter.

```powershell
Get-NetAdapter | Format-Table Name, InterfaceDescription, Status, LinkSpeed
Get-NetAdapter -Name "Ethernet"
Get-NetAdapterAdvancedProperty -Name "Ethernet" -DisplayName "*Duplex*"
Get-NetIPConfiguration -InterfaceAlias "Ethernet" -Detailed
```

- `Get-NetAdapter`: link status, negotiated speed, and adapter identity. The adapter name may differ on another PC.
- `Get-NetAdapterAdvancedProperty`: driver setting for speed/duplex. Here `Auto Negotiation` (registry value 0) was correct; do not change it to 1.
- `Get-NetIPConfiguration`: addresses, gateway, DNS and DHCP status. Its output contains private identifiers.
- The pipe `|` passes objects into the next command; `Format-Table` makes selected fields readable.

**Observed:** Laptop link improved from 10 Mbps to 1 Gbps after a known-good cable substitution. The link rate is not a throughput benchmark.

**[TEST]** Verify transport reachability after identifying the current management address locally.

```powershell
$SwitchIP = Read-Host "Enter verified switch management IPv4 address"
Test-NetConnection -ComputerName $SwitchIP -Port 8291
Test-NetConnection -ComputerName $SwitchIP -Port 23
Test-NetConnection -ComputerName $SwitchIP -Port 22
```

The variable avoids embedding a real address in documentation. Expected after hardening: WinBox 8291 succeeds; Telnet 23 and switch SSH 22 fail. A successful ping does not establish TCP reachability, and a successful TCP test is not authentication. Verify a fresh WinBox login separately.

## B. RouterOS — physical link and administrator access

Run in **WinBox → New Terminal**, not a Windows or Ubuntu shell. First establish authenticated management access. If IP access is unavailable, locally discovered MAC-based WinBox can provide a recovery path when permitted.

**[READ/TEST]**

```routeros
/interface ethernet monitor ether2 once
/user print
/user active print
```

Replace the interface name with the actual test port. Monitor reports status, negotiated rate, full duplex, local and peer advertisement. `once` returns a single sample. The user commands list configured accounts and active sessions.

**[CHANGE]** After creating a named full-access administrator through the GUI, storing its secret securely, and independently validating a fresh login, keep that session open. Only then disable the known factory account, if present:

```routeros
/user disable [find name="admin"]
/user print
```

The `find` expression selects the default account by name; `X` indicates disabled. Do not disable the account you are relying on. The original accidental password change was recovered using a still-authenticated GUI session, not a factory reset. Do not copy passwords into terminal history or public documentation.

## C. RouterOS — management IPv4, routing and DNS

**[READ]** Inspect first:

```routeros
/ip address print
/ip dhcp-client print detail
/ip route print
/ip dns print
```

These reveal the switch's addresses, DHCP lease, routes and name resolution settings. The original factory management address was not in the gateway's LAN and there was no DHCP client/default route.

**[CHANGE]** Only if the switch is already acting as a bridge behind the intended gateway, the bridge name is verified, no existing client is configured there, and a recovery session is available:

```routeros
/ip dhcp-client add interface=bridge disabled=no add-default-route=yes use-peer-dns=yes use-peer-ntp=no
```

This requests a management address for the switch itself, obtains a default route and DNS from the gateway, and leaves NTP independently configured. It does not create a DHCP server for clients. Do not repeat the add command if a client already exists.

**[TEST]** Re-run the four inspection commands; expect DHCP status bound, an active default route and DNS learned from the gateway. Verify TCP 8291 and a fresh IP WinBox login from the laptop. Keep the factory address until backup and management-address decisions are approved.

## D. RouterOS — local clock and NTP

**[READ]**

```routeros
/system clock print
/system ntp client print
/system ntp client servers print detail
```

**[CHANGE]** Set the local time zone only after confirming the desired IANA name. The following is a template, not a literal command to paste:

```routeros
/system clock set time-zone-autodetect=no time-zone-name=<IANA_TIME_ZONE>
/system clock set date=<YYYY-MM-DD>
/system clock set time=<HH:MM:SS>
```

Manual date/time adjustment was used as an initial correction in this session; do not override an already correctly synchronized clock unnecessarily.

Check existing NTP servers first. With a working route and DNS, add only missing desired pool entries:

```routeros
/system ntp client servers add address=0.pool.ntp.org
/system ntp client servers add address=1.pool.ntp.org
/system ntp client servers add address=2.pool.ntp.org
/system ntp client servers add address=3.pool.ntp.org
/system ntp client set enabled=yes
```

**[TEST]** Repeat the three read commands. Expect `status: synchronized`, a selected source and reasonable offset; a resolved hostname alone does not prove synchronization.

## E. RouterOS — reduce unused administrative services

**[READ]** `/ip service print` lists enabled, disabled and dynamic services.

**[CHANGE]** Session-specific policy: WinBox retained, these access methods were not needed. Reassess if SSH or APIs become operational requirements. Confirm current WinBox and recovery access first; never disable your only management path.

```routeros
/ip service disable telnet,ftp,www,api,api-ssl,ssh
/ip service print
```

**[TEST]** Look for the X flag; repeat PowerShell tests in A. Do not disable dynamic DHCP/NTP/discovery entries as if they were unused login services. This is not a complete firewall or management-access policy.

## F. Ubuntu local console — wired endpoint

**[READ]** Executed:

```bash
ip -br address
```

Brief interface state and addresses; `-br` means brief. The wired interface was UP with IPv6 but no IPv4. UP alone does not establish routing or Internet connectivity.

**[READ/PENDING]** Next diagnostic checks (not executed yet):

```bash
sudo netplan get
networkctl status
ip -4 route
ip -6 route
resolvectl status
systemctl --failed
```

These inspect network configuration, link management, IPv4 and IPv6 routes, DNS and service health. Inspect locally; no Netplan edits, SSH activation, masking or OS updates until diagnostics and approved next steps. Do not assume missing IPv4 is a cable or DHCP failure without evidence.

## G. Recovery checkpoint — pending, not a completed backup

Retain current authenticated access. If a link drops during a cable swap, reconnect using the verified management path. An encrypted binary switch backup and separately reviewed non-secret text export are planned, with a verified off-switch copy and integrity record. Backup/restore commands and upgrade procedures are intentionally deferred to the dedicated backup step, not part of this executed command list. No raw exports or backups belong in this public repository.

**Build → Test → Understand → Document → Verify.**
