# Quantum Sensor Simulation – Work Plan

## Project: Exploiting Phase-Transition-Like Behavior in Quantum Walk Splitting Probabilities for Precision Sensing

**Based on:** Singh, Kessler & Barkai, "Transition in Splitting Probabilities of Quantum Walks" (arXiv:2601.16111v1)

**Goal:** Validate via Mathematica simulation that the sharp transition at τ_c = 2π/ΔE can be exploited as a precision quantum sensor for detecting changes in energy bandwidth (and by extension, physical parameters that shift the Hamiltonian spectrum).

---

## Phase 1: Core Algorithm Validation (Notebook Sections 1–4)

### 1.1 – Reproduce the Paper's Core Results
- **Implement the tight-binding Hamiltonian** H = -γ Σ (|x⟩⟨x+1| + |x+1⟩⟨x|) for N sites
- **Build the unitary evolution operator** U(τ) = exp(-iHτ)
- **Implement the measurement protocol** (Steps 1–5 from the paper):
  - Survival operator: S = [(1 - |xL⟩⟨xL| - |xR⟩⟨xR|) U(τ)]
  - First-detection amplitudes: ϕ_n^(α) = ⟨xα| U(τ) S^(n-1) |ψ₀⟩
  - Splitting probability: P_α = Σ |ϕ_n^(α)|²
- **Validate against Figure 2** of the paper (N=5, x₀=4): reproduce P_L(4) vs τ

### 1.2 – Implement the Superposition Mapping
- Construct auxiliary states |d±⟩ = (|xL⟩ ± |xR⟩)/√2
- Implement single-target detection amplitudes χ_n^(±) via Eq. (SM2)
- Verify ϕ_n^(L) = (χ_n^(+) + χ_n^(-))/√2 (Eq. SM1)
- Cross-validate splitting probabilities from both methods

### 1.3 – Critical Sampling Time Verification
- Compute energy eigenvalues E_k = -2cos(πk/(N+1)) for the tight-binding model
- Calculate ΔE = E_max - E_min = 4γ (bandwidth)
- Verify τ_c = 2π/ΔE = π/(2γ)
- Demonstrate the flat (universal P=1/2) regime for τ < τ_c
- Demonstrate the fluctuating (non-universal) regime for τ > τ_c

### 1.4 – Eigenvalue Analysis of Survival Operators
- Compute eigenvalues {λ±} of S+ and S- as a function of τ
- Show all eigenvalues lie on the unit circle for τ < τ_c (unitary-like)
- Show eigenvalues move inside the unit circle for τ > τ_c (dissipative)
- Reproduce the spectral reorganization at the transition point

---

## Phase 2: Sensor Design Simulation (Notebook Sections 5–7)

### 2.1 – Sensitivity Analysis: ∂P_L/∂(ΔE) Near the Critical Point
- **Core sensing principle:** Changes in ΔE shift τ_c, causing large changes in P_L when operating at fixed τ ≈ τ_c
- Compute the derivative ∂P_L/∂γ (since ΔE = 4γ) as a function of τ
- Show the derivative diverges/peaks near τ_c → **maximum sensitivity**
- Compare sensitivity in the flat regime (τ ≪ τ_c) vs. near-critical vs. fluctuating regime

### 2.2 – Sensor Operating Point Optimization
- For a given target parameter (γ), find the optimal τ_operating that maximizes |∂P_L/∂γ|
- Study how sensor sensitivity scales with system size N
- Determine the optimal initial state |ψ₀⟩ for maximum sensitivity
- Map the "sensitivity landscape" as a 2D heatmap: (τ, x₀) → |∂P_L/∂γ|

### 2.3 – Signal-to-Noise Model
- Model measurement noise: after M repetitions, the estimated splitting probability has statistical uncertainty ~ 1/√M
- Define the minimum detectable change δγ_min = σ_P / |∂P_L/∂γ|
- Plot δγ_min vs τ and vs N → demonstrate quantum advantage near τ_c
- Compare against classical random walk sensitivity (linear, no phase transition)

---

## Phase 3: Large-Scale Validation & Stress Testing (Notebook Sections 8–10)

