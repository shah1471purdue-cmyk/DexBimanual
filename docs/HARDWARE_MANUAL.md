# MARS Lab Bimanual Dexterous Robot Platform
## Comprehensive Hardware & System Technical Manual

**Laboratory:** Multi-Agent Robotic Systems (MARS) Lab  
**Institution:** Purdue University  
**Project:** Bimanual Dexterous Hand (DexHand) Platform  
**Version:** 1.0 (Fall 2026)  
**Authors/Contributors:** Vishva Shah, Chanyoung Ahn, Mahmoud, Pengyuan, and MARS Lab Team  

---

## Table of Contents
1. [Executive Summary & System Architecture](#1-executive-summary--system-architecture)
2. [Hardware Specifications & Bill of Materials (BOM)](#2-hardware-specifications--bill-of-materials-bom)
3. [Mechanical Design, Adapters & Assembly](#3-mechanical-design-adapters--assembly)
4. [Electrical, Power & Wiring Guide](#4-electrical-power--wiring-guide)
5. [Teleoperation, Retargeting & Control Pipeline](#5-teleoperation-retargeting--control-pipeline)
6. [Simulation & Digital Twin (Isaac Lab / Isaac Sim)](#6-simulation--digital-twin-isaac-lab--isaac-sim)
7. [Data Collection SOP & Imitation Learning Pipeline](#7-data-collection-sop--imitation-learning-pipeline)
8. [Safety, Maintenance & Troubleshooting Matrix](#8-safety-maintenance--troubleshooting-matrix)

---

## 1. Executive Summary & System Architecture

### 1.1 Purpose and Research Scope
The **MARS Lab Bimanual Dexterous Robot Platform** is an advanced robotic research testbed engineered for high-dexterity bimanual teleoperation, multi-modal demonstration data collection, digital-twin simulation, and learning-based manipulation policies (Diffusion Policy, ACT, OpenPI).

The platform pairs two industrial 6-DoF collaborative manipulators (**Universal Robots UR5e**) with high-degree-of-freedom anthropomorphic hands (**Tesollo Delto Gripper DG-5F-S** / **LEAP Hand**). Operator intent is captured in real-time using an **Apple Vision Pro** spatial computing headset and synchronized foot pedals, retargeted via kinematic optimization (Pinocchio & NLopt SLSQP), and controlled at low latency over dedicated high-speed Ethernet (500 Hz).

```
+-----------------------------------------------------------------------------------+
|                            OPERATOR INTERACTION TIER                             |
|  +-------------------------------------+   +------------------------------------+ |
|  |     Apple Vision Pro (Spatial)      |   |        3-Pedal Foot Switch         | |
|  |  • 3D Wrist Pose Tracking (L & R)   |   |  • Left: Discard / Reset           | |
|  |  • 21-pt Finger Keypoint Tracking   |   |  • Middle: Start Gate / Calibrate  | |
|  |  • Operator Egocentric Feedback     |   |  • Right: Save Episode & Success   | |
|  +-------------------------------------+   +------------------------------------+ |
+------------------------------------------+----------------------------------------+
                                           | WebSocket / gRPC (Streaming @ 60-90Hz)
+------------------------------------------v----------------------------------------+
|                            RETARGETING & CONTROL CORE                             |
|  • Coordinate Conversion: Vision Pro Headset Frame -> World Robot Base Frame       |
|  • Kinematic Solver: Pinocchio Dynamics Engine                                   |
|  • Nonlinear Optimizer: NLopt (SLSQP with joint limits & bounded wrist residual)  |
|  • Temporal Smoothing: Exponential Moving Average (EMA) Jitter Reduction          |
|  • Output Action Vector: 22-DoF to 26-DoF per arm/hand (44-DoF to 52-DoF total)   |
+------------------------------------------+----------------------------------------+
                     |                                         |
     Simulation Path | (PhysX @ 200Hz)         Hardware Path   | (Ethernet @ 500Hz)
+--------------------v-------------------+ +-------------------v--------------------+
|     ISAAC LAB / ISAAC SIM TWIN         | |           PHYSICAL TESTBED             |
|  • High-Fidelity USD/URDF Articulation | |  • Left & Right UR5e Manipulators      |
|  • Implicit Joint-Space PD Controller  | |  • Dual Tesollo DG-5F-S Dexterous Hands|
|  • Synthetic D405 Wrist Cameras        | |  • RealSense D405 Wrist RGB-D Cameras  |
|  • Synthetic D415 Overhead Camera      | |  • Stationary D415 Overview Camera     |
|  • Gymnasium Env API for Policy Rollout| |  • 24V / 20A Isolated Power Network    |
+--------------------+-------------------+ +-------------------+--------------------+
                     |                                         |
                     +--------------------+--------------------+
                                          |
+-----------------------------------------v-----------------------------------------+
|                         DATASET & POLICY LEARNING PIPELINE                        |
|  • Zarr Demonstration Logger (Synchronized Arm, Hand, Wrist Cam, Front Cam RGB-D) |
|  • Pre-Processing: Coordinate Normalization, Delta Actions, Frame Chunking        |
|  • Policy Frameworks: Diffusion Policy, Action Chunking Transformers (ACT), OpenPI|
|  • Training Infrastructure: PyTorch + Weights & Biases (WandB) Evaluation        |
+-----------------------------------------------------------------------------------+
```

---

## 2. Hardware Specifications & Bill of Materials (BOM)

### 2.1 Bill of Materials (BOM)

| Subsystem | Component | Description / Model | Qty | Key Specifications |
|---|---|---|---|---|
| **Manipulator** | Robotic Arm | Universal Robots UR5e | 2 | 6-DoF, 5 kg payload, 850 mm reach, ISO 9409-1-50-4-M6 tool flange |
| **End Effector** | Dexterous Hand | Tesollo DG-5F-S (Right & Left) | 2 | 20-DoF (or 15-DoF), 4 joints/finger, 24V DC, 880g, 500 Hz Ethernet |
| **Alternative Hand** | Dexterous Hand | LEAP Hand | 2 | 16-DoF anthropomorphic hand platform |
| **Wrist Vision** | Wrist Camera | Intel RealSense D405 | 2 | Sub-millimeter RGB-D, 7 cm to 50 cm range, global shutter, USB-C |
| **Global Vision** | Overhead Camera | Intel RealSense D415 | 1 | Long-range active stereo RGB-D, stationary workspace capture |
| **Teleoperation** | Headset | Apple Vision Pro | 1 | High-precision visual-inertial hand tracking, stereoscopic passthrough |
| **Teleoperation** | Foot Controller | 3-Pedal USB Foot Switch | 1 | Heavy-duty mechanical pedals (Left, Center, Right) |
| **Power Supply** | Bench Power | Wanptek WPS3010H | 1 | 0–30V, 0–20A adjustable switching DC power supply for debugging |
| **Power Supply** | System SMPS | Dual 24V / 400W SMPS Units | 2 | High-efficiency 24V DC, 16.7A continuous output for hands |
| **Mounting** | Wrist Adapters | Custom 3D Printed Flange Plates | 2 | ISO 9409-1-50-4-M6 to DG-5F-S interface plate (PETG/PA12) |
| **Mounting** | Camera Cradles | Custom L-Bracket Cradles (0°-20°) | 4+ | RealSense D405 cradle with calibrated optical tilt (0°, 10°, 15°, 20°) |
| **Mounting** | Overhead Mount | Custom D415 Mast Bracket | 1 | Bimanual Platform D415 overhead camera mounter |
| **Compute** | Simulation/Host | Workstation GPU PC | 1 | NVIDIA RTX 4090 / A6000, AMD Ryzen 9 / Threadripper, 64GB+ RAM |

### 2.2 Tesollo Delto Gripper DG-5F-S Specifications

The DG-5F-S is an anthropomorphic 5-finger dexterous gripper available in **20-DoF** (4 DoF per finger across 5 fingers) and **15-DoF** configurations:

| Parameter | DG-5F-S (20-DoF) | DG-5F-S (15-DoF) | Unit |
|---|---|---|---|
| **Total Degrees of Freedom** | 20 (4 DoF / finger × 5) | 15 (3 DoF / finger × 5) | DoF |
| **Product Weight** | 880 | 780 | g |
| **Pinching Payload (Rated / Max)** | 1.0 / 2.0 | 0.8 / 1.6 | kg |
| **Envelop Payload (Rated / Max)** | 7.0 / 12.0 | 5.6 / 9.6 | kg |
| **Peak Joint Stall Torque** | 0.65 | 0.65 | Nm |
| **Rated Joint Torque** | 0.11 | 0.11 | Nm |
| **Maximum Fingertip Force** | 19.4 | 14.5 | N |
| **No-Load Joint Speed** | 85 | 85 | RPM |
| **Absolute Encoder Resolution** | 14 | 14 | bit |
| **Joint Repeatability** | 0.1 | 0.1 | deg |
| **Rated Supply Voltage** | 24 | 24 | V DC |
| **Peak Current Consumption** | 10 | 10 | A |
| **Communication Protocols** | Modbus-TCP / Ethernet TCP/IP | Modbus-TCP / Ethernet TCP/IP | - |
| **Control Frequency** | 500 | 500 | Hz |
| **Fingertip Silicone Hardness** | 40 Shore A (White/Gray) | 40 Shore A (White/Gray) | Shore A |

### 2.3 Joint Sequence & Range of Motion (20-DoF Right Hand)

Each finger features independent actuator channels with the following motion limits:

- **Finger 1 (Thumb):**
  - Motor 1 (Base Yaw): -90° to +90°
  - Motor 2 (Base Pitch): -148° to 0° (Right) / 0° to +148° (Left)
  - Motor 3 (Proximal Pitch): -90° to +90°
  - Motor 4 (Distal Pitch): -90° to +90°
- **Finger 2 (Index):**
  - Motor 5 (Abduction/Adduction): -45° to +12° (Right) / -12° to +45° (Left)
  - Motor 6 (Metacarpophalangeal MCP): 0° to +121°
  - Motor 7 (Proximal Interphalangeal PIP): -90° to +90°
  - Motor 8 (Distal Interphalangeal DIP): -90° to +90°
- **Finger 3 (Middle):**
  - Motor 9 (Abduction/Adduction): -30° to +39° (Right) / -39° to +30° (Left)
  - Motor 10 (MCP): 0° to +125°
  - Motor 11 (PIP): -90° to +90°
  - Motor 12 (DIP): -90° to +90°
- **Finger 4 (Ring):**
  - Motor 13 (Abduction/Adduction): -9° to +45° (Right) / -45° to +9° (Left)
  - Motor 14 (MCP): 0° to +121°
  - Motor 15 (PIP): -90° to +90°
  - Motor 16 (DIP): -90° to +90°
- **Finger 5 (Pinky):**
  - Motor 17 (Palm Arch / Abduction): 0° to +96° (Right) / -96° to 0° (Left)
  - Motor 18 (MCP): -5° to +90° (Right) / -90° to +5° (Left)
  - Motor 19 (PIP): -90° to +90°
  - Motor 20 (DIP): -90° to +90°

---

## 3. Mechanical Design, Adapters & Assembly

### 3.1 Tool Flange Interface (UR5e to DG-5F-S)
The UR5e arm terminates in a standard **ISO 9409-1-50-4-M6** mechanical flange (50 mm pitch circle diameter, 4 × M6 tapped holes, and a 6 mm locating pin hole).

To mount the Tesollo DG-5F-S hand vertically and preserve a natural human-like wrist orientation:
1. **Flange Adapter Plate:** Bolts directly to the UR5e tool flange using four $M6 \times 12$ mm Hexagon Socket Head Cap Screws (DIN 912).
2. **Gripper Mount Fastening:** The DG-5F-S base mates into the adapter's locating recess and is secured with four $M3 \times 10$ mm Hexagon Socket Head Cap Screws torqued to $1.2\text{ Nm}$.
3. **Locating Pin:** Uses a $6\text{ mm} \times 10\text{ mm}$ dowel pin for zero-backlash radial repeatability.

```
+------------------+       +-------------------------+       +---------------------+
|  UR5e Wrist 3    |  M6   | Custom Adapter Bracket  |  M3   | Tesollo DG-5F-S     |
|  Flange (ISO     | ----> |  (Locating register,    | ----> | Dexterous Hand      |
|  9409-1-50-4-M6) |       |   pass-through conduit) |       | (Base enclosure)    |
+------------------+       +-------------------------+       +---------------------+
```

### 3.2 Wrist Camera Mount Iterations (Intel RealSense D405)
A wrist camera provides an egocentric perspective of grasped objects without occlusion from the operator's body or the robot torso. However, camera angle and standoff distance critically influence visibility during manipulation.

We developed and evaluated five systematic revisions of the L-bracket camera adapter cradle:

| Revision ID | Part File | Tilt Angle | Intended Viewing Field | Primary Trade-Off / Observations |
|---|---|---|---|---|
| **C01 / c0** | `Part4^Camera_adapter_assembly_1_Lc0.SLDPRT` | 0° (Flat) | Parallel to palm normal | Good palm view; loses fingertips during full curl and precision pinch. |
| **C02 / c10** | `Part2^Camera_adapter_assembly_1_c10.SLDPRT` | 10° Downward | Mid-palm toward fingertips | Balanced view of thumb-index opposition; acceptable table clearance. |
| **C03 / c15** | `Part5^Camera_adapter_assembly_1_c15.SLDPRT` | 15° Downward | Fingertip contact zone | **Optimal general configuration.** Keeps both fingertips and contact patch in view. |
| **C04 / c20** | `Part1^Camera_adapter_assembly_1_c20.SLDPRT` | 20° Steep | Direct contact point | Excellent fingertip contact resolution; risk of mount touching table on steep downward grasps. |
| **Lc10 / Lc0**| `Part3^Camera_adapter_assembly_1_Lc10.SLDPRT`| 10° Left-Hand | Mirrored Left Arm assembly | Symmetrical view for bimanual manipulation experiments. |

### 3.3 Rejection & Acceptance Criteria (R1–R6 Checklist)
Before installing any new mount revision on the physical arms, the candidate must pass the six strict rejection checks:

- **[R1] Mechanical Collision:** The camera or cradle must not contact the table, objects, or the robot links during full operational trajectory.
- **[R2] Range of Motion Freedom:** The mount must not interfere with Finger 1 (Thumb) base yaw/pitch or Finger 5 palm arch.
- **[R3] Lens Protection:** The camera lens must be recessed $\ge 2\text{ mm}$ inside the shroud to prevent contact during inadvertent collisions.
- **[R4] Contact Visibility:** The contact area between fingertips and grasped object must not be occluded at the moment of initial touch.
- **[R5] Cable Strain Relief:** USB-C camera cable must have a continuous bend radius $>25\text{ mm}$ and a captive clamp to avoid port fatigue.
- **[R6] Metrology & Repeatability:** Camera mounting pose must be physically measurable and locked by locating pins.

### 3.4 3D Printing Recommendations
- **Material:** PETG (Polyethylene Terephthalate Glycol) or Carbon Fiber Reinforced Nylon (PA-CF). Avoid standard PLA due to creep under sustained screw clamp load.
- **Layer Height:** $0.20\text{ mm}$ ($0.12\text{ mm}$ for precision camera mating surfaces).
- **Infill:** $45\%$ to $50\%$ Gyroid or Cubic infill.
- **Perimeters / Walls:** Minimum 5 wall perimeters; 5 top and bottom solid layers.
- **Heat-Set Threaded Inserts:** Use brass threaded inserts ($M3 \times 4\text{ mm}$) melted in place with a temperature-controlled soldering iron at $230^\circ\text{C}$ for camera cradle fastening.

---

## 4. Electrical, Power & Wiring Guide

### 4.1 Power Distribution Architecture
Each Tesollo DG-5F-S hand contains up to 20 DC motors and onboard microcontroller boards. High-torque grasping maneuvers cause substantial transient current spikes (up to $10\text{ A}$ per hand at $24\text{ V}$).

```
+-----------------------------------+       +------------------------------------+
|  120V / 240V AC Mains Wall Outlet | ----> |  Wanptek WPS3010H (Bench Supply)   |
+-----------------------------------+       |  • 0-30V / 0-20A (Debug & Test)    |
                                            +------------------------------------+
                                                              |
                                                              v
+-----------------------------------+       +------------------------------------+
|  Industrial Dual 24V/400W SMPS    | ----> |  Isolated DC Bus (24V DC / 16.7A)  |
|  (Production Lab Deployment)      |       +------------------------------------+
+-----------------------------------+                 |                |
                                                      | XT30U-F        | XT30U-F
                                                      v                v
                                              [Left DG-5F-S]    [Right DG-5F-S]
```

> [!WARNING] Power Supply Undersizing
> Operating both hands from a power supply rated below $20\text{ A}$ will trigger voltage drops during bimanual power grasps, causing microcontroller brownout resets or packet loss. Always use independent $400\text{ W}$ supplies or a bench supply rated $\ge 20\text{ A}$.

### 4.2 Power Cable Pinout (XT30U-F Connector)
The power connector located on the wrist base of the DG-5F-S is an **XT30U-F** receptacle:

| Pin # | Wire Color | Signal Definition | Electrical Specifications |
|---|---|---|---|
| **Pin 1** | **White** | $+24\text{ V DC}$ | $+24\text{ V DC} \pm 5\%$, continuous current $\le 10\text{ A}$ |
| **Pin 2** | **Black** | $\text{GND}$ | System Ground / Power Return |

### 4.3 High-Speed Communication Cable (USB-C to RJ45)

> [!CAUTION] Proprietary Cable Pin Assignment — DO NOT CONNECT STANDARD USB-C!
> The Tesollo DG-5F-S uses a physical USB-C connector on the hand **exclusively as a compact rugged connector for Ethernet**. It does NOT speak standard USB protocols or USB-PD. Connecting standard USB-C laptop chargers, hubs, or PC ports directly will cause **permanent electrical destruction**.

The supplied custom cable breaks out the USB-C pins directly to an **RJ45 Ethernet jack (T568B standard)**:

| USB-C Pin (Plug Front) | RJ45 Pin (T568B) | Ethernet Signal | Wire Color (T568B) |
|---|---|---|---|
| **Pins 1, 12** | **Pin 1** | $\text{TX}+$ (Transmit +) | White / Orange |
| **Pin 4** | **Pin 2** | $\text{TX}-$ (Transmit -) | Orange |
| **Pin 6** | **Pin 3** | $\text{RX}+$ (Receive +) | White / Green |
| **Pin 7** | **Pin 6** | $\text{RX}-$ (Receive -) | Green |

### 4.4 DIP Switch Settings & Operating Modes
A 2-position DIP switch and status LEDs are located on the wrist enclosure:

```
     ON
   +-----+
1  | [ ] |   Switch 1: Operator Mode (Modbus-TCP)
2  | [ ] |   Switch 2: Developer Mode (Raw Socket Ethernet TCP/IP @ 500 Hz)
   +-----+
```

- **Mode 1 — Operator Mode (Switch 1 ON):**
  - Uses the embedded firmware controller.
  - Communicates via Modbus-TCP.
  - Used for graphical UI inspection, individual joint testing, and calibration.
  - *Status LED:* White LED blinks $1\times$. Green LED solid ON when socket connected; blinks when disconnected.
- **Mode 2 — Developer Mode (Switch 2 ON):**
  - Bypasses high-level Modbus interpreter; enables direct joint position/torque streaming via raw TCP/IP packets at $500\text{ Hz}$.
  - **Required for real-time teleoperation, Isaac Sim digital twin, and RL/Diffusion policy rollouts.**
  - *Status LED:* White LED blinks $2\times$. Green LED solid ON when connected to the control workstation.
- **Diagnostic Red LED:**
  - Rapid blinking indicates bootloader mode, communication timeout, over-temperature alert, or encoder initialization error.

---

## 5. Teleoperation, Retargeting & Control Pipeline

### 5.1 System Data Flow
The teleoperation system captures natural human arm and finger kinematics and retargets them to the kinematic structure of the UR5e and Tesollo hands without lag:

```
[Apple Vision Pro] --(60-90 Hz Hand Poses)--> [RetargetCore Server]
                                                        |
                                       +----------------+----------------+
                                       | Pinocchio Kinematics & NLopt    |
                                       | SLSQP Optimizer + EMA Filter    |
                                       +----------------+----------------+
                                                        |
                                                        v
                                       [UR5e + DG-5F-S Joint Stream @ 500 Hz]
                                                        |
                         +------------------------------+------------------------------+
                         |                                                             |
                         v                                                             v
             [Isaac Sim Virtual Robot]                                     [Physical Real Robot]
```

### 5.2 Kinematics & Optimization Engine
- **Kinematic Model:** Hand and arm trees modeled using `Pinocchio` (C++ / Python bindings).
- **Optimization Formulation:** Nonlinear constrained optimization solved using `NLopt` via Sequential Least Squares Programming (**SLSQP**):
  $$\min_{\mathbf{q}} \|\mathbf{x}_{\text{human}} - \mathbf{f}_{\text{FK}}(\mathbf{q})\|^2_W + \lambda \|\mathbf{q} - \mathbf{q}_{\text{prev}}\|^2 + \gamma \|\mathbf{q} - \mathbf{q}_{\text{nominal}}\|^2$$
  Subject to:
  $$\mathbf{q}_{\min} \le \mathbf{q} \le \mathbf{q}_{\max}, \quad \|\dot{\mathbf{q}}\| \le \dot{\mathbf{q}}_{\max}$$
- **Exponential Moving Average (EMA) Temporal Filtering:**
  $$\mathbf{q}_{\text{filtered}}^{(t)} = \alpha \mathbf{q}_{\text{opt}}^{(t)} + (1 - \alpha) \mathbf{q}_{\text{filtered}}^{(t-1)}$$
  Where $\alpha \in [0.65, 0.85]$ smooths high-frequency operator tremor without adding perceptible phase delay.

### 5.3 3-Pedal Foot Switch Logic
To keep the human operator's hands free for continuous manipulation, task episode states are governed by foot pedals:

| Pedal | Function | System Behavior |
|---|---|---|
| **LEFT** | **DISCARD / ABORT** | Discards current episode trajectory buffer; commands arms to retract to safety stow pose. |
| **MIDDLE** | **START / CALIBRATE** | Verifies calibration start gate (hands open, facing forward, within tracking volume); begins recording episode. |
| **RIGHT** | **SAVE / SUCCESS** | Marks episode as successful demonstration; serializes action and visual observation buffers to Zarr dataset. |

---

## 6. Simulation & Digital Twin (Isaac Lab / Isaac Sim)

### 6.1 Simulation Environment Setup
The simulation twin runs in **NVIDIA Isaac Sim / Isaac Lab** using the PhysX 5 physics engine:
- **Simulation Time Step:** Physics stepping at $200\text{ Hz}$ ($dt = 0.005\text{ s}$).
- **Collision Simplification:** Complex finger linkage CAD meshes are enclosed in simplified convex decomposition hulls (V-HACD) to prevent PhysX penetration bugs and allow real-time multi-contact grasping.
- **Arm-Hand Articulation:** Integrated URDF/USD connecting UR5e `tool0` flange frame to Tesollo root link via the measured mechanical adapter transform.

### 6.2 Joint-Space Implicit PD Control
The virtual and physical actuators are governed by joint-space implicit PD control:
$$\boldsymbol{\tau} = \mathbf{K}_p (\mathbf{q}_{\text{target}} - \mathbf{q}_{\text{current}}) + \mathbf{K}_d (\dot{\mathbf{q}}_{\text{target}} - \dot{\mathbf{q}}_{\text{current}})$$
- **Stiffness ($K_p$):** Tuned higher for arm joints to reject gravity; compliant on fingertip DIP/PIP joints to conform smoothly around grasped geometry.
- **Damping ($K_d$):** Sized for critical damping to eliminate oscillation upon object impact.

### 6.3 Synthetic Sensor Rendering
- **Wrist Cameras:** Dual virtual Intel RealSense D405 cameras rigidly bound to the respective wrist mounts matching the physical optical tilt (e.g. $15^\circ$ pitch down, $848 \times 480$ resolution, $87^\circ \times 58^\circ$ FOV).
- **Overhead Camera:** Virtual Intel RealSense D415 capturing global workspace scene state.

---

## 7. Data Collection SOP & Imitation Learning Pipeline

### 7.1 Data Collection Quick Start SOP
1. **Pre-Flight System Check:**
   - Power supplies ON ($24\text{ V DC}$ confirmed on both hands).
   - Robot emergency stop clear; UR5e polyScope in remote control mode.
   - Host workstation terminal:
     ```bash
     cd ~/dex_hand_manipulation/tactile_isaac_lab_main
     ```
2. **Execute Teleoperation Launch Script:**
   - *Single Hand Data Collection:*
     ```bash
     ENVIRONMENT=env_shape_insert TELEOP_OUTPUT_ROOT=outputs/practice bash scripts/teleop_single_hand_collection.sh
     ```
   - *Bimanual Data Collection:*
     ```bash
     ENVIRONMENT=env_bimanual_packaging TELEOP_OUTPUT_ROOT=outputs/bimanual bash scripts/teleop_bimanual_collection.sh
     ```
3. **Headset Verification:**
   - Put on Apple Vision Pro; open lab teleoperation tracking client.
   - Confirm stereo camera streaming in headset overlay.
4. **Episode Recording:**
   - Hold hands in initial pose $\rightarrow$ press **MIDDLE** pedal.
   - Execute grasping/packaging task.
   - Press **RIGHT** pedal on clean completion; press **LEFT** pedal if grasp slipped or collision occurred.
5. **Session Shutdown:**
   - Press `Ctrl+C` once in the terminal. Wait for Zarr buffer flush and validation check.

### 7.2 Action Space Representation
- **Single Arm:** 25-dimensional action vector:
  - 3D End-Effector Cartesian Translation ($\Delta x, \Delta y, \Delta z$)
  - 6D Continuous Rotation Representation ($r_1 \dots r_6$)
  - 16 (or 20) Joint Angles for Dexterous Hand
- **Bimanual System:** 50-dimensional combined action vector per timestep.

### 7.3 Learning Frameworks
- **Diffusion Policy:** Formulates manipulation trajectory generation as a conditional denoising diffusion process; excels at multi-modal dexterous actions.
- **Action Chunking with Transformers (ACT):** Predicts chunks of future joint trajectories conditioned on current image tokens.
- **OpenPI:** Open-source foundation manipulation model finetuned on the bimanual demonstration corpus.
- **WandB Tracking:** Real-time logging of episode reward, success rate, grasping stability, and cycle time.

---

## 8. Safety, Maintenance & Troubleshooting Matrix

### 8.1 Critical Safety Directives
1. **Never exceed joint stall torque:** Continuous operation at peak stall torque ($0.65\text{ Nm}$) causes thermal breakdown of the micro gearmotors.
2. **Emergency Stop (E-Stop):** Keep the physical red E-stop mushroom buttons accessible to both the operator and the spotter at all times.
3. **Work Zone Clearance:** No personnel within the $1.5\text{ m}$ spherical radius envelope of the UR5e arms while power is energized.
4. **Pinch Point Awareness:** High finger closing speed can cause serious skin pinching. Always handle the hands powered OFF or with software limits enabled.

### 8.2 Troubleshooting Matrix

| Symptom / Error | Root Cause | Corrective Action |
|---|---|---|
| **No headset view / "Headset not reachable"** | Vision Pro disconnected from lab Wi-Fi or streaming port blocked. | Check that headset is on the dedicated low-latency 5 GHz SSID. Restart the tracking app. Re-run teleop script. |
| **Robot does not follow hand / Arms remain stationary** | Operator did not pass start gate or calibration failed. | Press MIDDLE pedal. Hold hands open, palms facing, fingers level in full view of headset front sensors. |
| **Arm halts abruptly with red banner** | Velocity limit or singularity limit breached. | Move human hands slowly back toward the robot's current position to match poses. Press LEFT pedal to abort. |
| **Red LED blinking on DG-5F-S hand base** | Over-temperature, encoder fault, or communication timeout. | Power cycle the $24\text{ V}$ power supply. Verify that Switch 2 is ON for Developer Mode and RJ45 cable is secure. |
| **"SETTINGS CHECK FAILED" on dataset exit** | Mismatched control frequency or missing camera frames in buffer. | Do not use this session dataset. Check system load on host PC (`top` / `nvidia-smi`) and re-record. |
| **Camera image dropped / USB bus reset** | USB bandwidth saturation or loose wrist cable. | Ensure D405 is plugged into a dedicated USB 3.2 Gen 2 host controller port. Verify cable strain relief clamp. |

---

*MARS Lab — Multi-Agent Robotic Systems Laboratory | Purdue University*
