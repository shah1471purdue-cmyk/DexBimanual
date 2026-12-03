# 07 — Data Collection Protocols & Policy Learning
**MARS Lab Bimanual Dexterous Robot Platform**  
*Purdue University*

---

## 1. Data Collection Protocol (SOP)

### 1.1 Step-by-Step Operator Procedure
```
[Pre-Flight System Check]
           |
           v
[Launch Teleoperation Shell Script]
           |
           v
[Put on Apple Vision Pro & Check Wi-Fi / Tracking]
           |
           v
[Depress MIDDLE Pedal -> Pass Start Gate]
           |
           v
[Execute Manipulation Task]
           |
     +-----+-----+
     |           |
     v           v
[SUCCESS]    [FAILURE / SLIP]
     |           |
     v           v
[RIGHT Pedal] [LEFT Pedal]
 (Save & Log) (Discard & Reset)
     |           |
     +-----+-----+
           |
           v
[Repeat Next Episode]
```

### 1.2 Execution Commands
To initiate single-hand practice data collection:
```bash
ENVIRONMENT=env_shape_insert \
TELEOP_OUTPUT_ROOT=outputs/practice \
bash scripts/teleop_single_hand_collection.sh
```

To initiate full bimanual data collection:
```bash
ENVIRONMENT=env_bimanual_packaging \
TELEOP_OUTPUT_ROOT=outputs/bimanual \
bash scripts/teleop_bimanual_collection.sh
```

---

## 2. Dataset Schema (Zarr Hierarchy)

Each demonstration session is recorded to disk as a chunked **Zarr archive** containing the following arrays:

```
session_YYYYMMDD_HHMMSS.zarr/
├── metadata/
│   ├── env_name: str
│   ├── operator_id: str
│   ├── camera_extrinsics: float32 [3, 4]
│   └── start_time: str
├── data/
│   ├── action: float32 [T, 50]         # 25-D per hand (End-effector pos + 6D rot + joints)
│   ├── qpos_robot: float32 [T, 52]     # UR5e (6x2) + Tesollo (20x2)
│   ├── qvel_robot: float32 [T, 52]     # Measured joint velocities
│   ├── wrist_left_rgb: uint8 [T, 480, 848, 3]
│   ├── wrist_left_depth: uint16 [T, 480, 848]
│   ├── wrist_right_rgb: uint8 [T, 480, 848, 3]
│   ├── wrist_right_depth: uint16 [T, 480, 848]
│   ├── overhead_rgb: uint8 [T, 720, 1280, 3]
│   ├── overhead_depth: uint16 [T, 720, 1280]
│   └── timestamp: float64 [T]
└── episode_ends: int64 [N_episodes]
```

---

## 3. Policy Training Architectures

### 3.1 Diffusion Policy
- **Model:** 1D Temporal Convolutional Residual UNet or Transformer Denoising Network.
- **Horizon ($T_p$):** 16 steps into the future; execution horizon $T_a = 8$.
- **Conditioning:** Observation horizon $T_{\text{obs}} = 2$ frames of concatenated wrist images (encoded via ResNet-18 / ViT) and proprioception states.

### 3.2 Action Chunking with Transformers (ACT)
- **Model:** Conditional VAE + Transformer Encoder-Decoder architecture.
- **Chunk Size:** $k = 50$ timesteps predicting continuous bimanual action trajectories.
- **Temporal Ensembling:** Exponential weighting across overlapping predictions to ensure smooth execution without jerk.

### 3.3 Evaluation & Metrics via Weights & Biases (WandB)
- Evaluation metric logged every 10 epochs:
  - **Task Success Rate (%):** Successful completion within $60\text{ s}$.
  - **Grasp Stability Index:** Variance in object 6D pose during lift.
  - **Execution Smoothness:** Mean joint acceleration norm $\int \|\ddot{\mathbf{q}}\|^2 dt$.
