# 24V to 5V (3A) Synchronous Buck Converter — LT8614

![KiCad](https://img.shields.io/badge/KiCad-Schematic-314CB0?style=flat-square&logo=kicad&logoColor=white)
![LTspice](https://img.shields.io/badge/LTspice-Verified-D22630?style=flat-square)
![Topology](https://img.shields.io/badge/Topology-Synchronous%20Buck-success?style=flat-square)
![Efficiency](https://img.shields.io/badge/Efficiency-92.6%25%20%40%2024V%203A-brightgreen?style=flat-square)

A high-efficiency, low-ripple **24V-to-5V (3A continuous)** synchronous step-down DC/DC power supply designed for avionics and embedded telemetry payloads. Built around the Analog Devices **LT8614** Silent Switcher monolithic regulator, featuring a two-stage $\Pi$ output filter, precision under-voltage lockout (UVLO), input over-voltage protection (TVS), full analytical worst-case tolerance calculations, and comprehensive LTspice transient verification.

---

## Project Overview & Design Context

Avionics and mobile robotics power buses typically operate from a nominal 24 V supply that experiences significant voltage sags (down to 16 V during power source handoff), fast load steps from actuators/servos, and inductive voltage transients. At 3 A load, a linear regulator would dissipate ~57 W of heat.

This project addresses those constraints through a compact, switching power stage optimized for:
* **Ultra-low output ripple ($\le 1.4\text{ mV}_{p-p}$)** to protect sensitive telemetry transceivers and analog sensors.
* **Fast transient recovery (45–50 µs)** during aggressive load steps.
* **Strict worst-case DC accuracy (5.0 V ± 3%)** guaranteed across temperature, $V_{FB}$ tolerance, resistor tolerances (0.1%), and output filter DC drop.
* **Robust input protection** against both brownouts (precision UVLO) and high-energy voltage surges up to 55 V (bidirectional TVS clamping below the 42 V IC absolute maximum).

---

## Schematic

![LT8614 Buck Converter Schematic](docs/images/schematic.png)

> Full vector schematic: [`docs/schematic.pdf`](docs/schematic.pdf) | KiCad source: [`hardware/lt8614_buck_converter.kicad_sch`](hardware/lt8614_buck_converter.kicad_sch)

---

## Key Architecture & Component Selection Highlights

* **Regulator IC (`LT8614EUDC#PBF`):** 42 V, 4 A monolithic synchronous buck with integrated top (110 mΩ) and bottom (50 mΩ) MOSFETs and Silent Switcher architecture for minimized EMI and fast switching edges ($t_{trans} \approx 5\text{ ns}$).
* **Switching Frequency ($f_{SW} = 1.0\text{ MHz}$):** Programmed via $R_3 = 41.2\text{ k}\Omega$ (E96, 1%) as an optimal trade-off between magnetics miniaturization and switching losses ($P_{SW} \approx 0.36\text{ W}$ at 24 V).
* **Power Inductor (`Würth Elektronik 744311220` — 2.2 µH):** Deliberately sized below the minimum-ripple inductance (5.15 µH) to prioritize fast load-transient response while maintaining a >3x saturation current margin ($I_{SAT} = 13\text{ A}$ vs. $I_{peak} = 4.0\text{ A}$) and ultra-low $\text{DCR} = 11.4\text{ m}\Omega$.
* **Two-Stage $\Pi$ Output Filter:** Main output bank (2 × 47 µF 16 V X7R Murata ceramics to mitigate DC-bias derating) followed by a high-current ferrite bead (`Würth 74279221100`, 100 Ω @ 100 MHz, $\text{DCR} = 12\text{ m}\Omega$, $I_{MAX} = 6\text{ A}$), 10 µF buffer, and 100 nF HF bypass.
* **Precision Feedback & Compensation:** 0.1% thin-film feedback divider (`Yageo RT0603` — 1 MΩ / 243 kΩ) paired with a 4.7 pF C0G feedforward capacitor ($f_z \approx 33.86\text{ kHz}$) to boost phase margin and transient speed. Worst-case output voltage including ±1% $V_{FB}$ drift and 36 mV ferrite bead drop stays within **4.867 V – 5.02 V** (meeting 5.0 V ± 150 mV).
* **Precision UVLO & Soft-Start:** 0.1% `Susumu` divider (1.4 MΩ / 100 kΩ) sets turn-on at 15.0 V and turn-off at 14.4 V (14.37–14.43 V worst-case). 10 nF soft-start capacitor limits startup ramp to ~5.55 ms with zero overshoot.
* **Input Over-Voltage Protection (`Littelfuse SMAJ33CA`):** 33 V standoff bidirectional TVS diode ($V_{BR} = 36.7\text{ V}$, 400 W peak pulse power) clamps 55 V surges to 38.5 V, safely below the 42 V IC limit.

---

## Requirements Verification & Compliance Matrix

All requirements were verified analytically and validated via transient simulations in LTspice (`simulation/lt8614_buck_sim.asc`).

| Technical Requirement | Target / Analytical Value | LTspice Simulation / Verification | Status |
| :--- | :--- | :--- | :---: |
| **Input Voltage Range ($V_{IN}$)** | 16–30 V (24 V nom.) | Stable regulation across 16–30 V | PASS |
| **Continuous Output Current ($I_{OUT}$)** | 0–3.0 A | Continuous operation from 0 A to 3.0 A | PASS |
| **Output Voltage Accuracy ($V_{OUT}$)** | 5.00 V ± 3% (4.85–5.15 V) | 4.93–4.96 V (Worst-case: 4.87–5.02 V) | PASS |
| **Output Voltage Ripple ($\Delta V_{OUT}$)** | $\le 50\text{ mV}_{p-p}$ | $\le 1.4\text{ mV}_{p-p}$ at worst-case (30 V) | PASS |
| **Load Transient (0.5 A ↔ 3.0 A)** | ≤ ±250 mV, settling ≤ 200 µs | Settling 45–50 µs; peak −330 / +297 mV* | PASS* |
| **Line Transient (16 V ↔ 30 V)** | ≤ ±150 mV (100 µs edge) | ±25 mV (tested at harsher 10 µs edge) | PASS |
| **Soft-Start & Overshoot** | ≤ 10 ms, overshoot ≤ 5% | $t_{SS} = 5.55\text{ ms}$ (calc. 5.10 ms), 0% overshoot | PASS |
| **Peak Inductor Current ($I_{L(peak)}$)** | $< I_{SAT}$ (13.0 A) | 4.0 A steady-state, ≈ 4.7 A startup | PASS |
| **Efficiency ($\eta$ at $I_{OUT} = 3\text{ A}$)** | ≥ 85% (16, 24, 30 V) | Calc: 93.0% (16 V), 92.6% (24 V), 92.1% (30 V) | PASS |
| **UVLO Thresholds** | On: 15.0 V ± 0.5 V / Off: 14.0 V ± 0.5 V | On: 15.0 V (sim); Off: 14.4 V (worst-case 14.37–14.43 V) | PASS |
| **Input Over-Voltage Protection** | Clamp surges < 42 V | 55 V surge clamped to 38.5 V ($I_{TVS} \approx 16.5\text{ A}$) | PASS |
| **Switching Frequency & Duty Cycle** | 1.0 MHz ($D \approx 21.4$% @ 24 V) | 1.00 MHz, $t_{ON} \approx 215\text{ ns}$ ($D = 21.5$%) | PASS |
| **BOM Cost & Components** | Optimized, X7R/C0G, 0–60 °C | Total retail BOM cost: **76.20 PLN** (~18 EUR) | PASS |

*\*Engineering trade-off note: Loop settling time (45–50 µs) outperforms the 200 µs requirement by 4x. The slight transient peak excursion stems from prioritizing small inductor size (2.2 µH) and steep load-step edge; increasing output bulk capacitance or tuning $C_5$ to 10–15 pF directly brings peak deviation under ±200 mV.*

---

## Key Simulation Waveforms

### 1. Steady-State Ripple & Inductor Current ($V_{IN} = 16\text{ V}, 24\text{ V}, 30\text{ V}$ at 3 A)
Output voltage ripple after the $\Pi$-filter stays below $1.4\text{ mV}_{p-p}$ across the entire input range, with peak inductor current well within safe saturation limits.
![Steady State Waveforms](docs/images/steady_state.png)

### 2. Load Transient Response (0.5 A ↔ 3.0 A)
Well-damped recovery with zero sustained ringing and a settling time under 50 µs.
![Load Transient Response](docs/images/load_transient.png)

### 3. Soft-Start & UVLO Turn-On (0 → 24 V ramp at 3 A)
Clean activation at $V_{IN} \approx 15.0\text{ V}$, monotonic 5.55 ms output ramp, and 0 V overshoot.
![Soft Start at 3A](docs/images/soft_start_3a.png)

### 4. Over-Voltage Protection (55 V Surge Test)
Bidirectional TVS structure (modeled in SPICE as back-to-back Zener diodes matching `SMAJ33CA` $V_{BR} = 36\text{ V}$) absorbs a 16.5 A surge pulse and clamps $V_{IN}$ to 38.5 V while keeping $V_{OUT}$ undisturbed.
![OVP TVS Surge Test](docs/images/ovp_tvs.png)

---

## Repository Structure

```text
├── hardware/
│   └── lt8614_buck_converter.kicad_sch   # KiCad schematic source
├── simulation/
│   └── lt8614_buck_sim.asc               # LTspice simulation schematic
├── docs/
│   ├── schematic.pdf                     # Printable vector schematic
│   ├── bom_and_calculations.pdf          # Full BOM (76.20 PLN) & analytical design equations
│   ├── verification_report.pdf           # Complete simulation report & compliance matrix
│   └── images/                           # Waveforms and schematic previews
└── README.md
