# Stryker — Ubuntu Server bare-metal deployment

**Session:** 2026-12-18–22 (local time)  
**Status:** Initial OS deployment, LVM validation and automatic UEFI warm reboot passed. Powered-enclosure cold start succeeded again in follow-up testing. Initial wired IPv4/IPv6 and secure remote access verified with reboot persistence; not ready for unattended or sustained compute workloads.

## Purpose and scope

Repurpose the recovered desktop as an additional bare-metal Linux platform for future infrastructure and AI work, without changing the numbered Local LLM Infrastructure Lab experiments. This follows the [original recovery](striker-hardware-recovery.md) and [MUSETEX Y6 migration](musetex-y6-migration.md).

## Hardware and firmware baseline

| Component | Observed configuration |
| --- | --- |
| Chassis | MUSETEX Y6 |
| Motherboard | MSI Z97S SLI Krait Edition (MS-7922) |
| CPU | Intel Core i7-4790K, 4 cores / 8 threads |
| Memory | 32 GB installed; approximately 30 GiB usable reported by Linux |
| Display | Integrated Intel HD Graphics 4600; monitor connected to motherboard |
| Cooling | GAMDIAS CHIONE E2-120R pump and radiator fan operational during initial checks |
| Power | Existing approximately 735 W PSU; no PSU replacement validated |
| Storage | Two nominal 500 GB NVMe drives in an external USB enclosure; separate USB installation media |

UEFI boot selected; integrated graphics selected as primary; fast boot disabled. SATA AHCI and onboard LAN enabled. Secure Boot was disabled for initial deployment and remains a security configuration item to review. BIOS settings were retained through a reboot; a later AC-removal cold start reached Ubuntu, but BIOS settings were not separately re-audited.

Legacy music-project storage was excluded from the installation. Its backup remains pending. The second NVMe was not selected for installation.

## Installation and storage validation

Ubuntu Server 26.04.1 LTS (amd64) was installed offline using separate GPT/UEFI USB installation media. The installer detected both NVMe devices through the enclosure. Guided LVM installation targeted one drive only, without disk encryption. OpenSSH was selected during installation; temporary password authentication was allowed at installation; secure remote access was verified at the later commissioning checkpoint.

| Observed storage item | Result |
| --- | --- |
| EFI system partition | FAT32, approximately 1 GiB |
| Boot partition | ext4, approximately 2 GiB |
| Root logical volume | 100 GiB allocated; approximately 98 GiB usable |
| Root usage at checkpoint | Approximately 11 GB used (12%) |
| LVM volume group | ubuntu-vg, 462.71 GiB total |
| Unallocated VG capacity | 362.71 GiB |
| LVM topology | One physical volume, one logical volume |
| Swap | 8 GiB reported; unused at checkpoint |
| Second NVMe | Detected separately, NTFS, not mounted or allocated to the Ubuntu installation |

The two disks are independent devices, not a RAID array or a single 1 TB logical volume. The USB bridge reported the same model/serial identification for both; do not assume device ordering or enclosure-reported identifiers uniquely distinguish the drives. Verify the actual target and filesystem identity before any destructive storage operation. No storage redundancy or backup was established by this installation.

## Boot and read-only verification

The initial F11 manual selection occurred before the final installed-system boot test. After installation, a normal reboot loaded Ubuntu automatically without manual boot-menu selection. UEFI runtime presence and the Ubuntu firmware boot entry were confirmed. At the initial checkpoint, cold boot and recovery from AC power loss had not been tested. Subsequent cold-start testing is recorded below; cold-start repeatability and AC-loss recovery remain unqualified.

| Check | Evidence / observation | Status |
| --- | --- | --- |
| OS and kernel identification | hostnamectl; Ubuntu Server 26.04.1 LTS | Passed |
| Actual UEFI boot | /sys/firmware/efi present; efibootmgr shows Ubuntu boot entry first | Passed |
| Automatic warm reboot | Ubuntu login reached without F11 intervention | Passed |
| CPU and memory | lscpu and free -h; 4 cores / 8 threads, ~30 GiB usable, VT-x recognized | Observed |
| Filesystems and LVM | lsblk, df -hT, sudo vgs; root, boot and EFI mounted; free VG capacity confirmed | Passed |
| Network | Initially disconnected, later IPv6-only; persistent IPv4 DHCP, routing and connectivity verified 2026-12-22 | Initial network passed |
| Service state | systemd-networkd-wait-online.service timed out; journal reviewed | Outstanding |
| SSH | Dedicated key-only SSH, scoped UFW policy and reboot persistence verified 2026-12-22 | Initial remote access passed |

Read-only inspection commands used during deployment validation:

```bash
hostnamectl
ls /sys/firmware/efi
sudo efibootmgr -v
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
lscpu
free -h
df -hT
sudo vgs
systemctl --failed
ip -br a
sudo journalctl -b -u systemd-networkd-wait-online.service --no-pager
```

