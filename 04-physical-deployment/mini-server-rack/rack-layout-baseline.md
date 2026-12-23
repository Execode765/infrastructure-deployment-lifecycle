# Mini server rack — layout baseline

**Date:** 2026-12-23

**Status:** Owner-approved layout; virtual configuration saved and retrieved at revision 12. Physical installation is owner-reported, not independently inspected or fully commissioned.

[MiniRackBuilder workspace](https://minirackbuilder.com/b/u9hdyetsrv) (live, may change).

| Position (top-down builder numbering) | Component | Status |
| --- | --- | --- |
| U1 | GeeekPi 12-port 10-inch patch panel (catalog DP-0034, 0.5U) | Delivered Dec 20; top position approved; exact label and mounting to verify |
| U2 | MikroTik CRS310-8G+2S+IN | Installed; initial management commissioning documented separately |
| U3 | Free | Reserved |
| U4 | HP EliteDesk 800 G5 Mini, node 01 | Owner reports installed; hardware and service acceptance pending |
| U5 | Free | Reserved |
| U6 | HP EliteDesk 800 G5 Mini, node 03 | Owner reports installed; hardware and service acceptance pending |
| U7–U11 | Free | Reserved |
| U12 | ElecVoztile 10-inch 1U eight-outlet PDU | Delivered Dec 20; owner reports installed at bottom |

DeskPi RackMate T2 12U enclosure. Existing virtual switch and node positions retained; exact physical U positions and mounts have not been measured. Builder reports 5U occupied, 7U free, zero errors and warnings, all listed equipment owned, and unlisted visibility. LCD placeholder absent. Catalog power estimates: 26 W idle, 164 W maximum for modeled equipment only; not measured consumption or circuit qualification. No cable mappings recorded.

PDU advertised ratings: 125 V, 15 A, 1875 W, eight rear flexible outlets, 6 ft input cable, overload switch. Verify physical label, safety listing, grounding, circuit capacity and cable clearance before acceptance. Advertised maximum is not a continuous-load target.

## External compute

HP Z2 G5 SFF (node 02, designated accelerator) and Stryker remain outside the rack; ASUS laptop remains external. Z2 receipt and commissioning not established by this layout. Proxmox and virtual firewall remain planned; NAS deferred.

## Remaining acceptance work

Verify physical mounting and clearances, node identity/specifications and power adapters, patch-panel port mapping, PDU electrical suitability, cable routing, measured power and temperatures, and node/network service commissioning. No additional purchases authorized. Layout finalization is administrative; technical roadmap unchanged.
