---
title: Software Proposal
---

## Introduction
This page will go through our **software proposal** and all the results we had with our product 


## Research Question

* How can a compact, low-cost LiDAR sensor be designed to deliver reliable real-time depth perception for robotics and automated systems while maintaining commercial-grade 
* What hardware and software design choices most effectively reduce LiDAR production cost without sacrificing durability, accuracy, and ease of deployment?
* How does lowering the cost barrier of advanced 3D vision affect the adoption, efficiency, and competitiveness of smart automation solutions in commercial markets?


## Images

![image caption](image/TeamSoftwareProposaldrawio.png)
![dead bug circuit](image/Image01.jpg){style width:"350" height:"300;"}
**Figure 2:** Early PCB working design


![showcase](image/ImageShowcase.png)
**Figure 3:** Innovation Showcase Spring '25, where the products were a STEM-themed display that demonstrates a single scientific/engineering concept with the intended user of K-12 students interested in learning about science, technology, engineering, or math.


---
title: Software Design and Team Report
---

### Team 105 Individual Datasheets

| Team Member | Subsystem | Individual Datasheet |
| :--- | :--- | :--- |
| **Jose Baldenegro** | Power Distribution & Current Monitoring Board | [Jose Baldenegro Datasheet](https://jabalden-max.github.io/JaBalden_RAS304_F26/) |
| **Khun Oo** | Data Collection Board | [Khun Oo Datasheet](https://wanderer-annoy.github.io/khunoo_RAS304_F26/) |
| **Mohammed Al Rasbi** | Interpretation & Haptic/Audio Alert Board | [Mohammed Al Rasbi Datasheet](https://rasbi-m.github.io/malrasbi_RAS304_fall26/) |
| **Isaiah Cruz** | Trigger / Control Subsystem | [Isaiah Cruz Datasheet](https://crimisonshadow.github.io/-iccruz_RAS304_F26/) |
| **William** | Laser / Scanning Subsystem | [William Layja Datasheet](https://williamlayja.github.io/wlayja_RAS304_F26/) |

---

## Software Design

### Overview & Architecture Decisions

The Team 105 Handheld LiDAR Accessibility Aid coordinates five subsystems—Power Distribution, Trigger, Laser/Scanning, Data Collection, and Interpretation—built around PIC18F57Q43 Curiosity Nano microcontrollers communicating over 115200 baud, 8N1 UART interfaces. Modular firmware files (`main.c`, `config.h`, `mcc_glue.h`, `team_stubs.c/.h`, `lidar.c/.h`, `motor.c/.h`, `console.c/.h`, and `scan_math.h`) separate hardware initialization, sensor parsing, scan math, motor/alert actuation, and serial console output so individual modules can be tested with stubs before full-system integration. Grounding the design in PIC18F57Q43 peripherals and clear module boundaries keeps timing deterministic and lets team members iterate on individual subsystems without waiting on every board to be assembled simultaneously. Using separate source and header pairs with explicit stub replacements also prevents compile-time deadlocks when a teammate's hardware interface or downstream board is still under revision.

---
title: Software & Hardware V2.0
---

## Version 2.0 System & Software Improvements

In Version 1.0/1.1 of the Handheld LiDAR Accessibility Aid, five separate PIC18F57Q43 Curiosity Nano boards coordinate power distribution, user trigger input, LiDAR scanning, scan data collection, and audio/haptic interpretation over 115200 baud UART links. Based on schematic analysis, bench testing, and subsystem integration, a Version 2.0 revision would focus on the following improvements:

1. **Unified Power Rail & Software-Controlled Load Switching:** In Version 1.0, the Power Board (`J4`, `J5`, `J6`) supplies power continuously whenever 12 V is connected to `J1`, and the firmware can only report overcurrent events over UART rather than isolating a fault. Version 2.0 would add microcontroller-driven load switches or e-fuses on each subsystem output so firmware can shut down a faulted rail while keeping the rest of the system alive, while standardizing on regulated 5 V logic distribution across all boards.
2. **Standardized Packet Framing, Checksums, and Heartbeats:** Because scanning, data collection, and interpretation run across independent UART links (`J1`, `J2`, `J3`), Version 2.0 would enforce a unified binary or framed packet protocol with start/end delimiters, CRC/checksum validation, and periodic subsystem heartbeat packets so dropped bytes or disconnected ribbon cables are detected immediately.
3. **Closed-Loop Fault Telemetry Across All Boards:** Version 2.0 would expand current and battery voltage telemetry on the Power Board using high-side sensing (such as an `INA180` on the motor and logic rails) and broadcast battery state-of-charge warnings to the Interpretation Board so the user receives a distinct low-battery audio/haptic cue before brownout occurs.
4. **Consolidated Board Architecture & Keyed Interfaces:** Moving from five separate development boards to a tighter, unified carrier or fewer integrated PCBs—paired with keyed connectors and clearly labeled RX/TX silkscreen markings—would eliminate ribbon-cable wiring confusion and reduce overall enclosure size for handheld portability.

### How Software Meets Product Requirements

The software architecture maps directly to Team 105's accessibility and embedded system requirements across sensing, processing, actuation, and diagnostics:

- **Real-Time Obstacle Detection & Alerting**
  - Consumes LiDAR distance data over UART at 115200 baud (8N1) and begins user alerts once an obstacle enters the 100 cm detection range.
  - Escalates audio feedback through stepped frequencies (~750 Hz, 1.2 kHz, and 1.8 kHz) while shortening vibration pulse intervals (650 ms, 400 ms, and 250 ms) as proximity tightens.
  - Keeps threshold transitions responsive so approaching obstacles produce timely changes in speaker pitch and haptic pulse cadence without requiring sighted confirmation.
- **Subsystem Coordination & Buffering**
  - Receives scan requests and trigger state from the Trigger Board, exchanges LiDAR and scanning data with the Laser/Scanning Board, and buffers collected samples for downstream interpretation.
  - Forwards processed scan information over UART to the Interpretation Board and provides serial console output for bench visibility.
  - Decouples incoming serial reception and sample buffering from outgoing alert generation so scan bursts do not starve status reporting.
- **Power & Fault Visibility**
  - Averages 16 ADC readings on the Power Board's motor current-sense channel (0.1 Ω shunt with gain of 11) to drive load (>100 mA) and overcurrent (≥2500 mA, clearing below 2300 mA) LEDs and report milliamps over UART twice per second.
  - Tracks rail and logic assumptions (such as 3.3 V logic interfaces and 5 V / 9 V / 12 V power rail contexts) so firmware status reporting matches actual hardware behavior.
  - Uses hysteresis between the 2500 mA overcurrent trigger and 2300 mA clear threshold to prevent rapid LED/flag chatter near current boundaries.

### Message Structure & Protocol Design

Inter-board communication relies on consistent serial framing, clear threshold mapping, and clean software interfaces:

- **UART Framing & Baud Rate**
  - Standardizes serial links at 115200 baud, 8N1 across subsystem UART connections so scan streams, trigger events, and diagnostic telemetry share predictable bit timing.
  - Separates dedicated UART ribbon links between boards from power/ground connections so serial signaling stays organized during bench and system testing.
  - Uses a common baud rate across PIC18F57Q43 nodes so serial analyzers, console monitors, and board-to-board links work with uniform timing settings.
- **Payload & Threshold Semantics**
  - Encodes distance measurements and telemetry values so receiving firmware can evaluate proximity bands (starting at 100 cm) or current thresholds (100 mA load indication and 2500 mA overcurrent warning) directly.
  - Formats human-readable console and UART telemetry strings (such as current in mA and overcurrent flags) alongside structured scan/alert data to simplify live debugging.
  - Maps parsed distance and fault states cleanly to downstream alert generators or serial logs without embedding hardware pin numbers inside message payloads.
- **Decoupled Module Interfaces**
  - Isolates PIC MCC/register setup (`config.h`, `mcc_glue.h`) from application logic (`main.c`, `lidar.c/.h`, `motor.c/.h`, `console.c/.h`, `scan_math.h`) and test stubs (`team_stubs.c/.h`).
  - Keeps message parsing and alert/scan math portable and easy to unit-test or substitute during staged bring-up.
  - Centralizes clock, peripheral, and pin-mapping glue code so changes to peripheral assignments do not require rewriting application-level scan or alert logic.

### Top 5 Biggest Software Design Changes Since Software Proposal

1. **Standardized 115200 Baud 8N1 UART Data Flow Across Subsystems:** Early planning required consistent inter-board serial communication across the scanning, data collection, and interpretation nodes. Standardizing on 115200 baud, 8N1 UART links kept data transfers uniform across PIC18F57Q43 subsystems and simplified logic/console verification during integration. It also gave every team member a single baseline serial configuration when hooking up ribbon cables or inspecting traffic on a terminal.
2. **Modular C File Split with Hardware Stubs (`team_stubs.c/.h`, `scan_math.h`, `lidar.c/.h`, `motor.c/.h`, `console.c/.h`):** Developing across multiple hardware boards simultaneously risked stalling firmware progress while waiting on external sensor streams or actuator boards. Splitting functionality into dedicated C source/header modules and stubs allowed independent compilation and testing of scan math, console logging, and subsystem interfaces before full hardware assembly. This structure also made it straightforward to swap simulated inputs for live UART streams once neighboring boards came online.
3. **Multi-Band Distance-to-Audio/Haptic Mapping (100 cm Entry):** A single static alarm would not convey changing obstacle proximity effectively to a user. The software design evolved around a 100 cm alert onset with stepped audio frequencies (~750 Hz, 1.2 kHz, and 1.8 kHz) paired with shorter vibration intervals (650 ms, 400 ms, and 250 ms) as distance decreases. Layering both pitch and pulse cadence gave the user unmistakable spatial cues as hazards moved closer.
4. **Separated Bench-Verification Firmware from Full Integration Firmware:** Troubleshooting hardware wiring, I²C acknowledgments, ADC scaling, and UART links at the same time as full LiDAR streaming made fault isolation harder during bring-up. Creating standalone bench-verification programs—such as button-triggered speaker and vibration tests with I²C NACK LED flashing and UART current monitoring—enabled targeted hardware checks prior to running integrated firmware. That separation let the team confirm power rails, actuator drivers, and sensor channels one piece at a time before combining full system loops.
5. **Alignment with Power-Rail & Hardware Revision Constraints:** Miscommunication around power expectations (9 V vs. 5 V / 12 V rails) and hardwired, non-switched power outputs shaped how subsystems reported status. The software design adapted to monitor and report conditions over UART and status LEDs while respecting hardware-controlled power rails and PIC18F57Q43 pin/MCC configurations. Rather than assuming firmware could cut power to a faulted rail in hardware, status code focused on accurate sensing, clear LED/UART reporting, and safe operation within existing hardware limits.

### Diagrams

![Team Software Architecture Diagram](image/TeamSoftwareProposaldrawio.png)
![Team Block Diagram](image/lidar-team-block-diagram.drawio.webp)

---

### Reflection & Lessons Learned

## Lessons Learned (Top 10)

1. **Confirm exact power rail voltages and current budgets across every board before starting schematic capture:** Early miscommunication around whether subsystems expected 9 V, 12 V, or regulated 5 V caused avoidable schematic and PCB revisions, proving that shared interface control documents must lock voltage levels and current limits upfront.
2. **Keep a single source of truth for pinouts, UART baud rates, and RX/TX orientation:** Agreeing early on 115200 baud, 8N1 framing, and explicit pin-1 / RX-to-TX crossover conventions prevented wiring reversals during multi-board integration.
3. **Validate subsystems incrementally on a breadboard before committing to final board bring-up:** Prototyping and testing hardware and firmware on a breadboard allowed rapid debugging with on-hand parts at zero extra cost while proving circuit behavior prior to PCB assembly.
4. **Add unambiguous polarity marks, pin-1 indicators, and grouped test points to every PCB:** Installing components backward during bring-up demonstrated that clear silkscreen cathode marks, keyed connectors, and nearby ground reference pads save significant troubleshooting time.
5. **Run Design Rule Checks (DRC) and Design for Manufacturing (DFM) checks after every schematic update:** Re-running DRC and verifying footprints against physical components before exporting Gerbers catches clearance violations and footprint mismatches before fabrication.
6. **Build standalone hardware-verification firmware before full-system integration:** Creating simple bench-test programs—such as button-triggered audio/haptic tests and UART current-reporting scripts—made it easy to isolate hardware faults from integration bugs.
7. **Design fault containment into power distribution rather than relying on a single shared fuse:** Relying on one main polyfuse means a fault on a high-current motor rail can reset the microcontroller and cut off diagnostic telemetry.
8. **Account for thermal dissipation in linear regulators early in the power budget:** Dropping 12 V down to 5 V through a linear regulator like the LM7805 wastes roughly 2 W as heat under load, making switching buck converters or matched input rails essential for compact enclosures.
9. **Keep firmware modular with clean hardware-abstraction headers:** Separating LiDAR parsing, motor actuation, console output, and scan math into dedicated C source and header files allowed team members to test logic independently using stubs before all boards were connected.
10. **Maintain synchronized version control for ECAD archives, Gerbers, BOMs, and documentation:** Tagging and archiving matched schematic PDFs, Gerber packages, BOM spreadsheets, and MPLAB X projects directly in GitHub prevented version drift during final report assembly.

---

## Recommendations for Future Students

1. **Lock your team's Interface Control Document (ICD) in the first two weeks:** Document every connector pinout, UART baud rate, logic voltage level, and power rail limit in one shared table so no teammate designs around conflicting voltage assumptions.
2. **Test each subsystem independently with dedicated bench firmware before connecting all boards together:** Write a small self-test program for each board's sensors, actuators, and UART links so you can verify hardware functionality in isolation.
3. **Print a 1:1 paper check of your PCB layout and verify every footprint against physical parts before ordering:** Checking connector keys, headers, and polarized components against actual hardware prevents costly board spins and soldering rework.
4. **Place dedicated test points and ground loops on every power rail and communication bus:** Adding labeled pads for power rails, UART TX/RX, and analog sense signals makes oscilloscope and multimeter verification dramatically faster during lab checkoffs.
5. **Commit documentation, exported images, and zipped project archives to GitHub continuously throughout the semester:** Hosting all diagrams, BOMs, and code archives directly in your repository as you go avoids broken links and last-minute formatting crunch before the final deadline.