The network wait-online timeout is consistent with the deliberately disconnected network, but its resolution has not been demonstrated. No service masking or disabling was performed to conceal the failure.

## Cold-start investigation and corrective action (2026-12-19)

- Symptom: automatic cold startup intermittently reached the EFI shell rather than Ubuntu when using the dual-NVMe USB enclosure.
- Recovery: Ctrl+Alt+Delete from the EFI shell restored boot in reproduced testing.
- Corrective action: connect the enclosure's supplemental power cable as well as its data cable. The owner then pressed the system power button and Ubuntu booted automatically.
- Disposition: the observed boot issue is operationally resolved with both connections present. The result supports inadequate enclosure power with the previous connection arrangement as the cause; no electrical measurements, detailed USB/UEFI enumeration analysis, repeated cold-start qualification or AC-loss recovery testing are claimed.
- Operating requirement: while the dual enclosure is in use, connect both power and data.

### Approved storage configuration — pending arrival and validation

| Role | Planned hardware |
| --- | --- |
| Ubuntu boot | Existing 500 GB NVMe moved from the dual enclosure into the ordered single-NVMe enclosure |
| Spare storage | Existing second 500 GB NVMe plus ordered 1 TB NVMe in the powered dual enclosure (1.5 TB aggregate nominal capacity across two independent devices) |

The single enclosure and the 1 TB NVMe are ordered; receipt, installation, mounting, reallocation and post-migration verification are not yet established. The 1.5 TB figure is nominal aggregate capacity, not a combined volume, RAID array or backup. Verify drive identity and preserve existing data before moving or allocating disks. Legacy music-project storage backup remains pending; the separate PKCP backup remains untouched.

## Follow-up cold start and wired baseline (2026-12-20)

- Owner disconnected system AC power completely, reconnected it, and manually pressed the power button. Ubuntu reached its normal login with enclosure supplemental power connected. This is a repeated successful cold-start observation, not verification of automatic restart after an outage or a complete reliability test.
- Local console `ip -br address` showed the wired interface UP with IPv6 addresses and no IPv4 address. This does not prove IPv6 Internet access or identify why IPv4 is absent. DHCP/Netplan, routing, DNS, wait-online and SSH validation are outstanding.
- No storage migration, Ubuntu package updates or unattended-load testing was performed at this checkpoint.

## Network checkpoint (2026-12-22)

Persistent DHCPv4 restored IPv4 routing and connectivity after a verified Netplan backup. Dedicated ED25519 public-key-only SSH, local-subnet UFW policy and reboot persistence were validated; a laptop alias was tested. See the [network engineering record](../../05-network-infrastructure/stryker-network-commissioning.md) for evidence and procedures. No updates performed.

## Ubuntu maintenance checkpoint (2026-12-23)

Routine package upgrades and controlled reboot completed on Ubuntu 26.04.1 LTS; running kernel 7.0.0-56-generic, zero failed units, no outstanding package updates, successful SSH reconnect, active UFW policy and external IPv4/DNS connectivity verified. The original service timeout was not present in the post-reboot failed-unit list, but was not independently diagnosed. See the [engineering record and command reference](../../08-maintenance-and-troubleshooting/2026-12-23-stryker-ubuntu-maintenance.md). This is a maintenance checkpoint, not a sustained-operation qualification.

## Commissioning items remaining

- Establish verified case airflow and fan electrical compatibility. The six factory fans and ARGB remain disconnected; short BIOS observations and successful OS installation are not proof of sustained cooling. The open case is a temporary inspection configuration, not a cooling qualification.
- Resolve safe RTX 2070 power delivery: obtain the exact PSU-compatible cable or evaluate the spare 600 W PSU using its native PCIe leads. No dedicated GPU installation, driver verification, VRAM validation or inference test is claimed.
- Initial wired networking through the managed switch is operational; no Wi-Fi card is required. See the [network commissioning record](../../05-network-infrastructure/stryker-network-commissioning.md). Final physical link qualification and targeted network wait-online review remain pending; address assignment, external connectivity and failed units rechecked successfully on December 23.
- SSH hardening verified; review Secure Boot; the earlier reported pending Ubuntu updates were addressed during December 23 maintenance. Stable DHCP identity and off-subnet firewall rejection tests remain pending.
- After the planned enclosure migration, verify repeated cold starts, AC-loss recovery behavior, storage persistence and controlled thermal stability before unattended operation or sustained workloads.
- Preserve and back up the removed legacy storage; defer second-NVMe allocation until its role is defined.

## Checkpoint disposition

Initial deployment and **initial network/secure remote access** are complete at the validated baseline. No comprehensive firewall verification, sustained load qualification, GPU compute or Lab 04 experiment completion is claimed. The original Lab 04 roadmap remains unchanged.

Evidence basis: owner-reported installation, reboot and console observations from the controlled migration session. Screenshots, device serial numbers, UUIDs, credentials and private network details are not republished here.

**Build → Test → Understand → Document → Verify.**
