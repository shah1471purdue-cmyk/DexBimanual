# 04 — Electrical Architecture, Power & Wiring Fabrication Guide
**MARS Lab Bimanual Dexterous Robot Platform**  
*Purdue University*

---

## 1. Electrical Architecture Overview
The bimanual platform requires independent high-current DC power and deterministic, low-latency Fast Ethernet. The electrical system isolates the UR5e controller (48V internal) from the hand actuators (24V DC bus) and the vision sensors (USB 3.2 Gen 1).

```
 [120V AC Mains]
       |
       +----> [UR5e Control Box] ---------------> [UR5e Left & Right Arms]
       |
       +----> [Wanptek WPS3010H] (0-30V / 20A Bench Supply for Testing)
       |           OR
       +----> [Dual Mean Well LRS-400-24 SMPS] (Production Deployment)
                   |
                   | +24V DC Bus (16 AWG High-Flex Silicone Wire)
                   | Inline 15A Blade Fuses
                   v
       +-----------------------+-----------------------+
       |                                               |
       v                                               v
 [Left DG-5F-S Hand]                           [Right DG-5F-S Hand]
   • XT30U-F Power (Pin 1=24V, Pin 2=GND)        • XT30U-F Power (Pin 1=24V, Pin 2=GND)
   • USB-C Ethernet (100BASE-TX)                 • USB-C Ethernet (100BASE-TX)
       |                                               |
       | Dedicated USB-C to RJ45 Cables                | Dedicated USB-C to RJ45 Cables
       v                                               v
+-------------------------------------------------------------+
|           High-Speed Gigabit Ethernet Switch (Unmanaged)     |
+-------------------------------------------------------------+
       |
       | Cat6 Ethernet Patch (Gigabit NIC)
       v
+-------------------------------------------------------------+
|                 Workstation Host Controller                 |
|       - Isaac Sim Digital Twin (PhysX 200 Hz)               |
|       - Pinocchio / NLopt Retargeting Server (500 Hz)       |
|       - Zarr Demonstration Dataset Logger                   |
+-------------------------------------------------------------+
```

---

## 2. Power Specifications & Fabrication Guidelines

### 2.1 Power Supply Requirements
- **Nominal Operating Voltage:** $24.0\text{ V DC} \pm 0.5\text{ V}$.
- **Current Demand per Hand:**
  - Standby / Encoders Active: $0.8\text{ A}$ ($19.2\text{ W}$)
  - Normal Motion: $2.5\text{ A}$ to $4.0\text{ A}$ ($60\text{ W}$ to $96\text{ W}$)
  - Full Bimanual Pinch / Stall: Up to $10.0\text{ A}$ ($240\text{ W}$) peak transient per hand.
- **Power Supply Options:**
  - **Bench Prototyping:** Wanptek WPS3010H ($0\text{--}30\text{ V}, 0\text{--}20\text{ A}$, digital display with voltage/current limit clamps).
  - **Full Production Deployment:** Dual **Mean Well LRS-400-24** ($24\text{ V DC}, 16.7\text{ A}, 400\text{ W}$) switched-mode power supplies. Adjust output potentiometer trim pot ($+V\text{ ADJ}$) to **$24.10\text{ V DC}$** to offset cable IR drop.

### 2.2 XT30U-F Power Cable Assembly SOP
- **Wire Specification:** 16 AWG high-flex stranded silicone wire ($252 \times 0.08\text{ mm}$ tinned copper strands, rated for $600\text{ V}, 200^\circ\text{C}$).
- **Connector:** Amass XT30U-F (Female gold-plated brass sockets, nylon body).

```
    +-------------------+
    |  [ (1) ]   [ (2) ]|   (Front View - Female Receptacle on Hand Base)
    +-------------------+
        Pin 1: White Wire (+24V DC)
        Pin 2: Black Wire (System Ground / GND)
```

