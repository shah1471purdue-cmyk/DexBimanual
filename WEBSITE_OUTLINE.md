# DexBimanual — Website Outline & Dual-Site Architecture (MARS Lab, Purdue University)

> **Presentation Status:** Direction & Structural Outline for Senior / Lab Feedback (Pre-Finals Checkpoint)  
> **Live Web Hub Entry (GitHub Pages Root):** [`index.html`](./index.html)

---

## 1. Dual-Website Strategy (Two Dedicated Sites)

Per lab direction, the web presence is split into **two complementary sites** sharing a unified visual identity (Purdue Gold `#CFB991` + Dark Engineering UI):

| Track | Site Focus | Entry File | Current Status | Post-Finals Completion Plan |
|---|---|---|---|---|
| **Site 1: Full Project** | Research Story, Teleoperation, Sim-to-Real, Policy Learning (Diffusion / ACT), Benchmarks & Paper | [`project.html`](./project.html) | **Interactive 4-Stage Explorer + Sim/Real Viewer Ready** | Insert final hardware rollout videos, real-world Policy vs. ACT plots, and arXiv/Code release links |
| **Site 2: Hardware Platform** | Physical Robot Workbench (Base, Torso, Shoulders, Active D415 Head, Dual UR5e, 15° D405 Wrist Cradle, DG-5F-S Hands), 3D Explorer & Diagnostics | [`website/index.html`](./website/index.html) | **Interactive 3D Robot Simulator, Camera FOV Matrix, LEDs & Pedals Live** | Sync final assembly photos & exploded STL 3D mesh viewer with **Duc** after finals |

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

1. **Overview Hero & Clickable Full-Body 3D Robot (`#workstation`):**
   - Full-body 54-DoF humanoid robot explorer (800 × 800 mm Mic-6 Baseplate, 900 mm Column Mast, 600 mm Shoulder Gantry, 2-DoF Active Head, Dual UR5e Arms, Wrist Optics, 20-DoF DG-5F-S Hands, Rear Power Bay) with click-to-zoom part inspection, Explode View, and whole-body joint sliders.
2. **Mechanical Design & Real SolidWorks CAD (`#head-design`, `#cad-explorer`, `#subsystems`):**
   - **Active 2-DoF Head & Neck Unit (`#head-design`):** Interactive pan/tilt RealSense D415 workspace gaze projection + real `D415 Camera Mounter.STL` CAD viewer.
   - **1:1 SolidWorks Arm-to-Hand CAD Stepper (`#cad-explorer`):** 5-step unified millimeter-scale `.STL` assembly (`UR5e Flange → Adapter → 15° D405 Cradle → RealSense D405 → DG-5F-S Hand`).
   - **8-Subsystem BOM & Torque Matrix (`#subsystems`):** Complete physical materials, geometry, and fastener torque specifications.
3. **Electrical Isolation & Hardware Diagnostics (`#electrical`):**
   - Isolated dual 24 V / 16.7 A Mean Well SMPS bus + Critical **USB-C to 100BASE-TX Fast Ethernet (T568B)** pinout guide.
   - Interactive **DIP Switch 2 / Boot LED Simulator**, **3-Pedal Foot Switch Station**, and **500 Hz Joint Telemetry Scope**.
4. **Teleoperation & Sim-to-Real Digital Twin (`#vision-pro`, `#sim2real`):**
   - **Apple Vision Pro Interaction (`#vision-pro`):** 90 Hz hand tracking → Start Gate → Pinocchio/SLSQP retargeting + live interactive EMA smoothing playground (`α = 0.75` Arm / `0.85` Hand) + teleoperation demo clip.
   - **NVIDIA Isaac Sim Twin (`#sim2real`):** 200 Hz PhysX articulation + V-HACD convex decomposition + Implicit PD Gains and D415/D405 optical parity tables.

---

## 4. Feedback Checkpoints for Tomorrow's Review

- [ ] Confirm split between **Full Project Page** (`project.html`) and **Hardware Platform Page** (`website/index.html`).
- [ ] Confirm section ordering & visual style (Purdue Gold / Dark Engineering theme vs. clean academic light theme for Site 1).
- [ ] Align hardware page subsections with **Duc's** hardware checklist before adding final build photos post-finals.
