# Pilot-gated quadratic–neural residual equalization for PAM-4 VLC

Simulation code, raw results, tables and figures for the paper



The study asks a narrow, practical question: **once an adaptive quadratic (second-order Volterra) equalizer is in place, does a pilot-updated neural correction add measurable value when LED compression and channel memory change?** The code simulates a normalized behavioral PAM-4 visible light communication (VLC) link. It compares linear, quadratic, higher-order polynomial and random-feature neural receivers with a *pilot-gated* quadratic–neural residual receiver whose held-out gate can switch the neural path off.

**Key finding.** Over 100 independent runs, the gated neural residual is statistically indistinguishable from the quadratic receiver in the shifted condition. In the severe condition it improves BER by only about 0.9%. Fitting the quadratic receiver on all pilot labels, or adding seven diagonal cubic terms (43 coefficients), gives two to three times larger gains at about one-eighth of the inference cost.

> ⚠️ **Scope.** The LED compression (`tanh`) and three-tap memory are *uncalibrated behavioral models*. They are not fitted to a measured LED or channel. The results describe the algorithms’ behavior, not the robustness of a particular LED.

---

## Repository layout

```
pilot-gated-vlc-equalizer/
├── src/pgvlc/              # the simulation package
│   ├── channel.py          # PAM-4 alphabet, LED compression, memory, noise, DC removal, windows (Sec. 3)
│   ├── receivers.py        # all receivers, ridge fits, gates, BER (Sec. 4, 5.2)
│   ├── experiment.py       # one independent run (seed) of an experiment
│   └── stats.py            # paired t / bootstrap / Wilcoxon statistics (Sec. 5.3)
├── config/experiments.json # seed sets and settings of every experiment (Table 9)
├── scripts/
│   ├── run_experiments.py  # Monte Carlo runs  -> results/raw/*.csv
│   ├── make_tables.py      # tables            -> results/tables/*.csv, *.md
│   ├── make_figures.py     # figures 4-11      -> results/figures/*.png
│   └── run_all.py          # everything in one command
├── results/
│   ├── raw/                # run-level results (one row per run x condition x SNR)
│   ├── tables/             # every results table of the paper (+ supplementary tables)
│   └── figures/            # every data figure of the paper
├── tests/                  # quick correctness and reproducibility tests
├── docs/
│   ├── REPRODUCIBILITY.md  # map: paper table/figure -> experiment -> script -> output file
│   └── RESULTS_COLUMNS.md  # meaning of every column in results/raw/*.csv
├── requirements.txt        # exact library versions used for the paper
├── environment.yml         # conda alternative
├── CITATION.cff
└── LICENSE                 # MIT
```

## Installation

Python 3.10 or newer works. The paper's results were produced with Python 3.13.18 and the exact versions in `requirements.txt`.

