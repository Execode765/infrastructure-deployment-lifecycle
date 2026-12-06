# MUSETEX Y6 — Stryker chassis acquisition

**Recorded:** 2026-12-06  
**Status:** Owner reports purchase; receipt, installation and compatibility testing not verified.  
**Cost:** Approximately US $89 before tax, roughly $100 including tax (owner estimate; receipt not reviewed).  
**Purpose:** Replacement enclosure for the legacy desktop rebuild, not evidence of completed restoration or a new technical milestone.

## Manufacturer specifications

Black Y6 ATX mid-tower, seven-fan Infinity Mirror PWM ARGB variant.

| Parameter | Published specification |
| --- | --- |
| Dimensions (D × W × H) | 425 × 275 × 398 mm (approx.) |
| Motherboards | ATX, Micro-ATX, Mini-ITX |
| GPU length limit | 410 mm |
| CPU cooler height limit | 160 mm |
| PSU length limit | 230 mm |
| Storage bays | Two 2.5-inch, one 3.5-inch |
| Included cooling | Seven 120 mm fans: three reverse-blade side, three reverse-blade bottom, one conventional rear |
| Radiator mounting | Top 360/280 mm; bottom 360 mm |
| Front I/O | USB-C, USB 3.0, USB 2.0, audio/microphone, power and reset |
| Panels | 270-degree tempered-glass viewing area; black chassis |

Source: [MUSETEX official Y6 product specifications](https://www.musetex.com/products/musetex-y6-pc-case-pre-installed-7-infinity-mirror-pwm-argb-fans-atx-mid-tower-computer-case-gaming-pc-case-with-type-c-270-full-view-tempered-glass-black). Published limits are not physical fitment results.

## Compatibility and acceptance — pending

- Verify actual delivered variant, condition, accessories and mounting hardware.
- Existing MSI Z97S SLI Krait Edition motherboard is recorded in the [historical recovery report](../04-physical-deployment/striker-rebuild/striker-hardware-recovery.md). Verify standoffs, rear I/O shield, cooler height, PSU dimensions, cable clearance and drive mounts before transfer.
- Verify fan power/header current limits and PWM control. Do not connect 5 V three-pin ARGB to 12 V four-pin RGB; verify motherboard/controller compatibility and leave unsupported lighting disconnected. Verify USB-C header availability; front USB-C may remain unused.
- Keep the previously suspected peripheral wiring isolated; do not intentionally reproduce an electrical fault. Disconnect AC before internal changes.
- When restoration is authorized, verify POST, storage detection, fan operation, temperatures and controlled stability. No tests are claimed complete.

Lab 04 Experiment 01 remains the immediate technical priority. No additional purchases or component installation authorized by this record.
