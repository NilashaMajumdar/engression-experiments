# Univariate experiments

Seven engression models from [`engressionts`](https://pypi.org/project/engressionts/)
(EnBlockRNN, EnTCN, EnTransformer, EnTSMixer, EnBEATS, EnHiTS, EnTiDE) compared with their
probabilistic Darts counterparts (Gaussian likelihood) on weekly Venezuela dengue
(2002 W1 – 2014 W36) and malaria (2002 W1 – 2014 W45) data, at horizons of 4 and 13 weeks.
The data are from [Epicasting](https://github.com/mad-stat/Epicasting) and are also in [`../data/`](../data/).

## Setup

| | Dengue H = 4 | Dengue H = 13 | Malaria H = 4 | Malaria H = 13 |
| --- | --- | --- | --- | --- |
| Training | 2001-12-31 → 2014-05-19 | 2001-12-31 → 2013-11-18 | 2001-12-31 → 2014-07-21 | 2001-12-31 → 2014-01-20 |
| Validation | 2014-05-26 → 2014-07-21 (9 weeks) | 2013-11-25 → 2014-05-19 (26 weeks) | 2014-07-28 → 2014-09-22 (9 weeks) | 2014-01-27 → 2014-07-21 (26 weeks) |
| Test | 2014-07-28 → 2014-08-18 | 2014-05-26 → 2014-08-18 | 2014-09-29 → 2014-10-20 | 2014-07-28 → 2014-10-20 |

- Weekly series on a Monday-based index (`W-MON`) starting 2001-12-31. Test = the last H weeks;
  validation = the V weeks before it. The splits are also in `results/config/splits.csv`.
- Lookback: 52 weeks. All H steps are forecast in one pass from one forecast origin.
- Engression training: the `engressionts` package energy score (M = 2), Adam, 100 epochs, batch size 32.
  Optional log1p transform, then standardisation. These are fitted on the training data during tuning
  and on training + validation for the final runs, never on the test weeks.
- Tuning: Optuna (TPE, seed 42, multivariate) with a median pruner, 100 trials per model and horizon.
  - Each trial is trained with seeds 0–2. The objective is mean CRPS (100 samples) over rolling
    validation origins (6 for H = 4, 14 for H = 13). Test data is never used in tuning.
  - Trial 0 is the package defaults.
  - Search space: each model's architecture parameters, plus
    learning rate (1e-5 to 0.1, log scale), noise type (Gaussian or uniform), noise sd (0.1 to 2.0)
    and log1p on/off. The full spaces and the chosen values are in `results/config/best_params.json`
    and `results/tables/tableS3_hyperparameters.csv`.
  - Every study stores its settings and search space as a fingerprint, so the space used for each
    model and horizon can be checked in `best_params.json`.
- Final runs: train on training + validation with the tuned settings, seeds 0–4. Per seed,
  50 forecast ensembles of 100 trajectories each.
  - Median = point forecast; 2.5% and 97.5% quantiles = 95% interval.
  - Metrics: MAE, RMSE, MASE, CRPS, 95% coverage and width, Winkler and pinball loss, averaged over
    the 50 ensembles and reported as mean (sd) over seeds. Pinball loss is reported at the 0.8 and 0.95 quantiles.
- Baselines: the matching Darts model (BlockRNN, TCN, Transformer, TSMixer, N-BEATS, N-HiTS, TiDE)
  with a Gaussian likelihood, using the engression model's tuned architecture, learning rate and log
  setting. Not tuned separately.

### Running one tuning notebook

1. Open the notebook for the model, dataset and horizon in `tuning/<dataset>/` on Kaggle with a GPU
   (EnBEATS and EnTransformer are slow on a CPU), and attach the data files.
2. Run all cells. The notebook writes an Optuna study (`.db`), `best_params_<horizon>.json`, a trials
   CSV and a tuning-history figure.
3. Each study stores a fingerprint of its settings. The results notebook only uses studies whose
   fingerprint matches its own settings and that have 100 finished trials.
4. The last cell of the tuning notebooks still says to attach the study to `<model>-final.ipynb`. Those
   notebooks are now in `archive/`; attach the study to `results/engressionts-results.ipynb` instead.

## Contents

- `tuning/`: Optuna tuning notebooks, one per model × horizon (`dengue/`, `malaria/`)
  - The chapter uses two horizons: short (H = 4) and long (H = 13). The four `*-tune-medium`
    notebooks in `dengue/` (EnBlockRNN, EnTCN, EnTransformer, EnTSMixer) come from an
    earlier three-horizon setup and are not used in the results.
  - Some file names differ slightly but refer to the same model: `entransformers` =
    `entransformer` and `en-tcn` = `entcn`.
- `studies/`: finished Optuna studies (`.db`)
- `results/engressionts-results.ipynb`: final training and evaluation of all models
- `results/`: config, metrics, tables (CSV + LaTeX), figures and forecasts

## Reproducing

Requires `darts==0.47.0` (0.48 breaks `engressionts 0.1.1`), `engressionts==0.1.1`,
`pytorch-lightning`, `optuna` and `openpyxl`. The experiments were run on Kaggle with a T4 GPU.

1. (Optional) Rerun the tuning notebooks. The finished studies are already in `studies/`.
2. Run `results/engressionts-results.ipynb` with `studies/` and the data files attached,
   and `RUN_MODELS = "all"`. Finished runs are cached, so rerunning it after an interrupted
   session only trains what is missing.
