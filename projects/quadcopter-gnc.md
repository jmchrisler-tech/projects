---
layout: default
---

[← Back to Portfolio](../index.md)

# Autonomous Quadcopter Modeling, Estimation & Nonlinear Control
**Guidance, Navigation & Control (MATLAB/Simulink) · Computational Dynamics (Python)**

This case study pairs two complementary 6-DOF quadcopter flight-control architectures:
1. **Closed-Loop Multi-Target Interception (MATLAB/Simulink):** Online state and sensor-bias estimation using a 21-state Extended Kalman Filter fused with a Lyapunov-inspired guidance law under noisy, multi-rate GPS/IMU feedback.
2. **Differential Flatness, Actuator Saturation & Custom RK4 Simulation (Python):** First-principles 12-state Newton-Euler dynamics, exact geometric inverse dynamics from snap-continuous quintic trajectories, and an X-configuration motor mixer.

---

## Part I: Multi-Target 3D Interception with 21-State EKF (MATLAB/Simulink)

### 1. Mission Objective & Simulation Architecture
Navigate a 1.5 kg 6-DOF quadcopter starting from rest in a North-East-Down (NED) frame to sequentially intercept four moving 3D targets (each following a constant-velocity vector) within a 10 m capture radius and a 1,000 s mission ceiling.

![Simulink Top-Level Closed-Loop Architecture](../assets/images/simulink-gnc-diagram.png)
*Figure 1: Top-level multi-rate Simulink closed-loop architecture pairing the 100 Hz 6-DOF rigid-body plant with configurable IMU/GPS bias and noise injection, 5 Hz GPS rate transitions, the 21-state EKF/Lyapunov-PID controller block, and workspace telemetry loggers.*

To mirror real flight-controller constraints, the Simulink testbed enforces **multi-rate sensor timing and corruption**:
- **Plant & Integration:** 12-state nonlinear rigid-body dynamics ($$m = 1.5\text{ kg}$$, $$I = \operatorname{diag}(0.02, 0.02, 0.04)\text{ kg}\cdot\text{m}^2$$) including gyroscopic Coriolis coupling ($$\boldsymbol{\omega} \times I\boldsymbol{\omega}$$) and ZYX Euler kinematics, stepped at **100 Hz** (`dt = 0.01 s`, fixed-step `ode4`).
- **Sensor Suite:** 100 Hz body-frame IMU (specific force + angular rates) and **5 Hz GPS** (`0.2 s` rate transition + unit delay), each injected with configurable constant biases and zero-mean Gaussian noise.
- **Embedded-Ready Controller:** Implemented inside a `#codegen`-compatible MATLAB Function block with persistent state management, greedy nearest-neighbor target selection, and automatic termination on mission completion.

---

### 2. State Estimation: 9-State vs. 21-State Extended Kalman Filter
A baseline 9-state EKF (position, velocity, attitude) struggled with altitude divergence and aggressive-maneuver drift once realistic sensor biases were enabled. Expanding the filter to **21 states** enabled online bias estimation via random-walk process models:

| State Indices | Physical Quantity | Frame | Count |
| :--- | :--- | :--- | :---: |
| `1–3` | Position ($$p_N, p_E, p_D$$) | NED | 3 |
| `4–6` | Velocity ($$v_N, v_E, v_D$$) | NED | 3 |
| `7–9` | Attitude ($$\phi, \theta, \psi$$) | Euler ZYX | 3 |
| `10–12` | Accelerometer Biases ($$b_{ax}, b_{ay}, b_{az}$$) | Body | 3 |
| `13–15` | Gyroscope Biases ($$b_{gx}, b_{gy}, b_{gz}$$) | Body | 3 |
| `16–18` | GPS Position Biases | NED | 3 |
| `19–21` | GPS Velocity Biases | NED | 3 |

- **Prediction (100 Hz):** Debiased IMU specific forces and angular rates propagate kinematics and an analytical $$21 \times 21$$ state-transition Jacobian $$F_k$$, with explicit pitch-singularity guards and angle wrapping.
- **Measurement Update (5 Hz):** Triggered only on fresh GPS packets via a condition-number-checked Kalman gain (`rcond(S)`) to guard against ill-conditioned matrix inversions.
- **Closed-Loop Benefit:** Feeding bias-corrected gyroscope rates directly into the attitude PID derivative term significantly damped flight-path oscillations during high-tilt intercepts.

---

### 3. Hierarchical Guidance & Attitude Control

The **Outer Loop (Lyapunov-Inspired `tanh` Guidance)** generates smooth, actuator-safe NED acceleration commands for each axis:

$$a_{\text{cmd},i} = K_{p,g}\tanh(\sigma_g e_{p,i}) + K_{d,g} e_{v,i}$$

