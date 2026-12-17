[← Back to Portfolio](/)

# Transformable Wheeled Reconnaissance Robots
**M.S. Mechanical Engineering Thesis · Colorado State University**

![Robot System Overview CAD Render](/assets/images/recon-cad-overview.png)
*Placeholder: Annotated CAD render or side-by-side photo of the 2-wheeled and 4-wheeled platforms.*

---

## 1. Problem & Engineering Constraints
Standard wheeled reconnaissance robots are fast and energy-efficient on flat ground, but their maximum step-climbing height is strictly limited by wheel radius. Traditional legged or static-wheg designs climb well but introduce severe chassis oscillation and power penalties on smooth surfaces.

**Objective:** Design compact, transformable wheel-leg ("wheg") mechanisms and a compliant spine that maximize the **Operational Ratio** (deployed obstacle-climbing reach vs. retracted rolling radius) while keeping actuation complexity, part count, and mass low.

---

## 2. Mechanical Design & Analytical Modeling

### A. Pneumatically Actuated Whegs (PAW)
* Modeled transverse loading, bending versus buckling limits, and operational expansion ratios (retracted radius $$R_{\text{retracted}} = 100\text{ mm}$$, deployed reach $$2R\sin(60^\circ)$$ with $$R = 140\text{ mm}$$).
* Empirically validated leg stiffness via bending load tests (~25 N load at a 50 mm moment arm against a 1 kg chassis mass) to verify structural factor of safety and characterize failure modes.

### B. Hoberman-Inspired Collapsible Whegs (HAW)
* Derived closed-form geometric kinematics (Law of Cosines) and ran iterative numerical optimization in Python on a symmetric kite four-bar linkage to maximize radial expansion while satisfying internal hub clearance constraints.
* Benchmarked 3-spoke and 4-spoke HAW configurations against prior active wheg mechanisms on a **Complexity vs. Expansion** trade-off curve.
* Eliminated pinned joint backlash and assembly overhead by printing monolithic **compliant TPU flexure joints** co-fabricated with rigid PETG links on a dual-toolhead Prusa XL.
* Characterized transverse load-displacement stiffness across **8-, 12-, and 16-link-pair** compliant whegs and **1.5 mm, 2.0 mm, and 2.5 mm** flexure joint thicknesses, alongside experimental actuation current-draw sweeps across **16-, 24-, and 32-joint** wheel configurations.

![CAD Exploded View & Linkage Optimization](/assets/images/haw-cad-and-plot.png)
*Placeholder: Side-by-side image of the HAW CAD assembly (retracted vs. deployed) and your Complexity vs. Expansion / stiffness characterization plots.*

### C. Compliant Tensegrity Spine (4-Wheeled Platform)
* Replaced a rigid chassis frame with an icosahedron-inspired compliant tensegrity spine printed in NinjaFlex 85A TPU tuned below the wheel shell stiffness.
* Enabled passive chassis pitch and roll compliance over uneven terrain and oblique ramps without adding extra active degrees of freedom.

---

## 3. Embedded Controls & Instrumentation Architecture

To test deployment torque, power draw, and obstacle traversal under untethered operation, I built a custom wireless control and telemetry stack:

* **Wireless Control:** 3-node low-latency **ESP-NOW** network connecting a handheld operator controller (Adafruit Joy FeatherWing + ESP32) to onboard microcontrollers (Adafruit QT Py ESP32-S3 / Seeed XIAO ESP32-C3).
* **Actuation:** **Feetech smart serial bus servos** daisy-chained over TTL serial—STS3215 servos in continuous rotation mode for wheel drive and SCS0009 positional servos for wheg deployment.
* **Telemetry & Power Benchmarking:** STEMMA QT I2C bus logging chassis attitude via a 9-DOF IMU (LSM6DSOX + LIS3MDL) and real-time current/power draw via an INA228 DC monitor for Cost of Transport (CoT) evaluation.

![Embedded Wiring Schematic & Hardware](/assets/images/embedded-stack.png)
*Placeholder: Clean block diagram or labeled photo of the ESP32 nodes, servo bus expansion board, and sensor layout.*

---

## 4. Experimental Validation & Demo

<!-- Replace YOUR_VIDEO_ID with the ID from an unlisted YouTube upload of your robot demo -->
<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; margin-bottom: 1.5rem;">
  <iframe
    src="https://www.youtube.com/embed/YOUR_VIDEO_ID"
    style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;"
    allowfullscreen>
  </iframe>
</div>
*Placeholder: Embed an unlisted YouTube video (30–60 seconds) showing wheg deployment, step climbing, and spine articulation.*

### Key Takeaways & Engineering Trade-offs
* **Print-in-Place Compliance:** Co-printing PETG links with soft TPU flexures eliminated fastener mass and joint slop, though stiffness sensitivity to joint thickness required systematic force-gauge bench characterization.
* **Climb vs. Flip Stability:** Free-body moment analysis on the 2-wheeled platform identified center-of-mass placement and tail-reaction torque as primary climb limiters, motivating the transition to the 4-wheeled compliant tensegrity architecture.

[← Back to Portfolio](/)