| Pin # | Wire Color | Signal Function | Target Specification |
|:---:|:---:|:---:|---|
| **Pin 1** | **White** | $+24\text{ V DC}$ | Regulated $+24.0\text{ V DC} \pm 5\%$ |
| **Pin 2** | **Black** | $\text{GND}$ | System Ground / Power Return ($0\text{ V}$) |

#### Soldering Instructions:
1. Strip $4.0\text{ mm}$ of silicone insulation.
2. Tin the wire strands with $60/40$ Rosin-Core solder.
3. Secure the XT30U connector in a vise. Solder at $360^\circ\text{C}$ for no more than 3 seconds per pin to avoid melting the nylon housing.
4. Cover joint with dual-wall adhesive-lined heatshrink tubing ($4.0\text{ mm}$ to $1.3\text{ mm}$ ratio).
5. Verify zero cross-continuity between Pin 1 and Pin 2 ($R > 10\text{ M}\Omega$).

---

## 3. Proprietary USB-C to Fast Ethernet Cable Fabrication

> [!CAUTION] DANGER OF MAINBOARD DESTRUCTION!
> The USB-C port on the DG-5F-S base carries **100BASE-TX Fast Ethernet signals**, NOT standard USB 3.0 or USB-PD power.
> **Never connect a laptop charger, phone charger, or standard USB hub to this port!**

```
       USB-C (HAND SIDE)                       RJ45 8P8C (SWITCH SIDE)
       
       Pin 1 & Pin 12 (TX+) -----------------> Pin 1: TX+ (White/Orange)
       Pin 4 (TX-) --------------------------> Pin 2: TX- (Orange)
       Pin 6 (RX+) --------------------------> Pin 3: RX+ (White/Green)
       Pin 7 (RX-) --------------------------> Pin 6: RX- (Green)
       Plug Outer Shell ---------------------> RJ45 Shield Casing (GND)
```

| USB-C Pin | RJ45 Pin (T568B) | Signal Name | Wire Color (T568B) | Function |
|:---:|:---:|:---:|:---:|---|
| **1, 12** | **1** | $\text{TX}+$ | White / Orange stripe | Differential Transmit (+) |
| **4** | **2** | $\text{TX}-$ | Solid Orange | Differential Transmit (-) |
| **6** | **3** | $\text{RX}+$ | White / Green stripe | Differential Receive (+) |
| **7** | **6** | $\text{RX}-$ | Solid Green | Differential Receive (-) |
| **Shell** | **Shield** | $\text{Shield}$ | Bare Drain Wire | High-frequency noise suppression |

---

## 4. DIP Switch Settings & Diagnostic LEDs

```
        ON
      +-----+
   1  | [ ] |   Switch 1: Operator Mode (Modbus-TCP)
   2  | [ ] |   Switch 2: Developer Mode (Raw Socket TCP/IP @ 500 Hz)
      +-----+
```

- **Set Switch 1 to OFF.**
- **Set Switch 2 to ON (Developer Mode).**
  - Developer Mode is mandatory for high-frequency control ($500\text{ Hz}$), real-time teleoperation via Apple Vision Pro, and Isaac Sim synchronization.

### LED Status Truth Table:

| LED Color | Pattern | Operating State | Corrective Action |
|---|---|---|---|
| **White** | **1 Short Blink** | Booted in Operator Mode (Modbus). | Normal for manual UI testing; switch to Switch 2 for teleop. |
| **White** | **2 Short Blinks** | Booted in Developer Mode (500 Hz). | Correct configuration for production research. |
| **Green** | **Solid ON** | TCP socket connected to host PC. | System ready for motion commands. |
| **Green** | **Blinking** | Powered ON; awaiting host socket connection. | Launch Python control script or check host static IP. |
| **Red** | **Rapid Blinking** | Error: Over-temperature ($\ge 70^\circ\text{C}$), stall, or timeout. | Cut 24V power immediately. Inspect for mechanical motor binding. |
