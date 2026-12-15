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
* Modeled transverse loading, bending versus buckling limits, and operational expansion ratios ($R_{\text{retracted}} = 100\text{ mm}$, deployed reach $2R\sin(60^\circ)$ with $R = 140\text{ mm}$).
* Empirically validated leg stiffness via bending load tests (~25 N load at 50 mm moment arm against a 1 kg chassis mass) to verify structural factor of safety and characterize failure modes.

### B. Hoberman-Inspired Collapsible Whegs (HAW)
* Derived closed-form geometric kinematics (Law of Cosines) and ran iterative numerical optimization in Python on a symmetric kite four-bar linkage to maximize radial expansion while satisfying internal clearance constraints.
* Evaluated 3-spoke and 4-spoke HAW configurations against prior active wheg mechanisms on a **Complexity vs. Expansion** trade-off curve.
* Eliminated pinned joint backlash and assembly overhead by printing monolithic **compliant TPU flexure joints** co-fabricated with rigid PETG links on a dual-toolhead Prusa XL.

![CAD Exploded View & Linkage Optimization](/assets/images/haw-cad-and-plot.png)
*Placeholder: Side-by-side image of the HAW CAD assembly (retracted vs. deployed) and your Complexity vs. Expansion plot from the thesis defense.*

### C. Compliant Tensegrity Spine (4-Wheeled Platform)
* Replaced a rigid frame with an icosahedron-inspired tensegrity spine using outer-edge tendon routing and softer NinjaFlex TPU segments tuned below the wheel shell stiffness.
* Allowed passive chassis pitch/roll compliance over uneven terrain without adding extra active degrees of freedom.

---

## 3. Embedded Controls & Instrumentation Architecture

To test deployment torque, power draw, and obstacle traversal under untethered operation, I built a custom wireless control and telemetry stack:

* **Wireless Control:** 3-node low-latency **ESP-NOW** network connecting an operator handheld controller (Adafruit Joy FeatherWing + ESP32) to onboard microcontrollers (Adafruit QT Py ESP32-S3 / Seeed XIAO ESP32-C3).
* **Actuation:** **Feetech smart serial bus servos** daisy-chained over TTL serial—STS3215 servos in continuous rotation mode for wheel drive and SCS0009 positional servos for wheg deployment.
* **Telemetry:** STEMMA QT I2C bus logging chassis attitude via a 9-DOF IMU (LSM6DSOX + LIS3MDL) and real-time current/power draw via an INA228 DC monitor.

![Embedded Wiring Schematic & Hardware](/assets/images/embedded-stack.png)
*Placeholder: Clean block diagram or labeled photo of the ESP32, servo bus expansion board, and sensor layout.*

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
* **Print-in-Place Compliance:** Tuning extrusion flow across PETG and soft TPU (NinjaFlex / 85A) eliminated fastener weight, though stiffness sensitivity to shell thickness required iterative bench testing.
* **Stability vs. Tail Balancing:** Free-body moment analysis on the 2-wheeled platform highlighted battery and motor center-of-rotation placement as the primary limiter during climbing, motivating the transition to the 4-wheeled tensegrity architecture.

[← Back to Portfolio](/)
