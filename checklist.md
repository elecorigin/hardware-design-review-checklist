# Pre-Fabrication Hardware Design Review Checklist (55 Checks)

> Full guide with engineering rationale: [https://elecorigin.com/hardware-design-review-checklist/](https://elecorigin.com/hardware-design-review-checklist/)

## Review Sign-Off
- **Project / Board:** `[Board Name]`
- **Board Revision:** `[Rev A / Rev B]`
- **Review Gate:** `[ ] Schematic Freeze` / `[ ] Layout Freeze`
- **Paired Firmware Target:** `[vX.Y-bringup]`
- **Reviewer / Date:** `@engineer` · `YYYY-MM-DD`

## 1. Requirements and Documentation

- [ ] 1. A requirements document exists, is versioned, and matches the schematic revision being reviewed.
- [ ] 2. Every requirement maps to a circuit block, a firmware behavior, or a test — nothing is unowned.
- [ ] 3. The BOM matches the schematic: every part listed, with correct quantities, values, and package.
- [ ] 4. Datasheets are on file for every active part; no part was chosen from memory or a previous project.
- [ ] 5. A change log records what changed since the last revision, and why.

## 2. Schematic Review

- [ ] 6. Every pin is connected as intended; no input is left floating and unused pins are terminated per the datasheet.
- [ ] 7. Net names are unique; no two nets accidentally share a name.
- [ ] 8. Component values and ratings suit the actual voltages, currents, and temperatures in this product.
- [ ] 9. Decoupling is present on every power pin, per the datasheet — drawn in the schematic, not assumed.
- [ ] 10. Reset and clock circuits are complete: pull-ups, load capacitors, and termination where required.
- [ ] 11. Every connector pin is defined; no connector pin is left unlabeled or unconnected without a reason.
- [ ] 12. Protection is present where the product meets the outside world: ESD, reverse polarity, and overvoltage.
- [ ] 13. Every power rail has a source; no rail is assumed present that nothing supplies.

## 3. Pin Map and Interfaces

- [ ] 14. One versioned pin map table exists, owned by one person, and matches the schematic and the firmware.
- [ ] 15. No pin is assigned to two peripherals, and no boot-strapping pin is reused as an output.
- [ ] 16. Debug UART and SWD pins are not shared with production sensors.
- [ ] 17. Interface voltage levels match on both sides — 3.3 V against 1.8 V, with level shifting where needed.
- [ ] 18. Connector pinouts are checked against the mating part's datasheet, not against the last project.

## 4. Power

- [ ] 19. A power budget exists: worst-case current per rail, with margin, at temperature extremes.
- [ ] 20. Regulator input and output ranges cover the full input voltage range, including transients.
- [ ] 21. The power-up sequence is defined: rail order, ramp times, and when reset is released.
- [ ] 22. Brown-out and low-battery behavior is defined, not something to discover in the field.
- [ ] 23. Thermal numbers are checked: worst-case dissipation per part, junction temperature within rating.
- [ ] 24. Grounding is intentional — single-point or partitioned grounds, with continuous return paths.
- [ ] 25. Fuses and protection are sized to this load, not copied from another board.

## 5. Clock, Reset, and Boot

- [ ] 26. Crystal or oscillator load capacitors match the crystal specification and the MCU's requirements.
- [ ] 27. The reset circuit holds reset for the required time at the slowest power ramp.
- [ ] 28. Boot mode pins are strapped correctly for the intended boot source.
- [ ] 29. A watchdog is present and configured, with a timeout that suits the slowest legitimate operation.

## 6. Signal Integrity and Layout

- [ ] 30. High-speed and sensitive signals are routed first, with controlled impedance where required.
- [ ] 31. Return paths are continuous under fast signals; no splits under critical traces.
- [ ] 32. Decoupling capacitors sit close to the pins they serve, on the same layer where possible.
- [ ] 33. Analog and digital sections are separated, and sensitive analog traces are kept from switching noise.
- [ ] 34. Antenna and RF keep-out is respected — no ground plane or traces under the antenna area.
- [ ] 35. Hot parts sit away from temperature-sensitive parts, with airflow considered.
- [ ] 36. Mechanical fit is checked: the board fits the enclosure, and mounting holes, connectors, and keep-outs match the mechanical drawing.

## 7. DFM (Design for Manufacturing)

- [ ] 37. Trace widths and clearances meet the fabricator's capabilities.
- [ ] 38. Footprints match the actual parts — checked against the datasheet, not the library default.
- [ ] 39. Assembly access is real: parts are reachable for placement, inspection, and rework.
- [ ] 40. Panelization and fiducials are defined, and board edge clearance is respected.
- [ ] 41. Solderability is checked: thermal relief on ground-connected pads, no tombstoning risk on small passives.

## 8. Testability and Debug Access

- [ ] 42. Test points exist on every power rail, key signal, and communication bus.
- [ ] 43. SWD or JTAG and a debug UART are reachable on the assembled board.
- [ ] 44. A bring-up firmware build is planned, with logging that survives into early production.
- [ ] 45. Bed-of-nails or boundary test access is considered for production volumes.
- [ ] 46. Every test in the test plan maps to an accessible point — nothing is tested by assumption.

## 9. Firmware Interface

- [ ] 47. Driver init order matches the hardware power-up sequence, with readiness checks instead of fixed sleeps where a status read exists.
- [ ] 48. Interrupt lines, DMA channels, and timers are assigned without conflict.
- [ ] 49. The communication protocol is versioned, and the message format is defined in one place both sides share.
- [ ] 50. A worst-case timing budget is written down per interface — response times at temperature and voltage corners.
- [ ] 51. Firmware can detect and report hardware faults — a missing sensor, a bus error — instead of failing silently.

## 10. Release Gate

- [ ] 52. Every finding has an owner and a decision: fix it, accept it with a written reason, or defer it with a date.
- [ ] 53. The reviewer is someone who did not design the board.
- [ ] 54. The checklist is signed off against the exact schematic and layout revisions being released.
- [ ] 55. The files released match what was reviewed — no silent edits after sign-off.