```bash
git clone https://github.com/<your-user>/pilot-gated-vlc-equalizer.git
cd pilot-gated-vlc-equalizer
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

With conda instead: `conda env create -f environment.yml && conda activate pgvlc`.

## Quick start

```bash
pytest -q                                   # 5 tests, about 1 s
python scripts/run_experiments.py --quick   # 3 seeds per experiment, about 15 s (smoke test)
python scripts/run_all.py --jobs 4          # full reproduction, a few minutes on 4 cores
python scripts/run_all.py --skip-sim        # rebuild tables and figures from the included raw CSVs
```

The complete raw results are already in `results/raw/`. You can inspect every table and figure without running anything.

## What each experiment reproduces

| Experiment | Seeds (runs) | Paper output |
|---|---|---|
| `E0_baseline5` | 400–404 (5) | Five-seed protocol: Tables 6–8, Figures 4–6, 8, 9 |
| `E0_pilot_sensitivity` | 400–404 (5) | Figure 7 (fresh pilots per budget, shared payload) |
| `E1_main100` | 1000–1099 (100) | Tables 10–11, Figure 10, Sections 6.7–6.9 |
| `E2_realism` | 2000–2049 (50) | Table 12: causal DC tracking and reduced look-ahead (Section 6.10) |
| `E3_sweep` | 3000–3039 (40 per cell) | Figure 11: 5 × 5 compression–memory sweep (Section 6.11) |
| `E4_pilots` | 4000–4099 (100) | Table 13: pilot budget, overhead and net efficiency (Section 6.12) |

Figures 1–3 of the paper are schematic diagrams and are not generated from data. `docs/REPRODUCIBILITY.md` gives the file-by-file mapping.

## Receivers implemented

| Name in code | Receiver | Coefficients | Fitting labels |
|---|---|---|---|
| `linear` | Adaptive linear | 8 | 384 |
| `quadratic` | Adaptive quadratic (second-order Volterra) | 36 | 384 |
| `frozen` | Neural readout trained offline only (distribution-shift diagnostic) | 65 | 0 |
| `adaptive_nn` | Random-feature neural readout fitted to current pilots | 65 | 384 |
| `ungated` | Quadratic + adapted neural residual, weight fixed to 1 | 36 + 65 | 384 |
| `proposed` | **Pilot-gated residual**: weight chosen on 128 held-out pilots by MSE | 36 + 65 | 384 + 128 |
| `gate_ser`, `gate_margin` | Same, gate chosen by held-out symbol-error rate / decision-margin loss | 36 + 65 | 384 + 128 |
| `gate_oracle` | Same, weight chosen with payload BER (not realizable; upper bound) | 36 + 65 | — |
| `zeroprior` | Gated residual with the offline prior set to zero | 36 + 65 | 384 + 128 |
| `quad_full` | Quadratic fitted on all pilots | 36 | 512 |
| `quadmp`, `quadmp_full` | Quadratic + 7 diagonal cubic terms (memory polynomial) | 43 | 384 / all |
| `cubic`, `cubic_full` | Full third-order Volterra | 120 | 384 / 512 |

## Reproducibility guarantees

* Every run draws all of its random numbers from `numpy.random.default_rng(seed)` (PCG64), in a fixed order: offline stream → hidden map → for each operating point and SNR, pilot block → payload. Receivers only consume data, so adding or removing a receiver never changes the results of the others.
* With the versions in `requirements.txt`, `scripts/run_experiments.py` regenerates `results/raw/*.csv` bit for bit. Parallel runs (`--jobs`) give identical output.
* All hyperparameters are defined in one place: `src/pgvlc/receivers.py` (ridge coefficients, hidden-layer size, weight distributions, gate grid, pilot split) and `src/pgvlc/channel.py` (drive, LED and memory parameters). Seed sets are in `config/experiments.json`.

## Main parameters (Table 4 of the paper)

| Parameter | Value |
|---|---|
| Modulation | Unit-energy PAM-4, Gray labels 00, 01, 11, 10 |
| LED drive | u = 0.5 + 0.15x (normalized units) |
| LED compression | p = tanh(κu) / tanh(κ) |
| Memory | 3 taps, h_l ∝ a^l |
| Conditions (κ, a) | nominal (1.7, 0.35), shifted (3.1, 0.52), severe (4.1, 0.65) |
| Electrical SNR | 12, 16, 20, 24, 28 dB |
| Window | 7 samples (3 future samples unless stated) |
| Offline training | 25,000 nominal windows at 24 dB |
| Pilot block | 512 symbols: 384 fitting + 128 gate selection |
| Payload per run and point | 20,000 symbols (40,000 bits) |
| Hidden map | 64 tanh nodes, W ~ N(0, 0.25²), c ~ U[−0.5, 0.5] |
| Ridge coefficients | linear 0.1; quadratic, cubic and neural 1.0 |
| Gate grid | α ∈ {0, 0.25, 0.5, 0.75, 1} (ties → smaller α) |


