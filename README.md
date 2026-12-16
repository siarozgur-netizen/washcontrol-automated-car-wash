<div align="center">

# WashControl

### A modular controller concept for self-service vehicle wash stations

![ESP32](https://img.shields.io/badge/Platform-ESP32-0ea5e9?style=for-the-badge&logo=espressif&logoColor=white)
![Embedded](https://img.shields.io/badge/Domain-Embedded%20Systems-7c3aed?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Prototype%20Planning-f59e0b?style=for-the-badge)

**QR authorization · timed wash cycles · independent water and foam control**

</div>

---

![Proposed system architecture](docs/images/washcontrol-architecture.svg)

> The block diagram is conceptual and is not a final wiring diagram.

## Overview

WashControl explores a low-cost, modular controller for a self-service car wash. A customer authorizes a wash, selects water or foam, and the controller operates the selected output for a defined time. The design also includes a stop control, status indicators, and a usage counter.

The project began with a Raspberry Pi-based concept and moved toward an ESP32 controller to reduce cost and simplify deployment. This repository documents the design and integration plan; it does not claim a production-ready installation.

## System concept

~~~mermaid
flowchart LR
    A["QR reader / payment input"] --> B["ESP32 controller"]
    B --> C["Timer and cycle logic"]
    C --> D["Water relay output"]
    C --> E["Foam relay output"]
    F["Stop button"] --> B
    G["Status lamps and counter"] <-- B
~~~

## Planned hardware

| Subsystem | Current direction |
| --- | --- |
| Controller | ESP32 |
| QR input | GM65 QR reader |
| Output switching | 4-channel relay module; ULN2803A considered for interface stages |
| Field power | 24 V control/actuator side with a 5 V buck supply |
| Operator controls | Water, foam, and stop buttons; status lamps |
| Enclosure | Weather-resistant panel enclosure concept |

Exact field wiring and the car-wash machine's enable terminals still need confirmation before integration.

## Intended behavior

- Validate a start authorization before enabling a wash cycle.
- Run water and foam as separate timed outputs.
- Let the operator stop an active cycle.
- Show active/idle status and record usage.
- Keep the payment/authorization interface separate from the relay-control layer.

## Current status

**Design and hardware selection.** The ESP32-based direction and main system blocks are defined. Site-specific interface checks, firmware, enclosure integration, and end-to-end validation remain to be completed.

## Roadmap

- [ ] Confirm the wash machine's start/enable input and field voltages.
- [ ] Define the authorization message and offline behavior.
- [ ] Implement a state machine for idle, active, stopped, and expired cycles.
- [ ] Integrate the relay outputs and operator controls.
- [ ] Add fault handling and persistent usage counts.
- [ ] Document wiring, enclosure layout, and validation results.

## Repository structure

The project will grow into firmware, wiring references, enclosure drawings, and test notes as those artifacts are produced. Planned hardware and behavior are labeled as design intent until verified on the prototype.

## Engineering notes

- [System architecture](docs/system-architecture.md): functional sequence, state machine, hardware boundaries, and validation plan.
- [Site interface checklist](docs/site-interface-checklist.md): field measurements and machine inputs to confirm before integration.

## About

A personal embedded-systems project focused on practical automation, modular I/O, and a clear path from prototype design to field integration.
