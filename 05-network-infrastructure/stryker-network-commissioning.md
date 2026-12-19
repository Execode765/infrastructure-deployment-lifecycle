# Stryker — Network infrastructure commissioning

**Scope approved:** 2026-12-19  
**Status:** Planned; commissioning not yet performed.

## Entry baseline

The recovered Stryker desktop (MSI Z97S SLI Krait Edition, Intel Core i7-4790K, 32 GB DDR3) has been migrated to the MUSETEX Y6 chassis. Offline Ubuntu Server deployment, LVM verification and automatic UEFI warm restart passed. A cold-start observation succeeded after connecting supplemental power and data to the dual-NVMe USB enclosure. The planned single-enclosure OS migration and repeated startup qualification remain deferred.

See the [Ubuntu deployment record](../04-physical-deployment/striker-rebuild/ubuntu-bare-metal-deployment.md) and [physical migration record](../04-physical-deployment/striker-rebuild/musetex-y6-migration.md). No network or SSH commissioning is claimed by the prior offline deployment.

## Scope and acceptance criteria

| Step | Planned work | Acceptance evidence |
| --- | --- | --- |
| 1 | Establish physical topology and cable mapping | Actual devices, uplinks and connected ports identified; private topology details retained locally |
| 2 | Receive, inspect and commission MikroTik CRS310-8G+2S+IN | Delivered model, condition, mounting/power and management access verified; initial configuration recorded; recovery access preserved |
| 3 | Configure and validate Ubuntu wired network | Physical link, interface state, address assignment and expected local connectivity verified |
| 4 | Validate gateway, DNS and service health | Expected routing and DNS behavior confirmed; failed units and network wait-online timeout rechecked; no masking to conceal failures |
| 5 | Verify SSH and implement security controls | Authorized LAN SSH access tested; authentication and access policy reviewed, applied and retested without lockout; unnecessary exposure avoided |
| 6 | Document and verify results | Evidence, actual topology, configuration decisions, rollback and outstanding issues recorded; each criterion marked with actual results |

No IP addressing scheme, VLAN plan, switch operating mode or firmware change is authorized by this document alone; establish actual conditions and approve changes incrementally. Evaluate updates and security settings once connectivity is established. No Wi-Fi card is required.

## Boundaries and dependencies

- Controlled, attended tests only; maintain safe operating temperatures. No sustained workload or unattended operation until thermal and boot qualification.
- No new purchases or additional roadmap changes. Factory case fans, ARGB, RTX 2070, PSU integration and legacy storage backup remain deferred.
- The dual-NVMe enclosure requires both supplemental power and data in the observed working configuration. Storage rearrangement remains on a separate track pending arrival of the ordered hardware. PKCP backup remains untouched.
- Lab 04 of the [Local LLM Infrastructure Lab](https://github.com/Execode765/local-llm-infrastructure-lab) remains unchanged; this is physical infrastructure commissioning, not a numbered experiment.
- Public records must omit private addresses, configuration secrets, credentials, serial numbers and employer-specific information.

## Validation log

No commissioning tests have been executed or recorded at this checkpoint. Results will be added only after actual observations and verification.

**Build → Test → Understand → Document → Verify.** Evidence over assumption; one variable at a time.
