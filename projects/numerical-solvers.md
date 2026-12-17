---
layout: default
---

[← Back to Portfolio](../index.md)

# Custom Numerical Solvers: 2D Transient FVM, 1D Acoustics & Multigrid Methods
**Computational Mechanics & Scientific Computing (Python)**

Commercial FEA and CFD suites make it easy to click "Solve" without seeing how spatial discretization, spectral properties, and solver architecture govern stability and runtime. This collection of standalone Python solvers implements three core computational engineering methods from first principles:

1. **2D Transient Heat Diffusion (Finite Volume Method):** Integral flux conservation across a 500-cell grid with an adjacency-matrix boundary dispatcher and real-axis stability analysis.
2. **1D Acoustic Pressure Wave Propagation (Method of Lines):** Eigenvalue and complex-plane stability study for a burst pipe, verifying imaginary-axis stability limits for RK1, RK2, and RK4.
3. **Recursive Multigrid V-Cycle vs. Direct & Stationary Solvers:** Custom Python implementations of LU decomposition, Gauss-Seidel, and 1-level vs. multi-level Galerkin V-cycles with parametric convergence and relative-residual analysis.

---

## 1. 2D Transient Heat Diffusion via Finite Volume Method (FVM)

### Problem & Integral Flux Formulation
Model 1 hour ($$t \in [0, 3600]\text{ s}$$) of transient 2D warming inside a **$$0.05\text{ m} \times 0.25\text{ m}$$ water column** initially at $$T(x, y, 0) = 0^\circ\text{C}$$ ($$\rho = 1{,}000\text{ kg/m}^3$$, $$c_p = 4{,}186\text{ J/(kg}\cdot\text{K)}$$, $$k = 0.606\text{ W/(m}\cdot\text{K)}$$) surrounded by $$T_\infty = 25^\circ\text{C}$$ ambient air with asymmetric convective surfaces:

$$\rho c_p \int_A \frac{\partial T}{\partial t}\,dA = k \int_\Gamma \mathbf{n} \cdot \nabla T\,dl, \qquad q_{\text{in}} = -h(T - T_\infty) \text{ on } \Gamma_c$$

| Boundary Face | Heat Transfer Coefficient $$h$$ | Physical Role |
| :--- | :---: | :--- |
| **Top (North)** | $$50\text{ W/(m}^2\cdot\text{K)}$$ | Open top surface — dominant warming |
| **Sides (East / West)** | $$25\text{ W/(m}^2\cdot\text{K)}$$ | Moderate lateral wall convection |
| **Bottom (South)** | $$2\text{ W/(m}^2\cdot\text{K)}$$ | Near-insulated resting base |

### Discretization & Adjacency-Matrix Implementation
* **Control-Volume Grid:** Partitioned the domain into **$$10 \times 50 = 500$$ uniform square cells** ($$\Delta x = \Delta y = 0.005\text{ m}$$) with cell-centered temperatures.
* **Adjacency Matrix Architecture:** Constructed an $$m \times 4$$ neighbor-lookup matrix (`[E, N, W, S]`) storing interior neighbor indices and negative boundary flags (`-1` to `-4`). At each step, the solver applies Fourier conduction across interior faces and Newton's Law of Cooling across boundary faces:

$$q_{E,\text{int}} = k\frac{\Delta y}{\Delta x}(T_E - T_p), \qquad q_{N,\text{bc}} = h_N \Delta x (T_\infty - T_p)$$

* **Explicit Conservation Update:** Summed net face heat fluxes into each cell to march temperatures forward at $$\Delta t = 10\text{ s}$$:

$$T_p^{n+1} = T_p^n + \frac{\Delta t}{\rho c_p \Delta x \Delta y}(q_E + q_N + q_W + q_S)$$

