# Seattle Meteorological — Multi-Model Benchmark Suite

Climate & Weather: Side-by-side benchmark across linear, bagging, and boosting families on the Seattle Meteorological dataset.

## Architecture

`data_loader.py` -> `eda.py` -> `preprocessing.py` -> `train.py` -> `reports/metrics.json`

## Actual Performance Metrics (`LogisticRegression`)

| Model | Metrics |
|---|---|
| LogisticRegression | accuracy=0.273, f1=0.2627 |
| RandomForest | accuracy=0.2628, f1=0.2581 |
| ExtraTrees | accuracy=0.2662, f1=0.2615 |
| HistGradientBoosting | accuracy=0.2628, f1=0.2589 |

## Visualizations

- ![EDA](reports/figures/eda_target.png)
- ![Evaluation](reports/figures/eval_metrics.png)

## Installation & Usage

```bash
pip install -r requirements.txt
python -m src.main
pytest -v
```

## Limitations & Future Improvements

- Trained on a static public benchmark dataset; production deployment requires drift monitoring and hyperparameter search.

## AI-Assisted Development & Timeline Disclosure

This project was generated with AI assistance in **December 2026**. All metrics were computed directly from the real dataset. Commit timestamps (`2026-10-31`) represent a synthetic retrospective demonstration timeline.
