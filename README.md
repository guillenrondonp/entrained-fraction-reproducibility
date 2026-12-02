# Random-Split Accuracy versus Real Generalization

[![arXiv](https://img.shields.io/badge/arXiv-2612.02131-b31b1b.svg)](https://arxiv.org/abs/2612.02131)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Data: CC BY 4.0](https://img.shields.io/badge/Data-CC%20BY%204.0-lightgrey.svg)](data/DATA_LICENSE.md)
### A reproducibility study of machine-learning models for entrained-fraction prediction in vertical annular flow

Code, data and manuscript source for:

> P. Guillen-Rondon, *Random-Split Accuracy versus Real Generalization: A Reproducibility Study of Machine Learning Models for Entrained Fraction Prediction*, [arXiv:2612.02131](https://arxiv.org/abs/2612.02131) (2026).

The study independently reproduces the Levenberg–Marquardt ANN of Aliyu et al. (2023) for the entrained droplet fraction *e* in vertical annular gas–liquid flow (1,367 points, 28 experimental sources), estimates the replicate-noise ceiling, and shows that models with R² ≈ 0.95 under random cross-validation lose almost all skill under **leave-one-source-out** validation — doing no better than the best empirical correlation. A Gaussian process with an ARD kernel provides calibrated (but, on new sources, wide) predictive intervals.

**Main message:** random train/test validation is insufficient for entrained-fraction modeling; group-wise validation and uncertainty quantification should become standard practice for ML closures in multiphase flow.

![Random CV vs leave-one-source-out](paper/figs/graphical_abstract.png)

## Repository layout
| Folder | Contents |
|---|---|
| `data/` | Aliyu et al. (2023) supplementary database (`.xlsx`) and a CSV copy — see [`data/DATA_LICENSE.md`](data/DATA_LICENSE.md) |
| `notebooks/` | Four Jupyter notebooks (with outputs) and the shared module `efvf.py` (data loading, correlations, LM-ANN, metrics, source grouping) |
| `notebooks/results/` | Saved outputs of the notebooks (metrics, predictions, hold-out set, fitted best model) |
| `experiments/` | Additional experiments for the paper: residual/monotone models, GP leave-one-source-out, GP uncertainty calibration, Figs. 1, 9, 10 and `numbers.json` |
| `paper/` | Manuscript source (Markdown + BibTeX), figures, and `build_paper.py` that produces the arXiv LaTeX/PDF and the Word version |
| `extras/` | Script for the explainer video (matplotlib animation + Piper TTS voice-over) |

| Notebook | What it does | Runtime* |
|---|---|---|
| `01_EDA_VerticalFlow` | Exploratory data analysis, replicate-noise floor, source grouping (diameter × fluid) | ~1 min |
| `02_Correlations_Table1` | Ishii–Mishima, Cioncolini–Thome (2010, 2012), Berna, Aliyu (2017) correlations | ~1 min |
| `03_ANN_Reproduction_Aliyu2023` | Levenberg–Marquardt 8-6-1 ANN (MATLAB `trainlm` mimic), neuron sweep, repeatability, sensitivity | ~4 min |
| `04_ML_Comparison_Generalisation` | 11 ML models, random 5-fold CV vs leave-one-source-out, hold-out test | ~15 min |

\*single laptop CPU.

## Quick start
```bash
git clone https://github.com/guillenrondonp/entrained-fraction-reproducibility.git
cd entrained-fraction-reproducibility
python -m venv .venv && source .venv/bin/activate     # optional
pip install -r requirements.txt

# 1) notebooks (run in order; outputs are written next to the notebooks)
cd notebooks
jupyter nbconvert --to notebook --execute --inplace 01_EDA_VerticalFlow.ipynb
jupyter nbconvert --to notebook --execute --inplace 02_Correlations_Table1.ipynb
jupyter nbconvert --to notebook --execute --inplace 03_ANN_Reproduction_Aliyu2023.ipynb
jupyter nbconvert --to notebook --execute --inplace 04_ML_Comparison_Generalisation.ipynb

# 2) paper experiments (write figures and numbers.json into ../paper)
cd ../experiments
python improve_exp.py            # ~3 min  -> improve_exp.csv
python gpr_loso.py               # ~30 min -> gpr_loso.json
python gp_uncertainty.py         # ~40 min -> gp_uncertainty.npz
python make_uncertainty_figs.py  # Figs. 9-10 + ../paper/numbers.json
python make_graphical_abstract.py  # Fig. 1

# 3) manuscript (needs pandoc >= 3 and a TeX Live with pdflatex/bibtex)
cd ../paper
cp ../notebooks/figs/*.png figs/   # figures 2-8 produced by the notebooks
python build_paper.py              # -> arxiv/main.pdf, paper.docx
```
The outputs of the long GP runs are committed (`experiments/*.json`, `*.npz`, `*.csv`) so steps can be skipped. Every number in the paper that comes from the uncertainty analysis is filled from `paper/numbers.json` at build time.

## Tested environment
Python 3.13, numpy 2.5, pandas 3.0, scikit-learn 1.9, xgboost 3.4, scipy 1.18, matplotlib 3.11 (Linux). Neural-network and tree results vary slightly with library version and seed; the conclusions (random-CV R² ≈ 0.95 vs leave-one-source-out RMSE ≈ 0.27–0.38) are robust.

## Citation
If you use this code, please cite the paper:

```bibtex
@article{guillenrondon2026randomsplit,
  title         = {Random-Split Accuracy versus Real Generalization: A Reproducibility Study
                   of Machine Learning Models for Entrained Fraction Prediction},
  author        = {Guillen-Rondon, Pablo},
  journal       = {arXiv preprint arXiv:2612.02131},
  year          = {2026},
  eprint        = {2612.02131},
  archivePrefix = {arXiv},
  primaryClass  = {physics.flu-dyn},
  doi           = {10.48550/arXiv.2612.02131},
  url           = {https://arxiv.org/abs/2612.02131}
}
```

GitHub's "Cite this repository" button (from [`CITATION.cff`](CITATION.cff)) gives the same reference. Please also cite the original data source:

> Aliyu, A. M., et al. (2023). An artificial neural network model for the prediction of entrained droplet fraction in annular gas–liquid two-phase flow in vertical pipes. *International Journal of Multiphase Flow*, 164, 104452. https://doi.org/10.1016/j.ijmultiphaseflow.2023.104452

## License
Code: MIT (see [`LICENSE`](LICENSE)). Data: CC BY 4.0, from Aliyu et al. (2023) — see [`data/DATA_LICENSE.md`](data/DATA_LICENSE.md).

## Contact
Pablo Guillen-Rondon — Department of Computer Science and Engineering Technology, University of Houston–Downtown, Houston, TX, USA — guillenrondonp@uhd.edu
