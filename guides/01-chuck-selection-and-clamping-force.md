# Guide 01 · Laser Chuck Selection, Clamping Force & Thin-Wall Mechanics

Selecting pneumatic chucks for a fiber laser tube cutting machine requires matching **geometric clear capacity**, **axial/rotational gripping torque**, **centrifugal jaw loss at operating RPM**, **servo-reducer inertia**, and **thin-wall radial deformation limits** across both the front and rear chucks.

> **Interactive Companion:** [VENORSEN Size Selector & Selection Guide](https://www.venorsen.com/selection-guide.html) · [Master Specification Chart](https://www.venorsen.com/chuck-specification-chart.html)

---

## 1. Frame Series vs. Actual Tube Capacity

A VENORSEN series number (`120`, `180`, `260`, `560/580`) identifies the frame class—not always the exact upper diameter bound:

| Series | Front Chuck Options | Rear Chuck Options | Round OD / Clear Opening | Square AF / Opening | Typical Industry Segment |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **120** | [VN-Q120FC](https://www.venorsen.com/products/vn-q120fc.html), [VN-Q120FC-L](https://www.venorsen.com/products/vn-q120fc-l.html), [VN-Q120FC-S](https://www.venorsen.com/products/vn-q120fc-s.html), [VN-Q120FD](https://www.venorsen.com/products/vn-q120fd.html), [VN-Q120FD-L](https://www.venorsen.com/products/vn-q120fd-l.html) | [VN-H120-K](https://www.venorsen.com/products/vn-h120-k.html), [VN-H120-KP](https://www.venorsen.com/products/vn-h120-kp.html) (0° / 180°) | 5–120 mm | 5–120 mm | [Thin-wall furniture & fitness tubes](https://www.venorsen.com/application-thin-wall-furniture-tubes.html) |
| **180** | [VN-Q180FC](https://www.venorsen.com/products/vn-q180fc.html), [VN-Q180FC-L](https://www.venorsen.com/products/vn-q180fc-l.html), [VN-Q180FC-S](https://www.venorsen.com/products/vn-q180fc-s.html) | [VN-H180-K](https://www.venorsen.com/products/vn-h180-k.html) (0° / 180°) | 5–190 mm (front, -L min 10 mm); 5–180 mm (rear) | 5–190 mm (front, -L min 10 mm); 5–180 mm (rear) | [Automotive exhaust & chassis tubes](https://www.venorsen.com/application-automotive-exhaust-tubes.html) |
| **260** | [VN-Q260FC](https://www.venorsen.com/products/vn-q260fc.html) *(also [VN-Q260FC-L](https://www.venorsen.com/products/vn-q260fc-l.html), [VN-Q260FC-S](https://www.venorsen.com/products/vn-q260fc-s.html) — specs Pending confirmation)* | [VN-H260-K](https://www.venorsen.com/products/vn-h260-k.html) (0° / 180°) | 10–260 mm (front); rear intervals up to 245 mm ID | 10–250 mm (front) | [Industrial frames & solar structures](https://www.venorsen.com/application-industrial-frames-solar.html) |
| **560 / 580** | [VN-580FC](https://www.venorsen.com/products/vn-580fc.html) | [VN-560](https://www.venorsen.com/products/vn-560.html) | Ø590 mm bore (580FC); 30–560 mm multi-setup (560) | 570 × 570 mm bore (580FC) | [Heavy structural steel pipes & beams](https://www.venorsen.com/application-heavy-structural-steel-pipes.html) |

### Rectangular & Structural Profile Diagonal Check

For rectangular tubing of outer width $W$ and height $H$ (or H-beams/channels), the circumscribed diagonal must clear the chuck bore and fit within the stroke envelope:

$$D_{\text{diag}} = \sqrt{W^2 + H^2}$$

Verify that $D_{\text{diag}} \le D_{\text{bore,clear}}$ and confirm jaw-face contact geometry against the installation drawing PDF before final sign-off.

---

## 2. Pneumatic Clamping Force & Pressure Scaling

All VENORSEN datasheet clamping forces are rated at **0.7 MPa (7 bar / 101.5 psi)** supply pressure with a **±10%** manufacturing/seal-friction tolerance. Because internal pneumatic cylinder piston area $A_{\text{piston}}$ and mechanical leverage ratio $\eta_{\text{mech}}$ are fixed for a given chuck body, single-jaw force scales approximately linearly with regulated gauge pressure $P$ inside the permissible operating band:

$$F_{\text{jaw}}(P) \approx F_{\text{rated},0.7} \times \left(\frac{P}{0.7\text{ MPa}}\right)$$

- **Minimum operating pressure:** `0.2 MPa` for 120-series (`VN-Q120FC/-L/-S`, `VN-Q120FD/-L`, `VN-H120-K`, `VN-H120-KP`), 180-series (`VN-Q180FC/-L/-S`, `VN-H180-K`), and `VN-Q260FC`; `0.3 MPa` for `VN-H260-K`, `VN-560`, and `VN-580FC`.
- **Maximum operating pressure:** `0.9 MPa` for 120–260 series and `VN-560`; `0.8 MPa` for `VN-580FC`.
- **VN-560 confirmed baseline:** Theoretical clamping force per jaw is **11.7 kN ±10% at 0.7 MPa**.

### Rated Force Reference at 0.7 MPa

| Model Group | Published Force Metric @ 0.7 MPa | Scaled Force @ 0.3 MPa (Thin-Wall) | Scaled Force @ 0.8 MPa (Heavy-Wall) |
| :--- | :--- | :--- | :--- |
| `VN-Q120FD` / `VN-Q120FD-L` | 1.0 kN/jaw (±10% thrust) | ~0.43 kN/jaw | ~1.14 kN/jaw |
| `VN-Q120FC` / `-L` / `-S` | 1.1 kN/jaw (±10% thrust) | ~0.47 kN/jaw | ~1.26 kN/jaw |
| `VN-Q180FC` / `-L` / `-S` | 1.45 kN/jaw (±10% thrust) | ~0.62 kN/jaw | ~1.66 kN/jaw |
| `VN-Q260FC` | 3.45 kN/jaw (±10% thrust) | ~1.48 kN/jaw | ~3.94 kN/jaw |
| `VN-H120-K` / `-KP` | 0.75 kN (±10% workpiece force) | ~0.32 kN | ~0.86 kN |
| `VN-H180-K` | 0.8 kN (±10% workpiece force) | ~0.34 kN | ~0.91 kN |
| `VN-H260-K` | 1.4 kN (±10% workpiece force) | ~0.60 kN | ~1.60 kN |
| `VN-560` | **11.7 kN/jaw (±10% theoretical)** | ~5.01 kN/jaw | ~13.37 kN/jaw |
| `VN-580FC` | 1,850 kgf/jaw (~18.14 kN/jaw upward lift) | ~7.78 kN/jaw | ~20.74 kN/jaw *(max 0.8 MPa)* |

---

## 3. Centrifugal Loss, Rotational Torque & Axial Slip Safety

### 3.1 Dynamic Centrifugal Loss at High RPM

During high-speed rotation on 120/180/260 chucks (`107–150 rpm`), centrifugal force pulls each moving jaw and top-jaw block outward:

$$\omega = \frac{2 \pi N}{60}$$

$$\Delta F_{\text{centrifugal}} = m_{\text{jaw}} \cdot r_{\text{cg}} \cdot \omega^2$$

Effective dynamic gripping force per jaw under external clamping becomes:

$$F_{\text{jaw,eff}}(N, P) = F_{\text{jaw}}(P) - \Delta F_{\text{centrifugal}}$$

At `150 rpm` ($\omega \approx 15.71\text{ rad/s}$), a `1.5 kg` jaw assembly at $r_{\text{cg}} = 0.12\text{ m}$ loses only $\Delta F_{\text{centrifugal}} \approx 44\text{ N}$ (~4% of a 1.1 kN jaw), which is why **do not exceed the rated speed** (`143 rpm` for 120/180 front, `107 rpm` for `VN-Q260FC`, `150 rpm` for `H120/H180` rear, `142 rpm` for `H260` rear, `30 rpm` for `560/580`): centrifugal loss grows with $N^2$.

### 3.2 Rotational Torque & Axial Feed Slip Check

Because laser cutting is a non-contact thermal process, the primary mechanical loads on the jaws come from **angular acceleration** ($\alpha$) of heavy stock, **axial feed acceleration** ($a_{\text{axial}}$), and any **out-of-balance tube whip**:

$$T_{\text{hold}} = 4 \cdot \mu_{\theta} \cdot F_{\text{jaw,eff}} \cdot r_{\text{contact}} \ge S_{\text{f}} \cdot J_{\text{tube}} \cdot \alpha$$

$$F_{\text{axial,hold}} = 4 \cdot \mu_{\text{axial}} \cdot F_{\text{jaw,eff}} \ge S_{\text{f}} \cdot m_{\text{tube}} \cdot a_{\text{axial}}$$

Where:
- $\mu_{\theta}, \mu_{\text{axial}} \approx 0.15\text{–}0.25$ for serrated hardened steel jaws on mill-finish carbon steel (lower ~0.12–0.15 on smooth oiled stainless or wide flat soft jaws).
- $S_{\text{f}} \ge 1.5\text{–}2.0$ recommended safety factor against micro-slippage during rapid corner indexing.

---

## 4. Thin-Wall Tube Ovalization & 4-Jaw vs. 2-Jaw Mechanics

Why do fiber laser tube cutters standardize on **4-jaw self-centering pneumatic chucks** rather than 2-jaw clamps? Compare the peak circular-ring bending moment under radial jaw loads (Roark's circular ring formulas):

- **2-jaw opposing load ($F$ on 2 points, 180° apart):**
  $$M_{\max,\text{2-jaw}} = \frac{F \cdot R}{\pi} \approx 0.3183 \, F R$$
- **4-jaw symmetric load ($F$ on 4 points, 90° apart):**
  $$M_{\max,\text{4-jaw}} = F \cdot R \left(\frac{1}{\pi} - \frac{1}{2}\left(1 - \frac{1}{\sqrt{2}}\right)\right) \approx 0.1366 \, F R$$

At identical total clamping force per contact, **4-jaw distribution lowers peak wall bending moment by ~57%** (over 2.3× reduction) and cuts radial ovalization $\delta$ dramatically:

$$\delta_{\text{4-jaw}} \approx 0.0156 \, \frac{F_{\text{jaw}} \, R^3}{E \, I_{\text{wall}}}, \qquad I_{\text{wall}} = \frac{b_{\text{jaw}} \, t^3}{12}$$

Where $R$ is mean tube radius, $t$ is wall thickness, $b_{\text{jaw}}$ is axial jaw contact width, and $E$ is Young's modulus ($\approx 200\text{ GPa}$ for steel/stainless, $\approx 69\text{ GPa}$ for aluminum).

**Practical engineering takeaway (verified example):**
For a **Ø50 mm × 1.0 mm** stainless furniture tube ($R = 24.5\text{ mm}$) clamped on `VN-Q120FC`:
- Dropping FRL pressure from `0.7 MPa` (`1.1 kN/jaw`) to `0.25 MPa` (`~0.39 kN/jaw`) reduces radial deflection $\delta$ by **64%**.
- Doubling jaw contact width $b_{\text{jaw}}$ via wide/V-contoured soft inserts doubles $I_{\text{wall}}$ and halves $\delta$ again—preventing ovalization before cutting holes.

See also: [4-Jaw vs. 2-Jaw Pneumatic Laser Chucks](https://www.venorsen.com/4-jaw-vs-2-jaw-laser-chucks.html) and [Pneumatic vs. Electric Chucks](https://www.venorsen.com/pneumatic-vs-electric-laser-chucks.html).

---

## 5. Rotational Inertia & Planetary Reducer Matching

When sizing a servo motor and planetary reducer (`1:3`, `1:4`, `1:6`, or `1:7` gear pair ratio), include both the chuck's own rotational inertia ($J_{\text{chuck}}$) and the maximum workpiece inertia ($J_{\text{tube}}$):

$$J_{\text{tube}} = \frac{1}{2} \, m_{\text{tube}} \, \left(R_{\text{o}}^2 + R_{\text{i}}^2\right)$$

$$J_{\text{reflected}} = \frac{J_{\text{chuck}} + J_{\text{tube}}}{i^2}$$

- **120 / 180 series front chucks:** $J_{\text{chuck}} = 1.40\text{–}3.90\text{ kg}\cdot\text{m}^2$ (±5%), internal gear pair `1:3`.
- **VN-Q260FC:** $J_{\text{chuck}} = 6.0\text{ kg}\cdot\text{m}^2$ (±5%), internal gear pair `1:4`.
- **Rear K/KP chucks (120–260):** $J_{\text{chuck}} = 0.085\text{–}0.51\text{ kg}\cdot\text{m}^2$ (±5%), gear pair `1:3` or `1:4`.
- **Heavy-duty pair (`VN-560` / `VN-580FC`):** $J_{\text{560}} = 12\text{ kg}\cdot\text{m}^2$ (`1:7`); $J_{\text{580FC}} = 165\text{ kg}\cdot\text{m}^2$ (`1:6`).

---

## 6. Front & Rear Pairing, Zero-Tail (`-L`), and Internal Expansion (`ID`)

### 6.1 Standard vs. Zero-Tail (`-L`) vs. Double-Sided (`-S`) Front Chucks

- **Standard (`VN-Q120FC`, `VN-Q120FD`, `VN-Q180FC`, `VN-Q260FC`, `VN-580FC`):** General-purpose front spindle holding beside the cutting head.
- **Zero-Tail (`-L`: `VN-Q120FC-L`, `VN-Q120FD-L`, `VN-Q180FC-L`, `VN-Q260FC-L`):** Forward-shifted jaw plane allows the rear chuck to approach or pass close to the cutting zone, minimizing raw bar remnant ([Zero-Tail Laser Chucks](https://www.venorsen.com/zero-tail-chucks.html)).
- **Double-Sided (`-S`: `VN-Q120FC-S`, `VN-Q180FC-S`, `VN-Q260FC-S`):** Dual-plane clamping inside one front housing for improved stability on heavy or slightly bowed profiles.

*(Note: Dimensional, pressure, stroke, speed, force, and mass figures for `VN-Q260FC-L` and `VN-Q260FC-S` are **Pending confirmation**; 3D STEP reference files are published for layout review.)*

### 6.2 Rear Chuck Discrete Clamping Intervals (External OD vs. Internal ID)

Rear K/KP chucks support two distinct gripping modes ([External Clamping vs. Internal Expansion](https://www.venorsen.com/external-vs-internal-clamping.html)):
- **External clamping (OD / outside AF):** Jaws close onto the outer surface.
- **Internal expansion (ID / inside AF):** Jaws expand inside the bore of large tubes, where:

$$\text{ID} = \text{OD} - 2t$$

Each jaw/spacer row below is a **discrete working interval** (do not treat combined figures as a single continuous stroke):

| Rear Model | Jaw / Spacer Setup | External Clamping (Outside Size) | Internal Expansion (Inside Size) |
| :--- | :--- | :--- | :--- |
| [VN-H120-K](https://www.venorsen.com/products/vn-h120-k.html) | Spacer 1 / Spacer 2 | 5–40 mm / 45–80 mm | 80–120 mm / 80–120 mm |
| [VN-H120-KP](https://www.venorsen.com/products/vn-h120-kp.html) | Jaw set 1 / 2 / 3 | 5–41 mm* / 17–55 mm / 46–84 mm | 82–120 mm |
| [VN-H180-K](https://www.venorsen.com/products/vn-h180-k.html) | Jaw set 1 / Jaw set 2 | 5–60 mm / 65–120 mm | 125–180 mm |
| [VN-H260-K](https://www.venorsen.com/products/vn-h260-k.html) | Spacer 1 / Spacer 2 / Exp. spacer 1 | 10–85 mm / 90–165 mm / 90–165 mm | 170–245 mm / On request / 165–210 mm |
| [VN-560](https://www.venorsen.com/products/vn-560.html) | Multi-setup barrel rear | 30–560 mm round overall (configured per jaw set & mounting position) | Configured per pipe profile & wall |

*\*VN-H120-KP Jaw set 1 minimum is 5 mm per current English datasheet (original diagram shows 3 mm; pending final confirmation).*

---

## 7. Quick Selection Checklist Before RFQ

1. Tube cross-section(s): round OD, square AF, rectangular $W \times H$, or structural beam profile.
2. Wall thickness range ($t_{\min}$ to $t_{\max}$) and material grade (carbon steel, stainless, aluminum).
3. Maximum bar length and single-tube weight ($m_{\text{tube}}$).
4. Target machine layout: 2-chuck or 3-chuck, zero-tail remnant goal, and rear `0°` or `180°` drive side.

Submit parameters at [https://www.venorsen.com/inquiry.html](https://www.venorsen.com/inquiry.html) or email [sales@venorsen.com](mailto:sales@venorsen.com).
