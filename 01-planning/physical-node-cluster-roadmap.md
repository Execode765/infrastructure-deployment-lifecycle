# Physical Node Cluster Commissioning Roadmap v1.0

**Approved:** 2027-01-02 (owner decision: Z2-first, incremental commissioning)  
**Status:** Approved planning baseline; physical validation not yet performed.  
**Scope:** CMP-004, CMP-005 and CMP-006. No numbered lab or procurement change.  
**Lifecycle amendment (2027-01-02):** Stryker decommissioned; no change to phase sequence or gates. See [retirement decision](../09-lifecycle-management/2027-01-02-stryker-decommissioning.md).

## Objective

Establish a repeatable hardware acceptance and commissioning process using the available HP Z2 G5 workstation as the pilot. Adapt the evidence-backed procedure to both EliteDesk Minis when received; do not assume identical hardware, BIOS settings or results. Progress only through demonstrated readiness, not delivery estimates.

## Current inventory and evidence (2027-01-02)

| Asset | Node | Receipt / current scope |
| --- | --- | --- |
| CMP-006 — HP Z2 G5 SFF | 02 | Owner confirms received; first validation candidate; exact configuration and health unverified |
| CMP-004 — HP EliteDesk 800 G5 Mini | 01 | In transit, owner-reported; estimated January 5 delivery, not guaranteed; receipt and acceptance pending |
| CMP-005 — HP EliteDesk 800 G5 Mini | 03 | In transit, owner-reported; estimated January 5 delivery, not guaranteed; receipt and acceptance pending |
| CMP-007 — Arduino VENTUNO Q | Independent | Owner confirms received; commissioning deferred |
| CMP-002 — Stryker | Independent | Decommissioned/offline; prior Ubuntu/SSH results historical; external Ubuntu storage reported preserved; restoration unverified; not a cluster dependency |
| ASUS ROG Strix / Lab-Admin VM | Administration | Existing Labs 01–04 completed within approved scopes; Prometheus and Grafana functioning at the documented final checkpoint |

The December 23 rack layout and topology remain historical baselines. Earlier owner-reported Mini placement is superseded by the January 2 receipt clarification; neither Mini is physically received or installed. Verify actual form factors, CPU, RAM, storage, adapters, mounting, physical patch-panel/PDU labels and port mapping rather than assuming a catalog listing or builder model is correct.

## Phase sequence and gates

| Phase | Scope | Exit evidence / gate |
| --- | --- | --- |
| 00 — Planning and inventory reconciliation | Record scope, receipt status, approved sequence and acceptance methodology | Approved roadmap and reconciled owner-reported status; remaining physical specifications checked during acceptance |
| 01 — Physical hardware validation | Node 02 pilot first, then repeat/adapt for nodes 01 and 03 as received | Individual evidence-backed hardware acceptance records; unresolved issues isolated; no failed or unverified tests marked passed |
| 02 — Network and power commissioning | Validate mounting/clearance, adapters, rack power suitability, links, port mapping, addressing and reachability | Safe and stable power/network arrangement, recorded baseline; existing management and internet path preserved |
| 03 — Virtualization platform evaluation | Evaluate Proxmox VE on a qualified pilot; review installation target, backups and compatibility | Owner approves platform, storage and installation; stand-alone host verified before clustering |
| 04 — Cluster formation | Evaluate membership, connectivity and quorum with validated hosts | Cluster health and quorum demonstrated; no assumption of HA, shared storage or pooled GPUs; deliberate failure/recovery tests separately approved |
| 05 — VM and container deployment | Linux guests and Docker/Compose initial workloads | Repeatable, verified workload deployment; n8n placement and further automation require separate scope review |
| 06 — Infrastructure monitoring integration | Extend existing Prometheus/Grafana to approved new targets without replacing the working baseline | Validated metric collection, dashboard interpretation, access, alerting and recovery; dedicated AI inference telemetry remains deferred |
| 07 — Operational acceptance | Stability, recovery, documented limitations and maintenance | Evidence-reviewed acceptance; unresolved risks recorded, rollback/recovery procedures documented and tested where approved |

Phase 00 planning is approved; physical inventory checks remain open. Phase 01 begins with Node 02 once the owner is ready. Do not wait for the other nodes to begin the Z2 bench validation. Do not proceed to destructive installation, production network changes or subsequent experiments without the relevant owner approval and readiness checks.

## Repeatable acceptance approach

Use the [reusable node commissioning template](../04-physical-deployment/physical-node-cluster/node-acceptance-template.md). Start with non-destructive inspection, component identification, native diagnostics and an observed baseline. Record the command or GUI action, observed output, interpretation, test conditions and pass/fail/blocked result. Verify data preservation before any destructive work. Benchmarking and stress testing are bounded, monitored and only performed once power and cooling suitability are established.

Pilot evidence informs the template; later nodes receive their own evidence and cannot inherit a pass from Node 02. The owner performs the hands-on work and interprets results with engineering guidance.

## Scope boundaries and deferred initiatives

- Stryker legacy platform retired; discontinue its cooling/PSU integration work. Root cause remains unconfirmed; retain hardware and external storage for preservation and potential validated reuse.
- Future independent AI host: deferred preconfigured expandable newer DDR4/DDR5 platform, preferably without a GPU. RTX 2070 in possession; Quadro RTX 5000 in transit. Neither GPU is authorized for installation; verify host, PSU, connectors and cooling first. A 1000 W supply remains a candidate only; no purchase authorized. Do not mix incompatible modular PSU cables.
- Mechanical drive inventory, integrity testing and benchmarking; additional 1 TB SSD acquisition; centralized AI inference monitoring; Arduino commissioning remain deferred.
- OPNsense virtual firewall and n8n are future evaluation items, not prerequisites. No gateway replacement or fixed service placement authorized.
- Preserve completed labs, existing network management, historical Stryker configuration/data and current monitoring baseline. No new hardware dependency or purchases authorized.

## Documentation and guardrails

Physical lifecycle, acceptance and asset decisions live in this repository. Technical experiments, commands, benchmarks and learning outcomes belong in the [Local LLM Infrastructure Lab](https://github.com/Execode765/local-llm-infrastructure-lab), linked rather than duplicating history. Do not publish serials, credentials, private addresses, recovery data or personal financial details.

GitHub is the source of truth. Research is not authorization. Purchasing freeze remains intact. No unapproved roadmap modification. No destructive storage operations without explicit approval. Never delegate the competency actively being developed.

**Build → Test → Understand → Document → Verify.**

**Next action:** Begin Node 02 receiving/inspection and read-only hardware discovery when the owner is ready; establish its individual commissioning record from actual evidence.
