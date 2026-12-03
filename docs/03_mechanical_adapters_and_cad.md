# 03 — Mechanical Design, Manufacturing & Tolerancing Specification
**MARS Lab Bimanual Dexterous Robot Platform**  
*Purdue University*

---

## 1. Overview & Mechanical Architecture
To rigidly mount the **Tesollo DG-5F-S** anthropomorphic dexterous hand onto the **Universal Robots UR5e** collaborative arm while integrating a forward-looking **Intel RealSense D405** macro RGB-D wrist camera, custom mechanical adapter components were designed, tolerance-analyzed, and iteratively optimized.

This document specifies all dimensions, manufacturing tolerances, CNC machining sequences, 3D printing parameters, and fastener torque standards to enable full reproduction from raw material stock.

```
                    UR5e Tool0 Flange (ISO 9409-1-50-4-M6)
                                      |
                                      v
                        [Base Wrist Flange Adapter]
                        - 4x M6x12 DIN 912 Screws (8.0 Nm)
                        - Ø6.0 mm m6 Dowel Pin (H7 fit)
                        - Ø31.5 mm f7 Pilot Register
                        - 6061-T6 Aluminum or PA12-CF
                                      |
                  +-------------------+-------------------+
                  |                                       |
                  v                                       v
      [Tesollo DG-5F-S Hand]                  [Wrist Camera L-Bracket Cradle]
      - Recessed 50.2 x 30.2 mm pocket        - Calibrated 15° Downward Tilt (Part 5)
      - 4x M3x10 Screws (1.2 Nm)              - Intel RealSense D405 Nest Pocket
      - Internal Wire Pass-Through            - 2x M3 Heat-Set Brass Inserts
                                              - Integrated Cable Strain Relief Clamp
```

---

## 2. Geometric Dimensioning & Tolerancing (GD&T) Standards

All dimensions adhere to **ASME Y14.5-2018** and **ISO 2768-m** (General Tolerances for Linear Dimensions):

```
       +-------------------------------------------------------------+
       |                  GD&T TOLERANCE CALLOUTS                    |
       |                                                             |
       | 1. Flange Face Mating Flatness:     [ ⏥ | 0.03 | A ]         |
       | 2. Flange Bolt Circle Position:     [ ⌖ | Ø 0.05 | A | B ]    |
       | 3. Central Dowel Pin Bore:          Ø 6.000 +0.012/-0.000 mm (H7)|
       | 4. Center Register Pilot Hub:       Ø 31.500 -0.025/-0.050 mm (f7)|
       | 5. Camera Cradle Axis Parallelism:  [ // | 0.05 | A ]         |
       | 6. Surface Texture (Mating Faces):  Ra ≤ 1.6 μm             |
       | 7. Non-Mating Relief Surfaces:      Ra ≤ 3.2 μm             |
       +-------------------------------------------------------------+
```

### 2.1 Fit Classes
- **Dowel Pin Press Fit:** $\varnothing 6.000\text{ mm H7}$ ($+0.012 / -0.000\text{ mm}$). Accommodates hardened steel dowel pins ground to $\varnothing 6.000\text{ mm m6}$ ($+0.012 / +0.004\text{ mm}$).
- **Pilot Register Fit:** $\varnothing 31.500\text{ mm f7}$ ($-0.025 / -0.050\text{ mm}$) to slide into the female UR5e flange bore with zero radial play.
- **Fastener Clearance Holes:**
  - $M6$ holes: $\varnothing 6.60\text{ mm}$ (Fine series, ISO 273). Counterbore: $\varnothing 11.00\text{ mm} \times 7.50\text{ mm}$ depth.
  - $M3$ holes: $\varnothing 3.40\text{ mm}$ (Fine series, ISO 273). Counterbore: $\varnothing 6.00\text{ mm} \times 3.50\text{ mm}$ depth.

---

## 3. Dimensional Blueprints & Geometry

### 3.1 Base Flange Adapter (`L_adapter_2.1` / `ADAPTER CAD`)
- **Outer Geometry:** $\varnothing 63.00\text{ mm}$ circular flange transitioning to a trimmed rectangular perimeter of $50.00\text{ mm} \times 30.00\text{ mm}$ ($R8.00\text{ mm}$ corners) matching the hand wrist footprint to eliminate interference with thumb base rotation.
- **Overall Thickness:** $21.50\text{ mm} \pm 0.10\text{ mm}$.
- **Flange Step Thickness:** $17.00\text{ mm} \pm 0.10\text{ mm}$.
- **Clamping Web Thickness:** $6.50\text{ mm} \pm 0.10\text{ mm}$.
- **Bolt Pattern:** 4× M6 counterbored holes equally spaced at $90^\circ$ on a $\varnothing 50.00\text{ mm} \pm 0.05\text{ mm}$ P.C.D. (offset $45^\circ$ from principal axes).
- **Hand Mounting Pocket:** $50.20\text{ mm} \times 30.20\text{ mm} \times 5.00\text{ mm}$ depth ($+0.10 / -0.00\text{ mm}$) with 4× $M3$ tapped holes spaced $30.30\text{ mm}$ horizontally by $29.50\text{ mm}$ vertically (diagonal $50.10\text{ mm}$).
- **Wiring Pass-Through Channel:** $24.00\text{ mm} \times 14.00\text{ mm}$ slot with $R4.00\text{ mm}$ internal fillets allowing the XT30 power cable and Ethernet cable to route without sharp bending.

