# Modeling Orientation Selectivity in the Visual Cortex (V1)

A computational neuroscience project investigating excitatory–inhibitory population dynamics, lateral inhibition, and orientation tuning using the Wilson–Cowan model.

**Author:** Tatevik Petrosyan · American University of Armenia · CS226 Mathematical Modeling Applications · Fall 2026

This is a mathematical model of one aspect of early visual processing and a potential computational foundation for the longer-term Artificial Occipital Lobe (AOL) research concept. It is not a validated neural interface or a clinical device.

## Overview

The project studies how a simplified network of orientation-selective cortical columns responds to a noisy, broad orientation stimulus. It combines nonlinear dynamical systems analysis with numerical simulation.

- Analyze an isolated excitatory–inhibitory column under two external input conditions using phase planes, nullclines, Newton–Raphson refinement, and Jacobian eigenvalues.
- Model 128 coupled columns on a periodic orientation ring, with narrow excitatory and wider inhibitory Gaussian connectivity kernels.
- Integrate the 256-dimensional network state with a custom vectorized fourth-order Runge–Kutta (RK4) solver (400 steps, step size 0.05, final time 20).
- Compare the normalized input and final excitatory response; visualize the network's spatiotemporal evolution.

## Mathematical model

The single-column equations are

```math
\begin{aligned}
\dot E &= -E+S(w_{ee}E-w_{ei}I+I_{\mathrm{visual}}),\\
\dot I &= -I+S(w_{ie}E-w_{ii}I),\\
S(u)&=\frac{1}{1+e^{-u}}.
\end{aligned}
```

The network replaces the scalar couplings with matrices defined through periodic angular distance. The numerical implementation uses NumPy array operations for the population updates.

## Results

### Single-column stability

| Visual input | Equilibrium (E, I) | Jacobian eigenvalues | Local classification |
|---:|---|---|---|
| -1.5 | (0.0207, 0.3633) | -1.140 ± 0.398i | Stable focus |
| +0.5 | (0.1327, 0.5102) | -0.732 ± 1.010i | Stable focus |

![Phase-plane comparison for resting and stimulated inputs](figures/phase_plane.webp)

### Orientation ring

| Recorded quantity | Value |
|---|---:|
| Columns | 128 |
| State variables | 256 |
| RK4 steps | 400 |
| Input above-threshold half-span | 1.2885 rad |
| Output above-threshold half-span | 1.0063 rad |
| Relative half-span reduction | 21.9% |
| Peak final excitatory activity | 0.0214 |

![Normalized input, cortical output, and spatiotemporal evolution](figures/sharpening_results.webp)

**Interpretation:** In this seeded synthetic experiment, the final response has a narrower above-threshold span. The original report calls this statistic HWHM, but the implementation measures half the distance between the first and last samples above the midrange threshold; it does not require a contiguous peak and does not account for periodic wrapping. It therefore should not be treated as a robust conventional HWHM measurement. There is no separate quantified noise-reduction or clinical result.

## Reproduce locally

Requires Python 3.12 (the notebook code was run using Python 3.12.16, NumPy 2.3.5 and Matplotlib 3.10.8).

```bash
python -m venv .venv
```

Activate the environment (Windows PowerShell: `.\.venv\Scripts\Activate.ps1`; macOS/Linux: `source .venv/bin/activate`), then:

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

Open [orientation_selectivity.ipynb](notebooks/orientation_selectivity.ipynb), select the Python environment, and run all cells in order. No external data download is required. The original synthetic random seed is fixed at 42. New plots are saved to the ignored `generated/` directory, preserving the submitted result images.

The code cells were executed end-to-end locally and the original numerical results reproduced. The JupyterLab dependency installation itself was not tested in a fresh environment.

## Project materials

- [Notebook](notebooks/orientation_selectivity.ipynb) — model, equilibrium analysis, vectorized solver and simulation.
- [Final report](docs/final_report.pdf) — original submitted report (public-sharing copy with instructor email removed).
- [Presentation slides](docs/presentation_slides.pdf) — original final presentation (public-sharing copy with instructor email removed).
- [Figures](figures/) — original phase portraits and sharpening experiment.

The portfolio notebook corrects outdated Python metadata, inconsistent explanatory kernel widths, duplicate fixed-point results, and the width-statistic label while retaining the original model parameters and random seed. The report and slides retain their original scientific wording; interpret the recorded HWHM values using the clarification above.

## Limitations and future work

- One seeded synthetic stimulus and one parameter configuration do not establish general robustness or causal effects of lateral inhibition.
- Extend evaluation with multiple random seeds, a control network, circular contiguous-peak width, convergence and parameter-sensitivity checks.
- A future spatial-orientation model could extend the ring to a two-dimensional visual field. Biological fidelity would require independent validation.

## Reference

H. R. Wilson and J. D. Cowan, “Excitatory and inhibitory interactions in localized populations of model neurons,” *Biophysical Journal*, 12(1), 1–24 (1972).
