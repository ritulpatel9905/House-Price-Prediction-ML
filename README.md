# House Price Prediction – PRCP-1020

A machine-learning regression project using the Ames Housing dataset to estimate residential sale prices.

## Repository contents

```text
House_Price_Prediction/
├── House_Price_Prediction_PRCP-1020_Final.ipynb
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── raw/
│       └── data.csv
└── models/
    └── best_house_price_model.joblib
```

## Project workflow

1. Load and inspect the housing dataset.
2. Assess missing values and data quality.
3. Perform exploratory data analysis (EDA).
4. Engineer additional property features.
5. Preprocess numerical and categorical variables using a pipeline.
6. Compare five regression models using 3-fold cross-validation.
7. Tune the selected model using RandomizedSearchCV.
8. Evaluate the tuned model on a held-out test set.
9. Inspect residuals and permutation feature importance.
10. Save the fitted preprocessing and model pipeline with Joblib.

## Dataset

The dataset is stored at `data/raw/data.csv`. The target variable is `SalePrice`.

## Reported hold-out test results

The notebook run for this project reported:

- Selected model: Random Forest
- Test R²: 0.8804
- Test MAE: 17,530.90
- Test RMSE: 30,291.39

These values belong to the fixed train/test split and random seed used in the notebook. Re-running with different data or settings may produce different results.

## Setup and run locally

1. Install Python 3.10 or later.
2. Clone or download this repository.
3. Open a terminal in the repository folder.
4. Create and activate a virtual environment (optional but recommended).
5. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

6. Start Jupyter:

   ```bash
   jupyter notebook
   ```

7. Open `House_Price_Prediction_PRCP-1020_Final.ipynb` and run the notebook from top to bottom.

The notebook expects the CSV file at `data/raw/data.csv`.

## Load the saved model

The fitted pipeline is available at `models/best_house_price_model.joblib`. It includes preprocessing and the tuned estimator.

```python
import joblib

model = joblib.load("models/best_house_price_model.joblib")
```

Use the same feature columns and compatible scikit-learn version when making predictions.
