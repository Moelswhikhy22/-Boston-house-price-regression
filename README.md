# Boston House Prices — Regression

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

Predicting the median value of homes (`medv`, in $1000s) in Boston suburbs from 13 neighbourhood features, and comparing three tree-based ensemble models.

## Dataset

[Boston Housing dataset](https://www.kaggle.com/datasets/willianleite/boston-housing-dataset) from Kaggle: 506 rows, 13 features (crime rate, rooms per dwelling, distance to employment centres, tax rate, pupil–teacher ratio, and more), no missing values.

## Approach

1. Load the data and drop the index column
2. Check for missing values, data types and summary statistics
3. Explore the target distribution and the feature correlation heatmap
4. Split 70% train / 30% test
5. Train and compare Random Forest, Gradient Boosting and XGBoost
6. Evaluate with R² and RMSE on the test set

## Results

| Model | Train R² | Test R² | Test RMSE |
|---|---|---|---|
| Random Forest | 0.966 | 0.902 | 3.00 |
| Gradient Boosting | 0.984 | 0.914 | 2.81 |
| **XGBoost** | 0.971 | **0.917** | **2.76** |

XGBoost gave the best result: it explains about 92% of the variance in house prices, with an average error of about $2,760.

## How to run

Open `Copy of Third task Boston house price regression.ipynb` in Google Colab or Jupyter. The notebook downloads the dataset with the Kaggle API, so you need a `kaggle.json` API token.

```bash
pip install numpy pandas seaborn matplotlib scikit-learn xgboost kaggle
```

---

Part of the machine learning internship at SYNC INTERN'S.
**Author:** [Mostafa Mohamed](https://www.linkedin.com/in/mostafa-mohamed-561633276)
