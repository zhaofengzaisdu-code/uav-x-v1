# UAV-X Circuit Academy — Game Specification V2

Status: implementation baseline; not a claim that all gameplay is complete.
Priority: finish the mobile game before returning to UAV-X hardware parameter design.

## Product rule

This is an electronics learning game, not a sci-fi wiring puzzle. The game must teach real circuit structure:
- Every component uses a real symbol, reference, value/part number, physical pin number and electrical pin name.
- Nets are explicit and shared between the game model, schematic view and connection validator.
- A visual wire is never treated as connected unless the underlying net model says it is.
- A module's reference schematic is an actual KiCad-exported schematic image or a verified schematic source. Do not draw substitute symbols and present them as a real schematic.
- Until a part number and datasheet pinout are verified, show the pin as provisional and do not score it as a validated physical pin.

## First playable product (M1)

The learner combines 18 functional modules into a phone-controllable quadrotor system. M1 is a system assembly and behavior demonstration, not a stabilized flight simulator.

### Six categories / eighteen modules

The following is a functional catalogue for the game. Physical component-level pin maps are bound later to verified part numbers and schematic sources.

| Category | ID | Module | Learning purpose |
|---|---|---|---|
| Power | PWR-01 | 4S battery input | Battery polarity, connector and voltage domain |
| Power | PWR-02 | Input protection | Fuse, reverse-polarity protection and transient clamp |
| Power | PWR-03 | DC/DC rails | Buck/LDO rails and common return |
| Flight controller | FC-01 | MCU core | MCU power domains and core connections |
| Flight controller | FC-02 | Clock / reset / boot / SWD | Clock, reset, boot straps and debug |
| Flight controller | FC-03 | Motor signal generation | Four timer/DMA-backed motor control outputs |
| Sensors | SNS-01 | Dual IMU | Primary/secondary IMU buses and interrupt lines |
| Sensors | SNS-02 | Barometer | Pressure sensor bus and local supply |
| Sensors | SNS-03 | Magnetometer | Heading sensor bus and placement awareness |
| Communication | COM-01 | RC command receiver | Phone/remote command input abstraction |
| Communication | COM-02 | Telemetry link | UART telemetry interface |
| Communication | COM-03 | Expansion bus | CAN / UART / I²C external interfaces |
| Propulsion | MOT-01 | ESC interface | Signal, ground reference and ESC power separation |
| Propulsion | MOT-02 | Four-motor mapping | Motor numbering and X-frame positions |
| Propulsion | MOT-03 | Power distribution | Battery-current paths and motor supply branches |
| Video | VID-01 | HD camera | Camera power and video interface |
| Video | VID-02 | Video transmitter | Digital video link and antenna interface |
| Video | VID-03 | 1 km link budget | Antenna, line-of-sight and link-budget concepts |

## M1 interaction and acceptance

1. Display all 18 modules together in a mobile-friendly inventory.
2. Provide a clear system-level target/reference before the learner starts connecting.
3. Let the learner connect modules using real logical interfaces; each interface states direction, bus/signal name, voltage domain and connector/pin identity where verified.
4. Validate compatibility from structured data, not screen coordinates.
5. When PWR-01, PWR-02 and PWR-03 are correctly assembled, animate them merging into a power subsystem. Do not hide their underlying circuit details.
6. Provide gentle guidance, clear incorrect-connection feedback and success sounds.
7. Once all 18 modules form the system, unlock a phone remote with Up, Down, Yaw Left/Right and Roll Left/Right.
8. Show four motor outputs individually. Use a documented X-frame motor map and mixer. This is a control-allocation visualization only; it does not model real attitude dynamics or flight stability.
9. Persist progress locally and provide reset/undo.

## M2 learning expansion

After M1 system assembly is playable, allow each of the 18 modules to open its verified schematic and reveal component-level learning tasks. Use real KiCad exports; no disconnected illustrative wires.

## M3 validation and behavior

- Test correct and incorrect connections against net/interface data.
- Verify motor order, rotation direction and command-to-motor mixing.
- Clearly label the demonstration as an educational mixer visualization, not a PX4 SITL simulation or flight certification.

## Mobile UX

- iPhone portrait layout first.
- Keep guidance above the work area.
- Avoid forcing all 18 modules into a cramped fixed canvas; use a scrollable categorized tray and a clear workspace.
- Touch targets at least 40 CSS px.
- Avoid requiring keyboard input for normal gameplay.
- Include sound toggle, reset, undo, progress and accessible text labels.

## Release gates

### Gate A — M1 playable
- [ ] All 18 modules visible and categorized.
- [ ] System-level reference is displayed before tasks.
- [ ] Real interface compatibility checks work.
- [ ] Power subsystem merge animation works.
- [ ] Phone remote drives a four-motor mixer visualization.
- [ ] iPhone portrait interaction tested.

### Gate B — M2 real schematics
- [ ] Every module has a verified schematic image/source.
- [ ] Component references, values and physical pin numbering match the source.
- [ ] No disconnected wires or invented pin maps.

### Gate C — M3 learning validation
- [ ] Wrong connections produce useful explanations.
- [ ] Correct connections advance tasks.
- [ ] Motor order and mixer behavior have test cases.

## Known current prototype limitation

The existing `academy/index.html` is an M1-01 single-board wiring prototype. It contains hand-authored SVG reference artwork and an isolated nine-component input-protection exercise. It is not yet the requested six-category / eighteen-module Academy. Its hand-drawn symbols and candidate pin labels must not be treated as verified production schematics or physical pinouts. Replace/retire that representation when verified KiCad exports and source data are ready.
