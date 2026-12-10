# CR-01 impact analysis

CR-01: 800 V platform with 350 kW charging (10 % to 80 % in ≤ 18 min) and UN GTR 20 thermal event warning. Raised by product management, 10 Dec 2026.

Traversal: from the changed stakeholder requirements BTMS-STK-103 (obsolete), BTMS-STK-108, BTMS-STK-402 and BTMS-STK-503 down every child link to UNIT level, plus every requirement in a budget that CR-01 touches (shutdown, cooling, energy, safety integrity).

| UID | Level | Classification | Reason | Successor |
|---|---|---|---|---|
| BTMS-STK-103 | STK | obsolete | Need changed from charging 'as short as possible' to a fixed 18 min target at 350 kW | BTMS-STK-108 |
| BTMS-STK-108 | STK | new | CR-01 item 1: 10 % to 80 % in ≤ 18 min at a 350 kW charger (driver) | — |
| BTMS-STK-402 | STK | new | CR-01 item 2: UN GTR 20 warning ≥ 5 min before a hazardous situation in the cabin (authorities) | — |
| BTMS-STK-503 | STK | new | CR-01 item 1: BTMS parts on the battery must be safe at 800 V (battery design team) | — |
| BTMS-STK-104 | STK | unchanged | Driver warning need still valid; GTR 20 timing captured in STK-402, now also parent of SYS-311 | — |
| BTMS-STK-301 | STK | unchanged | Charging station operator need unchanged; still parent of SYS-405 and new SYS-412 | — |
| BTMS-STK-401 | STK | unchanged | UN ECE R100 compliance still required; GTR 20 added as separate STK-402 | — |
| BTMS-SYS-405 | SYS | changed | Cooling level during fast charging 50 % → 100 %; parent STK-103 → STK-108, SYS-412 | — |
| BTMS-SYS-412 | SYS | new | Cooling capacity ≥ 10 kW during fast charging (8.4 kW average, 31.5 kW peak heat at 350 kW) | — |
| BTMS-SYS-101 | SYS | changed | Maximum coolant flow 12 → 34 l/min to carry 10 kW at 5 K; new parent SYS-412 | — |
| BTMS-SYS-103 | SYS | changed | PumpCommand range 0–12 → 0–34 l/min, follows SYS-101 | — |
| BTMS-SYS-107 | SYS | new | Radiator cannot cool below ambient → chiller needed during fast charging | — |
| BTMS-SYS-108 | SYS | new | Interface for new outgoing flow ChillerCommand | — |
| BTMS-SYS-311 | SYS | new | 5 min warning requirement at system level with the time budget (1.3 s BTMS, ≥ 6 min battery) | — |
| BTMS-SYS-312 | SYS | new | Detected thermal event sets ThermalWarning 'runaway' within 100 ms | — |
| BTMS-SYS-313 | SYS | new | New detection path: pack pressure rise (cell venting) | — |
| BTMS-SYS-314 | SYS | new | New detection path: single cell voltage collapse (internal short) | — |
| BTMS-SYS-307 | SYS | unchanged | ThermalWarning interface text unchanged; parent link to SYS-312 added | — |
| BTMS-SYS-001 | SYS | unchanged | 10–35 °C range and −20…40 °C ambient still valid; used as limits for SYS-412 | — |
| BTMS-SYS-303 | SYS | unchanged | Shutdown on 1 °C/s: 300 ms budget unchanged; not sufficient alone for 5 min warning (see SYS-311) | — |
| BTMS-SYS-304 | SYS | unchanged | Shutdown on 80 °C: same as SYS-303 | — |
| BTMS-SYS-305 | SYS | unchanged | Temperature-based warning stays as second, independent path | — |
| BTMS-SYS-410 | SYS | changed | Stretch: energy budget 300 W → 50 W from WLTP calculation (BTMS ≈ 10 W of 7.7 kW drive power) | — |
| BTMS-SYS-411 | SYS | unchanged | 5 K module spread kept; it sets the 5 K coolant ΔT used in SYS-101 | — |
| BTMS-HW-101 | HW | changed | Pump flow 12 → 34 l/min; stretch calculation for 150 kW and 350 kW in rationale | — |
| BTMS-HW-102 | HW | unchanged | 700 ms pump response still fits the 1 s budget of SYS-101 | — |
| BTMS-HW-103 | HW | changed | PWM mapping 0–12 → 0–34 l/min | — |
| BTMS-HW-301 | HW | unchanged | 3 kW still covers driving (2.6 kW at 100 kW); charging heat goes to chiller; stretch rationale added | — |
| BTMS-HW-302 | HW | unchanged | 2 bar pressure rating; see open question on pressure drop at 34 l/min | — |
| BTMS-HW-401 | HW | unchanged | 5.0–5.1 l tank; see open question on circuit volume with chiller | — |
| BTMS-HW-311 | HW | unchanged | Fan size not affected; fan only serves the radiator while driving | — |
| BTMS-HW-312 | HW | unchanged | Fan speed range not affected | — |
| BTMS-HW-313 | HW | unchanged | Fan response not affected | — |
| BTMS-HW-205 | HW | new | Thermal sensor insulation for 800 V (2.7 kV test voltage) | — |
| BTMS-HW-503 | HW | unchanged | 100 ms contactor opening time unchanged in the 300 ms budget | — |
| BTMS-HW-505 | HW | unchanged | One sensor per module is the reason temperature detection is too late for GTR 20 | — |
| BTMS-HW-506 | HW | new | Contactors must break 600 A at 850 V on the 800 V pack | — |
| BTMS-HW-507 | HW | new | Battery share of the 5 min budget: no hazard in the cabin for ≥ 6 min after venting | — |
| BTMS-HW-508 | HW | new | Battery sends cell voltages every 100 ms for SYS-314 | — |
| BTMS-HW-702 | HW | unchanged | Red symbol within 200 ms; reused for thermal events (part of 1.3 s budget) | — |
| BTMS-HW-703 | HW | unchanged | Acoustic warning within 200 ms; reused for thermal events | — |
| BTMS-HW-801 | HW | new | New component chiller: ≥ 10 kW at 20 °C coolant outlet and 40 °C ambient | — |
| BTMS-HW-802 | HW | new | Chiller receives ChillerCommand on CAN | — |
| BTMS-HW-803 | HW | new | Chiller response ≤ 60 s, below the 170 s thermal buffer | — |
| BTMS-HW-901 | HW | new | New component pack pressure sensor: 50–150 kPa, ±0.3 kPa | — |
| BTMS-HW-902 | HW | new | Pressure reading every 100 ms | — |
| BTMS-HW-903 | HW | new | Pressure sensor failure detectable | — |
| BTMS-SW-001 | SW | unchanged | 100 ms detection share of the 300 ms shutdown budget unchanged | — |
| BTMS-SW-002 | SW | unchanged | ShutdownRequest message unchanged | — |
| BTMS-SW-004 | SW | unchanged | PWM update every 100 ms; mapping lives in HW-103 | — |
| BTMS-SW-005 | SW | unchanged | ThermalWarning message every 100 ms; part of the 1.3 s budget | — |
| BTMS-SW-007 | SW | changed | Stretch: HARA gives S3/E4/C3 → ASIL D instead of C | — |
| BTMS-SW-008 | SW | new | ECU receives cell voltages | — |
| BTMS-SW-009 | SW | new | ECU detects pressure/voltage event and sets warning within 1 s | — |
| BTMS-SW-010 | SW | new | ASIL D for the new detection software (decomposition B(D) + B(D) possible) | — |
| BTMS-UNIT-001 | UNIT | unchanged | Rise-rate calculation unchanged | — |
| BTMS-UNIT-002 | UNIT | unchanged | Input check unchanged | — |
| BTMS-UNIT-003 | UNIT | unchanged | Thresholds 80 °C and 1 °C/s unchanged | — |
| BTMS-UNIT-004 | UNIT | unchanged | Latch unchanged | — |
| BTMS-UNIT-005 | UNIT | new | is_thermal_event(): 3 kPa or 0.5 V threshold | — |

