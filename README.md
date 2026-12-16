# Metaheuristic Tuning for Volatility Forecasting: Averaging the Best Configurations from Multiple Searches

Code and data for experiments on tuning LSTM/GRU hyperparameters with metaheuristics (PSO, DE, GA, GWO, WOA) to forecast the 5-day-ahead log realized volatility of 9 financial assets.

Three ways of using the search results are compared under the same budget (budget = number of model trainings during the search):

| Approach | Description |
|---|---|
| Single winner | 1 optimizer, the configuration with the best validation score |
| Mean of top 5 | 1 optimizer, average forecast of the 5 best configurations |
| Proposed method | 1 optimizer run 5 times with different seeds (budget split by 5), average forecast of the 5 best configurations from each search |

## Repository contents

| File | Contents |
|---|---|
| `01_budget_40_120.ipynb` | Budget variation (40, 120), combinations of several optimizers, multi-start control, stability across seeds |
| `02_budget_240_convergence.ipynb` | Budget 240 and search convergence curves |
| `03_ablation_validation_ensemble_size.ipynb` | Ablation: search splitting, different vs. same validation periods, ensemble size |
| `04_benchmarks_gru_var.ipynb` | HAR-RV and GARCH(1,1) benchmarks, GRU model, Value at Risk backtest, Ljung-Box test |
| `data/financial_data.xlsx` | Daily closing prices of the 9 assets, one sheet per asset |
| `results/` | Results as CSV files (created when the notebooks are run) |

## Data

Nine assets: IHSG (Jakarta Composite Index), S&P 500, Bitcoin, gold, Brent crude oil, TLT, USD/IDR, EUR/USD, and VIX. Daily data from 2010 to October 2026 (columns `Date` and `Close`). Data source: _(to be completed)_.

The data are split chronologically, with a 5-day gap between segments:
- Notebooks 01–02: train 60% | validation 15% | reserve validation 10% (unused) | test 15%
- Notebooks 03–04: train 60% | validation 25% | test 15%

## How to run

1. Install the packages: `pip install -r requirements.txt` (or run section 0 of each notebook). A GPU is optional.
2. Run the notebooks from the root folder of this repository, in this order:
   - **01, then 02.** Both use the same `cache/` folder.
   - **03, then 04.** Notebook 04 reuses the LSTM cache `cache_mw/` from notebook 03, so the LSTM results do not need to be retrained and are identical to notebook 03.
3. Each notebook prints a runtime estimate before the experiment starts. If a run stops, rerun it; completed jobs are skipped.
4. For a quick test (2 assets, 1 seed, small budget), change `PILOT = False` to `PILOT = True` in the Run the experiment section.

## Reproducibility

- Five repetitions (seeds 0–4) for each asset.
- The training seed of each configuration is derived from the configuration itself, so the same configuration always produces the same model, in any search.
- Training on a GPU may give very small numerical differences across devices.
- Cache folders are not included because of their size. They are rebuilt when the notebooks are run.
