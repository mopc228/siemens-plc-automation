# Cotton Fabric Production Automation

**SIMATIC S7-1500 PLC | WinCC HMI | TIA Portal | Team project, 2026**

A PLC-based automation prototype for a cotton-fabric processing and conveyor section. The modeled sequence combines **heating, pH adjustment, timed bleaching and material transfer**, with automatic and manual operation, safety interlocks and an operator HMI. The broader textile production workflow (ginning to packing) was analyzed to establish the process context.

> **Scope:** the project was verified in a PLC/HMI simulation under normal and abnormal operating scenarios. It was not installed or commissioned on a physical production line.

![P&ID of the heating, pH, bleaching and conveyor stages](docs/images/pid-diagram.png)

## Objective

Design a coordinated control system that:

- allows conveyor movement **only when technological conditions and interlocks are satisfied**;
- supports **automatic and manual** operation;
- responds to abnormal **temperature or pH** readings with an automatic emergency state.

## My contribution

This was a team project. My part:

- research on the control process;
- about half of the control logic, in **LAD, FBD, SCL and GRAPH**;
- automatic / manual **mode switch**;
- **HMI** screens, **trends**, **alarms** and alarm groups.

## System overview

**Process (as modeled in the PLC):**

1. **Heating:** the heater runs until the process temperature reaches the threshold.
2. **pH adjustment:** the dosing valve opens until the pH reaches the acceptable value.
3. **Bleaching:** a timed stage (TON timer) holds the product before it moves on.
4. **Conveyor transfer:** the motor starts only if the start command is present, the stop command and emergency are inactive, the end sensor is not triggered, temperature and pH are in range, and the start lock is released.
5. **Cycle end:** the end sensor sets a start lock, so the system cannot restart until it is reset deliberately.

**Hybrid control architecture** (IEC 61131-3), where each language is used for what it does best:

| Language | Role in the project |
|---|---|
| **LAD** | Conveyor interlocks for automatic and manual start, 5 s startup delay (TON), blinking emergency lamp, start lock (SET / R_TRIG), PID temperature control |
| **SCL** | Process state machine (CASE, 6 states), simulated sensor behavior driven by a 1 Hz clock, manual mode bypass, conveyor position tracking and cycle reset |
| **FBD** | Independent supervision of limits: comparators + MOVE blocks force the state machine into the over-temperature or pH emergency state |
| **GRAPH** | Step-by-step sequence: Heating, pH adjustment, Bleaching / hold, Cycle end |

Emergency detection is deliberately **separate from the main sequential logic**. Limit violations in FBD override the normal state and shut down the actuators.

## Technical highlights

### Ladder Diagram: interlocks and start lock
![LAD conveyor interlocks](docs/images/lad-conveyor-interlocks.png)

- Separate networks for automatic and manual startup. Both drive the same motor output, and only one mode is active at a time.
- `R_TRIG` edge detection on the end sensor sets a start lock with a single pulse instead of reacting continuously.
- Emergency lamp flashes at 2 Hz from a system clock bit.
- Temperature is controlled with `PID_Compact`; the raw sensor value is converted with `NORM_X` (0.0-1.0) and `SCALE_X` (engineering units).

### SCL: state machine
![SCL state machine](docs/images/scl-state-machine.png)

- State 0: heating. State 1: pH dosing. State 2: timed bleaching. State 3: cycle end and reset.
- State 4: over-temperature emergency with cooling recovery. State 5: pH emergency with gradual pH reduction.
- Sensor behavior is simulated each second from a 1 Hz clock pulse, so the whole process can be tested without hardware.

### GRAPH: processing sequence
![GRAPH sequence](docs/images/graph-sequence.png)

Four steps with transitions on temperature, pH, elapsed time and conveyor position. The sequence loops back to the first step after each cycle.

### Operator HMI (WinCC)

| Automatic mode | Emergency mode |
|---|---|
| ![Auto mode](docs/images/hmi-auto-mode.png) | ![Emergency mode](docs/images/hmi-emergency-mode.png) |

The HMI provides:

- **Automatic**, **Manual** and **Emergency** screens with live temperature and pH values and status indicators for heater, valve and conveyor motor.
- Start / stop controls and mode selection. In manual mode the operator controls the heater and valve directly.
- Emergency mode has absolute priority: all actuators are switched off, and a deliberate manual reset is required before normal operation resumes.
- **Trend view** of temperature and pH.
- **Analog alarms** (`High_temp`, `High_ph`) with a popup for unacknowledged alarms and an alarm history page.

<details>
<summary>More HMI screens</summary>

| Manual mode | Trend view | Alarm view |
|---|---|---|
| ![Manual mode](docs/images/hmi-manual-mode.png) | ![Trend view](docs/images/hmi-trend-view.png) | ![Alarm view](docs/images/hmi-alarm-view.png) |

</details>

## Demo video

<!-- Add the link to the demo video here, for example:
[![Demo video](docs/images/hmi-auto-mode.png)](https://youtu.be/VIDEO_ID)
-->

## Key PLC tags

| Tag | Type | Address | Purpose |
|---|---|---|---|
| `Start_Button` / `Stop_Button` | BOOL | %M0.0 / %M0.1 | Operator start / stop commands |
| `Temperature` | INT | %MW48 | Process temperature |
| `Ph_sensor` | REAL | %MD16 | Measured pH |
| `EndSensor` | BOOL | %M0.4 | Fabric reached the end of the conveyor |
| `Emergency` | BOOL | %M0.5 | Emergency signal |
| `Start_Lock` | BOOL | %M6.0 | Prevents restart after a cycle or an emergency |
| `state` | INT | %MW40 | Current step of the process sequence |
| `heater`, `valve` | BOOL | %M4.0, %M4.1 | Heater and chemical dosing valve control |
| `ConveyerMotor` | BOOL | %Q0.0 | Conveyor motor output |
| `EmergencyLamp` | BOOL | %Q0.1 | Visual alarm output |

## Process analysis

Before programming, the team described the process with a structure schema, a detailed block diagram, a black-box model and a P&ID, then defined the I/O signal specification and the PLC tag table.

<details>
<summary>Black-box model</summary>

![Black-box model](docs/images/black-box-model.png)

</details>

## Tools and technologies

Siemens TIA Portal, SIMATIC S7-1500 PLC, WinCC HMI, LAD, SCL, FBD, Siemens GRAPH, `PID_Compact`, `NORM_X`, `SCALE_X`, TON timers, `R_TRIG` edge detection.

## Repository structure

```
cotton-fabric-s7-1500/
├── README.md
├── docs/images/      # screenshots and diagrams
└── src/              # TIA Portal project archive / exported blocks
```

## Context

Course project at Kazakh-British Technical University: *Design of Automation Systems Based on SIMATIC S7-1500* (2026).
