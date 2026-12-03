# Research Paper Outline & Page-Budget Plan (6–8 Pages)
**Target Venues:** IEEE ICRA (International Conference on Robotics and Automation), IEEE/RSJ IROS, RSS, or CoRL  
**Tentative Title:** *DexBimanual: A Teleoperated Anthropomorphic Dual-Arm Robotic Platform for Complex Contact-Rich Manipulation via Imitation Learning*  
**Authors:** Vishva Shah, Chanyoung Ahn, Mahmoud, Pengyuan, and MARS Lab Team  
**Institution:** Multi-Agent Robotic Systems (MARS) Laboratory, Purdue University  

---

## 1. Page Budget Breakdown (Target: 6–8 Pages Total)

| Section # | Section Title | Page Target | Primary Content & Figures |
|:---:|---|:---:|---|
| **I** | **Introduction & Motivation** | 1.0 Page | • The challenge of high-DoF bimanual dexterity.<br>• Shortcomings of traditional parallel grippers.<br>• Core contributions: integrated teleop testbed, custom camera-wrist mechanics, Isaac Sim digital twin, and empirical imitation learning benchmark. |
| **II** | **Related Work** | 0.75 Page | • Bimanual manipulation and anthropomorphic hands (Shadow Hand, Allegro, LEAP Hand).<br>• Vision-based teleoperation (VR headsets, Apple Vision Pro, motion capture).<br>• Imitation learning for manipulation (Diffusion Policy, ACT, OpenPI). |
| **III** | **System Architecture & Hardware Design** | 1.5 Pages | • Dual UR5e arms + Tesollo DG-5F-S 20-DoF hands.<br>• **Figure 1 (System Overview):** Photo/schematic of operator in Vision Pro, dual arms, and physical setup.<br>• Custom mechanical adapter design (UR5 tool flange to hand).<br>• Systematic camera mount analysis: 0°, 10°, 15°, 20° tilt trade-offs.<br>• **Figure 2 (CAD & Camera Mounts):** SolidWorks iterations & visibility cone analysis.<br>• Electrical architecture (24V/10A isolation, 500 Hz Ethernet). |
| **IV** | **Kinematic Retargeting & Teleoperation** | 1.25 Pages | • Spatial frame coordinate mapping ($\mathcal{F}_{AVP} \to \mathcal{F}_{\text{world}}$).<br>• Non-linear optimization formulation (Pinocchio + NLopt SLSQP).<br>• Real-time constraint enforcement & null-space bias.<br>• Temporal jitter filtering (EMA).<br>• Hands-free 3-pedal foot switch state machine (Discard, Start Gate, Save).<br>• **Figure 3 (Retargeting Pipeline):** Latency breakdown and tracking error curves. |
| **V** | **Digital Twin Simulation (Isaac Lab)** | 0.75 Page | • GPU-accelerated PhysX simulation setup at 200 Hz.<br>• Convex decomposition (V-HACD) for multi-contact stability.<br>• Implicit joint-space PD controller parameterization.<br>• Synthetic sensor rendering matching real RealSense D405 optical properties. |
| **VI** | **Policy Learning & Empirical Evaluation** | 1.75 Pages | • Demonstration collection protocol and dataset schema (Zarr).<br>• Benchmarked algorithms: Diffusion Policy vs. Action Chunking with Transformers (ACT).<br>• Benchmark tasks: Bimanual Packaging, Peg-in-Hole / Shape Insertion, Bottle Cap Unscrewing.<br>• **Figure 4 (Qualitative Trajectories):** Side-by-side rollout comparison in sim and real.<br>• **Table I:** Quantitative success rates, completion times, and grasp stability. |
| **VII** | **Discussion, Limitations & Conclusion** | 0.75 Page | • Sim-to-real gap analysis and tactile sensor integration roadmap.<br>• Limitations (cable fatigue, operator fatigue over long sessions).<br>• Summary of findings and open-source release announcement. |
| **Ref** | **References & Citations** | ~0.75 Page | • 25–35 foundational citations in IEEE format. |

---

## 2. Key Mathematical Formulations for the Paper

### 2.1 SLSQP Kinematic Optimization
$$\min_{\mathbf{q}} \mathcal{L}(\mathbf{q}) = w_{\text{wrist}} \|\mathbf{x}_{\text{wrist}}^{\text{human}} - \mathbf{f}_{\text{wrist}}(\mathbf{q})\|^2 + \sum_{i=1}^5 w_i \|\mathbf{x}_{\text{tip}, i}^{\text{human}} - \mathbf{f}_{\text{tip}, i}(\mathbf{q})\|^2 + \lambda \|\mathbf{q} - \mathbf{q}^{(t-1)}\|^2 + \gamma \|\mathbf{q} - \mathbf{q}_{\text{nominal}}\|^2$$
Subject to:
$$\mathbf{q}_{\min} \le \mathbf{q} \le \mathbf{q}_{\max}, \quad |\dot{\mathbf{q}}| \le \dot{\mathbf{q}}_{\text{limit}}$$

### 2.2 EMA Temporal Smoothing
$$\mathbf{q}_{\text{filtered}}^{(t)} = \alpha \mathbf{q}_{\text{opt}}^{(t)} + (1 - \alpha) \mathbf{q}_{\text{filtered}}^{(t-1)}$$

### 2.3 Implicit Joint-Space PD Dynamics
$$\boldsymbol{\tau} = \mathbf{K}_p (\mathbf{q}_{\text{target}} - \mathbf{q}) + \mathbf{K}_d (\dot{\mathbf{q}}_{\text{target}} - \dot{\mathbf{q}})$$

---

## 3. Figures & Visual Assets Planned for the Paper
1. **Fig. 1 (Page 1):** Hero figure showing the physical MARS Lab bimanual testbed, an operator using Apple Vision Pro teleoperating the robot, and autonomous execution.
2. **Fig. 2 (Page 3):** Mechanical engineering drawings: UR5 tool flange adapter, the five camera mount revisions (c0, c10, c15, c20, Lc10), and the corresponding field-of-view heatmaps showing fingertip occlusion vs. contact patch visibility.
3. **Fig. 3 (Page 4):** Retargeting accuracy: Plot of human joint trajectory vs. robot executed trajectory showing latency ($<25\text{ ms}$) and jitter suppression via EMA.
4. **Fig. 4 (Page 6):** Task rollouts: 3 bimanual benchmark tasks in Isaac Sim and physical execution.
5. **Fig. 5 (Page 7):** Success rate bar chart comparing Diffusion Policy vs. ACT under varied object initial orientations.
