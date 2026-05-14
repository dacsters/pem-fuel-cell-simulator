<div align="center">

# ⚡ PEM Fuel Cell Simulator

### Real-time electrochemical simulation of a Proton Exchange Membrane hydrogen fuel cell

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-0078FF?style=for-the-badge&logo=github)](https://josephsanta.github.io/pem-fuel-cell-simulator)
[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](LICENSE)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-f59e0b?style=for-the-badge)](index.html)
[![HTML5](https://img.shields.io/badge/Built%20with-HTML5%20Canvas-E34F26?style=for-the-badge&logo=html5&logoColor=white)](index.html)

<br/>

> Watch hydrogen split, protons cross a membrane, electrons flow through a circuit, and water form — all rendered particle by particle, in real time.

<br/>

![Simulator Preview](https://josephsanta.github.io/pem-fuel-cell-simulator/preview.png)

</div>

---

## What is this?

A fully self-contained, interactive physics simulation that brings the internal workings of a PEM hydrogen fuel cell to life. No frameworks. No build step. No server. Just open `index.html` and watch electrochemistry happen.

The simulation models the Nernst equation to compute **voltage, current, power, and efficiency** as you adjust operating parameters in real time. Every particle on screen corresponds to an actual species in the electrochemical reaction.

---

## How it works

```
H₂ feed → [ ANODE ] → H⁺ crosses membrane → [ CATHODE ] ← O₂ feed
                ↓                                    ↓
           e⁻ enter circuit               e⁻ + H⁺ + ½O₂ → H₂O
                ↓
         [ RESISTOR / LOAD ]
                ↓
           Electrical energy
```

| Half-reaction | Location | Type |
|---|---|---|
| H₂ → 2H⁺ + 2e⁻ | Anode | Oxidation |
| ½O₂ + 2H⁺ + 2e⁻ → H₂O | Cathode | Reduction |
| **H₂ + ½O₂ → H₂O + Energy** | Net | — |

Protons migrate through the **polymer electrolyte membrane**. Electrons are blocked by it and are forced through the **external circuit** — that forced flow is your electricity.

---

## Features

- **Particle-level animation** — H₂, O₂, H⁺, e⁻, and H₂O rendered individually on an HTML5 Canvas
- **Live electrochemical metrics** — Voltage (V), Current (A), Power (W), Efficiency (%), Temperature (°C), H₂ consumption rate, H₂O production rate
- **Interactive parameter controls** — H₂ flow, O₂ flow, and external load resistance, adjustable mid-simulation
- **Nernst equation model** — output metrics respond to physical operating conditions, not hand-waved numbers
- **Bézier electron arc** — electrons animate along a curved external circuit path through the resistor
- **Reaction panel** — anode, cathode, and net reactions displayed and updated live
- **Single file, zero dependencies** — the entire simulation is ~500 lines of vanilla HTML/CSS/JS

---

## Quick Start

No installation, no `npm install`, no build step.

```bash
git clone https://github.com/JosephSanta/pem-fuel-cell-simulator.git
cd pem-fuel-cell-simulator
open index.html          # macOS
# xdg-open index.html   # Linux
# start index.html      # Windows
```

Or just **[open the live demo](https://josephsanta.github.io/pem-fuel-cell-simulator)** — no cloning required.

---

## Controls

| Control | What it does |
|---|---|
| **H₂ Flow (%)** | Hydrogen feed rate at the anode — more H₂ means more protons and electrons available |
| **O₂ Flow (%)** | Oxygen/air feed rate at the cathode — limits the reduction reaction |
| **Load (Ω)** | External resistance — lower load draws more current; higher load raises voltage |
| **Start / Stop** | Toggle the simulation |
| **Reset** | Clear all particles and zero all metrics |

> **Try this:** Run the simulation at full H₂ and O₂ flow, then slowly drag the Load slider from high to low. Watch power peak at an intermediate resistance — that's the maximum power point, a real phenomenon in fuel cell operation.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Rendering | HTML5 Canvas 2D (`requestAnimationFrame` loop) |
| Styling | Vanilla CSS — dark UI, CSS custom properties, flexbox |
| Logic | Vanilla JavaScript ES6+ — physics loop, Bézier interpolation, Nernst model |
| Deployment | GitHub Pages (static, no server needed) |

---

## Project Structure

```
pem-fuel-cell-simulator/
├── index.html    ← entire simulation (HTML + CSS + JS, self-contained)
└── LICENSE
```

---

## Use Cases

- **Education** — visualize fuel cell chemistry for students and curious minds
- **Presentations** — embed or link as a live demo in energy/sustainability talks
- **Reference implementation** — a clean example of Canvas-based scientific visualization without any framework overhead

---

## License

Released under the [MIT License](LICENSE). Free to use, modify, and distribute — including in commercial or educational contexts.

---

<div align="center">

Built to make hydrogen fuel cell technology tangible and visual.

**[josephsanta.github.io/pem-fuel-cell-simulator](https://josephsanta.github.io/pem-fuel-cell-simulator)**

</div>