### Parabolic Stability Analysis (Real Eigenvalues)
Because pure heat diffusion produces strictly **negative-real eigenvalues**, stability is governed by the negative real-axis extent of each integrator's stability region. With water thermal diffusivity $$\alpha = \frac{k}{\rho c_p} = 1.448 \times 10^{-7}\text{ m}^2/\text{s}$$:

| Time-Integration Scheme | Real-Axis Limit $$|\lambda_{\max}|\Delta t$$ | Max Stable $$\Delta t$$ ($$\Delta x = \Delta y = 0.005\text{ m}$$) | Formula |
| :--- | :---: | :---: | :--- |
| **Forward Euler (RK1)** | $$2.0$$ | $$43.17\text{ s}$$ | $$\Delta t_{\text{FE}} \le \frac{1}{2\alpha(\Delta x^{-2} + \Delta y^{-2})}$$ |
| **Classical RK4** | $$2.785$$ | $$60.10\text{ s}$$ | $$\Delta t_{\text{RK4}} = \frac{2.785}{2}\Delta t_{\text{FE}}$$ |

Running Forward Euler at $$\Delta t = 10\text{ s}$$ stays well inside the $$43.17\text{ s}$$ stability bound while resolving the thermal penetration from the top and side walls across the full 3,600 s transient.

![2D Transient Heat Diffusion FVM Contours](../assets/images/fvm-heat-diffusion.png)
*Temperature contours at $$t = 0, 60, 600, 1800,$$ and $$3600\text{ s}$$ showing asymmetric inward warming driven by the $$50\text{ W/(m}^2\cdot\text{K)}$$ top surface and $$25\text{ W/(m}^2\cdot\text{K)}$$ side walls relative to the near-insulated base.*

---

## 2. 1D Acoustic Pressure Wave Propagation & Spectral Stability Analysis

### Problem & Method-of-Lines Formulation
Model the undamped acoustic pressure wave triggered by an instantaneous rupture in a **100 ft water-filled pipe** ($$c = 1{,}125\text{ ft/s}$$, initial pressure $$P(x, 0) = 850\text{ psi}$$) with a fractured left end ($$P(0, t) = 0\text{ psi}$$) and a constant reflective right boundary ($$P(100, t) = 850\text{ psi}$$):

$$\frac{\partial^2 P}{\partial t^2} = c^2 \frac{\partial^2 P}{\partial x^2}$$

Using the **Method of Lines (MoL)** with central finite differences over $$N_x = 101$$ nodes ($$\Delta x = 1.0\text{ ft}$$, 99 interior points) converts the PDE into a first-order state-space system:

$$\frac{d\mathbf{u}}{dt} = B\mathbf{u} = \begin{bmatrix} 0 & I \\ A & 0 \end{bmatrix} \begin{bmatrix} \mathbf{P} \\ \dot{\mathbf{P}} \end{bmatrix}, \qquad A = \frac{c^2}{\Delta x^2}\operatorname{tridiag}(1, -2, 1)$$

Applying **Sylvester's Criterion** to $$A$$ (alternating leading principal minors $$-2, +3, -4, \dots$$) proves $$A$$ is negative definite. Since $$B\mathbf{u} = \lambda\mathbf{u} \implies A\mathbf{P} = \lambda^2\mathbf{P}$$, every eigenvalue of $$B$$ is **purely imaginary**—matching a lossless wave reflecting between boundaries.

### Complex-Plane Stability & Knife-Edge Verification
For an explicit Runge-Kutta scheme to stay bounded, every scaled eigenvalue $$z = \lambda\Delta t$$ must lie inside $$|G(z)| \le 1$$. Extracting the spectral radius of $$B$$ ($$|\lambda_{\max}| = 2249.72\text{ s}^{-1} \approx 2c/\Delta x$$) directly predicts each method's timestep ceiling:

