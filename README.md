# Quantum-HRL for Vehicular Edge Computing

This repository contains the code, data assets, figures, and paper artifacts for
Quantum-Enhanced Hierarchical Reinforcement Learning (Quantum-HRL) in
multi-layer non-terrestrial vehicular edge computing.

The main simulation studies task offloading over a four-tier T-NTN topology
(RSU, LAP, HAP, LEO) using LuST mobility traces, realistic communication and
compute models, and quantum-inspired decision components:

- A Variational Quantum Circuit (VQC) policy for tier and offloading-ratio
  decisions.
- A QAOA node selector for per-tier edge-node assignment.
- Bayesian optimization for noise-robust QAOA parameter refinement.
- Classical baselines including Random, Greedy, Single-DQN, Classical-HRL, and a
  TinyClassical-PG parameter-matched control.

## Repository Layout

```text
.
├── simulation/              # Canonical experiment code and generated results
├── EC_HRL_Baseline/         # Original classical HRL baseline assets
├── Lust_dataset/            # LuST SUMO scenario documentation/license
├── overleaf/                # Paper figure assets
├── paper/                   # Paper-related material
├── quantum_hrl_paper.tex    # Main LaTeX source
├── Main_paper.pdf           # Current paper PDF
└── references.bib           # Bibliography
```

Key simulation files:

```text
simulation/config.py             # Single source of experiment configuration
simulation/paper_results.py      # Canonical paper-facing experiment driver
simulation/quantum_hrl.py        # Quantum-HRL and classical agents
simulation/tntn_environment.py   # T-NTN environment
simulation/vqc_circuit.py        # VQC implementation
simulation/qaoa_solver.py        # QAOA node selection
simulation/lust_mobility.py      # LuST mobility provider/cache loader
simulation/EXPERIMENT_RESULTS.md # Results log and interpretation
```

Note: `simulation/run_experiments.py` is kept for legacy figure generation and
is marked deprecated in the source. Use `simulation/paper_results.py` for
reported comparison numbers.

## Setup

Python 3.10+ is recommended.

```bash
cd simulation
python -m venv ../.venv_hrl
source ../.venv_hrl/bin/activate
pip install -r requirements.txt
```

Dependencies are listed in `simulation/requirements.txt` and include
PennyLane, NumPy, SciPy, scikit-learn, scikit-optimize, NetworkX, SymPy, and
Matplotlib.

## Quick Run

From the repository root:

```bash
cd simulation
python paper_results.py --quick
```

This runs a small sanity-check version of the experiment and writes:

```text
simulation/paper_results.json
simulation/results_manifest.json
```

## Reproduce Paper-Facing Results

Default 5-seed run:

```bash
cd simulation
python paper_results.py
```

10-seed verification run:

```bash
cd simulation
python paper_results.py --seeds 10 --abl-seeds 5 --tag _10seed_verify
```

Heavy-load regime:

```bash
cd simulation
QHRL_HEAVY_LOAD=1 python paper_results.py --tag _heavy
```

Full-day LuST cache run:

```bash
cd simulation
QHRL_LUST_CACHE=simulation/lust_roi_trajectories_24h.npz \
  python paper_results.py --tag _24h
```

The driver records provenance in `results_manifest*.json`, including
configuration hash, seeds, package versions, git commit/dirty status, mobility
source, output files, and wall-clock time.

## Main Findings

See `simulation/EXPERIMENT_RESULTS.md` for the full results log. The current
interpretation is intentionally conservative:

- Quantum-HRL is competitive with Classical-HRL on latency, but does not show a
  statistically significant latency advantage in the reported seed-level tests.
- Quantum-HRL keeps a much smaller online trainable footprint: 24 parameters vs
  20,224 for Classical-HRL in the default configuration.
- The VQC component is essential in ablations.
- QAOA is most useful under heavier or more diverse load, where node selection
  among loaded nodes matters.
- Bayesian optimization is most clearly justified for noise robustness rather
  than mean-latency improvement.
- The parameter-matched TinyClassical-PG control helps separate the quantum
  representation claim from a simple low-parameter-count artifact.

## Data

The repository includes LuST scenario documentation under `Lust_dataset/` and
prebuilt mobility caches used by the simulator:

```text
simulation/lust_roi_trajectories.npz
simulation/lust_roi_trajectories_24h.npz
```

The default configuration uses the 17:00-18:00 LuST window over a dense 3 km ROI.
Configuration values are centralized in `simulation/config.py`.

## Generated Outputs

Common outputs include:

```text
simulation/paper_results*.json
simulation/results_manifest*.json
simulation/figures/
overleaf/figures/
```

Legacy figure scripts in `simulation/fig_*.py`, `simulation/make_*_fig.py`, and
`simulation/visualize_results.py` can regenerate visual assets when needed.

## License and Attribution

LuST scenario material is distributed with its own MIT license in
`Lust_dataset/LICENSE.md`. The classical baseline directory also includes its
own license in `EC_HRL_Baseline/LICENSE`.

When citing the LuST scenario, refer to the publication details in
`Lust_dataset/README.md`.
