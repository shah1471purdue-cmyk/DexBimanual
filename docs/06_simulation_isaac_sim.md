# 06 — Isaac Sim & Isaac Lab Simulation Environment
**MARS Lab Bimanual Dexterous Robot Platform**  
*Purdue University*

---

## 1. Simulation Architecture
The digital twin replicates the full physical testbed inside **NVIDIA Isaac Sim / Isaac Lab**, utilizing the GPU-accelerated **PhysX 5** simulation engine. This enables both real-time operator teleoperation practice and massively parallel reinforcement learning and policy evaluation rollouts.

```
+-----------------------------------------------------------+
|                     ISAAC LAB / SIM                       |
|                                                           |
|  +-----------------------------+  +--------------------+  |
|  |       Robotics Assets       |  |   Physics Engine   |  |
|  | - UR5e USD / URDF           |  | - PhysX 5 @ 200 Hz |  |
|  | - Tesollo DG-5F-S Artic.    |  | - Implicit PD      |  |
|  | - Convex Decomposition      |  | - Multi-Contact    |  |
|  +-----------------------------+  +--------------------+  |
|                                                           |
|  +-----------------------------+  +--------------------+  |
|  |       Synthetic Vision      |  |   Gymnasium Env    |  |
|  | - Wrist D405 (L & R RGB-D)  |  | - Shape Insert     |  |
|  | - Overhead D415 (RGB-D)     |  | - Packaging        |  |
|  | - Optical Intrinsics Match  |  | - Bottle Cap Twist |  |
|  +-----------------------------+  +--------------------+  |
+-----------------------------------------------------------+
```

---

## 2. Asset Articulation & Collision Geometry

### 2.1 URDF / USD Asset Pipeline
- High-poly CAD files from SolidWorks/Fusion were exported as STEP/STL.
- To prevent PhysX engine crashes and severe collision penetration errors during fast finger motion:
  - **Visual Meshes:** High-resolution polygonal meshes preserved for photorealistic synthetic rendering.
  - **Collision Meshes:** Simplified using **V-HACD** (Volumetric Hierarchical Approximate Convex Decomposition). Each finger link is decomposed into 2–4 bounding convex hulls.

### 2.2 Joint-Space Implicit PD Tuning
The control loop steps at $200\text{ Hz}$ ($dt = 0.005\text{ s}$):
$$\tau = K_p (q_{\text{target}} - q) + K_d (\dot{q}_{\text{target}} - \dot{q})$$

| Joint Group | Proportional Gain ($K_p$) | Derivative Gain ($K_d$) | Max Effort ($\text{Nm}$) |
|---|---|---|---|
| **UR5e Base / Shoulder / Elbow** | $800.0$ | $40.0$ | $150.0$ |
| **UR5e Wrist 1, 2, 3** | $300.0$ | $15.0$ | $28.0$ |
| **Tesollo Base Yaw / Pitch (MCP)** | $12.0$ | $0.6$ | $0.65$ |
| **Tesollo Finger Distal Joints (PIP/DIP)** | $6.0$ | $0.3$ | $0.65$ |

---

## 3. Synthetic Cameras & Vision Matching
Virtual cameras in Isaac Sim are configured to precisely replicate the real physical Intel RealSense camera specifications:

| Parameter | Wrist RealSense D405 | Overhead RealSense D415 |
|---|---|---|
| **Resolution** | $848 \times 480$ pixels | $1280 \times 720$ pixels |
| **Horizontal Field of View (H-FOV)**| $87^\circ \pm 3^\circ$ | $65^\circ \pm 2^\circ$ |
| **Vertical Field of View (V-FOV)** | $58^\circ \pm 2^\circ$ | $40^\circ \pm 1^\circ$ |
| **Near / Far Clipping** | $0.05\text{ m} / 1.50\text{ m}$ | $0.20\text{ m} / 3.00\text{ m}$ |
| **Rigid Transform Relative to Wrist**| Pitch down $15^\circ$, $+X\text{ offset} = 42\text{ mm}$ | Static world overhead frame |
