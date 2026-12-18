# Guide 03 · Aftermarket Replacement Measurement & Commissioning Checklist

When retrofitting a worn pneumatic laser chuck—or commissioning a matched front/rear pair on an OEM tube-cutting bed—accurate interface measurement eliminates adapter machining delays and coaxial alignment errors.

> **Website Companions:** [Measure Existing Chuck for Replacement](https://www.venorsen.com/measure-existing-laser-chuck-replacement.html) · [Installation & Maintenance](https://www.venorsen.com/installation.html) · [0° vs 180° Rear Mounting](https://www.venorsen.com/rear-chuck-mounting.html)

---

## 1. Six-Point Shop-Floor Measurement Protocol

Record these six items (plus smartphone photos) before ordering a drop-in replacement or custom transition flange:

| Step | Parameter to Measure | Engineering Tolerance / Why It Matters |
| :---: | :--- | :--- |
| **01** | **Chuck Position & Tube Envelope** | Specify front, middle support, or rear feeding chuck, plus min/max round OD, square AF, and wall thickness. |
| **02** | **Spindle Center Height ($H_{\text{c}}$)** | Distance from bed mounting baseplate to true bore centerline (e.g., `235 mm` on 120-series front, `280 mm` on 180-series front, `300 mm` on `VN-560`, `610 mm` on `VN-580FC`). Critical for front-to-rear coaxiality. |
| **03** | **Bed Mounting Footprint** | Center-to-center bolt spacing (`Length × Width`), bolt diameter, and locating keyway/dowel slot dimensions. |
| **04** | **Planetary Reducer & Gear / Flange Interface** | Servo/reducer brand, frame size (e.g., `90 / 120 / 140 / 200` flange), bolt circle diameter (PCD), pilot spigot bore, and pinion module/tooth count. |
| **05** | **Rear Drive Orientation (`0°` vs. `180°`)** | Stand facing the chuck face and verify whether the drive reducer sits on the **left** or **right** side of the bed. |
| **06** | **Pneumatic Ports & Photos** | Count air inlets, note thread type and tubing OD (`8 mm` on 120–260 series), and snap clear front/rear/nameplate photos. |

---

## 2. Coaxial Centerline & Bed Alignment Math

Even small height or lateral offsets between the front and rear chucks induce cyclic bending stress on the clamped tube and overload the cross-roller bearings during rotation.

### 2.1 Coaxial Offset Error Budget

If the front chuck centerline and rear chuck centerline differ radially by $\Delta r = \sqrt{\Delta x^2 + \Delta y^2}$ over a chuck-to-chuck span $L_{\text{span}}$, the induced angular misalignment is:

$$\theta_{\text{align}} \approx \arctan\!\left(\frac{\Delta r}{L_{\text{span}}}\right)$$

For a rigid thick-wall pipe clamped at both ends, the transverse reaction load grows rapidly as $L_{\text{span}}$ shortens toward the end of a bar (zero-tail approach):

$$F_{\text{side}} \propto \frac{E \, I_{\text{tube}} \, \Delta r}{L_{\text{span}}^3}$$

Notice the **$1 / L_{\text{span}}^3$ sensitivity**: a `0.3 mm` center-height mismatch that feels harmless on a `6,000 mm` full bar creates **8× higher side load** when the rear chuck approaches `3,000 mm` and **216× higher side load** at `1,000 mm`! Always shim or match center height $H_{\text{c}}$ accurately before tightening final bed bolts.

### 2.2 Star-Pattern Mounting & Ground Mandrel Sweep

1. Stone and wipe all bed pads, transition flange faces, and locating spigots free of paint, burrs, and dried threadlocker.
2. Torque hold-down bolts evenly in an alternating cross/star sequence to prevent housing distortion.
3. Clamp a **precision ground test bar** simultaneously across front and rear chucks (at low `0.3 MPa` clamp pressure) and sweep a dial indicator along both $X$ (horizontal) and $Y$ (vertical) planes near each jaw face.
4. Confirm smooth manual rotation and proper pinion-to-ring-gear backlash before energizing servo drives.

---

## 3. Rear Chuck `0°` vs. `180°` Mounting Selection

For `VN-H120-K`, `VN-H120-KP`, `VN-H180-K`, and `VN-H260-K`, **0° and 180° versions have identical clamping capacity, jaw stroke, rated speed, and force**. Only the reducer mounting orientation and air port layout mirror across the centerline to clear left-hand vs. right-hand machine bed rails.

- Download **both** the `0°` and `180°` STEP models and installation PDFs from [Guide 04](04-cad-step-and-pdf-index.md) or [https://www.venorsen.com/resources.html](https://www.venorsen.com/resources.html) to verify motor interference in your machine CAD assembly.
- Always state the exact suffix (`0°` or `180°`) on your purchase order.

---

## 4. Pneumatic FRL Commissioning & Operating Pressure Presets

Install a dedicated **5 µm Filter-Regulator-Lubricator (FRL)** assembly as close as practical to the chuck air inlet:

| Workpiece Wall Thickness & Material | Recommended Regulated Pressure | Jaw Setup Guidance |
| :--- | :--- | :--- |
| **Thin-wall (`0.8–1.5 mm` stainless, aluminum, furniture tube)** | `0.20–0.35 MPa` *(use `0.30 MPa` min on `VN-H260-K`, `VN-560`, `VN-580FC`)* | Wide-face or contoured soft jaws to avoid ovalization |
| **Medium-wall (`1.5–4.0 mm` carbon / structural tube)** | `0.40–0.60 MPa` | Standard serrated 4-jaw setup |
| **Heavy pipe / H-beam (`>= 4.0 mm` wall, heavy mass)** | `0.60–0.80 MPa` *(never exceed `0.8 MPa` on `VN-580FC`, `0.9 MPa` on others)* | Verify rated speed (`30 rpm` on `560/580`) and axial feed acceleration |

**Shift & weekly preventive maintenance:**
- **End of every shift:** Blow out metallic cutting slag from jaw guides, T-slots, and through-bores; verify FRL moisture bowl auto-drain.
- **Weekly / scheduled hours:** Apply heavy-duty EP grease to jaw rack/gear teeth; inspect rotary union weep port for early seal wear.

---

## 5. Retrofit Commercial Terms, MOQ & Delivery

- **MOQ:** **1 unit / 1 set** for standard chucks, custom transition flanges, rotary air unions, seal kits, and stepped jaw sets.
- **Typical lead times:** `7–15 working days` for standard `120 / 180 / 260` series chucks; `2–4 weeks` for `560 / 580` assemblies and custom machined adapter flanges.
- **Pre-shipment release:** Every unit ships in a fumigation-free export plywood crate with a **continuous 0.8 MPa (`>= 15 min`) air-holding & TIR runout video** prior to dispatch.
- **Incoterms & freight:** `EXW`, `FOB Ningbo`, `CIF`, or urgent door-to-door air express (`DHL / FedEx / UPS`).
- **Warranty:** **12-month limited manufacturing warranty** ([full terms](https://www.venorsen.com/terms.html)).

Send existing chuck measurements and photos directly via [https://www.venorsen.com/inquiry.html](https://www.venorsen.com/inquiry.html), [sales@venorsen.com](mailto:sales@venorsen.com), or WhatsApp [+86 19305748261](https://wa.me/8619305748261) for a 24-hour engineering fit check.
