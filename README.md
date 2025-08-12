# Robot-Arm-Torque-Sizing

# Week 6 – Day 2: Robot Arm Torque Sizing

## 1) Problem Statement
We have a 3-DOF planar robot arm (shoulder–elbow–wrist) with the following link lengths (measured from the slide):
  Link 1 (base to joint 2): **15 cm**
  Link 2 (joint 2 to joint 3): **10 cm**
  Link 3 (joint 3 to gripper): **4 cm**

We must compute the torque required at each joint to hold a payload at the gripper in the worst case (arm fully horizontal). Then we decide if the selected servos can lift:
  Scenario A: **1 kg payload**
  Scenario B: **2 kg payload** (possibly using gear reduction)

> Assumption: We **ignore link/self weights** (as is typical for this basic sizing task). Including them increases required torque.

Gravity constant: **g = 9.81 m/s²**  
Unit conversions:  
  1 N·m = **10.197 kg·cm** (approx)
  cm → m: divide by 100

## 2) Geometry (distance from each joint to payload)
  Joint 3 → payload: **d3 = 0.04 m**
  Joint 2 → payload: **d2 = (10 + 4) cm = 14 cm = 0.14 m**
  Joint 1 → payload: **d1 = (15 + 10 + 4) cm = 29 cm = 0.29 m**

Worst-case posture: arm horizontal → maximum torque.

## 3) Formula
Torque at a joint due to payload:
\[
\tau = F \times d,\quad F = m \cdot g
\]

Where:
  \(\tau\) in N·m
  \(F\) in N
  \(d\) in m

## 4) Calculations

## Scenario A — Payload = 1.0 kg
Force: \(F = 1.0 \times 9.81 = 9.81\) N

 **Joint 3**
  \(\tau_3 = 9.81 \times 0.04 = 0.392\) N·m  
   **3.996 ≈ 4.0 kg·cm**

  **Joint 2**
  \(\tau_2 = 9.81 \times 0.14 = 1.3734\) N·m  
   **14.01 ≈ 14.0 kg·cm**

  **Joint 1**
  \(\tau_1 = 9.81 \times 0.29 = 2.8449\) N·m  
   **29.01 ≈ 29.0 kg·cm**
  
## Scenario B — Payload = 2.0 kg
Force: \(F = 2.0 \times 9.81 = 19.62\) N
  
**Joint 3**
  \(\tau_3 = 19.62 \times 0.04 = 0.784\) N·m  
  **7.99 ≈ 8.0 kg·cm**

 **Joint 2**
  \(\tau_2 = 19.62 \times 0.14 = 2.7468\) N·m  
  **28.02 ≈ 28.0 kg·cm**

  **Joint 1**
  \(\tau_1 = 19.62 \times 0.29 = 5.6898\) N·m  
  **58.02 ≈ 58.0 kg·cm**

## 5) Results Summary (Required torque, payload only)

| Joint | Distance to payload | 1 kg required | 2 kg required |
|------:|---------------------|---------------|---------------|
| J3    | 0.04 m              | ~4.0 kg·cm    | ~8.0 kg·cm    |
| J2    | 0.14 m              | ~14.0 kg·cm   | ~28.0 kg·cm   |
| J1    | 0.29 m              | ~29.0 kg·cm   | ~58.0 kg·cm   |

> **Safety margin:** always size actuators with ≥ 1.5–2.0× margin to account for link weights, dynamic motion, and friction.

Suggested **minimum target ratings** (including ~2× safety):
  For **1 kg**:  
  J1 ≥ **60 kg·cm**, J2 ≥ **30 kg·cm**, J3 ≥ **10 kg·cm**
  For **2 kg**:  
  J1 ≥ **120 kg·cm**, J2 ≥ **60 kg·cm**, J3 ≥ **20 kg·cm**

## 6) Can typical hobby servos lift it?
  Small plastic micro servos (e.g., ~2 kg·cm) → **No** (even for J3 with 1 kg they are under-rated).
  Mid-range metal-gear servos (~9–11 kg·cm) → can be ok for **J3 with 1 kg** only. Not enough for J2/J1.
  High-torque servos (~20–35 kg·cm) → can work for **J2/J3 with 1 kg** and maybe **J2 with 2 kg** if margin is low, but **J1 still needs ~60+ kg·cm** for 1 kg with margin.

**Conclusion:**  
  For **1 kg**: pick **~60 kg·cm** class at J1, **~30 kg·cm** at J2, **~10–15 kg·cm** at J3.  
  For **2 kg** without heavy gearboxes: you’ll likely need **very high-torque servos** or **gearing** at least on J1 and J2.

## 7) Using a Gearbox (if servo torque is lower)
Effective output torque = Servo torque × Gear ratio × Efficiency

Rearranged for sizing:
\[
\text{Required servo torque} \le \frac{\text{Required joint torque}}{\text{Gear ratio} \times \eta}
\]
Typical efficiency \(\eta\): 0.75–0.85 (assume **0.8**).

**Example (J2, 1 kg case):** Required ≈ 14 kg·cm.  
If you only have a 10 kg·cm servo and use **3:1 gears** with \(\eta=0.8\):  
Effective = \(10 \times 3 \times 0.8 = 24\) kg·cm → **OK** with margin.  
Trade-off: speed is divided by the gear ratio (slower), and backlash may increase.

**Example (J1, 2 kg case):** Required ≈ 58 kg·cm (no margin).  
With a **20 kg·cm** servo and **4:1 gears**, \(\eta=0.8\):  
Effective = \(20 \times 4 \times 0.8 = 64\) kg·cm → barely OK **without** 2× margin; for real use, aim higher (e.g., 5–6:1 or a stronger servo).

## 8) Final Recommendations

**If the goal is 1 kg payload (preferred for student build):**
  J1: choose **≥ 60 kg·cm** servo (or 20–25 kg·cm + ~3:1 gearbox)
  J2: choose **≥ 30 kg·cm** servo (or 10–15 kg·cm + ~3:1 gearbox)
  J3: choose **≥ 10–15 kg·cm** servo (direct drive is fine)

**If you must lift 2 kg:**
  J1: **≥ 120 kg·cm** (or ~35 kg·cm + 4–5:1 gearbox)
  J2: **≥ 60 kg·cm** (or ~20–25 kg·cm + 3–4:1 gearbox)
  J3: **≥ 20 kg·cm** (or ~10 kg·cm + 2–3:1 gearbox)
  
Add **counterweights** or **springs** if possible to reduce required torque at J1/J2.

## 9) What to submit on GitHub
1. **README.md** (this document).  
2. A simple spreadsheet or short code (optional) that recomputes torques for any payload/length.  
3. A short note on the chosen servo models or gear ratios and why (e.g., availability, cost, weight, speed).
   
## 10) Notes & Limitations
  Ignored link/servo masses → real design needs extra margin.  
  Static analysis only (holding). Dynamic motions require higher torque.  
  Arm posture assumed horizontal (worst case for gravity load).  
  For precise builds, include gripper mass and center-of-mass of each link.
