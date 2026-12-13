# Exoplanet Radial-Velocity MCMC & Mass–Radius Inference (`K2-24`)

A scientific Python pipeline that models multi-planet **Keplerian radial-velocity (RV)** observations using **Markov Chain Monte Carlo (`emcee`)** Bayesian inference, derives planetary minimum masses ($M_p \sin i$), and combines spectroscopic masses with transit radii to constrain bulk densities and internal compositions.

## Physical & Mathematical Methodology

1. **Kepler's Equation & Orbital Kinematics:** Solves $M(t) = E(t) - e \sin E(t)$ via vectorized Newton–Raphson iteration and evaluates true anomaly $\nu(t)$ to compute line-of-sight stellar reflex motion:
   $$v_r(t) = \gamma + \sum_{j} K_j \left[\cos(\nu_j(t) + \omega_j) + e_j \cos\omega_j\right]$$
2. **Bayesian Parameter Estimation:** Parameterizes orbital eccentricity via $(\sqrt{e}\cos\omega, \sqrt{e}\sin\omega)$ to eliminate boundary bias near circular orbits, fits a stellar RV jitter term $\sigma_{\text{jit}}$, and samples the posterior distribution with an affine-invariant ensemble sampler (`emcee`, 32 walkers $\times$ 1,500 steps).
3. **Mass–Radius Bulk Composition:** Converts RV semi-amplitudes $K_j$ into planetary masses ($M_\oplus$) and pairs them with K2 transit radii ($R_b = 5.40\,R_\oplus$, $R_c = 7.50\,R_\oplus$) to infer low bulk densities ($\rho_p \sim 0.3\text{--}0.6\;\text{g cm}^{-3}$) indicative of extended H/He volatile envelopes.

## Generated Diagnostic Plots

### 1. Multi-Planet Keplerian RV Time Series & Phase-Folded Curves
![K2-24 Radial Velocity Fit](results/k2_24_rv_fit.png)

### 2. Exoplanet Mass–Radius Composition Diagram
![K2-24 Mass-Radius Diagram](results/k2_24_mass_radius.png)

### 3. MCMC Posterior Corner Plot
![K2-24 MCMC Corner Plot](results/k2_24_corner.png)

## Execution

Open `rv_mcmc_pipeline.ipynb` directly in Google Colab via the badge at the top of the notebook, or install dependencies locally:

```bash
pip install -r requirements.txt
