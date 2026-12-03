# 05 — Teleoperation & Kinematic Retargeting Pipeline
**MARS Lab Bimanual Dexterous Robot Platform**  
*Purdue University*

---

## 1. Pipeline Overview
The teleoperation system enables an operator wearing an **Apple Vision Pro** headset to control two 6-DoF UR5e robotic arms and two 20-DoF Tesollo DG-5F-S hands with intuitive, low-latency responsiveness. Foot pedals provide non-intrusive state control for dataset collection.

```
+--------------------------+
|     Apple Vision Pro     |
| (visionOS Hand Tracking) |
+--------------------------+
             |
             | WebSocket stream (60-90 Hz):
             | - 3D Wrist Pose (Translation + Quaternion)
             | - 21 3D Joint Keypoints per Hand
             v
+-----------------------------------------------------------+
|                 RetargetCore Solver Server                |
|                                                           |
| 1. Frame Alignment & Origin Normalization                |
| 2. Pinocchio Forward Kinematics Engine                    |
| 3. NLopt SLSQP Constrained Nonlinear Optimization         |
| 4. Bounded Wrist Residual Compensation                    |
| 5. Exponential Moving Average (EMA) Temporal Filtering    |
+-----------------------------------------------------------+
             |
             | Synchronized Joint Position Targets (500 Hz):
             | - Left:  UR5e (6) + DG-5F-S (20) = 26 DoF
             | - Right: UR5e (6) + DG-5F-S (20) = 26 DoF
             v
+-----------------------------+-----------------------------+
|                             |                             |
v                             v                             v
[Isaac Sim Digital Twin]     [Physical Testbed]          [Zarr Logger]
```

---

## 2. Coordinate Transformations & Frame Alignment
The human operator stands or sits facing the physical robot or virtual workspace.
- **Vision Pro Frame ($\mathcal{F}_{AVP}$):** Egocentric coordinate frame with origin at the headset bridge. $X$ right, $Y$ up, $Z$ backward.
- **Robot World Frame ($\mathcal{F}_{\text{world}}$):** Placed at the midpoint between the dual UR5e arm bases. $X$ forward, $Y$ left, $Z$ upward.

### Calibration / Start Gate Procedure:
1. Operator depresses the **MIDDLE** foot pedal.
2. The operator holds both hands open, palms facing each other, level with the chest.
3. The system checks the **Start Gate criteria**:
   - Hands detected within the valid tracking volume ($d_{\text{hands}} \in [0.25\text{ m}, 0.55\text{ m}]$).
   - Wrist velocity $< 0.05\text{ m/s}$ (hands held steady for $0.5\text{ s}$).
4. Once gate criteria are satisfied, the current operator wrist position is captured as $\mathbf{p}_{\text{operator, 0}}$, establishing the origin offset:
   $$\mathbf{p}_{\text{robot\_target}} = \mathbf{p}_{\text{nominal}} + \mathbf{R}_{\text{align}} (\mathbf{p}_{\text{operator}} - \mathbf{p}_{\text{operator, 0}})$$

---

## 3. Kinematic Retargeting Formulation (Pinocchio + NLopt)

### 3.1 Optimization Objective
Retargeting is formulated as an optimization problem solved at every frame:
$$\min_{\mathbf{q}} \mathcal{L}(\mathbf{q}) = w_{\text{wrist}} \|\mathbf{x}_{\text{wrist}}^{\text{human}} - \mathbf{f}_{\text{wrist}}(\mathbf{q})\|^2 + \sum_{i=1}^5 w_i \|\mathbf{x}_{\text{tip}, i}^{\text{human}} - \mathbf{f}_{\text{tip}, i}(\mathbf{q})\|^2 + \lambda \|\mathbf{q} - \mathbf{q}^{(t-1)}\|^2 + \gamma \|\mathbf{q} - \mathbf{q}_{\text{rest}}\|^2$$

Where:
- $\mathbf{f}_{\text{wrist}}(\mathbf{q})$ and $\mathbf{f}_{\text{tip}, i}(\mathbf{q})$ are the forward kinematic functions computed via **Pinocchio**.
- The regularization term $\lambda \|\mathbf{q} - \mathbf{q}^{(t-1)}\|^2$ penalizes large joint excursions between timesteps, preventing discontinuous jumps.
- $\gamma \|\mathbf{q} - \mathbf{q}_{\text{rest}}\|^2$ acts as a null-space bias pulling redundant joints toward a comfortable posture.

### 3.2 Constraint Bounds
The solver enforces hard bounds matching the physical limits of each joint:
$$\mathbf{q}_{\min} \le \mathbf{q} \le \mathbf{q}_{\max}$$
$$\|\dot{\mathbf{q}}\| \le \dot{\mathbf{q}}_{\text{limit}}$$

### 3.3 Temporal Smoothing Filter (EMA)
To eliminate minor visual tracking jitter from the Apple Vision Pro cameras without adding latency:
$$\mathbf{q}_{\text{filtered}}^{(t)} = \alpha \mathbf{q}_{\text{opt}}^{(t)} + (1 - \alpha) \mathbf{q}_{\text{filtered}}^{(t-1)}$$
We use $\alpha = 0.75$ for arm joints and $\alpha = 0.85$ for finger joints.

---

## 4. 3-Pedal Foot Switch Operational Logic

| Pedal | Color / Location | Event Handler | Action |
|:---:|:---:|---|---|
| **LEFT** | Far Left | `on_abort_pressed()` | **Abort & Discard.** Cancels current episode buffer, discards data from memory, commands arms to execute smooth retreat trajectory to default home position. |
| **MIDDLE**| Center | `on_start_pressed()` | **Start Gate / Calibrate.** Locks initial human wrist origin, tests hand tracking fidelity, transitions state machine from `IDLE` to `RECORDING`. |
| **RIGHT**| Far Right | `on_save_pressed()` | **Save & Complete.** Appends timestamped demonstration episode to Zarr dataset, marks success label `True`, increments good episode counter. |
