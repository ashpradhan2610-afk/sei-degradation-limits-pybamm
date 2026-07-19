# sei-degradation-limits-pybamm
### A PyBaMM Simulation Study Validated Against NASA Battery Aging Data

## Overview

This project simulates lithium-ion battery discharge behavior and cycling degradation using [PyBaMM](https://pybamm.org/), and benchmarks the simulated capacity fade against real experimental aging data (NASA B0005 cell) to assess the strengths and limits of a single-mechanism (SEI-only) degradation model.

## Motivation

Battery datasheets typically report three standard characterization results: rate capability, temperature sensitivity, and cycle life. This project reproduces all three computationally, then goes a step further — asking whether a simplified physics-based degradation model can actually predict real-world aging, using NASA's public battery aging dataset as ground truth.

## Project Stages

| Stage | What it does | Key concept |
|---|---|---|
| 1. Rate capability | Discharge at 0.5C–5C, compare capacity/voltage curves | Butler-Volmer kinetics, diffusion limitation at high current |
| 2. Temperature sensitivity | Discharge at -10°C to 40°C | Arrhenius-type temperature dependence of diffusion & kinetics |
| 3. Cycle life (SEI degradation) | 300-cycle CC-CV simulation with SEI growth enabled | SEI consumes cyclable lithium; identified and explained a numerical equilibration transient in early cycles |
| 4. Real-data validation | Overlaid simulated fade curve against NASA B0005 real aging data (168 cycles) | Assessed whether SEI-only fade matches real-world degradation rate |

## Key Result

<p align="center">
  <img src="simulated_vs_real_capacity_fade.png" width="600">
</p>

The SEI-only simulated model faded far more slowly than the real B0005 cell — the real cell lost ~30% capacity by cycle 168, while the simulation was still in its initial equilibration phase over a similar cycle range.

## Conclusion

A single-mechanism (SEI-only) degradation model significantly underpredicts real-world Li-ion capacity fade. This indicates that real battery aging is governed by multiple concurrent mechanisms — SEI growth, lithium plating, particle/electrode mechanical degradation, and electrolyte depletion — rather than any one dominant pathway. Part of the gap also reflects parameter mismatch: this study used PyBaMM's default cell parameters rather than parameters specific to the B0005 cell's actual materials and geometry, meaning the comparison is qualitative (trend/behavior) rather than a quantitative prediction.

This mirrors a genuinely active area in battery R&D: accurate lifetime prediction requires multi-mechanism degradation models, not single-effect approximations.

## Tools & Data

- **Simulation:** [PyBaMM](https://pybamm.org/) (DFN model, SEI = "ec reaction limited")
- **Real data:** [NASA Li-ion Battery Aging Dataset](https://data.nasa.gov/dataset/li-ion-battery-aging-datasets) (cell B0005)
- **Environment:** Google Colab, Python (pandas, scipy.io, matplotlib)

## Limitations

- Simulated cell uses PyBaMM's default parameter set, not B0005-specific materials parameters
- Degradation model includes only SEI growth (no plating, no mechanical fade)
- Early simulated cycles show a numerical equilibration transient unrelated to real degradation — excluded from direct fade-rate interpretation, marked explicitly in the comparison plot

## Files

- `pybamm_project.ipynb` — full notebook, all 4 stages + conclusion
- `B0005_capacity_fade.csv` — extracted real capacity-vs-cycle data from NASA's raw `.mat` file
- `simulated_vs_real_capacity_fade.png` — key comparison plot