### 3.1 – Scaling Study (N = 5 to N = 500)
- Run the splitting probability computation for increasing N
- Verify τ_c = 2π/ΔE holds for all N
- Study how the sharpness of the transition increases with N (finite-size scaling)
- Benchmark computation time; identify N limits for exact diagonalization

### 3.2 – Robustness Testing (Large Dataset Simulations)
- **Parameter sweep dataset:** Generate 10,000+ (τ, γ, N, x₀) combinations
- Compute P_L for each → export as structured dataset
- Statistical analysis: confirm universality (P_L = 1/2) below τ_c across all parameters
- Test with perturbations:
  - **Disorder:** Random on-site potential H → H + Σ ε_x |x⟩⟨x| (ε_x ~ Normal(0, σ))
  - **Non-uniform hopping:** γ_x varies site-to-site
  - **Decoherence model:** Add phenomenological damping to U(τ)
- Quantify how robustly the phase transition survives under realistic imperfections

### 3.3 – Alternative Hamiltonians
- Test on 2D lattice (square grid)
- Test on ring topology (periodic boundary conditions)
- Test with long-range hopping (power-law decay)
- Verify that τ_c = 2π/ΔE generalizes (as conjectured by the authors)

---

## Phase 4: Device Concept Simulation (Notebook Sections 11–13)

### 4.1 – Photonic Waveguide Array Simulation
- Model an array of N coupled optical waveguides (evanescent coupling = γ)
- The "measurement" = segmented waveguides with photodetectors
- Simulate: perturbation of coupling γ → γ + δγ (e.g., temperature, strain)
- Show that the splitting ratio at the output changes dramatically near τ_c
- This models a real interferometric sensor

### 4.2 – Trapped Ion / Qubit Implementation Sketch
- Map the tight-binding chain to a qubit register (N qubits)
- Define the quantum circuit: Trotterized U(τ) + mid-circuit measurements
- Estimate circuit depth and gate count for N = 5, 10, 20
- Simulate the sensor protocol as a quantum circuit (using Mathematica's QuantumFramework if available, or matrix simulation)

### 4.3 – Sensor Performance Dashboard
- Interactive Mathematica Manipulate panel:
  - Sliders: N, τ, γ, x₀, disorder strength σ
  - Real-time plots: P_L vs τ, eigenvalue spectrum, sensitivity ∂P_L/∂γ
  - Traffic-light indicator: "Operating in sensitive regime" (green) vs "Universal regime" (red)

---

## Phase 5: Documentation & Deliverables (Notebook Section 14)

### 5.1 – Results Summary
- Key finding validation table (paper result → our reproduction → match?)
- Sensor concept feasibility assessment
- Scaling limits and practical constraints

### 5.2 – Exported Datasets
- CSV/JSON exports of all large parameter sweeps
- Plots exported as high-resolution PDFs
- Summary statistics and sensitivity curves

### 5.3 – Next Steps Recommendations
- Identify most promising physical platform (waveguide vs qubit vs trapped ion)
- Define requirements for a proof-of-concept experiment
- List open theoretical questions (e.g., multi-target, higher dimensions)

---

## Timeline Estimate

| Phase | Effort | Dependencies |
|-------|--------|-------------|
| Phase 1: Core validation | 2–3 days | None |
| Phase 2: Sensitivity analysis | 2–3 days | Phase 1 |
| Phase 3: Large-scale testing | 3–4 days | Phase 1 |
| Phase 4: Device simulation | 3–4 days | Phases 1 & 2 |
| Phase 5: Documentation | 1–2 days | All phases |
| **Total** | **~2–3 weeks** | |

---

## File Structure

```
quantum-sensor-simulation/
├── WORK_PLAN.md                          ← This file
├── QuantumSensorSimulation.nb            ← Main Mathematica notebook
├── outputs/
│   ├── splitting_probability_validation.pdf
│   ├── sensitivity_landscape.pdf
│   ├── scaling_study.pdf
│   ├── robustness_analysis.pdf
│   ├── parameter_sweep_results.csv
│   └── sensor_performance_summary.pdf
└── README.md                             ← Quick-start guide
```
