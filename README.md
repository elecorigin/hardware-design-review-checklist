# Hardware Design Review Checklist (55 Pre-Fab Checks)

A practical, engineering-focused pre-fabrication review checklist for catching schematic, power, layout, DFM, and hardware–firmware boundary defects before ordering Gerbers.

Maintained by the engineering team at [ElecOrigin](https://elecorigin.com/).

## Why This Checklist Exists

Automated ERC/DRC checks and standard PCB factory DFM checks catch trace-width or clearance violations—not the cross-layer bugs that actually force a rev-2 board spin:

- A pin assignment updated in the schematic but never synced to firmware
- A sensor or peripheral probed before its power rail stabilizes
- Missing test points, pull-ups, or SWD/JTAG/UART debug access on rev-1 hardware
- Return-path discontinuities under high-speed or sensitive analog traces

This checklist separates a **functional hardware design review** from basic factory manufacturability checks so small teams can run a consistent freeze gate before fabrication.

## What Is Covered (55 Checks)

The copy-pasteable Markdown checklist in [`checklist.md`](./checklist.md) covers all 10 review areas: **Requirements and Documentation**, **Schematic Review**, **Pin Map and Interfaces**, **Power**, **Clock, Reset, and Boot**, **Signal Integrity and Layout**, **DFM (Design for Manufacturing)**, **Testability and Debug Access**, **Firmware Interface**, and **Release Gate**.

## How to Use It

1. Copy [`checklist.md`](./checklist.md) into your repository's `.github/pull_request_template.md`, Jira release ticket, or internal design-freeze document.
2. Run a **first pass at schematic freeze** (when pin and power fixes are cheapest).
3. Run a **second pass at layout freeze** before exporting Gerbers, ODB++, centroid files, and the production BOM.
4. Record any intentional waivers alongside the exact board revision (e.g., `Rev B`) so bring-up engineers know what was verified.

## Full Guide & Companion Engineering References

- **Full 55-Point Guide (with rationale for each check):** [Hardware Design Review Checklist: 55 Checks Before You Build](https://elecorigin.com/hardware-design-review-checklist/)
- **Design Review vs. Factory DFM:** [Hardware Design Review Before You Build](https://elecorigin.com/hardware-design-review/)
- **Companion Firmware Handover Reference:** [Sample Firmware Delivery & Bench Acceptance Package](https://elecorigin.com/firmware-delivery-sample/) (hardware-revision pairing, reproducible builds, and bench pass/fail criteria)
- **Companion GitHub Repo (Firmware Handover):** [elecorigin/firmware-handover-template](https://github.com/elecorigin/firmware-handover-template)

## Contributing

Issues and pull requests adding concrete, field-tested review checks (especially for low-power battery designs, high-voltage isolation, or Embedded Linux bring-up) are welcome.

## License

Released under the [MIT License](./LICENSE). Free to adapt for internal engineering teams and commercial hardware projects.
