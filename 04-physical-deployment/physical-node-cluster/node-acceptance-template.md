# Physical node acceptance template

**Status:** Reusable checklist, not evidence of a completed test. Copy to a node-specific commissioning record when validation begins.

## Identity and receiving

- Asset ID / node number:
- Model / verified form factor:
- Receipt date and condition:
- Test date / operator:
- CPU, installed RAM, storage devices and interfaces:
- BIOS/UEFI version, power adapter or PSU details:
- Data preservation requirements / authorization boundaries:
- Evidence references (redacted for public release):

## Validation record

Use Pending / Pass / Fail / Blocked / Not applicable. Record actual results and exceptions; do not inherit results from another node.

| Check | Method / acceptance criterion | Status | Observation / evidence |
| --- | --- | --- | --- |
| Physical inspection | Identify hardware; inspect case, ports, cooling and connectors; confirm safe power before energizing | Pending | |
| CPU identification | Verify model, cores and expected configuration | Pending | |
| Memory identification and diagnostics | Verify installed capacity; complete appropriate memory diagnostic with no reported errors | Pending | |
| Storage identification and health | Identify media and read health/diagnostic data; preserve existing data, no destructive tests without approval | Pending | |
| Firmware and virtualization readiness | Record boot mode, firmware revision, CPU virtualization options and compatibility; changes separately reviewed | Pending | |
| Cold start and reboot | Verify repeatable POST and boot without unexplained faults | Pending | |
| Power and cooling | Verify suitable power source, connectors, airflow, fans and temperatures; stop on abnormal behavior | Pending | |
| Network hardware | Verify interface identity, link negotiation and basic connectivity where authorized | Pending | |
| Bounded stability test | Define safe duration and workload, record temperature and errors; only after cooling/power checks | Pending | |
| Acceptance review | Summarize observed evidence, remaining risks, next action and owner decision | Pending | |

## Findings and change log

- Observed issues:
- Hypotheses / diagnostic actions:
- Confirmed findings:
- Changes and rollback method:
- Remaining tasks:
- Acceptance decision and date:

Keep node-specific technical evidence separate. Record tested conditions and limitations; do not assert unattended operation, cluster health, workload readiness or long-term reliability from a short bench test.
