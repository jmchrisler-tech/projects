---
layout: default
---

# Mechanical & Robotics Engineering Portfolio

I design, model, and empirically validate electromechanical systems—bridging first-principles mechanics, multi-material additive manufacturing, embedded controls, and numerical simulation.

**[Download Resume (PDF)](assets/Josh_Chrisler_Resume.pdf)** · **[LinkedIn](https://linkedin.com/in/your-profile)** · **[GitHub](https://github.com/your-username)** · **[Email](mailto:your.email@domain.com)**

---

## Featured Projects

### 1. Transformable Wheeled Reconnaissance Robots (M.S. Thesis)
*Colorado State University — Adaptive Robotics Lab*

![4-Wheeled HAW Robot Hero Demo](assets/images/recon-robot-hero.gif)
*Placeholder: 5–10 second looping GIF of the 4-wheeled robot deploying its collapsible whegs and climbing an obstacle.*

* **Overview:** Designed, modeled, fabricated, and tested wheeled reconnaissance platforms capable of switching between smooth rolling and obstacle-climbing modes using deployable whegs and an articulated compliant chassis.
* **Key Systems:** Pneumatically Actuated Whegs (PAW), Hoberman-Inspired Collapsible Whegs (HAW), an icosahedron-based compliant tensegrity spine, and a wireless 3-node ESP-NOW control architecture.
* **Core Tools:** Multi-material 3D printing (Prusa XL: PETG + NinjaFlex/85A/95A TPU), ESP32-S3/C3, Feetech serial bus servos, Python, MATLAB.

👉 **[Read the Full Case Study (CAD, Kinematics & Test Data)](projects/recon-robot.md)**

---

### 2. Autonomous Quadcopter GNC: Multi-Target Interception & Differential Flatness
*Guidance, Navigation & Control (MATLAB/Simulink) · Computational Dynamics (Python)*

![Quadcopter 3D Multi-Target Interception Trajectory](assets/images/quadcopter-gnc-hero.png)
*Placeholder: 3D NED interception plot from your 21-state EKF Simulink benchmark (Plot 5.1b or 5.2b).*

* **Overview:** Designed, modeled, and validated two complementary 6-DOF quadcopter control architectures—a **multi-rate MATLAB/Simulink GNC stack** for intercepting moving 3D targets under noisy/biased sensors, and a **from-scratch Python differential flatness & RK4 framework** quantifying rotor saturation limits.
* **Key Systems:** 21-state Extended Kalman Filter (position, velocity, attitude + 12 IMU/GPS bias states), Lyapunov-inspired `tanh` guidance law, cascaded attitude PID with target-switch anti-windup, snap-continuous quintic trajectory generation, and X-frame motor mixing.
* **Core Tools:** MATLAB, Simulink (fixed-step `ode4`, multi-rate sensor modeling, `#codegen` MATLAB Function blocks), Python (NumPy, SciPy, Matplotlib).

👉 **[Read the Full Case Study (EKF Architecture, Flatness Math & Benchmark Plots)](projects/quadcopter-gnc.md)**

---

### 3. Custom Numerical Solvers: 2D Transient FVM, 1D Acoustics & Multigrid Methods
*Computational Mechanics & PDE Modeling (Python)*

![2D Transient Heat Diffusion FVM Contours](assets/images/fvm-heat-diffusion.png)
*Placeholder: 5-panel transient temperature contour strip (0–3600 s) from the 2D Finite Volume heat diffusion solver.*

* **Overview:** Built standalone scientific computing solvers from scratch in Python without relying on black-box PDE or linear algebra wrappers—contrasting real- vs. imaginary-eigenvalue stability across heat transfer, wave propagation, and multi-scale linear solvers.
* **Key Systems:** 2D transient heat diffusion FVM solver (500 control volumes, adjacency-matrix boundary dispatcher), 1D burst-pipe acoustic wave Method-of-Lines solver (RK1/RK2/RK4 spectral stability verification), and recursive Multigrid V-Cycle vs. Direct LU and Gauss-Seidel benchmarks.
* **Core Tools:** Python (NumPy, SciPy, Matplotlib), Finite Volume Method (FVM), Finite Difference Method (FDM), Multigrid & Numerical Linear Algebra.

👉 **[Read the Full Case Study (Discretization, Stability & Solver Benchmarks)](projects/numerical-solvers.md)**

---

## Technical Stack

| Domain | Tools & Hardware |
| :--- | :--- |
| **Modeling, GNC & Analysis** | Python (NumPy, SciPy, SymPy, Matplotlib, Seaborn, python-control), MATLAB, Simulink, LaTeX |
| **Mechanical & CAD** | Parametric CAD, build123d, Multi-material Additive Manufacturing (Prusa XL, TPU/PETG), Compliant Flexure Design |
| **Embedded & Electronics** | ESP32 (QT Py S3 / XIAO C3), ESP-NOW, I2C (9-DOF IMU, INA228 Power Monitor), TTL Serial Bus Servos (Feetech), Oscilloscope & Bench Validation |
