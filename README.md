# Freight rate prediction

Predicts `posted_rate` for truckload freight. Model: scikit-learn HistGradientBoostingRegressor on rate per mile.

## Run (Google Colab or Jupyter)
1. Put these files from the assessment pack in `data/` (not included in this repo): `train_test.csv`, `validation.csv`, `validation_predictions_template.csv`, `december_chart_inputs.csv`.
2. Put the provided `score.py` next to the notebook.
3. Run `freight_rate_model.ipynb` from top to bottom. The first cell installs `requirements.txt`.

## Outputs
- `validation_predictions.csv`
- `data/december_chart_inputs.csv` (filled in)
- `scorer_results/candidate_december.png`
