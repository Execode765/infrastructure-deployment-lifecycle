# Stryker — MUSETEX Y6 migration

**Initial migration checkpoint:** 2026-12-13  
**Latest checkpoint:** 2027-01-01 (local time)  
**Status:** Initial physical migration, BIOS validation and offline Ubuntu Server deployment passed; six factory fans passed a short functional test on 2027-01-01; electrical/load qualification and operational commissioning remain incomplete.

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

## Follow-up: factory fan functional test and Linux hardware telemetry (2027-01-01)

**Classification:** Successful short-duration functional test; experimental configuration only. Electrical compatibility, repeated cold-start qualification and sustained thermal/load validation remain open.

### Controlled fault isolation

| Configuration | Observed result |
| --- | --- |
| Factory fan chain with SATA power only | No fan rotation |
| Factory chain with SATA and CPUFAN2 | No fan rotation; POST and BIOS otherwise operational |
| Original rear factory fan temporarily reconnected | No change to the non-rotating condition |
| Salvaged ASUS 12 V DC, 0.30 A three-pin fan on CPUFAN2 | No rotation |
| Same salvaged fan on SYSFAN3 | Fan rotated, establishing an independent functional header/fan combination |
| Factory chain on SYSFAN3, 60% fixed speed, SATA connected | Delayed/hesitant startup; some fans required manual assistance before maintaining rotation |
| Six installed factory fans on SYSFAN3, 100% fixed speed, SATA disconnected | All six reported rotating; video evidence shows three side fans in rotation |

The BIOS System 3 manual setting was changed from 60% to 100% with Smart Fan Mode disabled while the factory chain was disconnected. CPU cooler settings were left unchanged. The original rear fan was removed again, leaving three top and three side factory fans; the liquid cooler remains installed. No GPU was installed for this test.

The result establishes that SATA power is not required for motor rotation in the tested configuration, consistent with the previously recorded MUSETEX support response. Higher DC control output plausibly improved startup, but multiple configuration changes occurred between tests and no startup voltage or current was measured. CPUFAN2 failure has not been established. No further manual assistance of fan blades is recommended.

### Electrical validation boundary

- The December 18–19 manufacturer-support record reports motor current up to 0.1 A per fan at 12 V and lighting current up to 0.7 A per fan at 5 V; it identifies SATA as the lighting supply and the four-pin lead as motor power/control.
- Six motor ratings total a calculated 0.6 A (7.2 W at 12 V); these are reported ratings, not measured current or startup peaks. Lighting is disconnected during the final functional test.
- The exact SYSFAN3 current limit for this motherboard remains unverified. The fan motor label alone is ambiguous and the earlier continuity tests were inconclusive. Successful rotation does not demonstrate electrical safety, header temperature, power margin or long-term reliability.
- End the brief supervised functional test and preserve the known-good configuration with the factory fan chain disconnected until the header rating and load compatibility are verified. Do not operate the experimental chain unattended or under CPU/GPU load. Secure loose cables away from blades before subsequent testing.

### Read-only Linux hardware telemetry investigation

Ubuntu 26.04.1 LTS, kernel `7.0.0-56-generic`, booted and SSH access succeeded after two initial timeouts. The stock case fan chain was disconnected during this diagnostic phase. The `lm-sensors` package was installed, and the existing in-tree `nct6775` driver was loaded temporarily using its normal detection path (no forced device ID or ACPI override).

```bash
sudo apt install lm-sensors
sensors
ls /sys/class/hwmon/
grep -H . /sys/class/hwmon/hwmon*/name
ls -l /sys/class/hwmon/hwmon*/
lsmod | grep nct6775
modinfo nct6775
sudo modprobe nct6775
lsmod | grep nct6775
sensors
grep -H . /sys/class/hwmon/hwmon*/curr*_input 2>/dev/null
```

Initial monitoring interfaces were `acpitz` and `coretemp`. After normal module loading, `nct6792-isa-0a20` exposed five fan tachometer channels, 15 voltage inputs and additional temperature/control attributes. CPU package temperature was 33°C before loading and 32°C afterward; `fan2` reported 2209 RPM, consistent with the observed BIOS cooler tachometer (mapping not independently proven). These are idle snapshots, not fan-chain thermal tests.

The final current-input search returned no output. No standard current sensor was exposed by the loaded drivers, so Node Exporter cannot currently establish fan-header electrical load from these interfaces. Some readings (e.g., 127.5°C, −128°C, 128% PWM, zero voltage limits) are unvalidated and must not be used for alerting without mapping/calibration. No persistent module-loading or Linux fan-control configuration was changed; no Prometheus/Grafana deployment or alerting is claimed by this checkpoint.

### Disposition and next steps

| Validation item | Status |
| --- | --- |
| SYSFAN3 functionality and stock fan rotation | Passed (short functional observation) |
| Final six-fan configuration startup | Observed once; repeatability not established |
| Electrical load and header capacity | Pending |
| Chassis airflow, sustained CPU/GPU thermal testing | Pending |
| Linux motherboard telemetry discovery | Passed; sensor mapping and persistent loading deferred |
| PSU and RTX 2070 integration | Deferred; candidate PSU has reportedly suitable connectors, exact compatibility and condition require verification before installation |

Do not reuse modular PSU cables across incompatible supplies. Verify GPU power connectors, PSU specifications, cable compatibility and cooling before GPU commissioning. No new purchase, hardware certification, unattended operation or numbered Lab 04 roadmap change is implied by this record. No additional hardware was purchased for this troubleshooting session.
