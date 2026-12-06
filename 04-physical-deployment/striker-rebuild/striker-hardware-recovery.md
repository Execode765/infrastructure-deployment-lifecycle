# Striker — Legacy Desktop Hardware Recovery

**Date:** December 5, 2026

**Status:** Initial operational recovery achieved; comprehensive assessment deferred until after Lab 04. This is supplemental infrastructure evidence, not a numbered lab.

## Initial condition and environment

Desktop reportedly unused for approximately four years following a power-on failure. Initial attempts produced a brief flicker followed by immediate shutdown; another attempt often required cycling AC power. Hardware identified during recovery: MSI Z97S SLI Krait Edition, Intel Core i7-4790K at 4.00 GHz, 32 GB DDR3-1600, Samsung 850 EVO 500 GB SSD and Western Digital drive. No dedicated GPU installed. BIOS E7922IMS V10.6.

## Diagnostic sequence and observations

- Disconnected front USB (JUSB1); initial symptom persisted.
- Tested the power switch with a digital multimeter while AC power was disconnected. Released switch showed no reading; pressed switch produced a low reading. Preliminary functional pass, not a calibrated electrical certification.
- Original CMOS battery measured zero according to the operator and was replaced.
- Disconnected peripheral/storage power connections during troubleshooting. Sustained power subsequently returned. Fans and one drive were reconnected with sustained operation; an upper-panel peripheral power connection remained isolated.
- POST displayed CPU, memory and storage detection and a firmware-defaults prompt.
- Entered MSI Click BIOS 4; observed CPU temperature 41°C, motherboard temperature 31°C, and 32768 MB memory. These are point-in-time readings, not stability tests.
- Successfully booted the existing Windows installation to the desktop using integrated graphics. No major hardware replacement or OS reinstall was required.

## Interpretation and limitations

The upper-panel peripheral or associated wiring is a strong working suspect, but an electrical short has not been confirmed. CMOS replacement and peripheral isolation both preceded recovery, so their individual causal contributions cannot be established. The exact upper-panel assembly and connector type remain unverified. Successful boot does not certify PSU, memory, storage or cooling health. Windows version and patch status remain unverified.

## Preservation and next steps

Leave the suspected peripheral disconnected; do not deliberately reproduce a suspected electrical fault. Disconnect AC before internal hardware changes. Review existing files and verify external backups before destructive changes. Assess OS security/support status before network exposure. After Lab 04, perform hardware inventory, storage health checks, thermal and fan verification, CMOS retention checks, PSU assessment and controlled stability testing. Identify any candidate salvaged GPU and verify compatibility, power and cooling before installation. Linux deployment and experimental GPU drivers are not authorized by this checkpoint.

## Engineering lesson

**Let diagnostic evidence drive component replacement, rather than using component replacement as the default diagnostic method.**

Demonstrated skills: electrical switch testing, peripheral fault isolation, firmware inspection, hardware inventory and operating-system recovery. Root cause and comprehensive restoration remain open.

**Roadmap:** Pause Striker technical restoration here; Lab 04 Experiment 01 remains the next numbered lab checkpoint.
