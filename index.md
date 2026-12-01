# Mechanical & Robotics Engineering Portfolio

I design, model, and empirically validate electromechanical systems—bridging first-principles mechanics, multi-material additive manufacturing, and embedded firmware.

**[Download Resume (PDF)](/assets/Josh_Chrisler_Resume.pdf)** · **[LinkedIn](https://linkedin.com/in/your-profile)** · **[GitHub](https://github.com/your-username)** · **[Email](mailto:your.email@domain.com)**

---

## Featured Projects

### 1. Transformable Wheeled Reconnaissance Robots (M.S. Thesis)
*Colorado State University — Adaptive Robotics Lab*

![4-Wheeled HAW Robot Hero Demo](/assets/images/recon-robot-hero.gif)
*Placeholder: 5–10 second looping GIF of the 4-wheeled robot deploying its collapsible whegs and climbing an obstacle.*

* **Overview:** Designed, modeled, fabricated, and tested wheeled reconnaissance platforms capable of switching between smooth rolling and obstacle-climbing modes using deployable whegs and an articulated compliant chassis.
* **Key Systems:** Pneumatically Actuated Whegs (PAW), Hoberman-Inspired Collapsible Whegs (HAW), an icosahedron-based compliant tensegrity spine, and a wireless 3-node ESP-NOW control architecture.
* **Core Tools:** Multi-material 3D printing (Prusa XL: PETG + NinjaFlex/85A/95A TPU), ESP32-S3/C3, Feetech serial bus servos, Python, MATLAB.

👉 **[Read the Full Case Study (CAD, Kinematics & Test Data)](/projects/recon-robot)**

---

### 2. Quadcopter Trajectory Tracking via Differential Flatness
*Nonlinear Control Systems — Graduate Research Project*

![Quadcopter 3D Trajectory Tracking Plot](/assets/images/quadcopter-trajectory.png)
*Placeholder: 3D Matplotlib plot showing reference vs. tracked trajectory and position error convergence.*

* **Overview:** Formulated a 12-state nonlinear ordinary differential equation (ODE) quadcopter dynamics model from first principles and implemented a differential flatness controller for aggressive 3D trajectory tracking.
* **Implementation:** Built a custom 4th-order Runge-Kutta (RK4) numerical integrator in Python (NumPy/SciPy) to evaluate tracking error, control effort saturation, and state convergence.
* **Source:** [View Repository on GitHub](https://github.com/your-username/quadcopter-flatness) *(update link)*

---

### 3. Custom Numerical Solvers: 2D Transient FEM & 1D Acoustic Waves
*Computational Mechanics & PDE Modeling*

![2D Transient Thermal Contour Plot](/assets/images/fem-heat-conduction.png)
*Placeholder: Transient temperature heatmap or GIF from the 2D isoparametric quad FEM solver.*

* **2D Transient Heat Conduction:** Implemented a Finite Element Method solver from scratch in Python using 4-node isoparametric quadrilateral elements on a rectangular domain.
* **1D Acoustic Wave Propagation:** Modeled pressure wave propagation in pipes and benchmarked numerical stability and runtime across explicit, implicit, and pentadiagonal matrix solvers.
* **Source:** [View Repository on GitHub](https://github.com/your-username/numerical-solvers) *(update link)*

---

## Technical Stack

| Domain | Tools & Hardware |
| :--- | :--- |
| **Modeling & Analysis** | Python (NumPy, SciPy, SymPy, Matplotlib, python-control), MATLAB, LaTeX |
| **Mechanical & CAD** | Parametric CAD, build123d, Multi-material Additive Manufacturing (Prusa XL, TPU/PETG), Compliant Flexure Design |
| **Embedded & Electronics** | ESP32 (QT Py S3 / XIAO C3), ESP-NOW, I2C (9-DOF IMU, INA228 Power Monitor), TTL Serial Bus Servos (Feetech), Circuit Assembly & Soldering |
