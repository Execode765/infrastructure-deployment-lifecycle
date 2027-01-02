# Stryker legacy AI node — decommissioning decision

**Decision date:** 2027-01-02  
**Asset:** CMP-002 — Stryker / MSI Z97S SLI Krait Edition platform  
**Disposition:** Owner-approved decommissioning; offline and removed from active deployment scope.  
**Evidence:** Owner-reported observations; component-level root cause not established.

## Failure and diagnostic evidence

- The system had been running, rebooted unexpectedly, and subsequently showed no power-on response.
- The original approximately 735 W PSU was replaced with an available 600 W spare; no power-on response was restored. The spare's independent health has not been established.
- The front USB 3.0, HD Audio and SYSFAN3 factory-fan connections were disconnected. The separate front USB 2.0 harness was already isolated. With the cooler and motherboard main/CPU power connected, the owner still reported no response.
- CMOS reset was not performed. No independent electrical failure analysis was completed.

Motherboard failure is suspected, not confirmed. The previous six-fan functional test did not establish exact header capacity, startup current or electrical compatibility; the fan chain is a suspected contributor only, not a proven cause. PSU, switch and other potential causes have not been conclusively excluded. Do not treat the prior short functional test as safety or sustained-load qualification.

## Disposition and preservation

- No further repair or modernization of the legacy DDR3 platform is planned. Keep it disconnected from power.
- Retain the MUSETEX Y6 chassis and potentially reusable components for future inspection; CPU, RAM, fans and PSUs are not certified functional by this record.
- The owner reports that Ubuntu, associated software and configuration are preserved on the external NVMe storage. Independent integrity/restore validation remains pending. Preserve media; do not reformat or overwrite it. A future host may require boot, network interface, addressing, SSH and driver revalidation.
- Preserve historical [migration](../04-physical-deployment/striker-rebuild/musetex-y6-migration.md), [Ubuntu deployment](../04-physical-deployment/striker-rebuild/ubuntu-bare-metal-deployment.md) and [network commissioning](../05-network-infrastructure/stryker-network-commissioning.md) records as evidence of earlier completed work, not current service availability.

## Future AI compute acquisition — deferred

Retire the legacy platform rather than buying another DDR3 motherboard or assembling an unplanned chain of replacement parts. Evaluate a preconfigured, expandable used/refurbished desktop with a newer DDR4 or DDR5 CPU/motherboard/RAM platform, functional cooling and suitable power supply; a GPU-free configuration is preferred where practical. Reuse the incoming Quadro RTX 5000 (16 GB VRAM) after receipt, inspection and host compatibility verification. The existing RTX 2070 remains an optional future resource, subject to independent validation. Verify PCIe, physical clearances, power connectors, PSU capacity and cooling before installation; multi-GPU operation is not assumed. A 1000 W PSU is a candidate, not a fixed requirement or authorized purchase. Never mix incompatible modular PSU cables.

No purchase is authorized by this decision. The purchasing freeze remains in effect; any new platform acquisition requires separate owner approval after requirements and compatibility review. Maintain separation between experimental AI compute and core infrastructure.

## Impact and next work

Stryker is not a member or prerequisite of the approved physical cluster. Its loss does not suspend Node 02 (HP Z2 G5) pilot acceptance, or subsequent independent acceptance of Nodes 01 and 03 (HP EliteDesk 800 G5 Minis) when received. The Z2-first [approved commissioning roadmap](../01-planning/physical-node-cluster-roadmap.md), phase gates and completed Labs 01–04 remain intact. Arduino VENTUNO Q and laptop-based local AI remain independent; Arduino commissioning is still deferred.

**Next authorized work:** Node 02 receiving/inspection and read-only hardware discovery, using the existing acceptance template. No new numbered lab, destructive storage operation or cluster deployment is authorized by this retirement record.

**Engineering lesson:** A short functional test is not electrical qualification. Separate experimental compute from core infrastructure; preserve software and evidence independently of an individual hardware platform.
