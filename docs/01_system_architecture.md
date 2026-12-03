# 01 — System Architecture Overview
**MARS Lab Bimanual Dexterous Robot Platform**  
*Multi-Agent Robotic Systems Laboratory, Purdue University*

---

## 1. System Philosophy & Objectives
The MARS Lab Bimanual Dexterous Robot Platform is engineered to solve complex, contact-rich dual-arm manipulation tasks that demand anthropomorphic dexterity. By coupling dual 6-DoF Universal Robots UR5e collaborative arms with multi-DoF anthropomorphic hands (Tesollo DG-5F-S / LEAP Hand) and an intuitive spatial teleoperation interface (Apple Vision Pro + Foot Pedals), researchers can capture high-fidelity demonstrations and transfer policies from Isaac Sim to the physical platform.

```mermaid
flowchart TD
    subgraph HumanOperator ["Human Teleoperator"]
        AVP["Apple Vision Pro\n(Hand Keypoints & 6D Wrist Poses)"]
        Pedal["3-Pedal Foot Switch\n(Discard / Start / Save)"]
    end

    subgraph RetargetCore ["Retargeting Engine (60-90 Hz)"]
        Pinocchio["Pinocchio Kinematics Engine"]
        NLopt["NLopt SLSQP Optimizer\n(Joint Limits & Smoothness Constraints)"]
        EMA["EMA Temporal Smoothing Filter"]
    end

    subgraph Targets ["Synchronized 500 Hz Joint Targets"]
        ArmQ["UR5e 6-DoF Position Targets (x2)"]
        HandQ["Tesollo DG-5F-S 20-DoF Targets (x2)"]
    end

    subgraph Simulation ["Digital Twin (Isaac Lab / Isaac Sim)"]
        PhysX["PhysX 5 Dynamics @ 200 Hz"]
        SimCameras["Simulated Wrist D405 & Overhead D415"]
        GymEnv["Gymnasium Task Environments"]
    end

    subgraph Hardware ["Physical Testbed (MARS Lab)"]
        UR5eHW["Dual UR5e Robot Arms (Real-Time Control)"]
        TesolloHW["Dual DG-5F-S Hands (Raw TCP/IP 500 Hz)"]
        SensorsHW["Intel RealSense D405 (x2) + D415 (x1)"]
    end

    subgraph Learning ["Learning & Policy Deployment"]
        Zarr["Demonstration Dataset (Zarr Format)"]
        Models["Diffusion Policy / ACT / OpenPI"]
        WandB["Weights & Biases (WandB) Evaluation"]
    end

    AVP --> Pinocchio
    Pedal --> RetargetCore
    Pinocchio --> NLopt
    NLopt --> EMA
    EMA --> Targets

    Targets --> Simulation
    Targets --> Hardware

    Simulation --> Zarr
    Hardware --> Zarr
    Zarr --> Models
    Models --> WandB
```

---

## 2. Key Subsystem Breakdown

### 2.1 Spatial Teleoperation Tier
- **Apple Vision Pro:** Provides low-latency visual-inertial tracking of 21 skeleton keypoints per hand, plus 6-DoF wrist pose in 3D space.
- **Headset Video Stream:** Real-time egocentric stereo feed rendered back to the operator for direct visual immersion.
- **Hands-Free Foot Control:** Foot pedal unit prevents operator fatigue and eliminates the need to hold cumbersome controllers.

### 2.2 Kinematic Retargeting Core
- **Coordinate Conversion:** Transforms spatial keypoints from headset frame into the robot's base frame with origin compensation.
- **Kinematics & Optimization:** Uses Pinocchio forward kinematics combined with an SLSQP solver in NLopt to map natural finger joint angles to the robot hand's mechanical linkage limits while minimizing jitter and trajectory jerk.

### 2.3 Physical Robot Platform
- **Manipulators:** Two Universal Robots UR5e collaborative arms mounted symmetrically.
- **Dexterous Hands:** Tesollo DG-5F-S 20-DoF (or 15-DoF) anthropomorphic hands mounted vertically on custom ISO 9409-1-50-4-M6 adapter brackets.
- **Vision Suite:** Two wrist-mounted Intel RealSense D405 cameras with calibrated downward tilt (10°–20°), and one overhead Intel RealSense D415 camera for workspace scene coverage.

### 2.4 Simulation Digital Twin
- **NVIDIA Isaac Sim / Isaac Lab:** Realistic multi-contact physics powered by PhysX 5 at 200 Hz.
- **Synthetic Sensing:** Accurate rendering of RGB, depth, and segmentation masks matching physical camera intrinsic matrices.
