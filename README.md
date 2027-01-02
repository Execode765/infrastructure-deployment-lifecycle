# Infrastructure Deployment Lifecycle

Public engineering portfolio for physical homelab infrastructure: requirements, acquisition decisions, asset inventory, hardware restoration, deployment, troubleshooting, maintenance, and eventual retirement.

> **Stryker retirement (2027-01-02):** Owner-approved decommissioning following complete loss of power-on response, including after a spare PSU swap. Motherboard failure is suspected; cause unconfirmed. External Ubuntu storage is reported preserved; restore verification pending. Future AI host acquisition is deferred; the Z2-first physical cluster roadmap and purchasing freeze remain intact. See the [decommissioning decision](09-lifecycle-management/2027-01-02-stryker-decommissioning.md).

> **Historical Stryker cooling checkpoint (2027-01-01):** Six factory fans (three top, three side) rotated during a short functional test with SYSFAN3 set to 100% fixed speed and SATA lighting power disconnected. The exact header current limit, electrical load compatibility, repeatable startup and sustained thermal qualification remain unverified; this is not an operationally commissioned cooling configuration. Temporary Linux `nct6775` driver loading expanded motherboard telemetry; no standard current sensor was exposed. See the [fan investigation and telemetry checkpoint](04-physical-deployment/striker-rebuild/musetex-y6-migration.md#follow-up-factory-fan-functional-test-and-linux-hardware-telemetry-2027-01-01). PSU and GPU integration remain deferred; the numbered lab roadmap is unchanged.

> **Ubuntu maintenance checkpoint (2026-12-23):** Stryker updated within Ubuntu 26.04.1 LTS (kernel 7.0.0-56); reboot, SSH, package integrity, host firewall status, service health and external IPv4/DNS connectivity verified. No outstanding package updates were listed. See [engineering record, command reference and plain-English summary](08-maintenance-and-troubleshooting/2026-12-23-stryker-ubuntu-maintenance.md). This also records the post-switch endpoint connectivity recheck. The companion Lab-Admin VM maintenance is [documented separately](https://github.com/Execode765/local-llm-infrastructure-lab/blob/main/labs/lab-03-ubuntu-server/lab-admin-maintenance-2026-12-23.md); the numbered lab roadmap remains unchanged.

> **Network maintenance checkpoint (2026-12-23):** CRS310 RouterOS and RouterBOOT upgraded from 7.21.5 to 7.24.8 long-term; both generations of configuration backups stored privately off-device. Switch-side checks and Stryker SSH reachability passed. See the [engineering maintenance checkpoint](05-network-infrastructure/stryker-network-commissioning.md#switch-maintenance-checkpoint--2026-12-23), [commands](05-network-infrastructure/stryker-network-command-reference.md#l-switch-maintenance--2026-12-23) and [plain-English explanation](05-network-infrastructure/stryker-network-commissioning-explained.md#10-switch-maintenance--december-23-2026). At the switch-only checkpoint, external connectivity and restore testing remained unverified; the later Stryker endpoint recheck passed. Restore testing remains unverified.

> **Historical Stryker checkpoint (2026-12-22):** Initial Ubuntu network and secure remote-access commissioning passed. Persistent IPv4 DHCP, routing, local and external connectivity, local SSH firewall policy, dedicated key-only login and client alias were verified, including reboot persistence. At that checkpoint, switch backup, replacement cable, OS updates and further security testing remained pending; no sustained/unattended workload qualification is claimed. See the [commissioning record](05-network-infrastructure/stryker-network-commissioning.md), [command reference](05-network-infrastructure/stryker-network-command-reference.md), [plain-English guide](05-network-infrastructure/stryker-network-commissioning-explained.md) and [Ubuntu deployment record](04-physical-deployment/striker-rebuild/ubuntu-bare-metal-deployment.md).

> **Historical status (2026-12-06):** Repository established for documentation and separation of responsibilities. The DeskPi RackMate T2 enclosure has been ordered according to the owner; receipt, assembly, dimensions, and operational validation are **not** yet complete. No additional hardware purchasing or new technical work is implied.

## Explore the homelab

![Execode Home Lab conceptual infrastructure topology v1.1](10-architecture-diagrams/infrastructure-topology-v1.1-full.svg)

*Historical December 23 topology baseline; Stryker is now decommissioned. Current receipt and acceptance status is in the [cluster roadmap](01-planning/physical-node-cluster-roadmap.md).*

- [Infrastructure topology v1.1](10-architecture-diagrams/conceptual-infrastructure-topology-v1.md) — historical hardware and conceptual service architecture; see the current lifecycle records for status.
- [Interactive rack layout](https://minirackbuilder.com/b/u9hdyetsrv) — MiniRackBuilder workspace.

## Purpose and repository boundaries

This repository is the source of truth for **physical hardware and its lifecycle**. The companion [Local LLM Infrastructure Lab](https://github.com/Execode765/local-llm-infrastructure-lab) is the source of truth for **experiments, commands, benchmarks, findings and lab verification**. When an experiment runs on one of these assets, link to its asset documentation here instead of copying the hardware history into the lab report.

## Current tracked work

> **Physical node cluster checkpoint (2027-01-02):** Labs 01–04 are complete within approved scopes. The owner approved a Z2-first commissioning roadmap; Z2 and Arduino receipt confirmed by owner, while both EliteDesk Minis remain in transit. Physical acceptance is pending. See the [approved roadmap v1.0](01-planning/physical-node-cluster-roadmap.md) and [reusable node acceptance template](04-physical-deployment/physical-node-cluster/node-acceptance-template.md). This supersedes earlier tentative Mini placement statements without rewriting the historical rack baseline.

| Workstream | Document | Verified status |
| --- | --- | --- |
| Physical node cluster | [Approved commissioning roadmap v1.0](01-planning/physical-node-cluster-roadmap.md) | Planning approved; Node 02 pilot validation next; Nodes 01 and 03 awaiting delivery |
| 12U mini rack | [DeskPi RackMate T2 acquisition record](03-hardware-acquisition/deskpi-rackmate-t2.md) | [Owner-approved layout baseline, revision 12](04-physical-deployment/mini-server-rack/rack-layout-baseline.md); physical acceptance and node commissioning pending |
| Striker legacy desktop | [Original recovery report](04-physical-deployment/striker-rebuild/striker-hardware-recovery.md) | Historical recovery documented; decommissioned 2027-01-02; [retirement record](09-lifecycle-management/2027-01-02-stryker-decommissioning.md) |
| Stryker replacement chassis | [MUSETEX Y6 acquisition record](03-hardware-acquisition/musetex-y6-stryker.md) | [Historical migration and initial BIOS validation](04-physical-deployment/striker-rebuild/musetex-y6-migration.md); legacy platform retired; chassis/component reuse subject to validation |
| Stryker bare-metal Linux | [Ubuntu Server deployment record](04-physical-deployment/striker-rebuild/ubuntu-bare-metal-deployment.md) | Historical OS/network commissioning passed within scope; host offline/decommissioned; external OS storage reported preserved; integrity and future-host recovery unverified |
| Network infrastructure | [Stryker commissioning record](05-network-infrastructure/stryker-network-commissioning.md) · [Command reference](05-network-infrastructure/stryker-network-command-reference.md) · [Plain-English guide](05-network-infrastructure/stryker-network-commissioning-explained.md) | Initial switch management, Ubuntu IPv4, SSH and UFW persistence verified; switch backup and upgrade completed 2026-12-23; cable replacement, stable addressing and further security tests pending; Stryker endpoint offline |
| Legacy hardware and spare drives | [Original salvage research](01-planning/hardware-salvage-and-repurposing.md) | Historical preliminary research; inventory and decisions require verification |
| Rogue restoration | [Rogue status](04-physical-deployment/rogue-restoration/README.md) | Preliminary planning; physical recovery not claimed |
| Inventory | [Provisional asset register](02-asset-inventory/README.md) | Labels, condition and specifications to be verified |

## Lifecycle methodology

1. **Requirements and planning:** Define the learning or operational goal, scope, constraints and success criteria.
2. **Research and compatibility:** Verify rack dimensions, interfaces, clearances, electrical needs, cooling, alternatives and total acquisition costs.
3. **Approval and acquisition:** Record a decision separately from an order or a completed purchase; no unapproved expansion.
4. **Receiving and inspection:** Inventory delivered hardware and accessories, check condition, and collect evidence without publishing serial numbers.
5. **Installation:** Capture cabling, mounting, power, safe changes and configuration baselines.
6. **Validation:** Record actual observations, pass/fail criteria, remaining unknowns and rollback methods.
7. **Operations and maintenance:** Track faults, repair, monitoring, changes and lifecycle costs.
8. **Upgrade, reuse or retirement:** Protect data, document disposal and close the asset record.

**Build → Test → Understand → Document → Verify.** Preserve the distinction between observed evidence, hypotheses, planned work and completed validation.

## Working guardrails

- Research is not project authorization. Acquisition of an enclosure is not authorization to fill it with new equipment.
- Follow the Hardware Acquisition Principles below.
- **An unresolved peripheral should not compromise a validated subsystem.** Preserve the known-good configuration until electrical compatibility and integration risks are understood.
- Never delegate the competency you are actively trying to develop; delegate repetitive surrounding work.
- Labs 01–04 of the Local LLM Infrastructure Lab are complete within approved scopes. Physical node commissioning is the approved next workstream; preserve the working monitoring baseline and defer optional telemetry.
- Public portfolio: do not publish credentials, serial numbers, private network addresses/configuration details, recovery data, account numbers or employer-specific infrastructure information.
- Do not manufacture test evidence or retroactively mark work complete. Preserve historical source reports and explicitly identify uncertainties.

## Hardware Acquisition Principles

All hardware acquisitions shall follow a deliberate, competency-driven approach to infrastructure development.

1. **A sale is a reason to research, not a reason to purchase.**
2. **Never purchase a component whose usefulness depends on another unapproved purchase.**
3. **Acquire hardware to satisfy a defined technical requirement or develop a specific competency.**
4. **Upgrade infrastructure when demonstrated operational requirements exceed existing capabilities, not simply because better hardware exists.**

Infrastructure expansion should occur incrementally, allowing sufficient time for deployment, configuration, testing, troubleshooting, documentation and competency development before introducing additional complexity.

Hypothetical configurations, market research and preliminary hardware evaluations do not constitute purchasing authorization.

Hardware acquisition should follow demonstrated requirements rather than anticipated possibilities.

## Public documentation and pricing standard

**Document the infrastructure, not the individual's finances.**

- Document hardware specifications, acquisition rationale, installation, troubleshooting and validation with evidence.
- Pricing is optional. Prefer approximate public market prices only when relevant to an engineering decision; omit personal purchase costs by default.
- Exclude personal financial information, financing arrangements, payment schedules, receipts, account information and serial numbers from public documentation.
- Keep private acquisition records separate from the public engineering portfolio.

## Repository organization

- `01-planning/` — Scope, requirements, salvage feasibility and decisions; [MiniRackBuilder planning workspace](01-planning/mini-rack-builder.md)
- `02-asset-inventory/` — Provisional, privacy-safe equipment register
- `03-hardware-acquisition/` — Compatibility and procurement decision records
- `04-physical-deployment/` — Rack and desktop restoration records
- `05-network-infrastructure/` — [Stryker network commissioning](05-network-infrastructure/stryker-network-commissioning.md), [command reference](05-network-infrastructure/stryker-network-command-reference.md), [concepts explained](05-network-infrastructure/stryker-network-commissioning-explained.md)
- `06-storage-infrastructure/`, `07-power-and-cooling/` — Created when actual work warrants them
- `08-maintenance-and-troubleshooting/` — [Stryker Ubuntu maintenance checkpoint](08-maintenance-and-troubleshooting/2026-12-23-stryker-ubuntu-maintenance.md)
- `09-lifecycle-management/` — [Stryker decommissioning and deferred AI host acquisition](09-lifecycle-management/2027-01-02-stryker-decommissioning.md)
- `10-architecture-diagrams/` — Versioned infrastructure topology and conceptual service architecture

## Technical references

- [Hardware planning resources](docs/references/hardware-planning-resources.md) — MiniRackBuilder, Project MINI RACK, and DeskPi manufacturer documentation.

## Migration provenance

The [Striker recovery document](04-physical-deployment/striker-rebuild/striker-hardware-recovery.md) and [hardware salvage document](01-planning/hardware-salvage-and-repurposing.md) were transferred verbatim from the Local LLM Infrastructure Lab. The source repository retains Git history; links there are redirected to this repository. Source spelling of “Striker” is retained as documented.

**Operating decision (2026-12-06):** Keep physical build-outs here and experiments in the lab repository. No new lab, procurement, repair or GPU investment has been authorized by this documentation work.
