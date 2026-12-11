# Custom DRV8428E Motor Driver Breakout Board

> ✅ **Completed.** Design finalized.

A custom breakout board for the **Texas Instruments DRV8428E** motor driver, designed as a more modern and more robust replacement for the DRV8835 based driver. This board was produced as a course improvement task assigned by the lab technical officer for **UNSW MTRN3100**, completed after I had taken the course.

---

## Overview

The DRV8428E is a dual H bridge motor driver capable of driving **one bipolar stepper motor**, **two bidirectional brushed DC motors**, or **four unidirectional brushed DC motors**. A standout feature is its **integrated current sensing**, requiring no external sense resistors, which simplifies the layout and reduces the component count.

The device also uses TI's **Smart Tune** technology, which automatically adjusts the current decay mode every PWM cycle to minimize current ripple. This removes the need for manual motor tuning and reduces audible motor noise.

This board was designed to replace the **DRV8835 based motor driver** used in the **UNSW MTRN3100 (Mechatronics)** course, upgrading to a newer driver chip and a more fault tolerant design. It was produced as part of a course improvement effort requested by the lab technical officer, carried out after I had completed the course myself.

## Design Improvement

This board modernizes the course's motor driver in two key ways:

* **Newer driver IC.** It uses the more capable DRV8428E in place of the older DRV8835, bringing integrated current sensing and Smart Tune decay control.
* **Reverse insertion protection.** The board is designed so that if it is plugged in the wrong orientation, it will **not burn out**. This directly addresses a common failure mode in the course, where incorrectly inserted drivers were destroyed.

## Key Features

* ⚙️ **DRV8428E** dual H bridge driver (bipolar stepper and brushed DC)
* 🔋 Supply voltage range: **4.2 V to 33 V**
* ⚡ Output current: up to **1.7 A peak, 1 A full scale, 0.7 A RMS** (depending on PCB design)
* 🧩 **Integrated current sense**, no external sense resistors
* 🎚️ **Smart Tune** decay control for low ripple and reduced noise
* 🛡️ **Reverse insertion protection**, survives being plugged in the wrong orientation
* 🎛️ Simple **PH/EN** control interface
* 🔁 Direct upgrade replacing the **DRV8835** used in UNSW MTRN3100
* 🛡️ Built in protection: UVLO, overcurrent (OCP), thermal shutdown (OTSD)
* 💤 Low power sleep mode
* 📐 Designed in EasyEDA

## Schematic

<!-- Add your schematic image here. Put the image file in the /docs folder in this repo,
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

* [x] Schematic capture
* [x] Component selection and current set configuration
* [x] Reverse insertion protection design
* [x] PCB layout
* [x] Design review
* [x] 3D render

## About

Designed by **Sina Hafezi Masoomi** as part of my engineering portfolio. Created as a course improvement task assigned by the lab technical officer for UNSW MTRN3100, after I had completed the course.
Feedback and suggestions are welcome!
