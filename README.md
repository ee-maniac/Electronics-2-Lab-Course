# Electronics II Laboratory (Analog PID Controller & PCB Design)

**University:** Sharif University of Technology (SUT)  
**Department:** Electrical Engineering  

## Overview
This repository contains the simulation files, schematic capture, and Printed Circuit Board (PCB) layout for the **Electronics II Laboratory** final project at Sharif University of Technology. The project implements a complete analog Proportional–Integral–Derivative (PID) controller using operational amplifiers, verified through SPICE simulation and translated into a manufacturable PCB design.

### Architecture & Design Stages
- **Error Input (`e(t) = V_error`):** Accepts the reference error signal tested under step and sign-function excitations.
- **Proportional Stage (P):** Op-amp amplifier stage generating `V_P = Kp * V_error`.
- **Integral Stage (I):** Active op-amp integrator generating `V_I = Ki * ∫ V_error dt`.
- **Derivative Stage (D):** Active op-amp differentiator generating `V_D = Kd * (dV_error / dt)`.
- **Summing Stage:** Op-amp summing amplifier combining all three control terms into `V_out = V_P + V_I + V_D`.
- **PCB Implementation:** Full schematic capture and PCB layout incorporating power supply decoupling, component placement, and trace-width/routing constraints for fabrication.

---

## Repository Structure

| Directory | Contents | Description |
| :--- | :--- | :--- |
| [`./spec`](./spec) | `Azelec2Project.pdf` | Official project specification and design requirements |
| [`./sim`](./sim) | `PID_controller.asc` | LTspice circuit schematic and transient simulation model |
| [`./pcb`](./pcb) | `Sharif_EE2LAB_Project.PrjPcb`, `Schematics.SchDoc`, `PCB.PcbDoc` | Altium Designer project, schematic capture, and PCB layout |
| [`./docs`](./docs) | PDFs / Images / Report | Exported schematic/PCB views, simulation waveforms, and documentation |

---

## Tools & Environment
- **Circuit Simulation:** LTspice
- **Schematic Capture & PCB Layout:** Altium Designer