| Time-Integration Scheme | Amplification Polynomial $$G(z)$$ | Imaginary Limit $$S$$ | Max Stable $$\Delta t$$ ($$\Delta x = 1\text{ ft}$$) | Behavior on Purely Imaginary Modes |
| :--- | :--- | :---: | :---: | :--- |
| **RK1 (Forward Euler)** | $$1 + z$$ | $$0$$ | $$0\text{ s}$$ | Unconditionally unstable |
| **RK2** | $$1 + z + \frac{z^2}{2}$$ | $$0$$ | $$0\text{ s}$$ | Unconditionally unstable |
| **RK4** | $$1 + z + \frac{z^2}{2} + \frac{z^3}{6} + \frac{z^4}{24}$$ | $$2\sqrt{2} \approx 2.828$$ | $$0.001255\text{ s}$$ | Stable up to $$\Delta t_{\max} = \frac{\sqrt{2}\,\Delta x}{c}$$ |

![Combined Complex-Plane Stability Regions for RK1, RK2, and RK4](../assets/images/rk-stability-regions.png)
*Complex-plane stability contours ($$|G(z)| \le 1$$): unlike parabolic diffusion on the negative real axis, undamped waves lie strictly on the imaginary axis where RK1 and RK2 have zero margin and only RK4 encloses $$\pm i\,2\sqrt{2}$$.*

Simulating a $$0.18\text{ s}$$ reflection cycle right at the eigenvalue limit confirmed both the exactness of the bound and the distinction between stability and accuracy: at **$$\Delta t = 0.001255\text{ s}$$**, the pressure surface stays bounded (with expected dispersive ringing at the step discontinuity), whereas a **+1% increase to $$\Delta t = 0.00126755\text{ s}$$** pushes the highest eigenmodes outside the RK4 contour and triggers immediate blowup past $$2{,}000\text{ psi}$$.

![RK4 Acoustic Wave Propagation: Stable Limit vs 1% Timestep Divergence](../assets/images/acoustic-wave-stability-comparison.png)
*3D pressure surfaces at $$\Delta x = 1.0\text{ ft}$$: bounded reflection at $$\Delta t = 0.001255\text{ s}$$ (left) vs. immediate numerical divergence after a 1% timestep increase to $$\Delta t = 0.00126755\text{ s}$$ (right).*

---

## 3. Recursive Multigrid V-Cycle vs. Direct LU & Gauss-Seidel Solvers

### Problem & Solver Implementations
Steady-state elliptic PDEs—modeled here as 1D steady conduction along a $$L = 1.0\text{ m}$$ bar ($$k = 152\text{ W/(m}\cdot\text{K)}$$, $$N_x = 1{,}000$$ to $$2{,}023$$ nodes, Dirichlet boundaries $$T(0) = -100$$ and $$T(L) = +100$$)—generate large, stiff tridiagonal systems ($$K\mathbf{T} = \mathbf{F}$$) with condition numbers scaling as $$O(N_x^2)$$. Four custom Python solvers were built and benchmarked head-to-head:

* **Direct LU Decomposition (`LU_decomp_solve.py`):** Custom partial-pivoting factorization with forward/backward substitution serving as the exact reference baseline.
* **Gauss-Seidel (`gauss_seidel_ig.py`):** Classical iterative smoother that rapidly damps high-frequency errors but decays smooth, low-frequency modes very slowly (requiring $$O(N_x^2)$$ sweeps to converge).
* **Single-Step Multigrid V-Cycle (`MG_Single_Step_V.py`):** Applies pre-smoothing, full-weighting restriction ($$[0.25,\;0.5,\;0.25]$$) to a half-size grid, Galerkin coarse-operator projection ($$A_c = 2 R A R^T$$), Gauss-Seidel on the coarse grid, linear prolongation ($$P = 2 R^T$$), and post-smoothing.
* **Multi-Step Recursive V-Cycle (`MG_Multi_Step_V.py`):** Recursively restricts across $$n$$ grid levels (shrinking $$N_x = 1{,}000 \rightarrow 62$$ at 4 levels), applies a direct solve at the coarsest grid to annihilate low-frequency error in one step, and prolongates back up with post-smoothing.

