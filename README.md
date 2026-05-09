# Seven-Day Landslide Forecasting from PCA-Derived InSAR Data with a Random Forest Classifier

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![DOI](https://img.shields.io/badge/DOI-10.1007%2Fs41748--026--01227--y-blue.svg)](https://doi.org/10.1007/s41748-026-01227-y)

Official code for seven-day landslide instability forecasting on the Palos Verdes Peninsula, California. A coherence-weighted Sentinel-1 SBAS pipeline (MintPy, 2017–2024) produces line-of-sight displacement; PCA reduces it to three interpretable modes per orbit; NASA GPM IMERG rainfall is joined in; and a Random Forest predicts a 7-day-ahead instability label derived by forecast-oriented pseudo-labeling.

**Result:** 91.67 % accuracy, 93.02 % F1, 95.29 % ROC-AUC on a held-out chronological test set covering the 2024 atmospheric river events. Full metrics, ablations, and significance tests are in the paper.

## Citation

Garg, A. (2026). *Seven-Day Landslide Forecasting from PCA-Derived InSAR Data with a Random Forest Classifier.* Earth Systems and Environment. https://doi.org/10.1007/s41748-026-01227-y

```bibtex
@article{garg2026landslide,
  author  = {Garg, Arnav},
  title   = {Seven-Day Landslide Forecasting from {PCA}-Derived {InSAR} Data with a Random Forest Classifier},
  journal = {Earth Systems and Environment},
  year    = {2026},
  doi     = {10.1007/s41748-026-01227-y}
}
```

## Install

```bash
git clone https://github.com/arnavgarg233/7-day-landslide-forecasting.git
cd 7-day-landslide-forecasting
uv venv && source .venv/bin/activate
uv pip install -r requirements.txt && uv pip install -e .
```

(conda / pip / Poetry work equivalently — `uv` shown for speed.)

## Reproduce

```bash
python src/launch.py                                        # main model (paper headline)

python src/launch.py --script Models/model_e_lda.py         # ablations
python src/launch.py --script Models/model_f_pure_rf.py
python src/launch.py --script Models/model_g_fair_rf.py
python src/launch.py --script Models/model_h_rf_3features.py

python Scripts/validation/bootstrap_confidence.py           # 10k bootstrap CIs
python Scripts/validation/mcnemar_tests.py                  # pairwise significance
python Scripts/analysis/pc_quantitative_support.py          # PC2 vs rainfall, FFT
python Scripts/visualization/generate_roc_curve.py          # figures
```

## Structure

```
Configs/        paper-aligned hyperparameters
Data/           Sentinel-1 / ASF acquisition helpers, figure inputs
Models/         Random Forest + ablation training scripts
Scripts/        analysis, validation, visualization, benchmarks
src/            installable package + launch entry point
final_results/  checked-in example outputs
```

## Data

Raw Sentinel-1 SLCs and the full MintPy interferogram stack are multi-TB and are **not** bundled here. `Data/acquisition/` holds ASF download helpers; GPM IMERG Final is available from NASA GES DISC.

The processed InSAR artifacts (`timeseries.h5`, `pvtimeseriesd.h5`, `pca_results.h5`) are read from `insar_data/`, and rainfall from `Average Rainfall data/Rain/`. Both resolve relative to the repo root; point them elsewhere with:

```bash
export LANDSLIDE_PROJECT_ROOT=/path/to/external/landslide_data
```

InSAR data courtesy of ASF DAAC / ESA Copernicus; rainfall from NASA GPM IMERG; DEM from Copernicus GLO-30. Processing uses [MintPy](https://github.com/insarlab/MintPy) and [PyAPS](https://github.com/insarlab/PyAPS).

## License

MIT — see [LICENSE](LICENSE).
