# 08 — Safety Protocols, Maintenance & Troubleshooting
**MARS Lab Bimanual Dexterous Robot Platform**  
*Purdue University*

---

## 1. Safety Protocols

### 1.1 Physical Zone Separation
- Maintain a minimum safety perimeter of **1.5 meters** around the dual UR5e arms when high-voltage power supplies or robotic motors are enabled.
- The emergency stop (E-stop) mushroom buttons for both UR5e arms and the DC hand power bus must be positioned immediately adjacent to the human operator and the spotter.

### 1.2 Thermal & Stall Torque Safeguards
- The micro DC gearmotors in the Tesollo DG-5F-S hand have a continuous rated torque of $0.11\text{ Nm}$ and a peak stall torque of $0.65\text{ Nm}$.
- **Never command the hand to sustain maximum stall torque for more than 3 continuous seconds.** Prolonged stall leads to irreversible thermal demagnetization, winding insulation breakdown, and nylon gear stripping.
- If motor casing temperature exceeds $65^\circ\text{C}$, cease operations immediately and allow 15 minutes of convective cooling.

---

## 2. Preventive Maintenance Schedule

| Interval | Inspection Item | Procedure & Acceptance Criteria |
|---|---|---|
| **Daily (Pre-Run)** | Cable Integrity & Routing | Inspect wrist USB-C and XT30 cables for kinking or fraying. Verify strain relief clamps are tight. |
| **Daily (Pre-Run)** | Screw Tightness | Verify M6 flange screws and M3 cradle screws are torqued. No tactile play in adapter assembly. |
| **Weekly** | Silicone Fingertip Wear | Check silicone pad surfaces for tearing or oil accumulation. Clean with 70% isopropanol wipes. |
| **Monthly** | Encoder Repeatability | Run automated zero-calibration script; verify joint position repeatability is within $\pm 0.15^\circ$. |
| **Quarterly** | Firmware & Driver Updates | Verify host controller ROS/Isaac drivers and Tesollo SDK packages are synchronized. |

---

## 3. Comprehensive Troubleshooting Guide

| Symptom / Error | Probable Cause | Corrective Action |
|---|---|---|
| **"headset not reachable" in terminal** | Apple Vision Pro dropped Wi-Fi or streaming port 8080/8081 is firewalled. | 1. Ensure headset is connected to the dedicated 5 GHz lab router.<br>2. Restart tracking client on Vision Pro.<br>3. Check `ping <HEADSET_IP>` from host PC. |
| **Robot does not move; Start Gate fails** | Hands outside tracking frustum or operator hands moving too fast during start gate check. | Hold hands open, palms facing, motionless between chest and eye level. Press MIDDLE pedal again. |
| **Arm halts with Red Banner alert** | Commanded trajectory breached velocity/acceleration limits or approached workspace singularity. | Slowly return human hands back to robot's physical configuration. Press LEFT pedal to discard and reset. |
| **DG-5F-S Hand Red LED rapidly blinking** | Communication packet timeout, DC bus undervoltage, or encoder initialization fault. | 1. Power cycle the 24V DC supply.<br>2. Verify DIP Switch 2 is ON for Developer Mode.<br>3. Ensure custom USB-C to RJ45 cable is firmly seated. |
| **USB camera stream crashes (D405)** | Host USB 3.0 controller bandwidth saturation or power sag. | Connect each D405 to a separate physical USB host controller root hub (do not use unpowered hubs). |
| **"SETTINGS CHECK FAILED" at session exit** | Frame drops or mismatched sample rates between arm states and camera images. | Discard dataset session. Check CPU/GPU utilization (`htop`, `nvidia-smi`). Ensure no other background simulations are active. |
