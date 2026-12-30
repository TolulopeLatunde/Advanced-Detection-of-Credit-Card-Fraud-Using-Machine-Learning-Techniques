# Credit card fraud detection

I used this project to explore a practical fraud-review trade-off: catching more suspicious transactions means reviewing more false alarms.

## Reproducible benchmark
```sh
python -m pip install -r requirements.txt
python evaluate.py
python -m pytest -q
```
The default dataset is synthetic. Use `python evaluate.py --csv /path/to/data.csv --output real-metrics.json` only with a validated, appropriately licensed dataset containing binary target `Class`. Review feature availability and remove any identifiers or post-outcome variables before use.

## Methodology
Stratified 60/20/20 training, validation and test split; training-only preprocessing; class-weighted logistic regression; validation-only threshold selection; held-out precision, recall, average precision, ROC AUC and confusion matrix. Average precision should be interpreted relative to prevalence. Scores are not calibrated probabilities.

## Business scenario
The default illustrative cost ratio is five units per false negative and one per false positive. Change with `--fn-cost` and `--fp-cost`. Compare scenario cost with an all-negative policy. The costs are illustrative. An operational estimate would need real costs, team capacity and evidence that the intervention works.

## How the project developed
My first notebook compared Random Forest, XGBoost, logistic regression and anomaly detection using a [Kaggle dataset](https://www.kaggle.com/datasets/nelgiriyewithana/credit-card-fraud-detection-dataset-2023). The preprocessing and anomaly threshold need revisiting before using those results. I added a separate synthetic benchmark to show how I would evaluate the trade-off with a held-out test split. A live deployment would also need temporal or group validation, fairness review and monitoring.