### 3.2 Camera Mount Revisions & Tilt Angle Analysis
- **Intel RealSense D405 Dimensions:** $42.00\text{ mm} \times 42.00\text{ mm} \times 23.00\text{ mm}$.
- **Cradle Nest Dimensions:** $42.30\text{ mm} \times 42.30\text{ mm} \times 23.30\text{ mm}$ with $2.00\text{ mm}$ protective front shroud.
- **Optimal Tilt Angle (Part 5):** **$15.0^\circ$ downward pitch**. Provides $98\%$ visibility of the thumb-index pinch patch while maintaining $28\text{ mm}$ of clearance from the tabletop during horizontal reaches.

---

## 4. Manufacturing Guidelines

### 4.1 CNC Machining from 6061-T6 Aluminum
- **Billet Stock:** $70\text{ mm} \times 70\text{ mm} \times 25\text{ mm}$ 6061-T6 aluminum block.
- **Setup 1 (Flange Side):**
  1. Face top surface to clean ($Ra \le 1.6\ \mu\text{m}$).
  2. Machine $\varnothing 31.5\text{ mm f7}$ pilot register boss ($4.5\text{ mm}$ height) with $1\times 45^\circ$ lead chamfer.
  3. Drill and counterbore 4× M6 holes on $\varnothing 50.0\text{ mm}$ P.C.D.
  4. Drill and ream $\varnothing 6.000\text{ mm H7}$ dowel hole.
- **Setup 2 (Gripper Side):**
  1. Flip part into soft jaws gripping on $\varnothing 63.0\text{ mm}$ flange.
  2. Mill $50.2\text{ mm} \times 30.2\text{ mm} \times 5.0\text{ mm}$ pocket ($R8.1\text{ mm}$ corners).
  3. Drill and tap 4× $M3 \times 0.5\text{ mm}$ holes ($6.0\text{ mm}$ thread depth).
  4. Mill central $24\text{ mm} \times 14\text{ mm}$ wiring conduit.
  5. Profile outer boundary and apply $0.5\text{ mm} \times 45^\circ$ chamfers.

### 4.2 3D Printing with Carbon Fiber Nylon (PA12-CF)
- **Nozzle:** $0.40\text{ mm}$ hardened steel.
- **Layer Height:** $0.16\text{ mm}$ layer height ($0.20\text{ mm}$ first layer).
- **Perimeters:** 6 perimeter wall loops (solid $2.4\text{ mm}$ shell).
- **Infill:** $50\%$ Gyroid infill.
- **Temperatures:** Nozzle $280^\circ\text{C}$, Bed $100^\circ\text{C}$, Heated Chamber $50^\circ\text{C}$.
- **Inserts:** Install two $M3 \times 4\text{ mm}$ brass heat-set inserts into cradle ears using soldering iron at $260^\circ\text{C}$. Allow $180\text{ s}$ cooldown before applying screw load.

---

## 5. Fasteners & Assembly Torque Standards

| Fastener | Size & Standard | Length | Qty | Location | Torque | Threadlocker |
|---|---|---|:---:|---|---|---|
| **Flange Screws** | M6 × 1.0 mm DIN 912 Class 12.9 | 12 mm | 4 | Adapter to UR5e Flange | **8.0 Nm** | Loctite 243 |
| **Hand Screws** | M3 × 0.5 mm DIN 912 Stainless A2-70 | 10 mm | 4 | Hand to Adapter Base | **1.2 Nm** | Loctite 222 |
| **Cradle Screws** | M3 × 0.5 mm DIN 912 Stainless A2-70 | 8 mm | 2 | Cradle to Adapter Plate | **0.8 Nm** | None (Brass insert) |
| **Clamp Screws** | M3 × 0.5 mm DIN 912 Stainless A2-70 | 12 mm | 2 | Camera Retention Shroud | **0.6 Nm** | None |
| **Dowel Pin** | Ø6.0 mm m6 DIN 6325 Ground Steel | 10 mm | 1 | Flange Locating Register | Press Fit | Light press |