Summary: 24 new, 7 changed, 1 obsolete, 28 checked and unchanged.

## Budget check

- **Does 1 °C/s or 80 °C give the driver 5 min? No.** There is one temperature sensor per 12-cell module (BTMS-HW-505), and heat crosses the cell stack slowly (about 0.7 W/(m·K) through-plane). The module sensor therefore sees a single-cell event late, possibly only once propagation has started, and no warning time can be guaranteed from it. CR-01 adds two faster paths, pack pressure (venting) and cell voltage (internal short), and splits the 5 min: BTMS warning within 1.3 s of the first venting (1 s ECU, 100 ms CAN, 200 ms display), battery keeps the cabin safe for ≥ 6 min (BTMS-HW-507). That leaves 58.7 s margin.
- **Do pump, radiator and fan carry 350 kW charging? No.** Cell heat P = I²R with R = 124.8 mΩ: 5.8 kW at 150 kW, 31.5 kW peak and 8.4 kW average at 350 kW. 12 l/min carries 3.6 kW at 5 K. That was enough at 150 kW because the 364 kJ/K cell mass absorbs the surplus for 27 min. At 350 kW cooling must be ≥ 10 kW, which needs 34 l/min (pump changed) and a chiller (new). The radiator and its fan cannot cool below ambient (40 °C), so they keep their driving duty only (2.6 kW at 100 kW drive power).
- **Shutdown budget (300 ms):** unchanged. 10 ms sensor + 100 ms ECU + 10 ms CAN + 100 ms contactor = 220 ms; contactors now rated for 800 V (BTMS-HW-506).
- **Coolant flow response (1 s):** unchanged, 700 ms pump response kept.
- **Energy (WLTP):** the BTMS draws about 10 W at 23 °C against a 7.7 kW average drive power; the budget is tightened from 300 W to 50 W.

## Assumptions and questions to product management

We assumed the 800 V pack is like the Kia EV6 / E-GMP pack: 77.4 kWh, 192s2p, 697 V nominal, cells with 1.3 mΩ DC resistance. We also assumed the 350 kW peak lasts no longer than about 3 minutes, that the vehicle's air-conditioning can feed a 10 kW chiller, and that a 3 kPa pressure rise and a 0.5 V cell voltage drop separate a thermal event from normal operation. The warning path is designed so the battery only has to hold for 6 min; whether it can is for the battery design team to show in the propagation test. Before accepting CR-01 we would ask product management: Which pack (energy, cell, cell resistance) will the 800 V platform use? How long must the 350 kW peak last, and at which ambient and battery start temperature must the 18 min hold (is preconditioning allowed)? Is a chiller with enough A/C capacity in the vehicle budget, and does the 400 V variant stay in production? Must the GTR 20 warning also work while the vehicle is parked, occupied or charging, and which GTR 20 compliance path (test or risk management) will be used? Does product management accept the cost of ASIL D, two new components (chiller and pack pressure sensor) and the larger pump?