### Baseline Benchmark ($$N_x = 1{,}000$$)

| Solver Method | Solve Time (s) | Final Residual $$\|\mathbf{F} - K\mathbf{T}\|_2$$ | Outcome |
| :--- | :---: | :---: | :--- |
| **Direct LU Decomposition** | $$1.40$$ | Exact (machine precision) | Converged baseline |
| **Gauss-Seidel** (1,000 iter cap) | $$2.48$$ | $$3.81 \times 10^{7}$$ | Failed — stalled on low-frequency modes |
| **Single-Step V-Cycle** | $$40.86$$ | $$4.31 \times 10^{6}$$ | Failed — coarse-grid Gauss-Seidel under-converged |
| **4-Level Multi-Step V-Cycle** | **$$0.76$$** | **$$9.43 \times 10^{-5}$$** | **Fastest (~1.8x faster than Direct LU)** |

![Comparison of Steady-State 1D Diffusion Solvers](../assets/images/multigrid-solver-comparison.png)
*Temperature profiles along the 1D bar ($$N_x = 1{,}000$$): the 4-Step Multigrid V-Cycle exactly overlays the Direct LU solution, while Gauss-Seidel and the Single-Step V-Cycle stall across the interior due to undamped low-frequency error.*

### Parametric Tuning & Relative-Residual Fix
Systematic sweeps across recursion depth, smoother iterations, and stopping tolerances exposed three practical multigrid behaviors:

* **Grid Depth Sweet Spot ($$n = 3$$ to $$8$$):** Increasing depth from 4 to **5 levels** cut the residual by 64% ($$9.43 \times 10^{-5} \rightarrow 3.44 \times 10^{-5}$$) with virtually no runtime increase ($$0.93\text{ s} \rightarrow 0.94\text{ s}$$). Beyond 6 levels, recursion overhead and coarse-grid projection errors worsened both runtime and residual.
* **Smoother Iterations (1 to 1,000):** The recursive V-cycle peaked around **5 pre-/post-smoothing sweeps** ($$1.10\text{ s}$$, residual $$2.77 \times 10^{-5}$$); heavier smoothing only added cost because the coarsest direct solve already eliminated global error.
* **Absolute vs. Relative Tolerance Wall:** Because $$r = k/\Delta x^2$$ scales forcing entries to $$O(10^{8})$$, tightening an unscaled absolute residual target from $$10^{-4}$$ to $$10^{-6}$$ caused V-cycle runtime to jump from **$$8.16\text{ s}$$ to $$172.47\text{ s}$$** while stalling at a floating-point floor of $$1.92 \times 10^{-5}$$. Refactoring the termination check to a **relative residual criterion** ($$\|\mathbf{F} - K\mathbf{T}\|_2 \le 10^{-12}\|\mathbf{F}\|_2$$) eliminated wasted cycles across grid refinements up to $$N_x = 2{,}023$$.

---

## Key Engineering Takeaways
* **Eigenvalue Location Dictates Integrator Choice:** Parabolic diffusion places eigenvalues on the negative real axis—making simple Forward Euler stable up to $$43.17\text{ s}$$—whereas undamped hyperbolic waves place eigenvalues strictly on the imaginary axis, breaking RK1/RK2 at every positive timestep and requiring RK4 or implicit integration.
* **Multi-Scale Error Elimination Beats Brute Force:** Pairing cheap high-frequency smoothing (Gauss-Seidel) with recursive coarse-grid direct solves (Multigrid V-Cycles) outperforms direct dense LU at $$N = 1{,}000$$—provided convergence criteria are scaled relative to $$\|\mathbf{F}\|_2$$ rather than hardcoded to arbitrary absolute tolerances.

*Source code available upon request for technical review.*

[← Back to Portfolio](../index.md)
