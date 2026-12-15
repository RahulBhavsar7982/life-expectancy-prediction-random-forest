# Life Expectancy Prediction with Random Forest (WHO Data)

Predicting a country's **life expectancy** from health, economic and social indicators, using a complete scikit-learn **Pipeline** (imputation, encoding and a Random Forest regressor) on the WHO Life Expectancy dataset.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange)
[![Kaggle](https://img.shields.io/badge/Kaggle-Notebook-20BEFF?logo=kaggle&logoColor=white)](<your-kaggle-notebook-link>)

---

## Overview

Which factors are linked to how long people live, and how accurately can we predict life expectancy from them? This project cleans the WHO data, handles missing values, trains a Random Forest model, evaluates it, and looks at which features it relies on most.

📓 **Kaggle notebook:** [<your-kaggle-notebook-link>](<your-kaggle-notebook-link>)

## Dataset

[Life Expectancy (WHO)](https://www.kaggle.com/datasets/kumarajarshi/life-expectancy-who) on Kaggle: **2,938 rows and 22 columns** covering countries from **2000 to 2015**.

- **Target:** `Life expectancy` (years)
- **Features include:** immunization coverage (Hepatitis B, Polio, Diphtheria), HIV/AIDS, BMI, alcohol, GDP, population, health expenditure, schooling, income composition of resources, thinness, and country `Status` (Developed / Developing)

The dataset is not included in this repo. Download it from the Kaggle link above and place the CSV in the project folder.

## Workflow

```
Load data → Clean column names → Drop rows with missing target
   → Drop 3 mortality columns → 80/20 train/test split
   → Pipeline:
        numeric columns     → IterativeImputer (Random Forest estimator)
        categorical columns → OneHotEncoder (Country, Status)
        model               → RandomForestRegressor
   → Evaluate (RMSE, MAE, R²) → Feature importance → Actual vs predicted
```

## What the Notebook Covers

1. **Exploring the data:** shape, `info()`, `describe()`, and a per-column missing-value count (14 columns have missing values).
2. **Cleaning:** stripping hidden spaces from column names, dropping 10 rows with no target value, and dropping `Adult Mortality`, `infant deaths` and `under-five deaths`.
3. **Preprocessing inside a `Pipeline`:** imputation and encoding are fitted on the training data only, so nothing leaks from the test set.
4. **Model:** `RandomForestRegressor` with `random_state=42`.
5. **Evaluation:** RMSE, MAE, R² and adjusted R² on the test set, plus a single-row prediction example.
6. **Interpretation:** a top-10 feature importance chart and an actual vs. predicted scatter plot.

## Results

| Metric | Test set score |
| ------ | -------------- |
| RMSE | 1.83 years |
| MAE | 1.25 years |
| R² | 0.9612 |

On average the predictions are about **1.25 years** away from the real value.

### Feature importance

![Feature importance](images/feature_importance.png)

### Actual vs. predicted

![Actual vs predicted](images/actual_vs_predicted.png)

## Limitations (Please Read)

- **Random row split:** the same country appears in both train and test (in different years), and its values change little from year to year. The model can partly recognise countries it has already seen, so the R² of 0.96 is likely **higher than the real accuracy on a completely new country**.
- **`Country` is used as a feature:** one-hot encoding it adds roughly 180 columns that behave like an ID.
- **One train/test split:** it gives a single score without showing how much it varies.
- **Feature importance is not causation:** it shows what the model used, not what changes life expectancy in the real world.

## Next Steps

- Evaluate with `GroupKFold` grouped by country, to test on unseen countries
- Compare results with and without the `Country` column
- Compare Gradient Boosting models and tune hyperparameters
- Use permutation importance instead of the built-in Random Forest importance

## Tech Stack

Python, NumPy, Pandas, Matplotlib, Seaborn, scikit-learn

## Project Structure

```
.
├── life-expectancy-prediction.ipynb   # Main notebook
├── images/
│   ├── feature_importance.png
│   └── actual_vs_predicted.png
├── requirements.txt
└── README.md
```

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/RahulBhavsar7982/<your-repo-name>.git
   cd <your-repo-name>
   ```

2. **Install the dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Download the dataset** from [Kaggle](https://www.kaggle.com/datasets/kumarajarshi/life-expectancy-who) and place `Life Expectancy Data.csv` in the project folder.

4. **Open the notebook** and change the file path in the loading cell to `'Life Expectancy Data.csv'`:
   ```bash
   jupyter notebook life-expectancy-prediction.ipynb
   ```

## Author

**Rahul Bhavsar**
B.Sc. Computer Science student | Aspiring Data Scientist
GitHub: [@RahulBhavsar7982](https://github.com/RahulBhavsar7982)

---

If you found this useful, consider giving the repo a star and the Kaggle notebook an upvote.
