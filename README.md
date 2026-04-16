# Flat-Adaptive Radial Heat Kernel (Power-Law Branch, Origin Source)

**ID:** `eq-flat-adaptive-radial-heat-kernel-power-law-branch-origin`  
**Tier:** derived  
**Score:** 84  
**Units:** OK  
**Theory:** PASS-WITH-ASSUMPTIONS  

## Equation

$$
K_f(r,t)=\frac{\lvert S^{d_{\mathrm{eff}}-1}\rvert}{2\pi\lambda_0 r_0^{-\beta}}(4\pi t)^{-d_{\mathrm{eff}}/2}\exp\!\left(-\frac{r^2}{4t}\right),\quad d_{\mathrm{eff}}=\beta+2,\quad \pi_f(r)=\pi\lambda_0(r/r_0)^\beta
$$

## Description

Proposed flat-adaptive fundamental solution for the radial heat equation in the power-law branch. Because \Delta_f^{rad}u=u''+((\beta+1)/r)u' is exactly the Euclidean radial Laplacian in effective dimension d_eff=\beta+2, the origin-source heat kernel has the standard Gaussian shape with a normalization fixed by the flat shell measure w_f(r)=2\pi\lambda_0 r_0^{-\beta}r^{\beta+1}. This is a transport/diffusion bridge result inside the \pi_f operator framework, not a claim about replacing ordinary Euclidean \pi.

## Assumptions

- Power-law flat branch: \pi_f(r)=\pi\lambda_0(r/r_0)^\beta with \lambda_0>0
- Radial sector only, with heat equation \partial_t u=\Delta_f^{rad}u
- Kernel is normalized with respect to the flat shell measure d\mu_f=w_f(r)dr, where w_f(r)=2\pi\lambda_0 r_0^{-\beta}r^{\beta+1}
- Origin-source fundamental-solution interpretation requires locally finite shell measure near r=0, so \beta>-2

## Repository Structure

```
images/       # Visualizations, plots, diagrams
derivations/  # Step-by-step derivations and proofs
simulations/  # Computational models and code
data/         # Numerical data, experimental results
notes/        # Research notes and references
```

## Links

- [TopEquations Leaderboard](https://rdm3dc.github.io/TopEquations/leaderboard.html)
- [TopEquations Main Repo](https://github.com/RDM3DC/TopEquations)
- [Certificates](https://rdm3dc.github.io/TopEquations/certificates.html)

---
*Part of the [TopEquations](https://github.com/RDM3DC/TopEquations) project.*
