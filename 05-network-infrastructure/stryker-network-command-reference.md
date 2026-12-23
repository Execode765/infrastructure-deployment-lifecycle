# Stryker — Network commissioning command reference

**Checkpoint:** 2026-12-22 · Companion to the [engineering record](stryker-network-commissioning.md).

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

## F. Ubuntu local console — IPv4 diagnosis and correction

**[READ]** Replace placeholders locally, not literally.

```bash
ip -br addr
ip route
sudo netplan get
sudo ls -lah /etc/netplan/
networkctl status <INTERFACE>
```

Netplan lacked DHCPv4; link was healthy. After verifying the actual filename and recovery console:

**[CHANGE]**
```bash
sudo cp -a /etc/netplan/00-installer-config.yaml /etc/netplan/00-installer-config.yaml.bak
sudo ls -lah /etc/netplan/
sudo netplan set ethernets.<INTERFACE>.dhcp4=true
sudo netplan get
sudo netplan generate
sudo netplan try --timeout 300
```

The backup was 173 bytes with mode 600; .bak is not active YAML. During the timed trial use a second local console to inspect addresses and routes before accepting. On failure verify rollback runtime and disk state; restore the backup as needed before reboot.

**[TEST]**
```bash
ping -c 4 <GATEWAY_IPV4>
ping -4 -c 4 google.com
sudo reboot
# After login:
ip -br addr
ip route
```

The actual external test used a mistyped but resolving hostname; zero packet loss in both tests. IPv4 and routing restored at reboot. **[PENDING]** Separately review IPv6 routes, DNS settings, failed units and wait-online; no IPv6 Internet qualification claimed.

## G. SSH and host firewall

**[READ]** On Ubuntu:

```bash
systemctl status ssh.socket ssh.service --no-pager
sudo ufw status
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
sudo ufw show added
grep '^IPV6=' /etc/default/ufw
```

OpenSSH socket was already listening. From Windows PowerShell, set verified values locally and compare the host fingerprint before accepting.

```powershell
$ServerIP = Read-Host "Verified server IPv4"
$RemoteUser = Read-Host "Verified Linux user"
ssh -4 "$RemoteUser@$ServerIP"
```

**[READ/TEST]** On server: `hostname`, `whoami`, `echo "$SSH_CONNECTION"`.

**[CHANGE]** Preserve physical console and authenticated session. Replace subnet placeholder locally.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from <LOCAL_IPV4_CIDR> to any port 22 proto tcp
sudo ufw show added
sudo ufw status
```

Verify staged policy before `sudo ufw enable`. Run `sudo ufw status verbose` and prove a fresh independent SSH connection works. If locked out, use the physical console and `sudo ufw disable` as contingency. Off-subnet rejection testing remains pending.

## H. Dedicated SSH key

**[READ/CHANGE]** Local Windows PowerShell; inspect filenames first and never overwrite existing keys. Choose a passphrase:

```powershell
Get-ChildItem "$env:USERPROFILE\.ssh" -Force | Select-Object Name
ssh-keygen -t ed25519 -f "$env:USERPROFILE\.ssh\stryker_ed25519" -C "stryker-admin"
Get-ChildItem "$env:USERPROFILE\.ssh" -Force | Select-Object Name
```

Using verified variables from G (set again in a new tab), transfer only the public key once:

```powershell
Get-Content "$env:USERPROFILE\.ssh\stryker_ed25519.pub" | ssh -4 "$RemoteUser@$ServerIP" "umask 077; mkdir -p ~/.ssh && chmod 700 ~/.ssh && tr -d '\r' >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

**[READ/TEST]** Linux:

```bash
ls -ld ~/.ssh
ls -l ~/.ssh/authorized_keys
ssh-keygen -lf ~/.ssh/authorized_keys
sudo journalctl -u ssh.service --since "10 minutes ago" --no-pager | grep 'Accepted publickey'
```

Test key-only connection from Windows before disabling passwords:

```powershell
ssh -4 -i "$env:USERPROFILE\.ssh\stryker_ed25519" -o IdentitiesOnly=yes -o PreferredAuthentications=publickey "$RemoteUser@$ServerIP"
```

## I. SSH hardening

**[READ]** Inspect existing drop-ins and effective settings.

```bash
sudo ls -lah /etc/ssh/sshd_config.d/
sudo sshd -T | grep -E '^(pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|permitrootlogin|authenticationmethods) '
```

