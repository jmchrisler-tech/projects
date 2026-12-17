---
layout: default
---

[← Back to Portfolio](../index.md)

# Custom Numerical Solvers: 2D Transient FEM, 1D Acoustics & Banded Linear Algebra
**Computational Mechanics & Scientific Computing (Python)**

Commercial FEA and CFD suites make it easy to click "Solve" without seeing how spatial discretization, spectral properties, and matrix conditioning govern stability and runtime. This collection of standalone Python solvers implements three core computational engineering methods from first principles:

1. **2D Transient Heat Diffusion (Finite Element Method):** 4-node isoparametric quadrilateral mesh, global matrix assembly, and convective (Robin) boundary conditions.
2. **1D Acoustic Pressure Wave Propagation (Method of Lines & Stability Analysis):** Eigenvalue and complex-plane stability study for a burst water pipe, benchmarking explicit/implicit FDM alongside RK1, RK2, and RK4 time integration.
3. **Custom Pentadiagonal Linear Solvers:** Structure-exploiting banded LU decomposition and Successive Over-Relaxation (SOR) built specifically for five-diagonal PDE stencils.

---

## 1. 2D Transient Heat Diffusion via Finite Element Method (FEM)

### Problem & Governing PDE
Model the transient 2D temperature field $$T(x, y, t)$$ inside a water domain subject to combined thermal conduction and surface convection:

$$\rho c_p \frac{\partial T}{\partial t} = \nabla \cdot (k \nabla T), \qquad -k \frac{\partial T}{\partial n} = h(T - T_\infty) \text{ on } \Gamma_c$$

### Implementation From Scratch
* **Isoparametric Element Formulation:** Discretized the rectangular domain using **4-node bilinear quadrilateral (Q4) elements**, mapping each physical element to a reference square $$(\xi, \eta) \in [-1, 1]^2$$ via shape functions $$N_i(\xi, \eta)$$ and Jacobian transformations $$J(\xi, \eta)$$.
* **Numerical Integration & Global Assembly:** Evaluated element-level consistent capacitance (mass) matrices $$\mathbf{M}^e$$, conduction stiffness matrices $$\mathbf{K}^e$$, and convective boundary line integrals using Gauss-Legendre quadrature, scattering local entries into the global semi-discrete system:

$$\mathbf{M}\dot{\mathbf{T}} + (\mathbf{K}_{\text{cond}} + \mathbf{K}_{\text{conv}})\mathbf{T} = \mathbf{f}_{\text{conv}}$$

* **Convective Boundary Enforcement:** Integrated Robin boundary conditions directly into the global stiffness matrix and thermal load vector rather than approximating surface fluxes with fixed Dirichlet temperatures.
* **Time Integration:** Advanced the semi-discrete ODE system in time to track thermal front propagation, boundary cooling, and approach to steady state.

![2D Transient Heat Diffusion FEM Contours](../assets/images/fem-heat-conduction.png)
*Placeholder: Multi-timestamp temperature contour plot (or looping GIF) showing transient 2D thermal diffusion and convective boundary gradients across the Q4 mesh.*

---

## 2. 1D Acoustic Pressure Wave Propagation & Spectral Stability Analysis

### Problem & Method-of-Lines Formulation
Model the acoustic pressure wave triggered by an instantaneous pipe rupture in a **100 ft water-filled pipe** ($$c = 1{,}125\text{ ft/s}$$, initial steady-state pressure $$P(x, 0) = 850\text{ psi}$$) with an instantaneous fracture at the left end ($$P(0, t) = 0\text{ psi}$$) and a constant reflective boundary at the right end ($$P(100, t) = 850\text{ psi}$$):

$$\frac{\partial^2 P}{\partial t^2} = c^2 \frac{\partial^2 P}{\partial x^2}$$

Using the **Method of Lines (MoL)** with central finite differences over $$N_x = 101$$ nodes ($$\Delta x = 1.0\text{ ft}$$, 99 interior points), the second-order PDE converts into a first-order state-space ODE system:

$$\frac{d\mathbf{u}}{dt} = B\mathbf{u} = \begin{bmatrix} 0 & I \\ A & 0 \end{bmatrix} \begin{bmatrix} \mathbf{P} \\ \dot{\mathbf{P}} \end{bmatrix}, \qquad A = \frac{c^2}{\Delta x^2}\operatorname{tridiag}(1, -2, 1)$$

Applying **Sylvester's Criterion** to the leading principal minors of $$A$$ (alternating signs $$-2, +3, -4, \dots$$) proves $$A$$ is negative definite. Because $$B\mathbf{u} = \lambda\mathbf{u} \implies A\mathbf{P} = \lambda^2\mathbf{P}$$, every eigenvalue of $$B$$ is **purely imaginary**—matching the physics of an undamped wave bouncing between pipe boundaries.

---

### Complex-Plane Stability Regions: RK1, RK2 & RK4
For a time-stepping scheme to remain stable, every scaled eigenvalue $$z = \lambda\Delta t$$ must lie inside the method's amplification region $$|G(z)| \le 1$$. Plotting the Taylor amplification polynomials for RK1, RK2, and RK4 across the complex plane reveals why integrator order is critical for undamped hyperbolic PDEs:

![Combined Complex-Plane Stability Regions for RK1, RK2, and RK4](../assets/images/rk-stability-regions.png)
*Complex-plane stability regions ($$|G(z)| \le 1$$): RK1 and RK2 touch the imaginary axis only at the origin, whereas RK4 spans $$\pm i\,2\sqrt{2}$$.*