Using the Lyapunov candidate $$V(e_p, e_v) = \frac{K_{p,g}}{\sigma_g}\ln(\cosh(\sigma_g e_p)) + \frac{1}{2}e_v^2$$ yields $$\dot{V} = -K_{d,g} e_v^2 \le 0$$ for constant-velocity targets, guaranteeing bounded effort at long range and linear PD precision near capture.

- **Attitude Mapping & Tilt-Compensated Thrust:** Converts NED acceleration commands into desired roll/pitch angles clamped to $$\pm 30^\circ$$ and scales total upward thrust by $$(\cos\phi\cos\theta)^{-1}$$ within $$[0, 40]\text{ N}$$.
- **Inner Loop (Attitude PID):** Tracks roll, pitch, and yaw setpoints ($$K_p = 10.0, K_i = 1.0, K_d = 0.8$$) with anti-windup clamping and torque saturation ($$\pm 2.5\text{ N}\cdot\text{m}$$ roll/pitch, $$\pm 1.2\text{ N}\cdot\text{m}$$ yaw).

---

### 4. Iterative Debugging & Validation Results
Moving from idealized states to noisy, biased sensors exposed several real-world GNC failure modes that required systematic iteration:
- **Altitude Divergence:** Resolved by increasing GPS vertical noise variance ($$R_{\text{gps}}$$) relative to vertical process noise ($$Q$$) so the EKF stopped chasing noisy GPS altitude spikes.
- **Startup & Target-Switch Oscillations:** Added a two-mode state machine—an **initial level-hover settling phase** so the EKF converges before pursuit begins, plus **PID integral resets** whenever switching to a new target to eliminate windup from prior maneuvers.
- **Rejected Fix (Rate Limiting):** Tested command rate limiting on desired roll/pitch angles, which introduced phase lag and worsened oscillations; rolled back based on logged trajectory data.

![Default Targets 3D Interception: Ideal vs. Biased Sensors](../assets/images/gnc-default-targets-comparison.png)
*Figure 2: 3D NED interception trajectories for the default four-target set—ideal sensors (left, final catch at 135.0 s) versus full IMU/GPS bias and noise injection (right, catches at 42.3 s, 62.8 s, 119.5 s, and 154.9 s).*

![Randomized Targets 3D Interception Benchmark](../assets/images/gnc-randomized-targets.png)
*Figure 3: 3D NED interception trajectory under full sensor bias and noise for a randomized moving-target set, showing sequential 10 m captures of all four targets at 55.9 s, 100.4 s, 223.6 s, and 295.0 s.*

**Monte Carlo Robustness:** Validated across **12 randomized 4-target scenarios** with randomized initial positions and 3D velocities. Compared to the 9-state EKF, the 21-state bias-estimating EKF maintained stable tracking across all trials at a modest overhead of only ~30–40 seconds of total simulation runtime.

---

## Part II: 6-DOF Differential Flatness, Actuator Saturation & Custom RK4 Solver (Python)

### 1. Problem & Validation Framework
Because quadcopters are underactuated (6 DOF driven by 4 fixed-pitch rotors), generating dynamically feasible trajectories usually requires solving coupled nonlinear differential equations. Using **differential flatness**, the full 12-state vector and required control inputs $$(u_1, \boldsymbol{\tau})$$ can be recovered algebraically from four flat outputs—position and yaw, $$\boldsymbol{\sigma} = [x, y, z, \psi]^T$$—and their derivatives up to **snap** (4th derivative).

To verify the algebraic inverse dynamics and quantify real-world hardware limits, I built a modular Python simulation (`dt = 0.01 s`, $$m = 1.0\text{ kg}$$, $$J = I_3$$) that runs **three models simultaneously** over a coupled 3D + yaw mission ($$[0,0,0,0] \rightarrow [0,0,10,0] \rightarrow [10,10,10,\pi/2] \rightarrow [20,0,0,0]$$):

1. **Flattened Reference:** Exact algebraic inverse dynamics computed directly from the trajectory polynomial.
2. **Ideal Differential (RK4):** Full 12-state Newton-Euler nonlinear plant driven by a nested PID controller assuming unbounded thrust and torque.
3. **Constrained Differential (RK4 + Mixer):** Identical nonlinear plant and nested PID, passed through a 4-rotor X-configuration mixing matrix with physical rotor speed bounds ($$\omega \in [50, 600]\text{ rad/s}$$).

---

### 2. Mathematical Formulation & Modular Software Architecture

