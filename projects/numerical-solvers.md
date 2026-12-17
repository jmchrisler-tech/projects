---
layout: default
---

[← Back to Portfolio](../index.md)

# Custom Numerical Solvers: 2D Transient FVM, 1D Acoustics & Banded Linear Algebra
**Computational Mechanics & Scientific Computing (Python)**

Commercial FEA and CFD suites make it easy to click "Solve" without seeing how spatial discretization, spectral properties, and matrix conditioning govern stability and runtime. This collection of standalone Python solvers implements three core computational engineering methods from first principles:

1. **2D Transient Heat Diffusion (Finite Volume Method):** Integral flux conservation across a 500-cell grid with an adjacency-matrix boundary dispatcher and real-axis stability analysis.
2. **1D Acoustic Pressure Wave Propagation (Method of Lines):** Eigenvalue and complex-plane stability study for a burst pipe, verifying imaginary-axis stability limits for RK1, RK2, and RK4.
3. **Custom Pentadiagonal Linear Solvers:** Structure-exploiting banded LU decomposition and Successive Over-Relaxation (SOR) built specifically for five-diagonal PDE stencils.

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
* **Adjacency Matrix Architecture:** Constructed an $$m \times 4$$ neighbor-lookup matrix (`[E, N, W, S]`) storing interior neighbor indices and negative boundary flags (`-1` to `-4`). At each step, the solver automatically applies Fourier conduction across interior faces and Newton's Law of Cooling across boundary faces:

$$q_{E,\text{int}} = k\frac{\Delta y}{\Delta x}(T_E - T_p), \qquad q_{N,\text{bc}} = h_N \Delta x (T_\infty - T_p)$$

* **Explicit Conservation Update:** Summed net face heat fluxes into each cell to march temperatures forward at $$\Delta t = 10\text{ s}$$:

$$T_p^{n+1} = T_p^n + \frac{\Delta t}{\rho c_p \Delta x \Delta y}(q_E + q_N + q_W + q_S)$$

### Parabolic Stability Analysis (Real Eigenvalues)
Because pure heat diffusion produces strictly **negative-real eigenvalues**, stability is governed by the negative real-axis extent of each integrator's stability region. With water thermal diffusivity $$\alpha = \frac{k}{\rho c_p} = 1.448 \times 10^{-7}\text{ m}^2/\text{s}$$:

| Time-Integration Scheme | Real-Axis Limit $$\vert{}\lambda_{\max}\vert{}\Delta t$$ | Max Stable $$\Delta t$$ ($$\Delta x = \Delta y = 0.005\text{ m}$$) | Formula |
| :--- | :---: | :---: | :--- |
| **Forward Euler (RK1)** | $$2.0$$ | $$43.17\text{ s}$$ | $$\Delta t_{\text{FE}} \le \frac{1}{2\alpha(\Delta x^{-2} + \Delta y^{-2})}$$ |
| **Classical RK4** | $$2.785$$ | $$60.10\text{ s}$$ | $$\Delta t_{\text{RK4}} = \frac{2.785}{2}\Delta t_{\text{FE}}$$ |

Running Forward Euler at $$\Delta t = 10\text{ s}$$ remains comfortably inside the $$43.17\text{ s}$$ stability bound while resolving the thermal penetration from the top and side walls across the full 3,600 s transient.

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
For an explicit Runge-Kutta scheme to stay bounded, every scaled eigenvalue $$z = \lambda\Delta t$$ must lie inside $$\vert{}G(z)\vert{} \le 1$$. Extracting the spectral radius of $$B$$ ($$\vert{}\lambda_{\max}\vert{} = 2249.72\text{ s}^{-1} \approx 2c/\Delta x$$) directly predicts each method's timestep ceiling:

| Time-Integration Scheme | Amplification Polynomial $$G(z)$$ | Imaginary Limit $$S$$ | Max Stable $$\Delta t$$ ($$\Delta x = 1\text{ ft}$$) | Behavior on Purely Imaginary Modes |
| :--- | :--- | :---: | :---: | :--- |
| **RK1 (Forward Euler)** | $$1 + z$$ | $$0$$ | $$0\text{ s}$$ | Unconditionally unstable |
| **RK2** | $$1 + z + \frac{z^2}{2}$$ | $$0$$ | $$0\text{ s}$$ | Unconditionally unstable |
| **RK4** | $$1 + z + \frac{z^2}{2} + \frac{z^3}{6} + \frac{z^4}{24}$$ | $$2\sqrt{2} \approx 2.828$$ | $$0.001255\text{ s}$$ | Stable up to $$\Delta t_{\max} = \frac{\sqrt{2}\,\Delta x}{c}$$ |

![Combined Complex-Plane Stability Regions for RK1, RK2, and RK4](../assets/images/rk-stability-regions.png)
*Complex-plane stability contours ($$\vert{}G(z)\vert{} \le 1$$): unlike parabolic diffusion on the negative real axis, undamped waves lie strictly on the imaginary axis where RK1 and RK2 have zero margin and only RK4 encloses $$\pm i\,2\sqrt{2}$$.*

Simulating a $$0.18\text{ s}$$ reflection cycle right at the eigenvalue limit confirmed both the exactness of the bound and the distinction between stability and accuracy: at **$$\Delta t = 0.001255\text{ s}$$**, the pressure surface stays bounded (with expected dispersive ringing at the step discontinuity), whereas a **+1% increase to $$\Delta t = 0.00126755\text{ s}$$** pushes the highest eigenmodes outside the RK4 contour and triggers immediate blowup past $$2{,}000\text{ psi}$$.

![RK4 Acoustic Wave Propagation: Stable Limit vs 1% Timestep Divergence](../assets/images/acoustic-wave-stability-comparison.png)
*3D pressure surfaces at $$\Delta x = 1.0\text{ ft}$$: bounded reflection at $$\Delta t = 0.001255\text{ s}$$ (left) vs. immediate numerical divergence after a 1% timestep increase to $$\Delta t = 0.00126755\text{ s}$$ (right).*

---

## 3. Custom Banded Linear Solvers for Pentadiagonal Systems

### Motivation & Algorithms
Implicit PDE discretizations and higher-order finite difference stencils routinely generate large **pentadiagonal systems** ($$A\mathbf{x} = \mathbf{b}$$) where non-zeros sit strictly on the main diagonal and two adjacent sub-/super-diagonals. Dense elimination wastes $$O(N^3)$$ flops and $$O(N^2)$$ memory operating on zeros.

* **Banded Pentadiagonal LU Decomposition (Direct):** Stores only the five active bands and restricts elimination and back-substitution to non-zero band offsets, achieving **$$O(N)$$ runtime and memory scaling** to machine precision.
* **Successive Over-Relaxation — SOR (Iterative):** Implements a banded Gauss-Seidel sweep accelerated by relaxation factor $$\omega \in (1, 2)$$, tracking residual convergence $$\Vert{}\mathbf{b} - A\mathbf{x}^{(k)}\Vert{}_2$$ against relaxation tuning:

$$x_i^{(k+1)} = (1 - \omega)x_i^{(k)} + \frac{\omega}{a_{ii}}\left(b_i - \sum_{j < i} a_{ij}x_j^{(k+1)} - \sum_{j > i} a_{ij}x_j^{(k)}\right)$$

![Pentadiagonal Solver Runtime & Convergence Benchmark](../assets/images/pentadiagonal-solver-benchmark.png)
*Placeholder: Runtime scaling (Banded LU vs. SOR vs. dense `np.linalg.solve`) and/or SOR iteration count vs. relaxation factor $$\omega$$.*

---

## Key Engineering Takeaways
* **Eigenvalue Location Dictates Integrator Choice:** Parabolic diffusion places eigenvalues on the negative real axis—making simple Forward Euler stable up to $$43.17\text{ s}$$—whereas undamped hyperbolic waves place eigenvalues strictly on the imaginary axis, breaking RK1/RK2 at every positive timestep and requiring RK4 or implicit integration.
* **Sparsity & Conditioning Matter:** Exploiting matrix structure via adjacency-based FVM loops, banded LU, or tuned SOR eliminates wasted computation and scales cleanly to fine meshes.

*Source code available upon request for technical review.*

[← Back to Portfolio](../index.md)
