# DexBimanual: Bimanual Dexterous Robot Platform
### Multi-Agent Robotic Systems (MARS) Laboratory — Purdue University

[![Purdue University](https://img.shields.io/badge/Purdue-MARS%20Lab-CFB991.svg)](https://purdue.edu)
[![Isaac Sim](https://img.shields.io/badge/NVIDIA-Isaac%20Sim%20%2F%20Lab-76B900.svg)](https://developer.nvidia.com/isaac-sim)
[![Pinocchio](https://img.shields.io/badge/Kinematics-Pinocchio-blue.svg)](https://github.com/stack-of-tasks/pinocchio)
[![PyTorch](https://img.shields.io/badge/PyTorch-Diffusion%20%26%20ACT-EE4C2C.svg)](https://pytorch.org)
[![Documentation](https://img.shields.io/badge/Docs-Hardware%20Manual-brightgreen.svg)](docs/HARDWARE_MANUAL.md)
[![Manufacturing Manual](https://img.shields.io/badge/Docs-Manufacturing%20SOP-orange.svg)](docs/COMPLETE_MANUFACTURING_AND_ASSEMBLY_MANUAL.md)
[![CAD Index](https://img.shields.io/badge/CAD-Fabrication%20Manifest-yellow.svg)](docs/CAD_AND_FABRICATION_MANIFEST.md)
[![Conference Paper](https://img.shields.io/badge/Paper-IEEE%20LaTeX-purple.svg)](paper/main.tex)

---

## 🌐 Website Outline & Dual-Site Architecture (Pre-Finals Review)

> **See [`WEBSITE_OUTLINE.md`](WEBSITE_OUTLINE.md) for the complete presentation outline.**

The project web portal uses a **Dual-Site Architecture** deployable directly via GitHub Pages from `main` (`/ root`):
1. **Landing Hub (`index.html`)** — Unified direction overview linking both tracks + ready vs. post-finals checklists.
2. **Site 1: Full Research Project (`project.html`)** — Teleoperation pipeline, Pinocchio retargeting, Isaac Sim digital twin, Diffusion Policy / ACT benchmarks, and IEEE paper blueprint.
3. **Site 2: Hardware Platform (`website/index.html`)** — Full robot hardware (Base, Torso Column, Shoulders, Active D415 Head, Dual UR5e + 15° D405 Cradles + DG-5F-S Hands), interactive 3D simulator, wiring pinouts, and [Illustrated Print Manual](docs/manual_print.html).

---

## 📖 Overview

The **DexBimanual Platform** is an open-architecture research testbed developed at the **MARS Lab at Purdue University** for contact-rich dual-arm dexterous manipulation. 

By integrating **dual Universal Robots UR5e 6-DoF manipulators** with **Tesollo Delto Gripper DG-5F-S 20-DoF anthropomorphic hands**, **Apple Vision Pro spatial teleoperation**, and an **NVIDIA Isaac Sim digital twin**, the platform enables sub-millimeter demonstration capture, real-time imitation learning (Diffusion Policy, ACT, OpenPI), and zero-shot sim-to-real policy transfer.

```
                           +-------------------------------+
                           |       Apple Vision Pro        |
                           |   (60-90 Hz Hand Tracking)    |
                           +---------------+---------------+
                                           |
                                           v
                           +---------------+---------------+
                           |        RetargetCore           |
                           | (Pinocchio + NLopt SLSQP)     |
                           +---------------+---------------+
                                           |
                    +----------------------+----------------------+
                    |                                             |
                    v                                             v
    +---------------+---------------+             +---------------+---------------+
    |    Isaac Sim Digital Twin     |             |    Physical MARS Lab Testbed  |
    |  • PhysX 5 Dynamics @ 200 Hz  |             |  • Dual UR5e Manipulators     |
    |  • Synthetic D405 Wrist RGB-D |             |  • Dual Tesollo DG-5F-S Hands |
    |  • Gym API Simulation Rollout |             |  • RealSense D405 & D415 Cams |
    +---------------+---------------+             +---------------+---------------+
                    |                                             |
                    +----------------------+----------------------+
                                           |
                                           v
                           +---------------+---------------+
                           |      Dataset & Learning       |
                           |  • Zarr Demonstration Logger  |
                           |  • Diffusion Policy / ACT     |
                           |  • WandB Performance Tracking |
                           +-------------------------------+
```

---

## 📂 Repository Directory Layout

```text
├── assets/                          # Images, technical drawings, and demonstration videos
│   ├── images/                      # Renders, schematics, and CAD diagrams
│   └── videos/                      # MP4 recordings of teleoperation and grasping
├── CAMERA ADAPTER/                  # SolidWorks and STEP files for wrist camera mounts
├── FUSION/                          # Autodesk Fusion 360 parametric source files (.f3d)
├── SOLIDWORKS/                      # SolidWorks assemblies, parts, and 2D engineering drawings
│   ├── hand adapter/                # Revisions of UR5e-to-DG5FS wrist adapter plates
│   └── New folder/                  # Angle adapter CAD and tolerance inspection drawings
├── SIMULATION/                      # Isaac Sim / Isaac Lab files, configs, and check sheets
│   ├── 0_deg/, 10_deg/, 20_deg/     # Simulation articulation meshes for each tilt revision
│   ├── PRINTS/                      # Production-ready 3D printable STL files (Parts 1-5)
│   ├── 07_evaluation_checklist.md   # Systematic camera mount evaluation worksheet
│   └── data_collection_quick_start.md # Laboratory operator quick-start guide
├── docs/                            # Internal Technical Documentation & System Manuals
│   ├── COMPLETE_MANUFACTURING_AND_ASSEMBLY_MANUAL.md # End-to-end ground-up fabrication & assembly manual
│   ├── HARDWARE_MANUAL.md           # Master Unified Technical Reference Manual
│   ├── CAD_AND_FABRICATION_MANIFEST.md # Index of all CAD models, STLs, STEPs & manufacturing drawings
│   ├── 01_system_architecture.md    # System design & component interaction overview
│   ├── 02_hardware_specification_and_bom.md # Complete BOM and Tesollo DG-5F-S specifications
│   ├── 03_mechanical_adapters_and_cad.md    # Tool flange & camera mount assembly manual
│   ├── 04_electrical_power_and_wiring.md    # 24V DC bus, XT30 & custom USB-C Ethernet pinouts
│   ├── 05_teleoperation_and_retargeting.md  # Apple Vision Pro, Pinocchio & foot pedal logic
│   ├── 06_simulation_isaac_sim.md   # Isaac Lab PhysX tuning, PD gains & synthetic cameras
│   ├── 07_data_collection_and_policy_learning.md # SOP for Zarr logging & imitation models
│   └── 08_safety_and_troubleshooting.md    # Safety rules, stall torque precautions & matrix
├── website/                         # Project Website & Showcase Application
│   ├── index.html                   # Modern interactive dark-mode website with 3D simulator
│   └── assets/                      # Media assets, videos, and images for the web app
├── paper/                           # Research Paper Planning & Draft Materials
│   ├── main.tex                     # Complete 6-8 page IEEE conference paper (ICRA/IROS/RSS/CoRL)
│   ├── references.bib               # Complete BibTeX bibliography with foundational citations
│   └── paper_structure_and_outline.md # 6–8 Page conference outline and budget
├── .gitignore                       # Standard robotics, CAD, and simulation gitignore
└── README.md                        # Master repository documentation
```

---

## 🚀 Quick Start Guide

### 1. Teleoperation & Data Collection
Ensure the Apple Vision Pro is connected to the dedicated 5 GHz lab Wi-Fi network and the 3-pedal USB switch is connected to the workstation.

```bash
# Navigate to the manipulation control directory
cd ~/dex_hand_manipulation/tactile_isaac_lab_main

# Launch Single-Hand Practice Teleop
ENVIRONMENT=env_shape_insert TELEOP_OUTPUT_ROOT=outputs/practice bash scripts/teleop_single_hand_collection.sh

# Launch Bimanual Data Collection
ENVIRONMENT=env_bimanual_packaging TELEOP_OUTPUT_ROOT=outputs/bimanual bash scripts/teleop_bimanual_collection.sh
```

### 2. Pedal Operations
| Pedal | Action | Result |
|:---:|:---:|---|
| **LEFT** | `Abort / Discard` | Discards current trajectory buffer; resets robot arms to home stow pose. |
| **MIDDLE** | `Start Gate / Calibrate` | Captures neutral operator wrist origin; verifies hand keypoint confidence. |
| **RIGHT** | `Save / Success` | Commits demonstration to Zarr archive; increments good episode count. |

### 3. Launching the Project Website
To preview the interactive project showcase website locally:
```bash
# Open directly in default web browser
start website/index.html
```

---

## ⚡ Hardware Safety Directives

> [!WARNING] Proprietary USB-C to Ethernet Cable
> The Tesollo DG-5F-S hand uses a USB-C style receptacle on the wrist **exclusively for 100BASE-TX Fast Ethernet**. **Never plug standard USB chargers, hubs, or PC ports directly into the hand.** Use only the dedicated breakout cable (T568B pinout).

> [!CAUTION] Motor Stall Torque Limit
> Micro gearmotors are rated for $0.11\text{ Nm}$ continuous torque with a peak stall torque of $0.65\text{ Nm}$. Sustained stall exceeding 3 seconds causes irreversible thermal damage.

---

## 📄 Publications & Citation

If you use this platform or CAD designs in your research, please cite:

```bibtex
@article{mars2026dexhand,
  title={DexBimanual: A Teleoperated Anthropomorphic Dual-Arm Robotic Platform for Complex Contact-Rich Manipulation via Imitation Learning},
  author={Shah, Vishva and Ahn, Chanyoung and Mahmoud and Pengyuan and MARS Lab Team},
  journal={arXiv preprint (MARS Lab, Purdue University)},
  year={2026}
}
```

---

## 👥 Contributors & Contacts
- **Vishva Shah** — MARS Lab, Purdue University
- **Chanyoung Ahn** — MARS Lab, Purdue University
- **Mahmoud** — MARS Lab, Purdue University
- **Pengyuan** — MARS Lab, Purdue University
- **Multi-Agent Robotic Systems (MARS) Laboratory**, School of Mechanical Engineering / Electrical and Computer Engineering, Purdue University.