- **Snap-Continuous Trajectory Planner (`trajectory_funcs.py`):** Generates piecewise **5th-order (quintic) polynomials** between waypoints with zero-velocity and zero-acceleration boundary conditions, ensuring bounded jerk and smooth snap so commanded torques never diverge.
- **Geometric Differential Flatness (`flatten_me.py`, `normalize_derivatives.py`):** Maps commanded acceleration, jerk, snap, and yaw derivatives directly to control inputs without numerical integration:
  - Constructs the thrust vector $$\mathbf{T} = m(\ddot{\mathbf{r}} + g\mathbf{e}_3)$$ and analytically differentiates normalized body frame axes ($$\mathbf{z}_B, \mathbf{x}_B, \mathbf{y}_B$$) via a custom vector quotient-rule routine (`normalize_derivatives`).
  - Recovers exact feedforward moments from Euler's rigid-body equation $$\boldsymbol{\tau} = J\boldsymbol{\alpha} + \boldsymbol{\omega} \times (J\boldsymbol{\omega})$$ after extracting body rates and accelerations directly from the rotation matrix derivatives:

$$\hat{\omega} = R^T\dot{R}, \qquad \hat{\alpha} = R^T\ddot{R} - \hat{\omega}^2$$

- **Clean Initialization (`main_sim.py`):** Pre-computes exact initial attitude and angular rates at $$t = 0$$ to initialize the RK4 states cleanly without startup PID transients.
- **Nested PID & X-Frame Motor Mixer (`quad_pid.py`, `simulation_funcs.py`):**
  - **Outer Position Loop:** PID with integral clamping ($$\pm 2.0$$) and trajectory acceleration feedforward, mapping horizontal accelerations into desired roll/pitch angles clamped to $$\pm 45^\circ$$.
  - **Inner Attitude Loop:** High-bandwidth PD torque controller ($$K_p = 50, K_d = 10$$); deliberately omits inner integral action to avoid phase lag while relying on the outer loop for steady-state rejection.
  - **Actuator Saturation (`mix_controls`):** Solves the $$4 \times 4$$ X-configuration allocation matrix ($$k_f = 10^{-5}\text{ N}/(\text{rad/s})^2$$, $$k_m = 10^{-7}\text{ N}\cdot\text{m}/(\text{rad/s})^2$$, $$L = 0.225\text{ m}$$) for squared rotor speeds $$\omega_i^2$$, clips each rotor to $$[50^2, 600^2]$$, and projects the achievable thrust and torque back into the hand-coded **4th-order Runge-Kutta (RK4)** dynamics integrator.

---

### 3. Time-Horizon Sweep & Actuator Saturation Results

Sweeping the total mission duration across **30 s, 45 s, and 60 s** exposed the exact boundary between ideal algebraic feasibility and physical actuator authority:

| Mission Duration | Ideal Differential vs. Flattened | Constrained Differential (50–600 rad/s Mixer) | Key Physical Behavior |
| :---: | :--- | :--- | :--- |
| **30 s** | Near-exact overlap | **Diverges** (loses altitude & attitude tracking after ~12 s) | Required accelerations and yaw/tilt torques exceed $$\omega_{\max} = 600\text{ rad/s}$$, triggering sustained saturation |
| **45 s** | Near-exact overlap | **Tracks closely** with minor transient roll/pitch rate oscillations at segment transitions | Peak control effort drops near the linear actuator envelope |
| **60 s** | Indistinguishable | **High-fidelity tracking** across all 12 states | Rotor speeds remain strictly within $$[\omega_{\min}, \omega_{\max}]$$ through simultaneous diagonal translation and $$90^\circ$$ yaw |

![30-Second Trajectory: Actuator Saturation Divergence](../assets/images/quadcopter-flatness-30s.png)
*Figure 4: (30 s trial): The Ideal Differential RK4 model overlaps the Flattened reference, confirming mathematical equivalence, while physical rotor saturation drives the Constrained model unstable.*

![60-Second Trajectory: Converged Constrained Tracking](../assets/images/quadcopter-flatness-60s.png)
*Figure 5: (60 s trial): Extending execution time keeps all four rotors within linear operating bounds, enabling the constrained 12-state nonlinear plant to track the flattened reference smoothly.*

---

### 4. Engineering Takeaways & Future Improvements
- **Estimation vs. Feedforward Trade-off:** Pairing Part I and Part II highlights two halves of real aerial GNC—**differential flatness** unlocks agile, dynamically consistent trajectory planning, while **21-state EKF bias estimation and bounded Lyapunov guidance** govern survivability when sensors drift and update asynchronously.
- **Natural Extensions:** Replacing zero-velocity waypoint stops with **minimum-snap piecewise optimization** for continuous pass-through flight, and upgrading reactive post-PID motor clipping to **Model Predictive Control (MPC)** to enforce rotor limits proactively over a receding horizon.

*Source code available upon request for technical review.*

[← Back to Portfolio](../index.md)
