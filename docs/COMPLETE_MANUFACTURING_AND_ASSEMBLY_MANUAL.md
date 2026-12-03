# MARS Lab Bimanual Dexterous Humanoid Robot Platform
## Complete Full-System Manufacturing, Tolerancing, Assembly & Commissioning Engineering Manual
### (Base Chassis, Torso Pedestal, Shoulder Gantry, Active Head Unit, Dual UR5e Arms, Wrist Adapters, DG-5F-S Hands & Electronics Bay)

**Laboratory:** Multi-Agent Robotic Systems (MARS) Laboratory  
**Institution:** Purdue University  
**Project:** Bimanual Dexterous Robot Platform (DexHand Full-System)  
**Document Classification:** Standard Operating Procedure (SOP) & Technical Manufacturing Specification  
**Version:** 3.0 — Complete Robot System Production Edition (Fall 2026)  
**Authors/Engineers:** Vishva Shah, Chanyoung Ahn, Mahmoud, Pengyuan, and MARS Lab Team  

---

> ### 🎯 Manual Purpose & Standard of Completeness
> This manual is the definitive, all-inclusive manufacturing and assembly specification for the **entire bimanual humanoid robot workstation**. It details every mechanical component, tolerance, fastener, electrical harness, and software configuration required to build the robot from raw stock:
> 1. **Mobile Baseplate & Outrigger Chassis** (optical breadboard base, handle cutouts, leveling casters).
> 2. **Vertical Torso Column & Pedestal** (structural extrusion mast, base gussets, collar grab handles).
> 3. **Shoulder Gantry & Chest Housing** (upper torso riser, lateral shoulder cantilever tubes, UR5e mounting flanges).
> 4. **Active Head & Neck Unit** (Head Cover, servo-driven tilt/pan mount, RealSense D415 global vision).
> 5. **Dual Manipulators** (Universal Robots UR5e collaborative robot arms).
> 6. **Wrist Adapters & Camera Cradles** (ISO 9409-1-50-4-M6 flange plates, 15° D405 camera cradles).
> 7. **End Effectors** (Tesollo DG-5F-S 20-DoF anthropomorphic hands).
> 8. **Power, Electronics & Safety Bay** (dual 400W SMPS, UR5e controllers, E-stop loop, Gigabit network).

![Lead Subsystem: Tesollo DG-5F-S 20-DoF Anthropomorphic Hand](../assets/images/hand_banner.jpg)
*Figure 0: Tesollo DG-5F-S 20-DoF anthropomorphic dexterous end-effector integrated with UR5e tool flange, wrist RealSense D405 macro depth camera, and high-frequency Fast Ethernet socket control.*

```mermaid
graph TD
    HEAD["Active Head Unit<br/>• RealSense D415 RGB-D<br/>• 2-DoF Pan/Tilt Servos<br/>• Aerodynamic Head Cover"]
    CHEST["Upper Torso Chest Gantry<br/>• 240x240x280 mm Welded Box<br/>• 600 mm Shoulder Span (15° Forward Yaw)"]
    L_ARM["Left UR5e Manipulator<br/>• 6-DoF Articulation<br/>• ISO 9409-1-50-4-M6 Flange"]
    R_ARM["Right UR5e Manipulator<br/>• 6-DoF Articulation<br/>• ISO 9409-1-50-4-M6 Flange"]
    L_WRIST["Left Wrist Adapter & Hand<br/>• 15° D405 Cradle (Part 5)<br/>• DG-5F-S Left Hand (20-DoF)"]
    R_WRIST["Right Wrist Adapter & Hand<br/>• 15° D405 Cradle (Part 5)<br/>• DG-5F-S Right Hand (20-DoF)"]
    TORSO["Torso Column Mast<br/>• 160x160x900 mm Structural Extrusion<br/>• 8x Triangular Gussets & Grab Handles"]
    BASE["Mobile Baseplate Chassis<br/>• 800x800x25.4 mm Mic-6 Ground Plate<br/>• 4x Footmaster GD-80F Leveling Casters"]
    ELEC["Electronics Bay (Chassis Base)<br/>• Dual Mean Well LRS-400-24 SMPS (Isolated)<br/>• UR5e OEM Controllers & Gigabit Subnet"]

    HEAD --> CHEST
    CHEST --> L_ARM
    CHEST --> R_ARM
    L_ARM --> L_WRIST
    R_ARM --> R_WRIST
    CHEST --> TORSO
    TORSO --> BASE
    BASE --- ELEC
```

---

