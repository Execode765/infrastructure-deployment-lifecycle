# Provisional physical asset register

This is a **planning index**, not a verified inventory audit. Owner-reported receipt status reconciled 2027-01-02; see the [approved cluster roadmap](../01-planning/physical-node-cluster-roadmap.md). Historical rack placements are not proof of receipt or installation. Asset IDs are provisional; identifiers, serials, private location and sensitive network details must not be published.

| Provisional ID | Asset | Status | Evidence boundary |
| --- | --- | --- | --- |
| CMP-001 | ASUS ROG Strix laptop | Existing operational local compute | Hardware baseline documented in [Local LLM Infrastructure Lab](https://github.com/Execode765/local-llm-infrastructure-lab); no new verification here |
| CMP-002 | Stryker legacy desktop | Recovered, migrated; Ubuntu initial network and secure SSH commissioning passed with reboot persistence; broader qualification pending | [Recovery](../04-physical-deployment/striker-rebuild/striker-hardware-recovery.md), [Ubuntu deployment](../04-physical-deployment/striker-rebuild/ubuntu-bare-metal-deployment.md) |
| CMP-003 | Rogue / spare desktop | Restoration and parts review pending | [Rogue record](../04-physical-deployment/rogue-restoration/README.md); reconcile model-to-nickname identities before formal assignment |
| RCK-001 | DeskPi RackMate T2 12U | Receipt reported 2026-12-11; switch powered on shelf; formal receiving and mounting acceptance pending | [Historical acquisition record](../03-hardware-acquisition/deskpi-rackmate-t2.md) |
| CHS-001 | MUSETEX Y6 black ATX chassis (Stryker) | Installed; initial migration validated; fan and peripheral integration pending | [Migration record](../04-physical-deployment/striker-rebuild/musetex-y6-migration.md) |
| NET-001 | MikroTik CRS310-8G+2S+IN managed switch | Received and powered; RouterOS and RouterBOOT 7.24.8 long-term, initial management and service hardening verified; upgrade and private off-device backups confirmed 2026-12-23; restore testing and remaining link acceptance pending | [Network commissioning record](../05-network-infrastructure/stryker-network-commissioning.md) |
| NET-002 | GeeekPi 12-port 10-inch patch panel | Delivered Dec 20; top position approved | [Rack baseline](../04-physical-deployment/mini-server-rack/rack-layout-baseline.md) |
| PWR-001 | ElecVoztile 1U eight-outlet PDU | Owner reports bottom-mounted; electrical acceptance pending | [Rack baseline](../04-physical-deployment/mini-server-rack/rack-layout-baseline.md) |
| CMP-004 | HP EliteDesk 800 G5 Mini node 01 | Owner confirms in transit as of 2027-01-02; estimated Jan 5 delivery, not guaranteed; receipt, mounting and acceptance pending | [Rack baseline](../04-physical-deployment/mini-server-rack/rack-layout-baseline.md) |
| CMP-005 | HP EliteDesk 800 G5 Mini node 03 | Owner confirms in transit as of 2027-01-02; estimated Jan 5 delivery, not guaranteed; receipt, mounting and acceptance pending | [Rack baseline](../04-physical-deployment/mini-server-rack/rack-layout-baseline.md) |
| CMP-006 | HP Z2 G5 SFF node 02 | Owner confirms receipt 2027-01-02; first commissioning candidate; hardware acceptance and final role pending | [Rack baseline](../04-physical-deployment/mini-server-rack/rack-layout-baseline.md) |
| CMP-007 | Arduino VENTUNO Q (ABX00181) | Owner confirms receipt 2027-01-02; placement and commissioning deferred | [Topology](../10-architecture-diagrams/conceptual-infrastructure-topology-v1.md) |
| STR-001 | Dual-NVMe USB enclosure with two nominal 500 GB NVMe devices | In use; supplemental power and data required for observed successful cold startups; one device hosts Ubuntu, second separately detected | [Ubuntu deployment](../04-physical-deployment/striker-rebuild/ubuntu-bare-metal-deployment.md) |
| STR-002 | Single-NVMe USB enclosure and 1 TB spare NVMe | Ordered; receipt and deployment pending | [Approved storage configuration](../04-physical-deployment/striker-rebuild/ubuntu-bare-metal-deployment.md#approved-storage-configuration--pending-arrival-and-validation) |
| STR-series | Spare HDDs, SSDs and NVMe media | Partial inventory; SMART health, data ownership and suitability not fully checked | [Historical salvage research](../01-planning/hardware-salvage-and-repurposing.md) |

Unapproved future equipment remains an uncommitted concept; it is not an asset. Ordered equipment is tracked provisionally and is not considered received or validated. When updating this register, record evidence, test dates, health, firmware/OS details, dependencies and service status without exposing serial numbers or personal data.
