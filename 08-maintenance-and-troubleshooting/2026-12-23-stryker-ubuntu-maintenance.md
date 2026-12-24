# Stryker — Ubuntu preventative maintenance

**Session:** December 23, 2026 (Indiana local time; server timestamps may be December 24 UTC)  
**Disposition:** Package maintenance and controlled reboot verified; broader commissioning remains in progress.

## Engineering record

This maintenance followed the [MikroTik switch maintenance checkpoint](../05-network-infrastructure/stryker-network-commissioning.md#switch-maintenance-checkpoint--2026-12-23) and used the existing secure SSH connection. The system remained on Ubuntu 26.04.1 LTS. No OS release migration, new hardware deployment or numbered lab experiment was performed.

| Check | Observed evidence |
| --- | --- |
| Kernel | 7.0.0-48-generic → 7.0.0-56-generic |
| Package plan | 73 upgrades, 8 new packages, 0 removals, 0 held back; 6 standard security updates reported |
| Installation | Owner confirmed completion |
| Controlled reboot | Successful; fresh key-based SSH login from Windows |
| Service health | systemctl --failed: 0 units |
| Package integrity | dpkg --audit: no output |
| Updates remaining | apt list --upgradable: no entries |
| Host firewall | UFW active; existing restricted SSH allowance retained in observed policy |
| Connectivity | Wired interface UP, DHCPv4 and default route present; external IPv4/DNS test succeeded |
| Network sample | 4 packets sent, 4 received; 0% loss; mean RTT 18.812 ms |
| Resource sample | 12.4% of 97.87 GB root filesystem used; 1% memory, 0% swap, 31°C reported at login |

These are point-in-time observations, not sustained load/thermal qualification or proof of every firewall rule. Earlier network wait-online failure was not present in the post-reboot failed-unit list; the service was not separately diagnosed. The external connectivity test also supplies the endpoint recheck after the switch upgrade. Full switch restore testing and physical link acceptance remain outstanding.

## Command reference

Run individually on the intended system. Review output before proceeding.

**Ubuntu — preparation and package management**

```bash
sudo apt update
sudo apt -s upgrade
sudo apt upgrade
sudo dpkg --audit
sudo reboot
```

- `apt update` refreshes package indexes; it does not install the updates.
- `apt -s upgrade` simulates the proposed transaction. Review additions, removals and deferred upgrades.
- `apt upgrade` applies the reviewed transaction; review its prompt rather than automatically answering yes.
- `dpkg --audit` checks for incomplete package states.
- `reboot` interrupts service and terminates SSH. Allow boot to finish before reconnecting.

**Windows PowerShell — reconnect**

```powershell
ssh stryker
```

**Ubuntu — post-reboot verification (executed)**

```bash
uname -r
uptime
systemctl --failed
sudo dpkg --audit
sudo ufw status verbose
ip -br addr
ip route
ping -4 -c 4 google.com
apt list --upgradable
```

Kernel identification confirms the running kernel, uptime confirms a recent boot, and the remaining checks inspect services, package state, host firewall, routing, DNS and external reachability. A four-packet ping is not a throughput or long-term reliability benchmark.

## Plain-English summary

Stryker received routine operating-system and security updates. It restarted normally, accepted the existing secure remote login, and retained working network access. The new kernel is running and no pending package updates or failed services were reported. This is comparable to servicing an already commissioned machine rather than rebuilding it.

## Recovery and remaining work

No recovery procedure was needed. A new full-system Stryker backup or tested kernel rollback is not evidenced by this session; retain known-good recovery options and local console access. No comprehensive security retest is claimed. Existing storage, cable, cooling, GPU and long-term stability work remains governed by the original [deployment record](../04-physical-deployment/striker-rebuild/ubuntu-bare-metal-deployment.md).

The [companion Lab-Admin VM maintenance record](https://github.com/Execode765/local-llm-infrastructure-lab/blob/main/labs/lab-03-ubuntu-server/lab-admin-maintenance-2026-12-23.md) documents the virtual endpoint and its separate snapshot recovery points. Lab 04 Experiment 01 remains next; this maintenance does not change the engineering roadmap.

*AI-assisted documentation based on owner-executed commands, reviewed package plans and terminal outputs. Private network details and recovery files are not published.*
