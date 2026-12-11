# Custom DRV8428E Motor Driver Breakout Board

> ✅ **Completed** — design finalized.

A custom breakout board for the **Texas Instruments DRV8428E** motor driver, designed to make this compact, integrated driver easy to use in prototyping, hobby, and portfolio projects.

---

## Overview

The DRV8428E is a dual H-bridge motor driver capable of driving **one bipolar stepper motor**, **two bidirectional brushed-DC motors**, or **four unidirectional brushed-DC motors**. A standout feature is its **integrated current sensing** — no external sense resistors required — which simplifies the layout and reduces the component count.

The device also uses TI's **Smart Tune** technology, which automatically adjusts the current decay mode every PWM cycle to minimize current ripple. This eliminates manual motor tuning and reduces audible motor noise.

This breakout board exposes the driver's control and output pins on a convenient, breadboard-friendly form factor, so it can be dropped straight into a microcontroller project (such as an ESP32 or Arduino).

## Key Features

- ⚙️ **DRV8428E** dual H-bridge driver (bipolar stepper / brushed-DC)
- 🔋 Supply voltage range: **4.2 V – 33 V**
- ⚡ Output current: up to **1.7 A peak / 1 A full-scale / 0.7 A RMS** (PCB-dependent)
- 🧩 **Integrated current sense** — no external sense resistors
- 🎚️ **Smart Tune** decay control for low ripple and reduced noise
- 🎛️ Simple **PH/EN** control interface
- 🛡️ Built-in protection: UVLO, overcurrent (OCP), thermal shutdown (OTSD)
- 💤 Low-power sleep mode
- 📐 Designed in EasyEDA

> *Detailed specs and pinout will be added as the design is finalized.*

## Schematic

<!-- Add your schematic image here. Put the image file in a /docs folder in this repo,
     then update the path below to match the file name. -->

![Schematic](docs/schematic.png)

*Schematic of the DRV8428E breakout board.*

## 3D View

<!-- Add your 3D render here. Put the image file in the /docs folder in this repo,
     then update the path below to match the file name. -->

![3D View](docs/3d-view.png)

*3D render of the assembled PCB.*

## Project Status

**Completed.** The design has been finalized:

- [x] Schematic capture
- [x] Component selection and current-set configuration
- [x] PCB layout
- [x] Design review
- [x] 3D render

## About

Designed by **Sina Hafezi Masoomi** as part of my engineering portfolio.
Feedback and suggestions are welcome!
