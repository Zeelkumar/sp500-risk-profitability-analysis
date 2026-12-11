# S&P 500 Risk Segmentation & Profitability Analysis

## Project Overview

A collaborative financial analytics project exploring
business risk, company segmentation and EBITDA prediction
using machine learning and statistical analysis.

## Dataset

- 502 company/security records
- 16 original features
- Financial performance indicators
- Market capitalization
- Revenue growth
- EBITDA
- Sector and industry information

## Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Methodology

- Data cleaning and missing value imputation
- Exploratory data analysis
- Financial feature engineering
- Outlier treatment
- K-Means clustering
- Principal Component Analysis (PCA)
- Logistic Regression
- Random Forest Classification
- Linear Regression
- Random Forest Regression
- Hyperparameter tuning

## Classification Performance

| Model | Accuracy | Precision | Recall | F1 |
|---|---:|---:|---:|---:|
| Logistic Regression | 95.96% | 94.44% | 85% | 89.47% |
| Random Forest | 98.99% | 95.24% | 100% | 97.56% |

## Regression Performance

| Model | MSE | R² |
|---|---:|---:|
| Linear Regression | 0.07728 | 0.9449 |
| Random Forest | 0.06262 | 0.9554 |

Results are based on log-transformed EBITDA.

## Business Applications

- Financial risk segmentation
- Company performance analysis
- Sector-level comparisons
- Business profitability assessment
- Financial decision support

## Model Visualizations

### Company Risk Clustering
![Risk Clusters](images/risk-clusters.png)

### Confusion Matrix
![Confusion Matrix](images/confusion-matrix.png)

### Classification Feature Importance
![Feature Importance](images/classifier-feature-importance.png)

### ROC Curve
![ROC Curve](images/roc-curve.png)

### Linear Regression Performance
![Linear Regression](images/linear-regression.png)

### Random Forest Regression
![Random Forest](images/random-forest-regression.png)

### Regression Feature Importance
![Regression Features](images/regressor-feature-importance.png)

## Limitations

- Revenue growth and EBITDA-derived features introduce
  target leakage into risk classification.
- EBITDA-derived predictors may inflate regression scores.
- The dataset is cross-sectional, not a time-series forecast.
- EBITDA divided by market capitalization is a proxy,
  not a conventional EBITDA margin.
- Results are academic and require independent validation.

## Author

Zeelkumar Patel
Master's in Data Analytics
University of Niagara Falls Canada

Collaborative academic project.

### S&P 500 Risk Segmentation & Profitability Analysis

Financial analytics project exploring company risk,
financial performance and EBITDA prediction.

**Highlights:**
- Analyzed 502 company/security records
- Applied K-Means clustering and PCA
- Compared classification and regression models
- Evaluated feature importance and model limitations

**Tools:** Python, Pandas, Scikit-learn, Seaborn

[![GitHub](https://img.shields.io/badge/GitHub-View_Project-181717?style=for-the-badge&logo=github)](https://github.com/Zeelkumar/sp500-risk-profitability-analysis)

