# Quantum Sensor Simulation

## Based on: Singh, Kessler & Barkai, "Transition in Splitting Probabilities of Quantum Walks" (arXiv:2601.16111v1)

### Quick Start

1. Open `QuantumSensorSimulation.nb` in Wolfram Mathematica (v13+ recommended)
2. Evaluate All Cells (`Ctrl+Shift+Enter` or Evaluation → Evaluate Notebook)
3. Results are exported to `outputs/`

### What This Simulates

The notebook validates the idea that the sharp phase transition in quantum walk splitting probabilities (at critical sampling time τ_c = 2π/ΔE) can be used as a **precision quantum sensor**. Operating near τ_c amplifies sensitivity to changes in the Hamiltonian's energy bandwidth.

### Notebook Sections

| Section | What It Does |
|---------|-------------|
| 1–2 | Reproduces paper's Figure 2 (validation) |
| 3 | Validates the superposition mapping (Eq. SM1) |
| 4 | Eigenvalue analysis & phase transition verification |
| 5 | Sensor sensitivity analysis: ∂P_L/∂γ near τ_c |
| 6 | Signal-to-noise model & minimum detectable δγ |
| 7 | Scaling study N = 5 to 200 |
| 8 | Robustness under Anderson disorder |
| 9 | Large-scale parameter sweep (10,000+ points) |
| 10 | Photonic waveguide sensor simulation |
| 11 | Interactive dashboard (Manipulate) |

### Requirements

- Wolfram Mathematica 13.0+
- ~4 GB RAM for large-scale sweeps (N ≤ 200)
- Parallel kernels recommended for speed

### See Also

- `WORK_PLAN.md` – Full 5-phase development plan
