[← Back to Portfolio](/)

# Custom Numerical Solvers: 2D Transient FEM, 1D Acoustics & Banded Linear Algebra
**Computational Mechanics & Scientific Computing (Python)**

Commercial FEA and CFD suites make it easy to click "Solve" without seeing how numerical discretization, boundary enforcement, and matrix conditioning govern accuracy and runtime. This collection of standalone Python solvers implements three core computational engineering methods from first principles:

1. **2D Transient Heat Diffusion (Finite Element Method):** 4-node isoparametric quadrilateral mesh, global matrix assembly, and convective (Robin) boundary conditions.
2. **1D Acoustic Pressure Wave Propagation (Burst Pipe):** Hyperbolic PDE solver benchmarking explicit, implicit, and RK4 time-integration schemes across stability limits.
3. **Custom Pentadiagonal Linear Solvers:** Structure-exploiting banded LU decomposition and Successive Over-Relaxation (SOR) built specifically for five-diagonal PDE stencils.

---

## 1. 2D Transient Heat Diffusion via Finite Element Method (FEM)

### Problem & Governing PDE
Model the transient 2D temperature field $$T(x, y, t)$$ inside a fluid/water domain subject to combined thermal conduction and surface convection:

$$\rho c_p \frac{\partial T}{\partial t} = \nabla \cdot (k \nabla T), \qquad -k \frac{\partial T}{\partial n} = h(T - T_\infty) \text{ on } \Gamma_c$$

### Implementation From Scratch
* **Isoparametric Element Formulation:** Discretized the rectangular domain using **4-node bilinear quadrilateral (Q4) elements**, mapping each physical element to a reference square $$(\xi, \eta) \in [-1, 1]^2$$ via shape functions $$N_i(\xi, \eta)$$ and Jacobian transformations $$J(\xi, \eta)$$.
* **Numerical Integration & Global Assembly:** Evaluated element-level consistent capacitance (mass) matrices $$\mathbf{M}^e$$, conduction stiffness matrices $$\mathbf{K}^e$$, and convective boundary line integrals using Gauss-Legendre quadrature, scattering local entries into the global semi-discrete system:

$$\mathbf{M}\dot{\mathbf{T}} + (\mathbf{K}_{\text{cond}} + \mathbf{K}_{\text{conv}})\mathbf{T} = \mathbf{f}_{\text{conv}}$$

* **Convective Boundary Enforcement:** Integrated Robin boundary conditions directly into the global stiffness matrix and thermal load vector rather than approximating surface fluxes with fixed Dirichlet temperatures.
* **Time Integration:** Advanced the semi-discrete ODE system in time to track thermal front propagation, boundary cooling, and approach to steady state.

![2D Transient Heat Diffusion FEM Contours](/assets/images/fem-heat-conduction.png)
*Placeholder: Multi-timestamp temperature contour plot (or looping GIF) showing transient 2D thermal diffusion and convective boundary gradients across the Q4 mesh.*

---

## 2. 1D Acoustic Pressure Wave Propagation (Burst Pipe)

### Problem & Governing Equations
A sudden pipe rupture generates steep pressure and velocity transients that travel at the acoustic wave speed $$c$$ and reflect off pipe boundaries. Because hyperbolic wave equations lack natural physical diffusion, poor discretization choices rapidly introduce either catastrophic instability or artificial numerical smearing.

### Scheme Comparison & Stability Analysis
Discretized the 1D acoustic wave system using Finite Difference spatial stencils and benchmarked three time-marching strategies across varying Courant-Friedrichs-Lewy ($$\text{CFL} = c\Delta t / \Delta x$$) numbers:

| Time-Integration Scheme | Stability Constraint | Key Numerical Characteristics |
| :--- | :--- | :--- |
| **Explicit Finite Difference** | Conditionally stable ($$\text{CFL} \le 1$$) | Lowest per-step cost; blows up immediately if $$\Delta t$$ violates the CFL bound |
| **4th-Order Runge-Kutta (RK4)** | Conditionally stable (expanded stability region) | High temporal accuracy and low phase/amplitude error for sharp wave fronts without matrix inversion |
| **Implicit Scheme** | Unconditionally stable | Permits large time steps without divergence, trading per-step linear solves and elevated numerical dissipation at high CFL |

![1D Acoustic Wave Propagation Scheme Comparison](/assets/images/acoustic-wave-comparison.png)
*Placeholder: Overlay plot comparing pressure wave profiles $$p(x, t)$$ across explicit, implicit, and RK4 integrators (highlighting wave-front preservation vs. numerical dissipation/dispersion).*

---

## 3. Custom Banded Linear Solvers for Pentadiagonal Systems

### Motivation
Higher-order finite difference stencils, biharmonic beam equations, and implicit 2D/4th-order PDE discretizations frequently produce large **pentadiagonal linear systems** ($$A\mathbf{x} = \mathbf{b}$$) where non-zero entries occupy only the main diagonal and two adjacent sub-/super-diagonals. Running dense Gaussian elimination wastes $$O(N^3)$$ operations and $$O(N^2)$$ memory multiplying zeros.

### Implemented Algorithms
* **Banded Pentadiagonal LU Decomposition (Direct):** Stored only the five active bands rather than the full $$N \times N$$ array, restricting elimination and forward/backward substitution strictly to non-zero band offsets to achieve **$$O(N)$$ computational complexity** and linear memory scaling.
* **Successive Over-Relaxation — SOR (Iterative):** Implemented a banded Gauss-Seidel sweep accelerated by relaxation factor $$\omega \in (1, 2)$$, tracking residual norm convergence $$\|\mathbf{b} - A\mathbf{x}^{(k)}\|_2$$ against relaxation tuning:

$$x_i^{(k+1)} = (1 - \omega)x_i^{(k)} + \frac{\omega}{a_{ii}}\left(b_i - \sum_{j < i} a_{ij}x_j^{(k+1)} - \sum_{j > i} a_{ij}x_j^{(k)}\right)$$

![Pentadiagonal Solver Runtime & Convergence Benchmark](/assets/images/pentadiagonal-solver-benchmark.png)
*Placeholder: Log-log runtime scaling plot (Banded LU vs. SOR vs. dense `np.linalg.solve`) and/or SOR iteration count vs. relaxation factor $$\omega$$.*

### Key Engineering Takeaways
* **Exploiting Sparsity Pays Off Immediately:** Specialized banded LU matches machine-precision accuracy while scaling linearly with grid refinement, making high-resolution implicit PDE sweeps feasible in pure Python.
* **Direct vs. Iterative Trade-offs:** For 1D pentadiagonal systems, banded direct LU outperforms iterative SOR in both speed and determinism, whereas SOR's minimal memory footprint and tunable convergence become essential once problem bandwidth expands in 2D/3D domains.

*Source code available upon request for technical review.*

[← Back to Portfolio](/)
