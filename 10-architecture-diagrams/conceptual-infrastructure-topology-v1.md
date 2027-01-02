# Execode Home Lab — Infrastructure topology v1.1

**Baseline:** 2026-12-23 · MiniRackBuilder revision 12

> **Current-status notice (2027-01-02):** This diagram and its tables preserve the December 23 historical baseline. Stryker is now [decommissioned/offline](../09-lifecycle-management/2027-01-02-stryker-decommissioning.md); Z2 and Arduino receipt are owner-confirmed, both Minis remain in transit, and physical acceptance is pending. See the [current Z2-first roadmap](../01-planning/physical-node-cluster-roadmap.md). No new AI host is authorized.

This is a public overview of acquired or ordered hardware and its potential uses, not a claim that all equipment is received, connected or commissioned. No hypothetical future hardware is included.

## Physical topology

![Execode Home Lab conceptual infrastructure topology v1.1](infrastructure-topology-v1.1-full.svg)

*Acquired and ordered hardware; connectivity and service deployment remain subject to validation.*

```mermaid
flowchart TD
    I[Internet] --> R[Existing modem / router]
    R --> S
    subgraph Rack["DeskPi RackMate T2 — 12U"]
        S["MikroTik CRS310 — managed switch"]
        P["GeeekPi 12-port patch panel"]
        D["ElecVoztile 8-outlet PDU"]
        N1["Node 01 — HP EliteDesk 800 G5 Mini"]
        N3["Node 03 — HP EliteDesk 800 G5 Mini"]
        S -.-> N1
        S -.-> N3
    end
    S -.-> N2["Node 02 — HP Z2 G5 SFF"]
    S -.-> E["Arduino VENTUNO Q — edge compute; in transit"]
    S --> ST["Stryker — bare-metal Ubuntu"]
    S -.-> L["ASUS ROG Strix — administration and local AI"]
```

Solid lines represent the established network architecture at a logical level, not exact port mapping. Dashed lines represent intended connectivity pending verification. Patch panel and PDU are passive cabling and power infrastructure, not network switches. Laptop connectivity may use the existing router rather than a direct switch port.

[View the rack layout](https://minirackbuilder.com/b/u9hdyetsrv) · [Rack baseline and acceptance record](../04-physical-deployment/mini-server-rack/rack-layout-baseline.md)

## Hardware and evidence

| Hardware | Location | Current evidence / potential use |
| --- | --- | --- |
| DeskPi RackMate T2 | Rack | Received; 5U modeled occupied, 7U available |
| MikroTik CRS310-8G+2S+IN | Rack | Initial management commissioning verified; 8 x 2.5GbE and 2 x 10G SFP+ |
| GeeekPi patch panel | Rack | 12 ports; delivered, top placement approved |
| ElecVoztile PDU | Rack | Eight outlets; bottom installation reported; electrical acceptance pending |
| HP EliteDesk 800 G5 Mini, node 01 | Rack | Acquired; owner-reported placement, receipt/acceptance to reconcile; virtualization candidate |
| HP EliteDesk 800 G5 Mini, node 03 | Rack | Acquired; owner-reported placement, receipt/acceptance to reconcile; virtualization candidate |
| HP Z2 G5 SFF, node 02 | External | Ordered; receipt and commissioning pending verification; acceleration candidate |
| Stryker / MUSETEX Y6 | External | Ubuntu and initial secure SSH verified; bare-metal Linux experiments |
| ASUS ROG Strix G814JI | External | Existing Windows laptop, RTX 4070 Laptop GPU (8 GB VRAM), local Ollama and Ubuntu VM |
| Arduino VENTUNO Q (ABX00181) | Placement TBD | Ordered, in transit per owner; edge AI, embedded Linux and microcontroller experiments; acceptance pending |

## Experimental service architecture — not deployed as a cluster

```mermaid
flowchart BT
    H["Acquired compute nodes"] --> V["Proxmox VE — candidate hypervisor"]
    V --> G["Linux guest VM"]
    G --> D["Docker / Compose"]
    D --> A["n8n — workflow automation"]
    V --> F["Isolated virtual firewall — OPNsense candidate"]
    G --> M["Prometheus / Grafana — monitoring candidate"]
    E["Arduino VENTUNO Q — independent edge platform"] -.-> A
    E -.-> M
    ST["Existing Stryker and laptop environments"] -.-> M
```

Arduino integration is exploratory: telemetry, edge inference, sensor/control workflows and API or MQTT integration are candidates, not deployed services. It is not counted as a Proxmox quorum node; networking, power and physical placement remain undecided.

The service diagram illustrates possible relationships, not permanent workload placement. Lab 04 read-only monitoring baseline remains the immediate priority and does not depend on Proxmox. Docker may run inside a Linux VM; n8n may run as a container. The virtual firewall is initially isolated, not a replacement for the existing internet gateway.

## Experiment-driven implementation

Validate hardware, storage, networking, power and cooling before assigning workloads. Evaluate virtualization, cluster quorum, container deployment, automation, monitoring and segmentation through controlled experiments. A three-node inventory does not establish an operational cluster, shared storage, high availability or pooled GPU resources. No fixed CPU/RAM allocations, VM placement or new procurement is authorized.

Maintain this topology as a versioned baseline. Update verified status only when evidence exists; record experiments in the [Local LLM Infrastructure Lab](https://github.com/Execode765/local-llm-infrastructure-lab). See the [asset register](../02-asset-inventory/README.md) for broader inventory.

**Architecture guides experimentation. Experimentation validates architecture.**
