# Guide 02 · Pneumatic Air Leak & Radial Runout (TIR) Troubleshooting

In fiber laser tube cutting, two field failures cause over 80% of unscheduled downtime and scrap: **rotating pneumatic pressure loss** (leading to tube slip or delayed jaw release) and **radial runout / concentricity drift** (causing misaligned opposite-face holes and bevel inaccuracies).

> **Website Companions:** [Laser Chuck Troubleshooting](https://www.venorsen.com/laser-chuck-troubleshooting.html) · [0.8 MPa Quality Inspection](https://www.venorsen.com/quality-inspection.html) · [Replacement & Spare Parts](https://www.venorsen.com/replacement-chucks.html)

---

## 1. Seal Architecture: Front Air Ring vs. Rear Rotary Union

Front hollow chucks and rear feeding chucks deliver compressed air through fundamentally different rotating interfaces:

| Chuck Type | Rotating Air Interface | Primary Dynamic Wear Element | Most Common Failure Trigger |
| :--- | :--- | :--- | :--- |
| **Hollow Front Chuck** (`VN-Q120/180/260FC/FD`, `VN-580FC`) | Large-diameter **radial rotating air ring** (sliding seal band around chuck OD/hub) + internal dual check valves | Elastomer/PTFE seal band, check-valve seats, cylinder piston O-rings | Fine metallic laser slag & conductive dust migrating into the seal groove; dry/unfiltered shop air |
| **Rear Feeding Chuck** (`VN-H120/180/260-K/KP`, `VN-560`) | Compact axial **multi-passage pneumatic rotary air union** mounted at the rear | High-speed lip seals / carbon-PTFE rotary union cartridge + bearing | Compressor moisture, oil emulsion sludge, or shaft runout overloading the rotary union bearings |

---

## 2. Quantitative Pressure-Decay & Leak Diagnostic Protocol

Before disassembling a chuck, isolate whether the leak is **static** (check valves / fittings / piston O-ring) or **dynamic** (rotary union / air-ring sliding seal).

### 2.1 Isothermal Pressure-Decay Benchmark

For a sealed internal pneumatic chamber of effective volume $V_{\text{eff}}$ (liters), the equivalent free-air leak rate $Q_{\text{FAD}}$ ($\text{L/min}$ at $P_{\text{atm}} \approx 0.1013\text{ MPa}$) during a pressure drop $\Delta P$ over interval $\Delta t$ (minutes) is:

$$Q_{\text{FAD}} = \frac{V_{\text{eff}}}{P_{\text{atm}}} \cdot \frac{\Delta P}{\Delta t}$$

**Factory baseline ([VENORSEN 0.8 MPa Inspection Standard](https://www.venorsen.com/quality-inspection.html)):**
Every new VENORSEN chuck is pressurized at **0.8 MPa (116 psi)** across clamp and release ports and held for **>= 15 minutes** with **zero observable gauge drop** across the air ring, rotary union, and piston seals.

### 2.2 Static vs. Dynamic Isolation Decision Tree

1. **Pressurize to 0.7–0.8 MPa** at a clean test gauge installed immediately upstream of the chuck inlet (or on the clamp port test tee).
2. **Close the upstream isolation ball valve** while the spindle is stationary (`0 rpm`) and observe for **15 minutes**:
   - **Gauge drops while stationary (`0 rpm`):**
     - Spray soapy leak-detector solution on push-in fittings (`8 mm` OD air tubing on 120–260 models), port plugs, and exhaust silencers.
     - Inspect internal pilot-operated **check valves** (which hold clamping pressure when air lines vent) and **cylinder piston lip/O-ring seals**.
   - **Holds steady at `0 rpm`, drops or hisses only while rotating (`60–150 rpm`):**
     - **Rear chuck:** Dynamic seals inside the **pneumatic rotary air union** are worn or scored by moisture/particulates. Replace the rotary air union cartridge or rebuild seal kit.
     - **Front hollow chuck:** Inspect the **radial air-ring sliding seal band** and housing wear track. Clean accumulated slag, verify FRL lubrication/filtration, and replace the seal band + check-valve kit.

### 2.3 Air-Prep Root Cause Check (5 µm FRL)

Unfiltered water and compressor rust rapidly abrade PTFE/elastomer dynamic seals at `143–150 rpm`. Always verify:
- **Filtration:** `5 µm` particulate filter + automatic bowl water drain upstream of the chuck solenoid.
- **Pressure regulation:** `0.2–0.9 MPa` per model rating (`0.3–0.9 MPa` on `VN-H260-K`/`VN-560`; `0.3–0.8 MPa` on `VN-580FC`).
- **Drain/vent lines:** Confirm the rotary union drain/weep port is unobstructed (never plug the weep hole—it alerts operators to primary seal wear before pressurized air enters bearings).

---

## 3. Radial Runout (TIR) & Concentricity Diagnostics

### 3.1 How Chuck Runout Translates to Laser Cut Error

If the workpiece axis is offset by radial eccentricity $e = \frac{\text{TIR}}{2}$ relative to the machine rotary center, cutting through-holes on opposite faces (0° vs. 180°) doubles the registration error:

$$\Delta_{\text{opposite-face}} = 2 \, e = \text{TIR}$$

For example, a `0.15 mm` TIR on a 120-series chuck creates up to `0.15 mm` misalignment between top and bottom bolt holes—exceeding tight automotive or furniture assembly tolerances.

### 3.2 Published Model-Tier Runout Benchmarks

| Model Group | Published Rotational Accuracy (Max TIR) | Published Repeatability (Max) |
| :--- | :--- | :--- |
| `VN-Q120FD` / `VN-Q120FD-L` | `<= 0.05 mm` | Pending confirmation *(test conditions)* |
| `VN-Q260FC` | `<= 0.05 mm` | `<= 0.05 mm` |
| `VN-Q120FC/-L/-S`, `VN-Q180FC/-L/-S` | Pending confirmation *(accuracy test conditions)* | Pending confirmation *(accuracy test conditions)* |
| `VN-H120-K` / `-KP`, `VN-H180-K`, `VN-H260-K` | `<= 0.10 mm` | Pending confirmation *(method/units)* |
| `VN-560` | `<= 0.30 mm` | `<= 0.30 mm` |
| `VN-580FC` | `<= 0.35 mm` | `<= 0.15 mm` |

*(Standard VENORSEN factory inspection targets `<= 0.02–0.05 mm` TIR near the jaw face on 120–260 front units using a precision ground test mandrel.)*

### 3.3 Five-Step Runout Root-Cause Audit

1. **Test on a ground mandrel (not raw mill tube):** Raw welded or extruded tubing has ovality and seam weld variation (`±0.15–0.40 mm`) that masks true chuck accuracy. Clamp a precision ground steel bar (`Ø30–Ø60 mm`) and sweep a `0.001 mm` or `0.01 mm` dial indicator within `20–50 mm` of the jaw face while rotating slowly by hand.
2. **Measure jaw-step & slag buildup:** Metallic cutting spatter packs behind jaw serrations and T-slot guides, preventing one jaw from seating synchronously. Disassemble top jaws, stone/clean mounting faces, and blow out internal gear teeth.
3. **Check base mounting bolts & locating spigot:** Loose bed bolts or crushed dowel pins tilt the chuck housing. Verify star-pattern torque and spigot clearance ([Installation Guide](https://www.venorsen.com/installation.html)).
4. **Separate chuck TIR from reducer backlash:** Lock the chuck housing ring gear and test angular play at the servo/planetary reducer pinion. Excessive angular backlash $\Delta \theta_{\text{backlash}}$ produces tangential error on square tube corners:
   $$\Delta_{\text{corner}} = r_{\text{corner}} \cdot \Delta \theta_{\text{backlash}}$$
5. **Verify front-to-rear coaxial centerline:** Even a zero-TIR front chuck will bend or walk a long bar if the rear chuck center height differs by `> 0.2 mm`.

---

## 4. Rebuild vs. Full Drop-In Replacement Matrix

| Symptom & Measured Finding | Recommended Action | Typical Scope |
| :--- | :--- | :--- |
| Runout within spec; air leaks only while spinning | **Rebuild seals / replace rotary union** | Rear rotary air union cartridge or front air-ring seal band + check valves |
| Jaw serrations worn or tube slips at 0.7 MPa; bearings smooth | **Replace top jaw sets / spacers** | Hardened serrated jaws or wide soft inserts (MOQ 1 set) |
| Runout exceeds limit after cleaning; detectable radial play in cross-roller bearing | **Full drop-in replacement chuck** | Standard replacement unit or custom transition flange |
| Housing collision / crash damage or cracked ring gear | **Full drop-in replacement chuck** | Pre-shipment 0.8 MPa & TIR video verified before dispatch |

Need a replacement rotary union, seal rebuild kit, or drop-in chuck match? Send nameplate/port photos to [sales@venorsen.com](mailto:sales@venorsen.com) or WhatsApp [+86 19305748261](https://wa.me/8619305748261). See [Terms & 12-Month Warranty](https://www.venorsen.com/terms.html) for warranty scope and spare-parts coverage.
