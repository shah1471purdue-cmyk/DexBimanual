# DexBimanual: CAD File Index & Manufacturing Fabrication Package

This document provides a comprehensive inventory of all CAD models, 3D printing STLs, CNC machining STEP files, and assembly drawings for the Purdue University MARS Lab **DexBimanual** robotic platform.

---

## 1. Primary Component CAD Index

### 1.1 3D Printed Parts (Additive Manufacturing: PA12-CF or PETG)

| Part Identifier | Description | Material / Infill | Primary STL File | SolidWorks Source |
|---|---|---|---|---|
| **Part 5 (Recommended)** | **$15^\circ$ Downward Inclined Camera Cradle** (Optimal $98.2\%$ contact visibility) | PA12-CF / 100% Solid | [Part5^Camera_adapter_assembly_1_c15.STL](file:///c:/Users/Vishva%20Shah/Desktop/PURDUE/MARS%20LAB/SIMULATION/PRINTS/Part5^Camera_adapter_assembly_1_c15.STL) | [Part5^Camera_adapter_assembly_1_c15.SLDPRT](file:///c:/Users/Vishva%20Shah/Desktop/PURDUE/MARS%20LAB/SIMULATION/Part5^Camera_adapter_assembly_1_c15.SLDPRT) |
| **Part 1** | $20^\circ$ Downward Inclined Camera Cradle (High-tilt contact study) | PA12-CF / 100% Solid | [Part1^Camera_adapter_assembly_1_c20.STL](file:///c:/Users/Vishva%20Shah/Desktop/PURDUE/MARS%20LAB/SIMULATION/PRINTS/Part1^Camera_adapter_assembly_1_c20.STL) | [Part1^Camera_adapter_assembly_1_c20.SLDPRT](file:///c:/Users/Vishva%20Shah/Desktop/PURDUE/MARS%20LAB/SIMULATION/Part1^Camera_adapter_assembly_1_c20.SLDPRT) |
| **Part 2** | $10^\circ$ Downward Inclined Camera Cradle | PA12-CF / 100% Solid | [Part2^Camera_adapter_assembly_1_c10.STL](file:///c:/Users/Vishva%20Shah/Desktop/PURDUE/MARS%20LAB/SIMULATION/PRINTS/Part2^Camera_adapter_assembly_1_c10.STL) | [Part2^Camera_adapter_assembly_1_c10.SLDPRT](file:///c:/Users/Vishva%20Shah/Desktop/PURDUE/MARS%20LAB/SIMULATION/Part2^Camera_adapter_assembly_1_c10.SLDPRT) |
| **Part 3** | $10^\circ$ Lateral Offset Camera Cradle (Lc10) | PA12-CF / 100% Solid | [Part3^Camera_adapter_assembly_1_Lc10.STL](file:///c:/Users/Vishva%20Shah/Desktop/PURDUE/MARS%20LAB/SIMULATION/PRINTS/Part3^Camera_adapter_assembly_1_Lc10.STL) | [Part3^Camera_adapter_assembly_1_Lc10.SLDPRT](file:///c:/Users/Vishva%20Shah/Desktop/PURDUE/MARS%20LAB/SIMULATION/Part3^Camera_adapter_assembly_1_Lc10.SLDPRT) |
| **Part 4** | $0^\circ$ Lateral Offset Camera Cradle (Lc0) | PA12-CF / 100% Solid | [Part4^Camera_adapter_assembly_1_Lc0.STL](file:///c:/Users/Vishva%20Shah/Desktop/PURDUE/MARS%20LAB/SIMULATION/PRINTS/Part4^Camera_adapter_assembly_1_Lc0.STL) | [Part4^Camera_adapter_assembly_1_Lc0.SLDPRT](file:///c:/Users/Vishva%20Shah/Desktop/PURDUE/MARS%20LAB/SIMULATION/Part4^Camera_adapter_assembly_1_Lc0.SLDPRT) |
| **Head Mounter** | **Active Pan-Tilt RealSense D415 Camera Bracket** | PA12-CF / 60% Gyroid | [Bimanual Platform Final Draft_D415 Camera Mounter.STL](file:///c:/Users/Vishva%20Shah/Desktop/PURDUE/MARS%20LAB/SIMULATION/Bimanual%20Platform%20Final%20Draft_D415%20Camera%20Mounter.STL) | [Bimanual Platform Final Draft_D415 Camera Mounter.SLDASM](file:///c:/Users/Vishva%20Shah/Desktop/PURDUE/MARS%20LAB/SIMULATION/Bimanual%20Platform%20Final%20Draft_D415%20Camera%20Mounter.SLDASM) |
| **L-Adapter Combine** | Monolithic L-Adapter Bracket | PA12-CF / 100% Solid | [L_adapter_combine.STL](file:///c:/Users/Vishva%20Shah/Desktop/PURDUE/MARS%20LAB/SOLIDWORKS/New%20folder/L_adapter_combine.STL) | [L_adapter_combine.SLDPRT](file:///c:/Users/Vishva%20Shah/Desktop/PURDUE/MARS%20LAB/SOLIDWORKS/New%20folder/L_adapter_combine.SLDPRT) |
| **Straight Fixture** | Inline Calibration Test Fixture | PETG / 50% Infill | [STRAIGHT FIXTURE.STL](file:///c:/Users/Vishva%20Shah/Desktop/PURDUE/MARS%20LAB/SOLIDWORKS/STRAIGHT%20FIXTURE.STL) | [STRAIGHT FIXTURE.SLDPRT](file:///c:/Users/Vishva%20Shah/Desktop/PURDUE/MARS%20LAB/SOLIDWORKS/STRAIGHT%20FIXTURE.SLDPRT) |

---

### 1.2 CNC Machined Aluminum Components (6061-T6 / Mic-6)

| Part Name | Description | Material & Stock | STEP / CAD Reference | Drawing File |
|---|---|---|---|---|
| **Mobile Baseplate** | $800 \times 800 \times 25.4\text{ mm}$ Plate with M6 grid on 25mm centers | Mic-6 Tooling Plate | [Manual Spec Section 3.1](file:///c:/Users/Vishva%20Shah/Desktop/PURDUE/MARS%20LAB/docs/COMPLETE_MANUFACTURING_AND_ASSEMBLY_MANUAL.md#L30-L55) | SolidWorks Drawing / CNC DXF |
| **Torso Column Mast** | $160 \times 160 \times 900\text{ mm}$ 8-slot structural column | 6061-T6 Extrusion | [Manual Spec Section 3.2](file:///c:/Users/Vishva%20Shah/Desktop/PURDUE/MARS%20LAB/docs/COMPLETE_MANUFACTURING_AND_ASSEMBLY_MANUAL.md#L56-L80) | Shop Cut Sheet |
| **Mast Gussets (8x)** | $150 \times 150 \times 12\text{ mm}$ Triangular reinforcement brackets | 6061-T6 Aluminum Plate | [Manual Spec Section 3.2](file:///c:/Users/Vishva%20Shah/Desktop/PURDUE/MARS%20LAB/docs/COMPLETE_MANUFACTURING_AND_ASSEMBLY_MANUAL.md#L65-L75) | Waterjet / CNC Mill 2D DXF |
| **Upper Torso Box** | $240 \times 240 \times 280\text{ mm}$ Machined electrical enclosure | 6061-T6 Welded Box | [Manual Spec Section 3.3](file:///c:/Users/Vishva%20Shah/Desktop/PURDUE/MARS%20LAB/docs/COMPLETE_MANUFACTURING_AND_ASSEMBLY_MANUAL.md#L81-L115) | Enclosure Assembly CAD |
| **Shoulder Flanges (2x)** | $\varnothing 120\text{ mm}$ UR5e base mounting flanges ($15^\circ$ forward yaw) | 6061-T6 Billet | [Manual Spec Section 3.3](file:///c:/Users/Vishva%20Shah/Desktop/PURDUE/MARS%20LAB/docs/COMPLETE_MANUFACTURING_AND_ASSEMBLY_MANUAL.md#L90-L105) | Lathe + 3-Axis Mill CAD |
| **Tesollo Palm Mount** | Base adapter plate for DG-5F-S hand | 6061-T6 Anodized Black | [[TESOLLO] DG-5F-S_MOUNT.STEP](file:///c:/Users/Vishva%20Shah/Desktop/PURDUE/MARS%20LAB/SOLIDWORKS/%5BTESOLLO%5D%20DG-5F-S_MOUNT.STEP) | [[TESOLLO] DG-5F-S_MOUNT.SLDPRT](file:///c:/Users/Vishva%20Shah/Desktop/PURDUE/MARS%20LAB/SOLIDWORKS/%5BTESOLLO%5D%20DG-5F-S_MOUNT.SLDPRT) |
| **UR5e Arm CAD Model** | Full kinematic model of Universal Robots UR5e | Reference Solid Body | [ur5.STEP](file:///c:/Users/Vishva%20Shah/Desktop/PURDUE/MARS%20LAB/FUSION/ur5.STEP) | [ur5.SLDPRT](file:///c:/Users/Vishva%20Shah/Desktop/PURDUE/MARS%20LAB/SOLIDWORKS/New%20folder/ur5.SLDPRT) |

---

## 2. 3D Printing Production Protocol (PA12-CF)

For all structural wrist adapter brackets and camera cradles:
1. **Material:** Polymaker PolyMide PA12-CF or Bambu Lab PAHT-CF (15% chopped carbon fiber).
2. **Pre-Drying:** 12 hours at $80^\circ\text{C}$ in a convection vacuum oven. Ensure relative humidity inside print chamber is $<15\%$.
3. **Nozzle:** $\varnothing 0.4\text{ mm}$ or $\varnothing 0.6\text{ mm}$ Hardened Steel or Ruby Nozzle (brass nozzles will wear rapidly due to abrasive carbon fiber).
4. **Hotend Temperature:** $285^\circ\text{C} - 295^\circ\text{C}$.
5. **Bed Temperature:** $100^\circ\text{C}$ on textured PEI sheet with Magigoo PA bed adhesive.
6. **Print Parameters:**
   - Layer Height: $0.16\text{ mm}$ (Adaptive for sloped faces).
   - Wall Loops: $6$ perimeters.
   - Top / Bottom Solid Layers: $6$ layers.
   - Infill Density: $100\%$ aligned rectilinear for maximum mechanical shear resistance.
7. **Post-Processing Annealing:**
   - Submerge part in sand bath or support fixture.
   - Heat in oven at $80^\circ\text{C}$ for 6 hours; allow to cool naturally inside oven to room temperature over 4 hours.

---

## 3. Fastener and Hardware Specification Sheet

```
+--------------------------------------------------------------------------------------------------+
| ITEM                      QTY  MATERIAL       SPECIFICATION              APPLICATION             |
+--------------------------------------------------------------------------------------------------+
| Baseplate Anchor Bolts     8   Class 10.9     M8 x 35 mm Socket Head     Mast to Base Gussets    |
| Column T-Nuts              16  Drop-in Steel  M8 Heavy-Duty Roll-in      160x160 Extrusion Slots |
| Shoulder Flange Bolts      8   Class 12.9     M8 x 25 mm Low Head        UR5e Base Mount         |
| Wrist Dowel Pin            2   Hardened Steel 6 mm m6 x 16 mm Ground     UR5e Flange Alignment   |
| Wrist Adapter Bolts        8   Class 12.9     M6 x 12 mm Socket Head     UR5e Flange to Adapter  |
| Camera Clamp Screws        4   A2-70 Inox     M3 x 10 mm Socket Head     D405 Clamp Bracket      |
| Brass Heat-Set Inserts     12  C36000 Brass   M3 x 4.0 mm Knurled        PA12-CF Camera Cradle   |
| Leveling Casters           4   Footmaster     GD-80F Ratchet Caster      Mobile Base Corners     |
+--------------------------------------------------------------------------------------------------+
```

---

## 4. Verification and Metrology Checklist

Before approving any machined or printed assembly:
- [ ] **Flange Runout:** Mount wrist adapter to UR5e flange; measure axial and radial runout with dial indicator ($\le 0.03\text{ mm}$ total indicated reading).
- [ ] **Thread Engagement:** Inspect all M3 brass heat-set inserts; ensure perpendicular insertion ($\le 1.0^\circ$) and pull-out resistance testing ($> 1000\text{ N}$).
- [ ] **Cable Passage:** Confirm that the $18\text{ mm}$ pass-through channel for the USB-C Fast Ethernet cable has a minimum corner radius of $R = 2.5\text{ mm}$ and is deburred to prevent insulation fraying.
- [ ] **Camera Line of Sight:** Install Intel RealSense D405; confirm optical center depression angle matches CAD nominal ($15.0^\circ \pm 0.5^\circ$) with unobstructed fingertip contact visibility.
