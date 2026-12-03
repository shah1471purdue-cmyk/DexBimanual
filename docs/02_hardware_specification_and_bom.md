# 02 — Hardware Specifications & Bill of Materials (BOM)
**MARS Lab Bimanual Dexterous Robot Platform**  
*Purdue University*

---

## 1. Complete Bill of Materials (BOM)

| Item # | Category | Part Name | Manufacturer / Source | Part / Model # | Qty | Key Technical Parameters |
|:---:|---|---|---|---|:---:|---|
| 1 | Manipulators | Collaborative Robotic Arm | Universal Robots | UR5e | 2 | 6-DoF, 5 kg payload, 850 mm radius, ISO 9409-1-50-4-M6 flange |
| 2 | End Effectors | 5-Finger Dexterous Hand (Right) | Tesollo Inc. | DG-5F-S (20-DoF Right) | 1 | 20-DoF, DC motor driven, 14-bit absolute encoders, 880g, 24V |
| 3 | End Effectors | 5-Finger Dexterous Hand (Left) | Tesollo Inc. | DG-5F-S (20-DoF Left) | 1 | 20-DoF, DC motor driven, 14-bit absolute encoders, 880g, 24V |
| 4 | End Effectors (Alt) | Dexterous Anthropomorphic Hand | LEAP Hand Project | LEAP Hand v1 | 2 | 16-DoF 4-finger dexterous hand, Dynamixel XC330 actuators |
| 5 | Wrist Cameras | Sub-millimeter RGB-D Camera | Intel RealSense | D405 | 2 | High-accuracy macro depth & RGB, 7–50 cm working distance |
| 6 | Global Camera | Active Stereo RGB-D Camera | Intel RealSense | D415 | 1 | High-resolution scene camera, integrated IR projector |
| 7 | Teleoperation | Spatial Computing Headset | Apple | Vision Pro (visionOS 2) | 1 | Micro-OLED 4K/eye, hand tracking 60–90 Hz, Wi-Fi 6 |
| 8 | Teleoperation | 3-Pedal Foot Switch | Generic / PCsensor | FS2020U1 / 3-pedal USB | 1 | Mechanical switches: Left (Discard), Mid (Start), Right (Save) |
| 9 | Power Supply | Bench DC Power Supply | Wanptek | WPS3010H | 1 | 0–30V, 0–20A adjustable digital switching power supply |
| 10 | Power Supply | Industrial SMPS | Mean Well / Generic | LRS-400-24 (or equiv.) | 2 | 24V DC / 16.7A (400W), screw terminals |
| 11 | Mechanical Adapters | UR5e Tool Flange Adapter Plate | Custom 3D Printed | `L_adapter_2.1` / `ADAPTER CAD` | 2 | High-temp PETG / PA12, ISO 9409-1-50-4-M6 to DG-5F-S |
| 12 | Mechanical Adapters | Wrist Camera Cradles | Custom 3D Printed | `Part5^Camera_adapter_c15` | 2 | D405 camera cradle with 15° calibrated tilt, recessed lens shroud |
| 13 | Mechanical Adapters | Overhead Camera Mounter | Custom 3D Printed | `Bimanual Platform D415 Mounter` | 1 | Clamps to lab aluminum extrusion gantry |
| 14 | Connectors | Power Cable Assembly | Custom Assembly | XT30U-F to Banana / Ring | 2 | 16 AWG stranded silicone wire, White (+24V), Black (GND) |
| 15 | Connectors | Dedicated Hand Ethernet Cable | Tesollo Inc. | DG-5F-S USB-C to RJ45 | 2 | Proprietary pinout: reassigns USB-C pins to 100BASE-TX |
| 16 | Fasteners | Flange Mounting Screws | Fastenal / McMaster | DIN 912 M6×12 mm | 8 | Class 12.9 Socket Head Cap Screws, black oxide / stainless |
| 17 | Fasteners | Hand Mounting Screws | Fastenal / McMaster | DIN 912 M3×10 mm | 8 | Stainless Socket Head Cap Screws |
| 18 | Fasteners | Camera Cradle Screws | Fastenal / McMaster | DIN 912 M3×8 mm & Inserts | 8 | M3 threaded brass inserts + M3×8 screws |
| 19 | Compute | Host Controller / Simulation PC | Custom Lab Build | Workstation | 1 | AMD Ryzen 9 7950X, 64 GB DDR5, NVIDIA RTX 4090 (24 GB) |

---

## 2. Tesollo DG-5F-S Detailed Mechanical Specifications

| Characteristic | Specification (20-DoF Version) | Specification (15-DoF Version) |
|---|---|---|
| **Form Factor** | Anthropomorphic 5-finger hand | Anthropomorphic 5-finger hand |
| **Total Actuated Joints** | 20 independent DC motors | 15 independent DC motors |
| **DoF Distribution** | 4 DoF per finger × 5 fingers | 3 DoF per finger × 5 fingers |
| **Mass (Bare Hand)** | $880\text{ g}$ | $780\text{ g}$ |
| **Dimensions (L × W × H)** | $215.5\text{ mm} \times 90.1\text{ mm} \times 56.9\text{ mm}$ | $189.5\text{ mm} \times 90.1\text{ mm} \times 56.9\text{ mm}$ |
| **Grip Payload (Pinch)** | $1.0\text{ kg}$ rated ($2.0\text{ kg}$ max) | $0.8\text{ kg}$ rated ($1.6\text{ kg}$ max) |
| **Grip Payload (Envelop)** | $7.0\text{ kg}$ rated ($12.0\text{ kg}$ max) | $5.6\text{ kg}$ rated ($9.6\text{ kg}$ max) |
| **Max Continuous Force** | $19.4\text{ N}$ at fingertip | $14.5\text{ N}$ at fingertip |
| **Joint Stall Torque** | $0.65\text{ Nm}$ | $0.65\text{ Nm}$ |
| **Joint Rated Torque** | $0.11\text{ Nm}$ | $0.11\text{ Nm}$ |
| **No-load Joint Velocity** | $85\text{ RPM}$ ($\approx 510^\circ/\text{s}$) | $85\text{ RPM}$ |
| **Encoder Architecture** | 14-bit magnetic absolute encoder | 14-bit magnetic absolute encoder |
| **Angular Resolution** | $\approx 0.022^\circ$ per count | $\approx 0.022^\circ$ per count |
| **Joint Repeatability** | $\pm 0.1^\circ$ | $\pm 0.1^\circ$ |

---

## 3. Electrical Characteristics & Environmental Limits

| Parameter | Rated Value | Absolute Limits | Notes |
|---|---|---|---|
| **Operating Voltage** | $24.0\text{ V DC}$ | $22.0\text{ V}$ to $26.0\text{ V DC}$ | Exceeding 26V risks driver damage |
| **Quiescent Current** | $0.8\text{ A}$ (idle) | $1.2\text{ A}$ | Controller and encoders active |
| **Peak Operational Current** | $8.0\text{ A}$ to $10.0\text{ A}$ | $12.0\text{ A}$ (transient fuse) | During bimanual hard pinch/envelop |
| **Communication Loop Rate**| $500\text{ Hz}$ ($2\text{ ms}$) | $100\text{ Hz}$ to $500\text{ Hz}$ | Via raw TCP/IP socket (Developer Mode) |
| **Ambient Temperature** | $10^\circ\text{C}$ to $35^\circ\text{C}$ | $0^\circ\text{C}$ to $45^\circ\text{C}$ | Built-in thermal cutoff at $70^\circ\text{C}$ motor temp |
| **Operating Humidity** | $20\%$ to $80\%$ | Non-condensing | IP40 protection level |
