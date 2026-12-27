<div align="center">

# 🚀 Mission SKYWARD
**High-Power Single-Stage Model Rocket Design & Flight Simulation**

**`OpenRocket`** • **`Aerodynamics & Recovery`** • **`India Space Lab Internship`**

*Designed, simulated, and aerodynamically validated by **B Shri Subhiksha** (BGS Institute of Technology, Mandya)*  
*Roll No: `ISL-11004291`*

</div>

---

## 📊 Flight Telemetry Dashboard (`K1000T-P`)

| 🎯 Apogee | ⚡ Max Velocity | 🔥 Peak Acceleration | 🧭 Stability Margin | 🪂 Descent Rate | ⏱️ Total Flight Time |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **2,000 m** | **230 m/s** | **108 m/s²** | **2.3 cal** | **4.18 m/s** | **157 s** |
| *at 19.8 s* | *~Mach 0.67* | *~11 G* | *CP trails CG* | *Touchdown: 4.14 m/s* | *~2 min 37 s* |

---

## 🛠️ Vehicle Specifications

| Parameter | Value | Parameter | Value |
| :--- | :--- | :--- | :--- |
| **Rocket Name** | Skyward (Single-Stage) | **Motor Class** | K1000T-P (Plugged) |
| **Total Length** | 148 cm (1,480 mm) | **Burn Time** | 2.5 s (~1,100 N plateau) |
| **Body Diameter** | 9 cm (90 mm) | **Launch Rod / Angle** | 2 m @ 87° |
| **Total Mass (Loaded)** | 9.97 kg | **Simulated Wind** | 5 m/s |
| **Deployment Method** | Altimeter-based (Dual) | **Main Parachute** | Deployed @ 200 m (111 s) |

---

## ⚖️ Motor Trade-Off Comparison (`K1000T-P` vs `J350-P`)

| Metric | Primary: `K1000T-P` | Secondary: `J350-P` | Delta |
| :--- | :---: | :---: | :---: |
| **Apogee (Max Altitude)** | **2,000 m** | 286 m | `+1,714 m` |
| **Max Velocity** | **230 m/s** | 69.1 m/s | `+160.9 m/s` |
| **Max Acceleration** | **108 m/s²** | 91.1 m/s² | `+16.9 m/s²` |
| **Velocity Off Rod** | **20.9 m/s** | 17.3 m/s | `+3.6 m/s` |
| **Time to Apogee** | **19.8 s** | 8.18 s | `+11.62 s` |
| **Optimum Delay** | **17.4 s** | 6.49 s | `+10.91 s` |
| **Total Flight Time** | **157 s** | 47.9 s | `+109.1 s` |
| **Ground Hit Velocity** | **4.14 m/s** | 3.87 m/s | `+0.27 m/s` |
| **Mission Verdict** | ✅ **Selected** | ❌ Insufficient | *K-class required for 9.97 kg mass* |

---

## 🌬️ Aerodynamic Validation (Drag Force)

To verify that the OpenRocket simulation matches real-world physics, peak aerodynamic drag was cross-checked analytically:

> **D = ½ × ρ × v² × Cd × A**

| Variable | Value | Description |
| :---: | :--- | :--- |
| **ρ** | `1.225 kg/m³` | Standard sea-level air density |
| **v** | `227.39 m/s` | Max vertical velocity (from plot) |
| **Cd** | `0.588` | Coefficient of drag |
| **A** | `0.00636 m²` | Cross-sectional area (d = 9 cm) |
| **Calculated D** | **`118.43 N`** | Matches OpenRocket graph (**`~118.43 N`**) |

---

## 📈 Flight Profile Highlights

* **Initial Launch (0–1.5 s):** Stability starts at `0.85 cal` while guided by the 2 m launch rod, then climbs rapidly after liftoff.
* **Boost & Coast (2.5–16 s):** Steady stability margin between **`2.2–2.3 calibers`**, ensuring straight, controlled ascent.
* **Apogee & Drogue (19.8 s):** Peaks at **2,000 m** (`1.9 cal` stability) with drogue chute deployment for controlled descent.
* **Main Recovery (111 s):** Main parachute opens at **200 m**, flattening the descent curve to **`4.18 m/s`** for a safe landing at **157 s**.

---

## 📂 Repository Contents

* [`Mission_SKYWARD.pdf`](./Mission_SKYWARD.pdf) — Full simulation report with OpenRocket graphs, thrust curves, and 3D renders.
* *(Optional)* `assets/` — Extracted simulation screenshots & 3D visuals.

---

## 🔗 References
* [OpenRocket User Guide](https://openrocket.info/manual.pdf)
* [ThrustCurve.org](https://www.thrustcurve.org)
