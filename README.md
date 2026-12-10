# BTMS – Battery Thermal Management System

Group 3 project for the course **Automotive Systems Engineering Processes** (WS 2026/27).
The BTMS keeps the traction battery of an electric vehicle in its optimal temperature range. It cools and heats the battery, detects thermal runaway, warns the driver and disconnects the high-voltage battery when needed.

The project follows the left side of the V-model: stakeholder analysis, a SysML model in Gaphor and testable requirements in StrictDoc.

## Repository structure

```
BTMS/
├── README.md
├── .github/workflows/strictdoc.yml  # builds and publishes the HTML export
├── model/
│   ├── BTMS_SysML_models.gaphor   # SysML model (Gaphor 3.3)
│   └── docs/                      # StrictDoc requirements (master)
│       ├── strictdoc.toml
│       ├── course.sgra            # shared course grammar – do not edit
│       ├── btms_stakeholder.sdoc  # BTMS-STK-nnn
│       ├── btms_system.sdoc       # BTMS-SYS-nnn (one section per logical block)
│       ├── btms_component.sdoc    # BTMS-HW-nnn / BTMS-SW-nnn (one section per physical component)
│       └── btms_unit.sdoc         # BTMS-UNIT-nnn (vertical slice)
└── pdfs/                          # practical handouts and group material
```

## SysML model (Gaphor)

Open `model/BTMS_SysML_models.gaphor` with [Gaphor](https://gaphor.org) 3.3 or later.

| Package | Content |
|---|---|
| 1. Context & Use Cases | Actors (driver, service technician, battery design team, suppliers) and use cases (normal operation, charging, winter operation, thermal runaway, maintenance) |
| 2. Requirements | All 107 requirements synced from StrictDoc with «deriveReqt» links; one requirement diagram per logical block, a stakeholder overview and the vertical slice with «satisfy» links |
| 3. Structure | Block definition diagram and IBD of the physical architecture (battery, thermal sensor, controlling ECU, coolant pump, coolant tank, radiator with cooling fan, display); logical blocks in *Logical blocks* |
| 4. Behaviour | State machine: Vehicle ON → Initialization → Standby/Monitoring ↔ Cooling / Heating, Fault |

## Requirements (StrictDoc)

StrictDoc is the single source of truth for requirements. The Gaphor model holds a one-way copy, synced with the course tool `sdoc2gaphor`.

ID scheme `BTMS-<LEVEL>-nnn`; IDs are never reused or renumbered.

| Level | ID | Written against | Count |
|---|---|---|---|
| Stakeholder | BTMS-STK-nnn | Stakeholders from Practical 1 | 20 |
| System | BTMS-SYS-nnn | Logical blocks and their flows | 46 |
| Component | BTMS-HW-nnn / BTMS-SW-nnn | Physical components | 30 HW / 7 SW |
| Unit | BTMS-UNIT-nnn | Software units of the vertical slice | 4 |

Every requirement has an EARS statement, a rationale and a verification method (Test, Analysis, Inspection or Demonstration). Every requirement except STK has at least one parent.

### Setup

StrictDoc 0.31.0 needs Python 3.10 – 3.13 (Python 3.15 has no prebuilt `tree-sitter` wheel yet).

```powershell
py -3.10 -m venv .venv
.venv\Scripts\Activate.ps1          # Linux/macOS: source .venv/bin/activate
python -m pip install strictdoc==0.31.0
```

### Use

```powershell
strictdoc server model\docs --watch                # web interface: http://127.0.0.1:5111
strictdoc export model\docs --formats=html          # check and export; must run without errors before every commit
```

### Published requirements

Every push to `main` runs `.github/workflows/strictdoc.yml`. The workflow exports the requirements to HTML and publishes them at **https://vinhnguyenthe-iae.github.io/BTMS/**. The run fails if a `.sdoc` file doesn't parse, so a red check on GitHub means the requirements need fixing. `output/` stays out of git.

### Coverage

| Stakeholder | STK |
|---|---|
| Driver | 7 |
| Service technician | 5 |
| Charging station operator | 2 |
| Vehicle safety authorities | 1 |
| Battery design team (OEM internal) | 2 |
| Coolant supplier | 1 |
| Thermal sensor supplier | 1 |
| Pump supplier | 1 |

| Logical block | Job | SYS | If … then |
|---|---|---|---|
| Temperature Check | measures the temperature of every battery module, checks it for plausibility and provides BatteryTemp | 5 | 2 |
| Keep Battery Temperature | compares BatteryTemp with the temperature thresholds and decides whether cooling or heating is needed | 12 | 1 |
| Cooldown | turns CoolingRequest into coolant flow through the battery and air flow through the radiator | 6 | 1 |
| Heatup | warms the battery when HeatingRequest is active | 5 | 2 |
| Thermal Runaways | detects overtemperature and thermal runaway, warns the driver and requests the high-voltage shutdown | 10 | 3 |
| Diagnostics and Information | stores faults, answers the diagnostic tester and provides the thermal state to the display and the vehicle network | 8 | 1 |

| Physical component | SW/HW |
|---|---|
| Coolant pump | 5 |
| Thermal sensor | 4 |
| Radiator | 3 |
| Cooling fan | 3 |
| Coolant tank | 3 |
| Battery | 4 |
| Controlling ECU | 11 |
| Display | 4 |

### Vertical slice: thermal runaway shutdown

| Level | ID | Requirement (short) |
|---|---|---|
| STK | BTMS-STK-106 | Disconnect the HV battery when thermal runaway is detected |
| SYS | BTMS-SYS-303 / -304 | Rise > 1 °C/s or module > 80 °C → HV disconnected within 300 ms |
| HW | BTMS-HW-203 | Thermal sensor: new reading every 10 ms, latency ≤ 10 ms |
| SW | BTMS-SW-001 | ECU sets ShutdownRequest within 100 ms |
| SW | BTMS-SW-002 | ShutdownRequest on CAN every 10 ms with alive counter and CRC |
| HW | BTMS-HW-503 | Battery opens main contactors within 100 ms |
| UNIT | BTMS-UNIT-001 … 004 | `temp_rate()`, `is_thermal_runaway()`, `update_shutdown_request()` |

Timing budget: 10 ms sensor + 100 ms ECU + 10 ms CAN + 100 ms contactor = 220 ms of 300 ms (80 ms margin).

## Workflow

1. Edit requirements in the StrictDoc web interface (one pair per `.sdoc` file).
2. Run `strictdoc export model\docs --formats=html`; it must finish without errors.
3. Close the model in Gaphor, run `python tools/sdoc2gaphor.py`, check, then apply changes.
4. Commit the `.sdoc` files and the `.gaphor` model together.

## Group

Group 3 – Automotive Systems Engineering Processes, WS 2026/27.