## Table of Contents
1. [Master System Bill of Materials (BOM)](#1-master-system-bill-of-materials-bom)
2. [Geometric Dimensioning & Tolerancing (GD&T) Standards](#2-geometric-dimensioning--tolerancing-gdt-standards)
3. [Subsystem 1: Mobile Base Chassis & Ground Support](#3-subsystem-1-mobile-base-chassis--ground-support)
4. [Subsystem 2: Vertical Torso Column & Pedestal](#4-subsystem-2-vertical-torso-column--pedestal)
5. [Subsystem 3: Upper Torso & Shoulder Gantry (Arm Mounts)](#5-subsystem-3-upper-torso--shoulder-gantry-arm-mounts)
6. [Subsystem 4: Active Head & Neck Unit (RealSense D415)](#6-subsystem-4-active-head--neck-unit-realsense-d415)
7. [Subsystem 5: Dual UR5e Manipulator Kinematics & Flanges](#7-subsystem-5-dual-ur5e-manipulator-kinematics--flanges)
8. [Subsystem 6: Tool Flange Adapters & 15° Camera Cradles](#8-subsystem-6-tool-flange-adapters--15-camera-cradles)
9. [Subsystem 7: Tesollo DG-5F-S 20-DoF Dexterous Hands](#9-subsystem-7-tesollo-dg-5f-s-20-dof-dexterous-hands)
10. [Subsystem 8: Power Architecture, Harnessing & Wiring Bus](#10-subsystem-8-power-architecture-harnessing--wiring-bus)
11. [Master Step-by-Step System Assembly SOP (From Scratch)](#11-master-step-by-step-system-assembly-sop-from-scratch)
12. [Kinematic Coordinate Frames & Calibration Verification](#12-kinematic-coordinate-frames--calibration-verification)
13. [System Commissioning & Acceptance Test Protocol (ATP)](#13-system-commissioning--acceptance-test-protocol-atp)

---

## 1. Master System Bill of Materials (BOM)

### 1.1 Structural, Mechanical & Actuation Parts

| Item # | Assembly Subsystem | Component Part Name | Manufacturer / Source | Part / Model # | Qty | Material / Raw Stock | Critical Specifications |
|:---:|---|---|---|---|:---:|---|---|
| **1** | **Chassis** | Heavy Optical Ground Baseplate | Thorlabs / Custom Lab Fab | Custom Machined | 1 | Mic-6 Cast Aluminum Plate | $800 \times 800 \times 25.4\text{ mm}$, M6 taps @ 25mm grid |
| **2** | **Chassis** | Heavy-Duty Leveling Casters | Footmaster / GD-Caster | GD-80F (or GD-60F) | 4 | Forged Steel / Polyamide wheel | 500 kg/caster capacity, NBR rubber vibration pad |
| **3** | **Torso** | Structural Mast Column | 80/20 Inc. / Item | 160-160 Profile / Steel Tube | 1 | 6005-T5 Aluminum | $160 \times 160\text{ mm}$ cross-section, height $900\text{ mm}$ |
| **4** | **Torso** | Column Base Mounting Flange | In-House Lab Fab | `Column_Base_Plate` | 1 | 6061-T6 Aluminum | $300 \times 300 \times 20\text{ mm}$, 8x M8 counterbored holes |
| **5** | **Torso** | Column Top Collar & Handles | In-House Lab Fab | `Collar_Handle_Assy` | 1 | 6061-T6 / 304 Stainless | Dual tubular grab rails ($\varnothing 25\text{ mm}$ OD) |
| **6** | **Chest/Shoulders**| Upper Torso Riser Box | In-House Lab Fab | `Torso_Upper_Chest` | 1 | 6061-T6 Aluminum Plate | $240 \times 240 \times 280\text{ mm}$ box, gusseted stiffeners |
| **7** | **Chest/Shoulders**| Lateral Shoulder Cantilever Tubes| In-House Lab Fab | `Shoulder_Tube_L_R` | 2 | Heavy-Wall Seamless Aluminum | $\varnothing 120\text{ mm}$ OD $\times 12\text{ mm}$ wall, length $250\text{ mm}$ |
| **8** | **Chest/Shoulders**| UR5e Base Mounting Flange Rings | In-House Lab Fab | `UR5_Shoulder_Flange` | 2 | 6061-T6 Aluminum | $\varnothing 180\text{ mm} \times 20\text{ mm}$, 4x M8 taps @ P.C.D. 120mm |
| **9** | **Head/Neck** | Active Neck Servo Actuator | Dynamixel / Feetech | XM430-W350-T (or RDS3225)| 2 | Aluminum / Metal gears | Pan/Tilt positioning, RS485 / PWM control |
| **10** | **Head/Neck** | Neck Servo Bracket | In-House Lab Fab | `Component4` | 1 | 6061-T6 Aluminum or PA-CF | Connects torso deck to tilt servo bracket |
| **11** | **Head/Neck** | D415 Camera Mount to Servo | In-House Lab Fab | `D415 Camera Mount to Servo`| 1 | PA12-CF 3D Print | Matches D415 rear $1/4''-20$ & anti-twist pins |
| **12** | **Head/Neck** | Aerodynamic Head Cover Cowling | In-House Lab Fab | `Head Cover` | 1 | PETG / Carbon Fiber Nylon | Protective aesthetic head shell |
| **13** | **Manipulators** | 6-DoF Collaborative Robot Arm | Universal Robots | UR5e | 2 | Aluminum / Titanium joints | 5 kg payload, 850 mm reach, ISO 50-4-M6 flange |
| **14** | **Wrists** | UR5e-to-Hand Flange Adapter | In-House Lab Fab | `L_adapter_2.1` | 2 | 6061-T6 Aluminum or PA12-CF | Adapts ISO 50-4-M6 to DG-5F-S base profile |
| **15** | **Wrists** | 15° Calibrated D405 Camera Cradle| In-House Lab Fab | `Part5^Camera_adapter_c15` | 2 | Carbon Fiber Reinforced Nylon | Holds D405 @ 15° downward pitch, recessed shroud |
| **16** | **End Effectors**| 20-DoF Anthropomorphic Hand (R)| Tesollo Inc. | DG-5F-S (Right) | 1 | Duralumin / Engineering Resin | 20 independent DC motors, 14-bit encoders, 880g |
| **17** | **End Effectors**| 20-DoF Anthropomorphic Hand (L)| Tesollo Inc. | DG-5F-S (Left) | 1 | Duralumin / Engineering Resin | 20 independent DC motors, 14-bit encoders, 880g |
| **18** | **Sensors** | Macro RGB-D Wrist Camera | Intel RealSense | D405 | 2 | Aluminum Casing | 7–50 cm macro depth, global shutter |
| **19** | **Sensors** | Scene Overview RGB-D Camera | Intel RealSense | D415 | 1 | Aluminum Casing | Long-range global workspace stereo vision |
| **20** | **Power** | Bench Testing Power Supply | Wanptek | WPS3010H | 1 | Steel chassis | 0–30V, 0–20A digital switching DC supply |
| **21** | **Power** | System Power Supplies (Hands) | Mean Well | LRS-400-24 | 2 | Perforated aluminum | 24V DC, 16.7A (400W continuous) per hand |
| **22** | **Power** | UR5e Robot Controller Boxes | Universal Robots | UR5e OEM Control Box | 2 | Steel enclosure | 48V bus, safety circuit, teach pendant |

---

## 2. Geometric Dimensioning & Tolerancing (GD&T) Standards

To ensure mechanical rigidity, dynamic stability, and zero backlash during multi-contact bimanual tasks, all machined and printed components must strictly satisfy **ASME Y14.5-2018** standards:

```
+---------------------------------------------------------------------------------------------+
|                                MASTER GD&T TOLERANCE TABLE                                  |
+---------------------------------------------------------------------------------------------+
| Feature / Interface               | Tolerance Specification        | Datum Reference        |
|-----------------------------------|--------------------------------|------------------------|
| Baseplate Flatness                | [ ⏥ | 0.05 mm ]                | Datum A (Ground Face)  |
| Column Perpendicularity to Base   | [ ⟂ | 0.08 mm ]                | Relative to Datum A    |
| Shoulder Tube Coaxiality (L to R) | [ ◎ | Ø 0.05 mm ]               | Across Upper Torso Box |
| UR5e Base Flange Bolt Circle      | [ ⌖ | Ø 0.05 mm ]               | P.C.D. Ø 120.00 mm     |
| UR5e Flange Dowel Pin Hole        | Ø 6.000 +0.012/-0.000 mm (H7)  | Pilot Register B       |
| UR5e Flange Pilot Register Boss   | Ø 31.500 -0.025/-0.050 mm (f7) | Mating Face C          |
| Wrist Camera Optical Axis Pitch   | 15.0° ± 0.25° Downward         | Hand Base Normal       |
| Head Tilt Servo Rotation Axis     | [ // | 0.05 mm ]               | Horizon Plane          |
+---------------------------------------------------------------------------------------------+
```

---

## 3. Subsystem 1: Mobile Base Chassis & Ground Support

The foundation of the entire humanoid robot platform is a mobile, vibration-damped optical breadboard baseplate with deployable outriggers.

```
                         BASEPLATE TOP VIEW (800 mm x 800 mm)
            
            +=======================================================+
            | [C1]   ( )                                     ( ) [C2]|
            |  ||                                             ||  |
            |  ==       M6 TAPPED HOLES @ 25 mm GRID SPACING  ==  |
            |                                                     |
            |   [HANDLE]                               [HANDLE]   |
            |      ||                                     ||      |
            |                                                     |
            |                   +-------------+                   |
            |                   | COLUMN BASE |                   |
            |                   |   FLANGE    |                   |
            |                   | (300 x 300) |                   |
            |                   +-------------+                   |
            |                                                     |
            |   [HANDLE]                               [HANDLE]   |
            |      ||                                     ||      |
            |                                                     |
            |  ==                                             ==  |
            |  ||                                             ||  |
            | [C3]   ( )                                     ( ) [C4]|
            +=======================================================+
```

### 3.1 Dimensions & Mechanical Specifications:
- **Baseplate Dimensions:** $800.0\text{ mm} \times 800.0\text{ mm} \times 25.4\text{ mm}$ ($1.0\text{ inch}$) thickness.
- **Material:** Cast Aluminum Tooling Plate (**Mic-6** or Alpase Cast-6), stress-relieved, precision surface machined on both faces to a flatness of $\le 0.05\text{ mm}$.
- **Grid Pattern:** Continuous array of $M6 \times 1.0\text{ mm}$ tapped holes on a standard $25.0\text{ mm} \times 25.0\text{ mm}$ square grid, counterbored on edge zones.
- **Cutout Handles:** 4× ergonomic handle cutouts ($120.0\text{ mm} \times 35.0\text{ mm}$ with $R17.5\text{ mm}$ semicircular ends, smoothed with a $6.0\text{ mm}$ round-over router bit) for manual repositioning.
- **Outrigger Casters (4 Corner Locations):**
  - **Model:** **Footmaster GD-80F** (or GD-60F) ratchet-leveling swivel casters.
  - **Dynamic Rating:** $500\text{ kg}$ per caster ($2000\text{ kg}$ combined payload capacity).
  - **Vibration Damper:** Integrated threaded NBR (Nitrile Butadiene Rubber) rubber foot pad. Turning the built-in manual ratchet wheel lowers the rubber foot to lift the wheel off the floor, anchoring the robot with zero rock or slip during high-acceleration arm swings.

---

## 4. Subsystem 2: Vertical Torso Column & Pedestal

The torso column elevates the shoulder gantry to human eye level ($1.2\text{--}1.4\text{ m}$ above ground) and isolates vibration.

```
                      VERTICAL COLUMN ELEVATION
                      
                    +---------------------------+
                    |  Top Collar Platform Face |
                    +-------------+-------------+
                         |  [HANDLE]  |  [HANDLE]  |
                         +------------+------------+
                         |                         |
                         | Heavy Extruded Column   |
                         | (160 mm x 160 mm Profile|
                         |  or Heavy Welded Box)   |
                         | Height: 900 mm          |
                         | Wall Thickness: 10 mm   |
                         |                         |
                         | Internal Cable Raceway  |
                         |                         |
                    +----+-------------------------+----+
                    |  [GUSSET]               [GUSSET]  |
                    +-----------------------------------+
                    |   Column Base Flange (300 x 300)  |
                    +===================================+
```

### 4.1 Dimensions & Fabrication Specifications:
- **Column Mast:** Heavy structural aluminum extrusion ($160.0\text{ mm} \times 160.0\text{ mm}$ profile with $8\text{ mm}$ T-slots) or seamless rectangular steel tubing ($150.0\text{ mm} \times 150.0\text{ mm} \times 9.5\text{ mm}$ wall). Total height: $900.0\text{ mm} \pm 0.5\text{ mm}$.
- **Bottom Base Flange Plate:** $300.0\text{ mm} \times 300.0\text{ mm} \times 20.0\text{ mm}$ 6061-T6 aluminum.
  - 8× $\varnothing 9.0\text{ mm}$ clearance holes for DIN 912 $M8 \times 30\text{ mm}$ bolts secured into the breadboard baseplate.
  - 4× triangular gusset plates ($120.0\text{ mm} \times 120.0\text{ mm} \times 12.0\text{ mm}$) welded or bolted on each quadrant to eliminate bending compliance.
- **Top Collar Platform & Safety Rail Handles:**
  - Collar Deck: $240.0\text{ mm} \times 240.0\text{ mm} \times 15.0\text{ mm}$ mounting deck.
  - Dual safety grab handles: $\varnothing 25.0\text{ mm}$ stainless steel tubing bent into curved loops flanking the left and right sides of the collar for operator stabilizing.

---

## 5. Subsystem 3: Upper Torso & Shoulder Gantry (Arm Mounts)

The upper torso houses the neck deck and extends the dual arms laterally, placing the shoulders at an anthropomorphic spacing of $600\text{ mm}$ center-to-center.

```
                     UPPER TORSO & SHOULDERS (Front View)
                     
                             [HEAD / NECK DECK]
                         +-----------------------+
                         |      Center Box       |
                         | (240 x 240 x 280 mm)  |
               +---------+                       +---------+
               | Gussets |                       | Gussets |
       +-------+---------+                       +---------+-------+
       |                                                           |
       | <--- Left Shoulder Tube           Right Shoulder Tube --->|
       |      (Ø120 mm x 250 mm)                 (Ø120 mm x 250 mm)|
       |                                                           |
       +-------+-------------------------------------------+-------+
               |                                           |
               v                                           v
       [UR5e Left Mount]                           [UR5e Right Mount]
       Ø180 mm Flange Face                         Ø180 mm Flange Face
       P.C.D. Ø120 mm (4x M8)                      P.C.D. Ø120 mm (4x M8)
```

### 5.1 Dimensions & Kinematic Configuration:
- **Center Torso Chest Box:** $240.0\text{ mm}$ width $\times 240.0\text{ mm}$ depth $\times 280.0\text{ mm}$ height. Machined from 6061-T6 plate with interlocking tongue-and-groove joints and continuous internal weld beads.
- **Shoulder Cantilever Tubes:** Two horizontal structural duralumin tubes ($\varnothing 120.0\text{ mm}$ outer diameter, $12.0\text{ mm}$ wall thickness, length $250.0\text{ mm}$) welded to the left and right sides of the chest box.
- **Center-to-Center Shoulder Span:** Exactly **$600.0\text{ mm} \pm 0.5\text{ mm}$** between the base centerlines of the Left and Right UR5e arms.
- **UR5e Shoulder Mounting Flanges:**
  - Outer Diameter: $\varnothing 180.0\text{ mm} \times 20.0\text{ mm}$ thickness.
  - Pilot Register Bore: $\varnothing 90.00\text{ mm H7}$ ($+0.035 / -0.000\text{ mm}$) center pilot.
  - Bolt Pattern: 4× $M8 \times 1.25\text{ mm}$ tapped holes on a $\varnothing 120.00\text{ mm} \pm 0.05\text{ mm}$ P.C.D., equally spaced at $90^\circ$.
  - Fasteners: Class 12.9 DIN 912 $M8 \times 25\text{ mm}$ socket head cap screws torqued to **$28.0\text{ Nm}$**.
- **Arm Orientation:** The UR5e bases mount horizontally facing laterally outward ($Z$-axis of base pointing left and right). When joints are homed, both elbows bend forward, creating a natural human-like bimanual manipulation volume.

---

## 6. Subsystem 4: Active Head & Neck Unit (RealSense D415)

As modeled in the STEP CAD archive (`FUSION/Bimanual Platform Final Draft_D415 Camera Mounter.step`), the head consists of an active pan/tilt servo assembly and protective aerodynamic cowling.

```
                      ACTIVE HEAD & NECK ASSEMBLY
                      
                      +-----------------------------+
                     /      HEAD COVER COWLING       \
                    |   +-------------------------+   |
                    |   |  RealSense D415 Camera  |   |  <--- Global Workspace RGB-D
                    |   +-------------------------+   |
                     \      [Camera Mount Plate]     /
                      +--------------+--------------+
                                     |
                               [Tilt Servo]
                                     |
                          [Component4 Neck Bracket]
                                     |
                               [Pan Servo]
                                     |
                      +--------------v--------------+
                      |    Top Chest Mounting Deck   |
                      +-----------------------------+
```

### 6.1 Mechanical Components & Geometry:
1. **Head Cover Cowling (`Head Cover`):** Lightweight 3D printed shell in black PETG / PA12-CF. Protects the internal servo electronics from dust and lab debris while providing an aesthetic humanoid head silhouette. Features an optical window cut-out for the D415 stereo baseline.
2. **Camera Cradle (`D415 Camera Mount to Servo`):** Machined or printed cradle with a captive $1/4''-20\text{ UNC}$ camera bolt and two anti-rotation locating pins mating into the bottom boss of the Intel RealSense D415.
3. **Neck Bracket (`Component4`):** U-shaped rigid servo bracket machined from $3.0\text{ mm}$ 6061-T6 aluminum sheet. Connects the output horn of the pan servo to the body of the tilt servo.
4. **Neck Servomotors:**
   - **Type:** Smart digital bus servos (Dynamixel XM430-W350-T or high-torque Feetech RDS3225 metal-gear servos).
   - **Torque:** $\ge 3.5\text{ Nm}$ stall torque.
   - **Control Protocol:** RS-485 serial bus or 50 Hz PWM.
   - **Range of Motion:** Pan: $\pm 90^\circ$; Tilt: $-45^\circ$ (downward looking at table) to $+20^\circ$ (horizontal).
   - **Nominal Operating Angle:** Fixed at **$35^\circ$ downward pitch** during teleoperation to frame the entire bimanual workspace table.

---

## 7. Subsystem 5: Dual UR5e Manipulator Kinematics & Flanges

- **Type:** 6-DoF Industrial Collaborative Robot Arm (Universal Robots UR5e).
- **Kinematic Limits & Parameters:**
  - Base Joint (J1): $\pm 360^\circ$, max speed $180^\circ/\text{s}$ ($3.14\text{ rad/s}$)
  - Shoulder Joint (J2): $\pm 360^\circ$, max speed $180^\circ/\text{s}$
  - Elbow Joint (J3): $\pm 360^\circ$, max speed $180^\circ/\text{s}$
  - Wrist 1 Joint (J4): $\pm 360^\circ$, max speed $180^\circ/\text{s}$
  - Wrist 2 Joint (J5): $\pm 360^\circ$, max speed $180^\circ/\text{s}$
  - Wrist 3 Joint (J6): $\pm 360^\circ$, max speed $180^\circ/\text{s}$
- **Tool Flange Standard:** **ISO 9409-1-50-4-M6**.
  - Flange Diameter: $\varnothing 63.0\text{ mm}$
  - Pitch Circle Diameter: $\varnothing 50.0\text{ mm}$ (4× M6 tapped holes, $6.0\text{ mm}$ thread depth)
  - Dowel Pin Hole: $\varnothing 6.000\text{ mm H7}$
  - Center Register Bore: $\varnothing 31.500\text{ mm H7}$

---

## 8. Subsystem 6: Tool Flange Adapters & 15° Camera Cradles

Detailed engineering drawing specifications for the wrist-to-hand interface:

![Figure 1: Wrist Adapter & Camera Cradle Assembly](../assets/images/wrist_adapter_assembly.png)
*Figure 1: Exploded SolidWorks render showing the ISO 9409-1-50-4-M6 tool flange bracket, the 15° downward inclined RealSense D405 cradle (`Part 5`), M3 heat-set inserts, and the DG-5F-S baseplate mount.*

![Figure 2: Machined Fixture Quality Inspection Drawing](../assets/images/fixture_inspection.png)
*Figure 2: SolidWorks 2D inspection model verifying the Ø 50 mm bolt circle, Ø 6 mm H7 locating dowel pin, and face flatness (<= 0.03 mm).*

### 8.1 Flange Adapter Blueprint (`L_adapter_2.1`):
- **Base Material:** 6061-T6 Aluminum or PA12-CF.
- **Pilot Register:** Male boss $\varnothing 31.500\text{ mm f7}$ ($-0.025 / -0.050\text{ mm}$), height $4.50\text{ mm}$, with a $1.0\text{ mm} \times 45^\circ$ chamfer.
- **Dowel Pin:** Hardened tool steel $\varnothing 6.000\text{ mm m6} \times 10.0\text{ mm}$ length press-fit into the adapter's $\varnothing 6.000\text{ mm H7}$ bore.
- **Fasteners:** 4× DIN 912 $M6 \times 12\text{ mm}$ socket head cap screws torqued to **$8.0\text{ Nm}$** with Loctite 243.
- **Mating Pocket for Hand:** $50.20\text{ mm} \times 30.20\text{ mm} \times 5.00\text{ mm}$ pocket with $R8.10\text{ mm}$ corner rounds.
- **Hand Mounting Fasteners:** 4× DIN 912 $M3 \times 10\text{ mm}$ screws torqued to **$1.2\text{ Nm}$** with Loctite 222.
- **Internal Wiring Conduit:** Central $24.0\text{ mm} \times 14.0\text{ mm}$ passage.

### 8.2 15° Downward Wrist Camera Cradle (`Part 5`):
- **Camera Nest:** $42.30\text{ mm} \times 42.30\text{ mm} \times 23.30\text{ mm}$ internal cavity.
- **Pitch Angle:** **$15.0^\circ$ downward**.
- **Lens Shroud:** Recessed $2.00\text{ mm}$ behind front lip.
- **Retention Fasteners:** 2× DIN 912 $M3 \times 8\text{ mm}$ screws threaded into brass heat-set inserts ($M3 \times 4\text{ mm}$).
- **Cable Relief:** Integrated clamp bar maintaining $> 25\text{ mm}$ bend radius.

---

## 9. Subsystem 7: Tesollo DG-5F-S 20-DoF Dexterous Hands

- **Mass:** $880\text{ g}$ per hand ($1760\text{ g}$ combined).
- **DoF Distribution:** 20 independent DC motors per hand (4 joints/finger × 5 fingers).
- **Fingertip Force:** $19.4\text{ N}$ maximum normal force at each fingertip.
- **Payload:** Pinch: $1.0\text{ kg}$ rated ($2.0\text{ kg}$ max); Envelop: $7.0\text{ kg}$ rated ($12.0\text{ kg}$ max).
- **Peak Torque:** Stall torque $0.65\text{ Nm}$ (strictly $\le 3\text{ s}$ dwell); Rated continuous torque $0.11\text{ Nm}$.
- **Feedback:** 14-bit absolute magnetic encoders ($0.1^\circ$ repeatability).
- **Fingertip Silicone:** 40 Shore A durometer replaceable pads.

---

## 10. Subsystem 8: Power Architecture, Harnessing & Wiring Bus

```
 [120V / 240V AC Mains]
            |
            +-----> [Main AC Breaker / E-Stop Contactor]
                          |
            +-------------+-------------+
            |                           |
            v                           v
  [UR5e Left Control Box]     [UR5e Right Control Box]
  (48V Internal Bus)          (48V Internal Bus)
            |                           |
            +-------------+-------------+
                          |
            +-------------+-------------+
            |                           |
            v                           v
  [Mean Well LRS-400-24 A]    [Mean Well LRS-400-24 B]
  (Left Hand Power Supply)    (Right Hand Power Supply)
  24V DC / 16.7A Output       24V DC / 16.7A Output
  Pot trimmed to 24.10V       Pot trimmed to 24.10V
            |                           |
     Inline 15A Fuse             Inline 15A Fuse
            |                           |
            v                           v
  [Left Hand XT30U-F]         [Right Hand XT30U-F]
  Pin 1: White (+24V)         Pin 1: White (+24V)
  Pin 2: Black (GND)          Pin 2: Black (GND)
            |                           |
     USB-C to RJ45               USB-C to RJ45
  (100BASE-TX Fast Eth)       (100BASE-TX Fast Eth)
            |                           |
            +-------------+-------------+
                          |
                          v
          [Unmanaged Gigabit Ethernet Switch]
                          |
                          v
          [Workstation Dual PCIe NIC (Host)]
```

### 10.1 Wiring Harness Specifications:
1. **Power Harness:** 16 AWG high-flex stranded silicone wire ($252 \times 0.08\text{ mm}$ strands). Soldered into gold-plated **Amass XT30U-F** connectors at $360^\circ\text{C}$ with adhesive-lined heatshrink.
   - **Pin 1 (White Wire):** $+24.0\text{ V DC}$
   - **Pin 2 (Black Wire):** $\text{GND}$ ($0\text{ V}$)
2. **Proprietary Fast Ethernet Cable (USB-C to RJ45):**
   - USB-C Pins 1 & 12 $\to$ RJ45 Pin 1 ($\text{TX}+$, White/Orange)
   - USB-C Pin 4 $\to$ RJ45 Pin 2 ($\text{TX}-$, Orange)
   - USB-C Pin 6 $\to$ RJ45 Pin 3 ($\text{RX}+$, White/Green)
   - USB-C Pin 7 $\to$ RJ45 Pin 6 ($\text{RX}-$, Green)
   - Metal Shell $\to$ RJ45 Shield
3. **Emergency Stop (E-Stop) Integration:**
   - Dual-channel safety relay linking the UR5e controller safety input circuit to a mushroom push-button adjacent to the operator.
   - High-current solid-state relay (SSR) in series with the $24\text{ V DC}$ hand bus so hitting the E-stop immediately cuts motor power to the hands in $< 30\text{ ms}$.

---

## 11. Master Step-by-Step System Assembly SOP (From Scratch)

Follow this 10-phase sequence to assemble the complete robot platform:

```
[Phase 1: Baseplate & Caster Assembly]
                   |
                   v
[Phase 2: Torso Column Mounting & Gusset Bolting]
                   |
                   v
[Phase 3: Top Collar & Grab Rail Installation]
                   |
                   v
[Phase 4: Upper Torso Chest Box & Shoulder Tubes]
                   |
                   v
[Phase 5: UR5e Left & Right Arm Mechanical Mounting]
                   |
                   v
[Phase 6: Active Head Unit & D415 Camera Assembly]
                   |
                   v
[Phase 7: Tool Flange Adapters & RealSense D405s]
                   |
                   v
[Phase 8: Tesollo DG-5F-S Hands Mechanical Mating]
                   |
                   v
[Phase 9: Electrical Bay, SMPS & Harness Routing]
                   |
                   v
[Phase 10: Multi-Meter Cold Test & Initial Power-Up]
```

### Step 1: Baseplate & Casters
1. Place the $800 \times 800 \times 25.4\text{ mm}$ Mic-6 aluminum plate flat on a level assembly table.
2. Bolt 4× **Footmaster GD-80F** casters to the four corners using $M8 \times 25\text{ mm}$ Grade 10.9 hex bolts with flat washers and nylon lock nuts. Torque to $22.0\text{ Nm}$.
3. Roll the base onto the floor. Rotate the ratchet wheels clockwise to lower all four rubber leveling pads until the wheels clear the floor by $3.0\text{ mm}$. Use a precision machinist level across both axes to ensure the plate is level within $\le 0.5\text{ mm/m}$.

### Step 2: Torso Column Pedestal
4. Place the column base flange ($300 \times 300 \times 20\text{ mm}$) centered over the baseplate grid.
5. Bolt down using 8× DIN 912 $M8 \times 35\text{ mm}$ socket head cap screws into the $M6$ grid using step-stud adapters (or direct $M8$ tapped holes). Torque to **$24.0\text{ Nm}$**.
6. Bolt the 4× corner gussets ($120 \times 120 \times 12\text{ mm}$) between the column mast and base plate. Verify column perpendicularity to the baseplate using a precision square: runout must be $\le 0.08\text{ mm}$ over $900\text{ mm}$.

### Step 3: Upper Torso Chest Box & Shoulder Cantilevers
7. Hoist the welded upper torso box ($240 \times 240 \times 280\text{ mm}$) onto the top collar plate.
8. Secure using 6× DIN 912 $M8 \times 30\text{ mm}$ bolts with Loctite 243. Torque to $25.0\text{ Nm}$.
9. Verify that the two lateral shoulder tubes ($\varnothing 120\text{ mm}$) are perfectly horizontal and collinear across the chest box ($< 0.05\text{ mm}$ runout).

### Step 4: Active Head Unit & D415 Vision
10. Fasten the pan servo to the top mounting deck of the chest box using four $M3 \times 8\text{ mm}$ screws.
11. Attach the `Component4` neck bracket to the pan servo horn.
12. Mount the tilt servo horizontally into `Component4`.
13. Fasten the `D415 Camera Mount to Servo` plate to the tilt servo horn.
14. Secure the **Intel RealSense D415** into the cradle with the $1/4''-20\text{ UNC}$ camera bolt.
15. Snap the aerodynamic `Head Cover` cowling over the neck assembly and fasten with four $M2.5 \times 6\text{ mm}$ button head screws.

### Step 5: Dual UR5e Manipulator Mounting
16. Position two technicians or an engine crane to lift the **Left UR5e arm** (mass: $20.6\text{ kg}$).
17. Align the arm base with the left shoulder flange plate ($\varnothing 180\text{ mm}$).
18. Thread 4× DIN 912 $M8 \times 25\text{ mm}$ Class 12.9 bolts through the flange into the UR5e base. Torque in a cross pattern to **$28.0\text{ Nm}$**.
19. Repeat the procedure for the **Right UR5e arm**.

### Step 6: Wrist Adapters, D405 Cameras & DG-5F-S Hands
20. Press the $\varnothing 6.0\text{ mm} \times 10.0\text{ mm}$ steel dowel pin into the flange adapter plate (`L_adapter_2.1`).
21. Bolt the adapter plate to the UR5e tool flange using 4× DIN 912 $M6 \times 12\text{ mm}$ Class 12.9 screws torqued to **$8.0\text{ Nm}$** with Loctite 243.
22. Install the **Intel RealSense D405** camera inside the 15° cradle (`Part 5`). Fasten the front clamp with two $M3 \times 8\text{ mm}$ screws into the heat-set brass inserts. Anchor the right-angle USB-C cable with the strain relief clamp.
23. Feed the XT30 power cable and Ethernet cable through the central adapter conduit.
24. Seat the **Tesollo DG-5F-S** hand base into the adapter pocket. Secure with 4× DIN 912 $M3 \times 10\text{ mm}$ screws torqued to **$1.2\text{ Nm}$** with Loctite 222.
25. Plug the XT30 power plug and custom USB-C Ethernet plug into the hand base sockets.

### Step 7: Electrical Bay & System Cabling
26. Mount the two **Mean Well LRS-400-24** power supplies and unmanaged Gigabit Ethernet switch on the lower chassis plate or inside a rear-column electrical enclosure.
27. Wire mains AC power through an IEC fused socket and the master E-stop contactor.
28. Connect the 16 AWG power leads from Supply A to the Right Hand and Supply B to the Left Hand.
29. Route all arm and hand cables neatly through flexible nylon drag chains or spiral wrap along the arm links. Leave sufficient service loops at each joint to permit full $\pm 360^\circ$ rotation without cable tension.

---

## 12. Kinematic Coordinate Frames & Calibration Verification

### 12.1 Kinematic Transform Tree

```
                                [WORLD ORIGIN]
                           (Baseplate Center Floor)
                                      |
                         T_world_torso (Z = +1.18 m)
                                      |
                               [TORSO CENTER]
                                      |
         +----------------------------+----------------------------+
         |                                                         |
T_torso_head                                              T_torso_shoulder (L & R)
(X = +0.08 m, Z = +0.22 m,                                (Y = ±0.30 m, Z = 0.00 m,
 Pitch = -35.0°)                                           Roll = ±90.0°)
         |                                                         |
    [HEAD CAMERA]                                            [UR5e BASE]
  (RealSense D415)                                                 |
                                                              T_base_flange
                                                              (UR5e 6-DoF FK)
                                                                   |
                                                             [UR5e TOOL0]
                                                                   |
                                                             T_tool0_hand
                                                             (Z = +0.0215 m)
                                                                   |
                                                             [HAND BASE]
                                                                   |
                                                             T_hand_wristcam
                                                             (X = +0.042 m, Y = +0.035 m,
                                                              Pitch = -15.0°)
                                                                   |
                                                            [WRIST CAMERA]
                                                           (RealSense D405)
```

### 12.2 Verification Procedure:
1. Load the unified URDF / USD file in Isaac Sim:
   - Check that the UR5e base frames are located at $Y = +0.300\text{ m}$ (Left) and $Y = -0.300\text{ m}$ (Right) relative to the torso center.
   - Confirm that the head camera origin is at $X = +0.080\text{ m}$, $Z = +0.220\text{ m}$, pitched down at $35.0^\circ$.
   - Confirm that the wrist cameras are offset by $X = +0.042\text{ m}$, $Y = +0.035\text{ m}$, pitched down at $15.0^\circ$ relative to the tool0 flange.

![Figure 3: Isaac Sim Convex Decomposition Mesh](../assets/images/cad_collision_mesh.png)
*Figure 3: V-HACD volumetric approximate convex decomposition of the 20-DoF Tesollo hand links and wrist adapter to achieve stable contact dynamics at 200 Hz.*

![Figure 4: Full Isaac Sim Articulation](../assets/images/isaacsim_articulation.png)
*Figure 4: Photorealistic digital twin inside NVIDIA Isaac Sim reproducing the exact multi-camera viewpoints and kinematic dimensions of the Purdue testbed.*

![Figure 5: Live Teleoperation Demonstration](../assets/images/teleop_demo.gif)
*Figure 5: Physical demonstration of bimanual shape insertion captured via the Apple Vision Pro and 3-pedal switch station (< 22 ms loop latency).*

---

## 13. System Commissioning & Acceptance Test Protocol (ATP)

Before conducting human teleoperation or autonomous learning experiments, verify each milestone:

- [ ] **Base Rigidity Check:** With outrigger leveling pads locked down, apply a $200\text{ N}$ horizontal force to the top of the torso mast. Mast deflection must measure $< 0.5\text{ mm}$ at the collar.
- [ ] **Shoulder Bolt Torques:** All 8x M8 shoulder bolts confirmed torqued to $28.0\text{ Nm}$ with threadlocker.
- [ ] **Head Pan/Tilt Servo Range:** Commanded sweep: Pan $\pm 60^\circ$, Tilt $-45^\circ$ to $+10^\circ$. Camera image centered on the tabletop workspace.
- [ ] **Polarity Pre-Check:** Multimeter verifies $+24.0\text{ V DC}$ on Pin 1 (White) and $\text{GND}$ on Pin 2 (Black) of both XT30 hand plugs.
- [ ] **DIP Switch 2 ON:** White LED blinks twice on hand boot-up. Green socket LED illuminates solid when host launches Python/Isaac node.
- [ ] **Network Round-Trip Ping:** Ping latency from workstation to `192.168.1.10` (Right) and `192.168.1.11` (Left) is $< 0.4\text{ ms}$ over 1000 packets.
- [ ] **E-Stop Verification:** Hitting the physical E-Stop drops power to both UR5e brakes and cuts the 24V hand bus within $< 30\text{ ms}$.
- [ ] **Thermal Dwell:** Run a 30-minute cyclic bimanual pick-and-place routine. Hand casing temperature must remain $< 50^\circ\text{C}$ and UR5e joint motors $< 60^\circ\text{C}$.

---

*Multi-Agent Robotic Systems (MARS) Laboratory — Purdue University*  
*School of Mechanical Engineering & School of Electrical and Computer Engineering*
