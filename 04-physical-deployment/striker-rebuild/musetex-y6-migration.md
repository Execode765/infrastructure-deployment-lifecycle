# Stryker — MUSETEX Y6 migration

**Initial migration checkpoint:** 2026-12-13  
**Latest checkpoint:** 2026-12-18–19 (local time)  
**Status:** Initial physical migration, BIOS validation and offline Ubuntu Server deployment passed; peripheral integration and operational commissioning incomplete.

See the [bare-metal deployment record](ubuntu-bare-metal-deployment.md) for the latest OS, storage and boot validation. The sections below retain the original migration observations.

This record follows the [original recovery report](striker-hardware-recovery.md), preserved unchanged as historical evidence.

## Configuration and controlled migration

- MSI Z97S SLI Krait Edition motherboard, existing approximately 735 W PSU and GAMDIAS CHIONE E2-120R liquid cooler migrated into MUSETEX Y6.
- Rear factory fan removed to accommodate the radiator; six factory fans remain (three top, three side).
- Front USB and audio integration deferred. Suspected faulty original chassis peripheral remains isolated.
- Initial POST successful; BIOS observed for five minutes. No dedicated GPU or Linux deployment validated at this checkpoint.

## Thermal observations

| BIOS metric | Original chassis | New chassis |
| --- | ---: | ---: |
| CPU temperature | 44°C | 46°C |
| System temperature | 31°C | 32°C |
| CPU1 tachometer | ~2220 RPM | ~2195 RPM |

Original chassis smart fan mode was temporarily disabled for five minutes with no observed RPM change, then restored. These are short-duration BIOS observations, not load testing or proof of pump-specific RPM, PSU health or sustained thermal stability. Rail voltage comparison is not included because the underlying readings have not been independently checked for this record.

## Factory fan investigation

With SATA power connected to the factory fan chain and liquid cooler controller powered, the radiator fan and cooler lighting operated; factory fans neither rotated nor illuminated. PWM and ARGB leads remained disconnected. This establishes the observed SATA-only behavior, not a defective fan diagnosis.

The removed factory fan label (TF-B28L0-L3) includes 12 V, 5 V and 0.06 A markings; the applicable motor versus lighting current is not established. Motherboard header current limit and harness power distribution remain unverified. A 12 V RGB connection must not be used for 5 V ARGB.

Unpowered continuity checks between candidate SATA ground contacts and four fan connector contacts yielded no beep. Probe-to-probe baseline was approximately 0.1 ohm. A controlled measurement remained in AUTO; a positive control using both probes on the same SATA contact also remained in AUTO with no beep. Consequently the harness measurements are inconclusive; neither continuity nor isolation has been established. An independent metal-object positive control was proposed but not completed.

## Historical checkpoint and next steps (2026-12-13)

- Passed: physical migration of motherboard, PSU and cooler; initial POST; five-minute BIOS observation.
- Deferred: factory fan PWM and ARGB integration, front-panel USB/audio, GPU compatibility and installation, storage preparation and Linux deployment.
- Preserve the known-good configuration with factory fan harness disconnected. Do not connect the PWM lead until header rating, motor current and power distribution are established. Obtain manufacturer specifications or improve measurement methodology; independently powered compatible control is an option for evaluation, not a purchase authorization.
- Verify chassis airflow and perform controlled thermal/load testing before operational commissioning. Protect legacy storage data before destructive changes.

**Engineering principle:** An unresolved peripheral should not compromise a validated subsystem.

Lab 04 remains the next numbered Local LLM Infrastructure Lab priority; this physical deployment record does not change that roadmap.

## Follow-up: fan investigation and OS deployment (2026-12-18–19 checkpoint)

Subsequent unpowered checks included adjacent contacts on the SATA connector as a positive control and manual resistance mode instead of AUTO. Although low-resistance readings were obtained on some connector contacts, ambiguous probe contact and inconsistent meter behavior prevented a reliable mapping of fan-harness power distribution. Open-line readings alone do not establish electrical isolation. No fan-header connection was made.

Manufacturer support subsequently reported that the fan motors use 12 V, up to 0.1 A per fan, that lighting uses 5 V ARGB, up to 0.7 A per fan, and that the SATA connection supplies the lighting circuit rather than the motors. The four-pin lead supplies motor power and control; DC control compatibility was reported. For six fans, the calculated aggregate ratings are up to 0.6 A motor current and 4.2 A lighting current; these are calculated from reported specifications, not measured currents or startup peaks. The exact MSI Z97S SLI Krait Edition system-fan header current limit is still unconfirmed; ratings for other motherboard models are not interchangeable. Manufacturer confirmation and any necessary independently powered control remain evaluation items.

The six case fans and lighting remain disconnected. The existing cooler and radiator fan were operational during the initial migration and OS installation. The chassis was left open temporarily; sustained thermal qualification remains pending.

Ubuntu Server was installed offline on one of the two NVMe drives in the external enclosure, and automatic UEFI warm reboot was confirmed. See [Ubuntu bare-metal deployment](ubuntu-bare-metal-deployment.md) for the installation, storage layout and read-only validation. Wired connectivity, GPU/PSU integration, case airflow, cold-boot repeatability and security commissioning remain open. The legacy drives were excluded from the installation; their backup remains pending.

**Latest disposition (2026-12-19):** Offline OS baseline achieved; not yet a commissioned server or GPU compute node. Follow-up testing identified the dual-NVMe enclosure power dependency: cold startup succeeded with supplemental power and data connected. The single-enclosure OS migration and repeated boot qualification remain pending. See the [cold-start investigation](ubuntu-bare-metal-deployment.md#cold-start-investigation-and-corrective-action-2026-12-19) and [network commissioning scope](../../05-network-infrastructure/stryker-network-commissioning.md). No new purchase or change to the Lab 04 roadmap is authorized by this update.
