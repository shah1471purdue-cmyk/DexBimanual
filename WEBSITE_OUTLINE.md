# DexBimanual — Website Outline & Dual-Site Architecture (MARS Lab, Purdue University)

> **Presentation Status:** Direction & Structural Outline for Senior / Lab Feedback (Pre-Finals Checkpoint)  
> **Live Web Hub Entry (GitHub Pages Root):** [`index.html`](./index.html)

---

## 1. Dual-Website Strategy (Two Dedicated Sites)

Per lab direction, the web presence is split into **two complementary sites** sharing a unified visual identity (Purdue Gold `#CFB991` + Dark Engineering UI):

| Track | Site Focus | Entry File | Current Status | Post-Finals Completion Plan |
|---|---|---|---|---|
| **Site 1: Full Project** | Research Story, Teleoperation, Sim-to-Real, Policy Learning (Diffusion / ACT), Benchmarks & Paper | [`project.html`](./project.html) | **Outline + Media & Paper Framing Ready** | Insert final hardware rollout videos, real-world Policy vs. ACT plots, and arXiv/Code release links |
| **Site 2: Hardware Platform** | Physical Robot Workbench (Base, Torso, Shoulders, Active D415 Head, Dual UR5e, $15^\circ$ D405 Wrist Cradle, DG-5F-S Hands), CAD, Wiring & SOP | [`website/index.html`](./website/index.html) | **Interactive Prototype Ready (3D Model, LEDs, Pedals, Camera Matrix, Manuals)** | Sync final assembly photos & wiring updates with **Duc** once parts arrive and physical build is completed |

---

## 2. Site 1 Outline — Full Project Website (`project.html`)

**Target Audience:** Robotics research community (ICRA / IROS / RSS / CoRL reviewers) & MARS Lab collaborators.

1. **Header & Project Identity:**
   - Title, authors, Purdue MARS Lab affiliation, quick pill links to **Hardware Platform Site**, **GitHub Repo**, **Paper PDF/LaTeX**, and **Dataset**.
2. **Hero & End-to-End Pipeline Diagram:**
   - Visual block flow: *Apple Vision Pro ($90\text{ Hz}$)* $\to$ *Pinocchio SLSQP Retargeting + EMA* $\to$ *Physical Testbed & Isaac Sim ($200\text{ Hz}$)* $\to$ *Zarr Dataset* $\to$ *Diffusion Policy / ACT*.
   - **Status:** Flow & architecture built; placeholder slots ready for final hero physical-robot video.
3. **Key Method Modules:**
   - **Spatial Teleoperation & Foot-Pedal FSM:** 3-pedal hands-free recording workflow (Discard / Clutch / Commit).
   - **Digital Twin (Isaac Sim / Lab):** PhysX V-HACD convex decomposition (`website/assets/images/cad_collision_mesh.png`) + $200\text{ Hz}$ PD gains.
   - **Dataset Schema & Imitation Learning:** Synchronized Head D415 + Dual Wrist D405 + 52-DoF proprioception in Zarr.
4. **Benchmark Tasks & Evaluation Matrix (Placeholders Ready):**
   - Task 1: *Bimanual Box Packaging*
   - Task 2: *Precision Peg-in-Hole Insertion* (clip staged: `teleop_demo.gif` / `teleop_session_ep0.mp4`)
   - Task 3: *Bottle Cap Unscrewing*
   - Quantitative table structure comparing Diffusion Policy vs. ACT vs. Ablations (w/o wrist cams, $0^\circ$ tilt).
5. **Paper Blueprint & BibTeX:**
   - Integrated 6–8 page IEEE breakdown (`paper/main.tex` & `paper/paper_structure_and_outline.md`) + one-click BibTeX copy.

---

## 3. Site 2 Outline — Hardware Platform Website (`website/index.html`)

**Target Audience:** Lab members, mechanical machinists, hardware replicators (synced with **Duc's** hardware directives).

1. **Full-Body Overview & 3D Interactive Workstation (`#simulator`):**
   - Procedural **Three.js 3D Robot Simulator** covering all 8 subsystems: Mic-6 Optical Baseplate, $160\times 160\text{ mm}$ Torso Column, $600\text{ mm}$ Shoulder Gantry, Active Pan/Tilt D415 Head, Dual UR5e arms, $15^\circ$ D405 Cradles, and 20-DoF DG-5F-S Hands.
   - Interactive joint sliders & full-body presets (*Bimanual Ready*, *Packaging*, *Wave*, *Zero*).
2. **8-Subsystem Architecture Explorer (`#subsystems`):**
   - Tabbed technical deep dive with dimensions, fasteners, and tolerances for Base, Column, Chest, Head, Arms, Wrist Adapters, Hands, and Power Bay.
3. **Wrist Camera Tilt Co-Design Study (`#cameratilt`):**
   - Interactive trade-off selector comparing `c0` ($0^\circ$), `c10` ($10^\circ$), **`c15` ($15^\circ$ — `Part 5`)**, and `c20` ($20^\circ$) with visibility vs. tabletop clearance metrics.
4. **Electrical Architecture & Safety Simulators (`#specs`):**
   - Isolated dual 24V/16.7A Mean Well SMPS bus + Critical **USB-C to 100BASE-TX Fast Ethernet (T568B)** warning diagram.
   - Interactive **DIP Switch & Boot LED Simulator** + **3-Pedal Foot Switch Audio Station** + **500 Hz Telemetry Scope**.
5. **Documentation Hub & Printable SOP (`#docs`):**
   - Illustrated print-to-PDF Engineering Manual: [`docs/manual_print.html`](./docs/manual_print.html)
   - Full Markdown Manufacturing SOP: [`docs/COMPLETE_MANUFACTURING_AND_ASSEMBLY_MANUAL.md`](./docs/COMPLETE_MANUFACTURING_AND_ASSEMBLY_MANUAL.md)
   - CAD & STL Manifest (linked to SolidWorks/Fusion/STL files): [`docs/CAD_AND_FABRICATION_MANIFEST.md`](./docs/CAD_AND_FABRICATION_MANIFEST.md)

---

## 4. Feedback Checkpoints for Tomorrow's Review

- [ ] Confirm split between **Full Project Page** (`project.html`) and **Hardware Platform Page** (`website/index.html`).
- [ ] Confirm section ordering & visual style (Purdue Gold / Dark Engineering theme vs. clean academic light theme for Site 1).
- [ ] Align hardware page subsections with **Duc's** hardware checklist before adding final build photos post-finals.
