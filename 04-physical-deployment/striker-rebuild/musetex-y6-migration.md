# Stryker — MUSETEX Y6 migration

**Checkpoint:** 2026-12-13  
**Status:** Initial physical migration and BIOS validation passed; peripheral integration incomplete.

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

## Checkpoint and next steps

- Passed: physical migration of motherboard, PSU and cooler; initial POST; five-minute BIOS observation.
- Deferred: factory fan PWM and ARGB integration, front-panel USB/audio, GPU compatibility and installation, storage preparation and Linux deployment.
- Preserve the known-good configuration with factory fan harness disconnected. Do not connect the PWM lead until header rating, motor current and power distribution are established. Obtain manufacturer specifications or improve measurement methodology; independently powered compatible control is an option for evaluation, not a purchase authorization.
- Verify chassis airflow and perform controlled thermal/load testing before operational commissioning. Protect legacy storage data before destructive changes.

**Engineering principle:** An unresolved peripheral should not compromise a validated subsystem.

Lab 04 remains the next numbered Local LLM Infrastructure Lab priority; this physical deployment record does not change that roadmap.
