# Superconducting Repetition-Code Benchmarks & Post-Processing Audit

Code, calibration snapshots, raw measurement distributions, Circuit OriginIR files, and publication figures for:

> **Separating Cloud Post-Processing Artifacts from Hardware Drift in Superconducting Repetition-Code Benchmarks**  
> Zhitao Zhang, School of Physics and Optoelectronic Engineering, Yangtze University, Jingzhou 434023, China  
> ORCID: [0009-0007-1590-6293](https://orcid.org/0009-0007-1590-6293) | Email: 2259399085@qq.com

## Quick Download

> Download [`wukong_qec_benchmarks_v1.0.zip`](wukong_qec_benchmarks_v1.0.zip) for the complete 103-file reproducible archive (`circuits/`, `data/`, `results/`, `figures/`, `scripts/`, `.gitignore`).

## Overview

This repository provides the complete two-phase dataset ($1{,}136{,}100$ shots across two 180-qubit superconducting processors on the Origin Quantum cloud platform) and deterministic analysis pipeline:

- **Phase I (`WK_C180`, Nov 2026, 556,000 shots):** Campaigns `B1`–`B3` across three disjoint chains (`old`, `L2`, `L3`) at $d \in \{3,5\}$, register widths `CREG=5/10`, and idle single-qubit $X$ bit-order controls (`D653`, `L2b`), quantifying mixed `amend=OFF`/`ON` modes and silent ascending-physical-ID (`q_asc`) bit re-indexing.
- **Phase II (`WK_C180_3`, Dec 2026, 580,100 shots):** Live bit-order/crosstalk probes (`20,100` shots) plus dual independent benchmark sessions (`Session S1` & `Session S2`, `280,000` shots each) across two strictly disjoint 13-qubit chains (Chain A and Chain B), dual logical states ($|0\rangle_L, |1\rangle_L$), distances $d \in \{3,5,7\}$, same-batch M3 readout calibration, interleaved within-job `ABAB` replicates, four-tier decoding (Majority, Uniform MWPM, Calibration-weighted Stim-DEM MWPM, Unclipped/Projected M3, and out-of-fold Spitz Empirical-DEM), and matched `amend=ON` controls.

## Directory Layout

- `circuits/routeA/`: 28 validated connected-subgraph OriginIR circuits for `WK_C180_3`.
- `data/calibration/`: Live cloud calibration and topology JSON snapshots (`WK_C180` and `WK_C180_3`).
- `data/legacy_audited/`: Phase I (`WK_C180`) raw measurement distributions and manifests (`B1`–`B3`, `D653`, `L2b`).
- `data/raw/`: Phase II (`WK_C180_3`) probe and session (`S1`, `S2`) manifests and raw distributions including extended cloud metadata (`mappingQprog`, `mappingQubit`, `probCount`, `convertQProg`).
- `results/`: Deterministic JSON ledgers (`legacy_forensic_ledger.json`, `probe_wk1803_ledger.json`, `routeA_ledger.json`).
- `figures/`: Vector PDF and 600-dpi PNG figures (`fig01`–`fig04`).
- `scripts/`: Standalone Python analysis, decoder, and plotting scripts.

## Setup & Reproduction

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Run the self-tests and reproduce all statistical ledgers and figures offline (zero QPU quota required):

```bash
# 1. Verify QEC statistical tests, M3 mitigation, and PyMatching decoders
python scripts/02_qec_decoders.py

# 2. Verify end-to-end Phase II analyzer self-test & regenerate Phase I + II ledgers
python scripts/03_audit_legacy_ledger.py
python scripts/05_analyze_routeA.py --self-test
python scripts/05_analyze_routeA.py data/raw/routeA_S1_fetched_*.json data/raw/routeA_S2_fetched_*.json

# 3. Reproduce all four publication figures (PDF + 600-dpi PNG)
python scripts/fig01_device_and_chains.py
python scripts/fig02_phase1_amend_audit.py
python scripts/fig03_wk1803_distance_scaling.py
python scripts/fig04_reproducibility_and_amend.py
```

*(Optional live cloud execution)* To submit new experiments to Origin Quantum Cloud, install `pyqpanda3` and set `ORIGINQC_API_KEY` in environment variables or a gitignored `.env.local` file before running `scripts/00_fetch_calibration.py` or `scripts/04_routeA_experiment.py`.

## License

Released under the [MIT License](LICENSE).
