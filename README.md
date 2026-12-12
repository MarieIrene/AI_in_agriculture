# Air-quality model training

The original notebook, [model_training.ipynb](./model_training.ipynb), is preserved. Use [model_training_improved.ipynb](./model_training_improved.ipynb) to compare the original features with engineered alternatives.

## What changed

- Added same-region PM2.5 lags (1, 3, and 7 days), prior 3-/7-day averages, and a one-day change.
- Added annual sine/cosine features and PM2.5 interactions with humidity and wind.
- Kept imputation, scaling, and region encoding inside each model pipeline.
- Compared nine classifiers across four feature sets: original, history/seasonality, interactions/seasonality, and all engineered features.
- Used chronological date splits: 60% training, 20% validation, and 20% held-out testing. The validation period selects the classification threshold; test data is reserved for final scoring.

## Results

On the 192-row held-out test set, Logistic Regression with the original features had the highest F1 score (**0.824**) and accuracy (**0.865**). The all-engineered feature set raised F1 for Decision Tree (**0.641 to 0.733**), Extra Trees (**0.770 to 0.803**), and Random Forest (**0.774 to 0.789**), but reduced F1 for several other models. Feature engineering is model-dependent; see the notebook tables for every model and feature-set comparison.

## Run

Keep `air_quality_clean.csv` beside the notebook, install pandas and scikit-learn, then run the cells in `model_training_improved.ipynb` from top to bottom.

The concise, formatted summary is available as [docs/model_training_improvements.docx](./docs/model_training_improvements.docx).