| Time-Integration Scheme | Amplification Factor $$G(z)$$ | Imaginary Axis Limit $$S$$ | Max Stable $$\Delta t$$ at $$\Delta x = 1\text{ ft}$$ | Stability Behavior |
| :--- | :--- | :---: | :---: | :--- |
| **RK1 (Forward Euler)** | $$1 + z$$ | $$0$$ | $$0\text{ s}$$ | Unconditionally unstable for purely imaginary eigenvalues |
| **RK2** | $$1 + z + \frac{z^2}{2}$$ | $$0$$ | $$0\text{ s}$$ | Unconditionally unstable along the imaginary axis |
| **RK4** | $$1 + z + \frac{z^2}{2} + \frac{z^3}{6} + \frac{z^4}{24}$$ | $$2\sqrt{2} \approx 2.828$$ | $$0.001255\text{ s}$$ | Conditionally stable up to $$\Delta t_{\max} = \frac{\sqrt{2}\,\Delta x}{c}$$ |
| **Implicit FDM** | Unconditional (L-stable) | $$\infty$$ | Unbounded | Stable at large $$\Delta t$$, trading linear solves and higher numerical dissipation |

Using `np.linalg.eigvals(B)`, the maximum spectral radius at $$\Delta x = 1.0\text{ ft}$$ is $$|\lambda_{\max}| = 2249.72\text{ s}^{-1}$$ (matching the analytical bound $$2c/\Delta x = 2250\text{ s}^{-1}$$). Combining this with the numerically extracted RK4 imaginary-axis limit (`2.822823`) predicts a sharp stability ceiling of **$$\Delta t_{\max} = 0.001255\text{ s}$$**, scaling linearly across $$\Delta x \in [10^{-4}, 10]\text{ ft}$$.

---

### Knife-Edge Verification: Stability vs. Accuracy
Simulating a full $$0.18\text{ s}$$ round-trip wave reflection right at the analytical boundary verified both the exactness of the eigenvalue limit and a core lesson in numerical PDEs:

* **At $$\Delta t = 0.001255\text{ s}$$ (Stable Limit):** The pressure field remains bounded across the full reflection cycle, though sharp step discontinuities excite dispersive high-frequency ringing—demonstrating that **numerical stability does not guarantee physical accuracy**.
* **At $$\Delta t = 0.00126755\text{ s}$$ (+1% Above Limit):** Increasing the time step by just 1% pushes the highest-frequency eigenmodes outside the RK4 contour, driving rapid exponential divergence past $$2{,}000\text{ psi}$$.

![RK4 Acoustic Wave Propagation: Stable Limit vs 1% Timestep Divergence](../assets/images/acoustic-wave-stability-comparison.png)
*Side-by-side 3D pressure surfaces for $$\Delta x = 1.0\text{ ft}$$: bounded wave reflection at $$\Delta t = 0.001255\text{ s}$$ (left) versus immediate numerical blowup after a 1% timestep increase to $$\Delta t = 0.00126755\text{ s}$$ (right).*

---

## 3. Custom Banded Linear Solvers for Pentadiagonal Systems

### Motivation
Higher-order finite difference stencils, biharmonic beam equations, and implicit 2D/4th-order PDE discretizations frequently produce large **pentadiagonal linear systems** ($$A\mathbf{x} = \mathbf{b}$$) where non-zero entries occupy only the main diagonal and two adjacent sub-/super-diagonals. Running dense Gaussian elimination wastes $$O(N^3)$$ operations and $$O(N^2)$$ memory multiplying zeros.

### Implemented Algorithms
* **Banded Pentadiagonal LU Decomposition (Direct):** Stored only the five active bands rather than the full $$N \times N$$ array, restricting elimination and forward/backward substitution strictly to non-zero band offsets to achieve **$$O(N)$$ computational complexity** and linear memory scaling.
* **Successive Over-Relaxation — SOR (Iterative):** Implemented a banded Gauss-Seidel sweep accelerated by relaxation factor $$\omega \in (1, 2)$$, tracking residual norm convergence $$\|\mathbf{b} - A\mathbf{x}^{(k)}\|_2$$ against relaxation tuning:

$$x_i^{(k+1)} = (1 - \omega)x_i^{(k)} + \frac{\omega}{a_{ii}}\left(b_i - \sum_{j < i} a_{ij}x_j^{(k+1)} - \sum_{j > i} a_{ij}x_j^{(k)}\right)$$

![Pentadiagonal Solver Runtime & Convergence Benchmark](../assets/images/pentadiagonal-solver-benchmark.png)
*Placeholder: Log-log runtime scaling plot (Banded LU vs. SOR vs. dense `np.linalg.solve`) and/or SOR iteration count vs. relaxation factor $$\omega$$.*

### Key Engineering Takeaways
* **Spectral Analysis Prevents Blind Trial-and-Error:** Computing matrix eigenvalues directly from the spatial operator predicts exact timestep ceilings before running expensive transient sweeps.
* **Exploiting Sparsity Pays Off Immediately:** Specialized banded LU matches machine-precision accuracy while scaling linearly with grid refinement, whereas SOR's minimal memory footprint and tunable convergence become essential once matrix bandwidth expands in 2D/3D domains.

*Source code available upon request for technical review.*

[← Back to Portfolio](../index.md)
