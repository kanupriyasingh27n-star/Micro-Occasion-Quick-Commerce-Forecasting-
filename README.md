# Predicting Demand Surges During Micro Occasions in Quick Commerce Using Machine Learning

## Project Overview

This project explores the application of Machine Learning to predict demand fluctuations during micro occasions in the quick-commerce and retail industry.

Micro occasions include weekends, holidays, small celebrations, unexpected guests and other short-term events that may influence consumer purchasing patterns.

The objective is to identify historical demand patterns and develop predictive models that can support inventory planning, replenishment and operational decision-making.

**Assignment Topic:** Micro Occasions Spark Quick Commerce Boom

**Domain:** Artificial Intelligence and Machine Learning – Quick Commerce and Retail Analytics

## Business Problem

Quick-commerce businesses face challenges in managing unpredictable demand fluctuations. Sudden increases in demand can lead to stockouts, lost sales, excess inventory and inefficient replenishment.

This project investigates how historical retail sales patterns and relevant variables can be used to forecast demand and support better inventory decisions.

## Project Objectives

- Analyse historical grocery retail sales patterns.
- Identify differences in demand across weekdays, weekends and holidays.
- Explore the relationship between promotions, transactions and sales.
- Develop machine learning models for sales forecasting.
- Evaluate and compare model performance.
- Identify potential business applications for quick-commerce inventory planning.

## Dataset

The project uses the Corporación Favorita Store Sales Forecasting dataset from Kaggle.

**Source:** https://www.kaggle.com/competitions/store-sales-time-series-forecasting/data

The dataset contains historical grocery retail sales from Ecuador, including information on stores, product families, promotions, transactions and holidays.

**Important:** This dataset is used as a proxy for analysing demand patterns relevant to quick commerce. It is not actual Blinkit, Zepto or Swiggy Instamart data.

For detailed dataset information, file descriptions, variables and preprocessing details, refer to `DATASET_DOCUMENTATION.md`.

## Methodology

The project follows these stages:

1. Data loading and understanding.
2. Data cleaning and preprocessing.
3. Exploratory Data Analysis (EDA).
4. Feature engineering.
5. Machine learning model development.
6. Model evaluation and comparison.
7. Demand surge analysis.
8. Business interpretation and recommendations.

## Machine Learning Models

The following regression algorithms were developed and compared:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

## Key Results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 82.25 | 255.91 | 0.963 |
| Decision Tree | 65.47 | 250.70 | 0.964 |
| Random Forest | 59.15 | 225.98 | 0.971 |

**Best-performing model:** Random Forest

- WAPE: 12.33%.
- Baseline RMSE: 334.4.
- RMSE improvement over baseline: approximately 32.4%.

These results are based on the evaluated historical test period and should not be interpreted as guaranteed future forecasting performance.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Repository Contents

| File/Folder | Description |
|---|---|
| README.md | Project overview and navigation |
| Quick_Commerce_Demand_Forecasting_Final.ipynb | Complete project implementation |
| Presentation.pptx | Final academic presentation |
| DATASET_DOCUMENTATION.md | Dataset details and preprocessing documentation |
| outputs/ | EDA charts, model comparisons and analytical visualisations |
| REFERENCES.md | Dataset, research and technical references |

## How to Run the Project

1. Clone or download this repository.
2. Download the dataset from the Kaggle source provided above.
3. Place the required CSV files in the appropriate location and update notebook paths if necessary.
4. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

5. Open `Quick_Commerce_Demand_Forecasting_Final.ipynb` in Jupyter Notebook, JupyterLab or Google Colab.
6. Execute the notebook cells sequentially.

## Limitations

- The dataset represents grocery retail sales in Ecuador rather than Indian quick-commerce platforms.
- Direct customer motivations and spontaneous purchase occasions are not captured.
- Historical associations do not establish causation.
- Model performance may vary across products, stores and future periods.
- Further validation using actual quick-commerce data is necessary before deployment.

## Responsible AI

The project acknowledges the limitations of proxy data, forecasting uncertainty and the importance of transparent interpretation. Model predictions should support, rather than independently determine, business decisions.

## Project Information

**Project Type:** Individual Academic AI/ML Application Project

**Domain:** Quick Commerce and Retail Analytics

**Purpose:** Academic and analytical exploration of machine learning-based demand forecasting.