**[CHANGE]** Only after key-only login succeeds and recovery access is available. Ensure the new drop-in does not already exist.

```bash
sudo tee /etc/ssh/sshd_config.d/10-stryker-hardening.conf > /dev/null <<'EOF'
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
AuthenticationMethods publickey
EOF
sudo sshd -t
sudo sshd -T | grep -E '^(pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|permitrootlogin|authenticationmethods) '
```

Verify all five settings before `sudo systemctl reload ssh.service`. Keep original sessions open; repeat positive key-only test in a fresh tab. Negative test from Windows:

```powershell
ssh -4 -o PubkeyAuthentication=no -o PreferredAuthentications=password "$RemoteUser@$ServerIP"
```

Expected: permission denied (publickey). Do not repeatedly attempt invalid logins. If rollback is needed, from console rename the added drop-in to a non-.conf suffix, validate and reload the active service.

**[TEST]** Reboot, reconnect with the designated key, verify:

```bash
uptime
ip -br addr
ip route
sudo ufw status verbose
sudo sshd -T | grep -E '^(pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|permitrootlogin|authenticationmethods) '
```

## J. Client alias — Windows

**[CHANGE/TEST]** Create the local client file `$env:USERPROFILE\.ssh\config` only if absent; if present, inspect and preserve unrelated host entries. Template:

```sshconfig
Host stryker
    HostName <SERVER_IPV4>
    User <REMOTE_USER>
    Port 22
    AddressFamily inet
    IdentityFile ~/.ssh/stryker_ed25519
    IdentitiesOnly yes
```

```powershell
ssh -G stryker | Select-String '^(hostname|user|port|identityfile|identitiesonly|addressfamily) '
ssh stryker
```

Successful login prompted for private key passphrase. Alias still depends on DHCP address; no keys, fingerprints or live configuration belong in public documentation.

## K. Switch recovery checkpoint — historical 2026-12-22 plan

Retain current authenticated access. If a link drops during a cable swap, reconnect using the verified management path. An encrypted binary switch backup and separately reviewed non-secret text export are planned, with a verified off-switch copy and integrity record. At this historical checkpoint, backup and upgrade commands were deferred; see section L for the completed maintenance. No raw exports or backups belong in this public repository.

## L. Switch maintenance — 2026-12-23

**[READ]** Record baseline in WinBox terminal:

```routeros
/system resource print
/system routerboard print
/system package print
```

**[CHANGE]** Create two distinctly named recovery files. This template applies before upgrade; repeat after successful validation with a new name containing the installed version and date. Enter the backup password privately (the GUI backup dialog is another option); never paste a real secret into documentation or shared history.

```routeros
/system backup save name=CRS310-preupgrade-7.21.5-20261223 password="<PRIVATE_BACKUP_PASSWORD>" encryption=aes-sha256
/export file=CRS310-preupgrade-7.21.5-20261223
/file print
```

Download both files using WinBox Files, verify nonzero sizes and retain them on private off-device storage. The RSC hides sensitive parameters by default but still contains private topology details. This is not a restore test.

**[READ/CHANGE]** Check available version; change update policy only after approving the desired channel, then check again.

```routeros
/system package update check-for-updates
/system package update print
/system package update set channel=long-term
/system package update check-for-updates
```

Observed target: 7.24.8, long-term. Review release notes, storage, stable power, maintenance window and local recovery access before proceeding.

**[CHANGE]** Install only after verifying the actual offered version and backup copies. Expect disconnect and automatic reboot; never interrupt power.

```routeros
/system package update install
```

**[TEST]** Reconnect; repeat the baseline read commands. Once RouterOS is verified, compare current and offered RouterBOOT versions. If different, and authorized, perform the separate firmware operation:

```routeros
/system routerboard upgrade
```

Confirm when prompted, wait for successful write, then:

```routeros
/system reboot
```

**[TEST]** Reconnect and confirm current and offered firmware match. Inspect switching and log state:

```routeros
/system routerboard print
/interface ethernet print
/interface bridge port print
/ip address print
/log print where topics~"error|critical|warning"
```

```powershell
ssh stryker
```

Authenticate using the existing alias. Repeat backup and export with basename `CRS310-postupgrade-7.24.8-20261223` and save both files privately. Successful remote shell and nonempty copies were demonstrated. External reachability recheck, restore testing, and formal config diff remain pending; do not replay a recovery import merely to test production connectivity.

**Build → Test → Understand → Document → Verify.**
