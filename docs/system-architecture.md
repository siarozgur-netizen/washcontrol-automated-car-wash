# WashControl — System Architecture

This document separates the current design direction from items that still need confirmation at the wash-station site. It is an engineering plan, not a commissioning record.

## Design goal

Provide a controller that accepts a start authorization, runs a timed wash function, and switches water and foam as separate outputs. A user-accessible stop control and clear status indication are part of the intended interface.

## Block diagram

~~~mermaid
flowchart LR
    A["QR / payment interface"] --> B["ESP32 application"]
    B --> C["Authorization and cycle state"]
    C --> D["Water output interface"]
    C --> E["Foam output interface"]
    F["Stop input"] --> B
    B --> G["Status indicators"]
    B --> H["Usage counter"]
    I["24 V field supply"] --> D
    I --> E
    J["5 V buck supply"] --> B
~~~

The diagram shows intended boundaries. It does not define final wiring, isolation, or the payment protocol.

## Functional sequence

1. **Idle:** outputs are inactive and the controller waits for an authorization.
2. **Authorization check:** validate the QR/payment input according to a protocol that is still to be specified.
3. **Ready:** accept the selected wash function.
4. **Active:** energize only the selected output and count down the configured duration.
5. **Stop or timeout:** de-energize outputs and return to idle.
6. **Fault:** keep outputs inactive and indicate the fault until a defined recovery action.

~~~mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Authorizing: input received
    Authorizing --> Ready: accepted
    Authorizing --> Idle: rejected
    Ready --> WaterActive: water selected
    Ready --> FoamActive: foam selected
    WaterActive --> Idle: timeout or stop
    FoamActive --> Idle: timeout or stop
    Ready --> Idle: stop
    Idle --> Fault: controller or I/O fault
    Fault --> Idle: recovery
~~~

## Hardware direction

| Subsystem | Current direction | Open detail |
| --- | --- | --- |
| Controller | ESP32 target; Raspberry Pi 5 was an earlier concept | Exact board and firmware framework |
| QR reader | GM65 was selected for exploration | Electrical interface, payload format, validation method |
| Payment input | QR flow; two existing coin boxes were also noted | Coin-box output voltage and integration method |
| Output switching | 4-channel relay module; ULN2803A considered | Relay coil/current, isolation, machine-side input type |
| Field power | 24 V field side and 5 V buck supply | Grounding, protection, power budget |
| Operator interface | Water, foam, and stop buttons; status lamps | Exact front-panel wiring and labeling |
| Enclosure | Weather-resistant panel enclosure concept | Final dimensions, cable glands, thermal layout |

## Safety behavior to implement

- Default all outputs to inactive at power-up and after reset.
- Use a single owner for output control in firmware.
- Enforce a maximum cycle duration.
- Make stop input handling independent of the currently selected mode.
- Reject malformed or stale authorization input.
- Record faults without silently restarting an active cycle.

These are implementation requirements; they are not yet verified features.

## Site checks before wiring

- Identify the machine's Start/Enable terminals and their electrical characteristics.
- Measure the existing coin-box signal voltage and polarity.
- Confirm whether control inputs are dry-contact, 24 V, or another interface.
- Confirm actuator and relay coil currents.
- Decide whether QR authorization must work without an internet connection.
- Document grounding, fusing, and isolation before connecting field equipment.

## Validation plan

1. Exercise the state machine with outputs disconnected.
2. Verify power-up, reset, stop, timeout, malformed input, and brownout behavior.
3. Test relay outputs using a safe bench load.
4. Confirm each machine input before field integration.
5. Record measured voltages, current, timing error, and restart behavior.

## Current status

The ESP32 direction, separate water/foam outputs, stop control, and QR-reader concept come from the project plan. Protocol details, site interfaces, firmware behavior, and test evidence remain open.
