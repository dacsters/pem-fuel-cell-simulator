# PEM Fuel Cell Simulator

An interactive, real-time electrochemical simulation of a **Proton Exchange Membrane (PEM) Hydrogen Fuel Cell** — built entirely in vanilla HTML, CSS, and JavaScript, with zero dependencies.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=flat-square&logo=github)](https://josephsanta.github.io/pem-fuel-cell-simulator)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
![HTML5](https://img.shields.io/badge/HTML5-Canvas-E34F26?style=flat-square&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

---

## Overview

This simulator visualizes the internal electrochemical processes of a PEM fuel cell at the particle level. Watch hydrogen molecules split at the anode, protons cross the polymer membrane, electrons travel through the external circuit, and water form at the cathode — all in real time.

The simulation computes voltage, current, power output, and efficiency based on the Nernst equation model, updating live as you adjust operating parameters.

---

## Features

- **Particle-level animation** — H₂, O₂, H⁺, e⁻, and H₂O molecules rendered with Canvas 2D
- **Real-time metrics** — Voltage (V), Current (A), Power (W), Efficiency (%), Temperature (°C), H₂ consumption, and H₂O production
- **Interactive controls** — Adjust H₂ flow, O₂ flow, and external load resistance on the fly
- **External circuit visualization** — Electrons animated along a Bézier arc through the resistor
- **Electrochemical reactions panel** — Anode oxidation, cathode reduction, and net cell reaction displayed
- **Fully self-contained** — Single HTML file, no build step, no dependencies

---

## Electrochemistry

| Half-reaction | Location |
|---|---|
| H₂ → 2H⁺ + 2e⁻ | Anode (oxidation) |
| ½O₂ + 2H⁺ + 2e⁻ → H₂O | Cathode (reduction) |
| **H₂ + ½O₂ → H₂O + Energy** | **Net reaction** |

Protons (H⁺) migrate through the **PEM membrane** while electrons are forced through the **external circuit**, generating usable electrical current.

---

## Getting Started

No installation required. Open the file directly in any modern browser:

```bash
git clone https://github.com/JosephSanta/pem-fuel-cell-simulator.git
cd pem-fuel-cell-simulator
open index.html
```

Or simply [view the live demo on GitHub Pages](https://josephsanta.github.io/pem-fuel-cell-simulator).

---

## Usage

| Control | Description |
|---|---|
| **H₂ Flow (%)** | Controls the hydrogen gas feed rate at the anode |
| **O₂ Flow (%)** | Controls the oxygen/air feed rate at the cathode |
| **Load (Ω)** | Sets the external circuit resistance |
| **Start / Stop** | Toggles the simulation |
| **Reset** | Clears all particles and resets metrics to zero |

> **Tip:** Power output peaks at intermediate load values. Try adjusting the load slider while running to observe the power-current trade-off.

---

## Tech Stack

- **HTML5 Canvas** — particle rendering and animation loop (`requestAnimationFrame`)
- **Vanilla CSS** — dark-mode UI with CSS custom properties and flexbox layout
- **Vanilla JavaScript (ES6+)** — physics update loop, Bézier path interpolation, metrics computation

---

## Project Structure

```
pem-fuel-cell-simulator/
└── index.html      # Complete simulation (single file)
```

---

## License

Released under the [MIT License](LICENSE). Free to use, modify, and distribute.

---

*Built as an educational tool to visualize the internal workings of hydrogen fuel cell technology.*
