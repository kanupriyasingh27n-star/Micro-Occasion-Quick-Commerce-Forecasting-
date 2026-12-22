# Predicting Demand Surges During Micro Occasions in Quick Commerce Using Machine Learning

## Project Overview

This project explores how Machine Learning can help predict demand fluctuations during micro occasions in the quick-commerce and retail industry.

Micro occasions include weekends, holidays, small celebrations, unexpected guests, cravings and other short-term events that may influence consumer purchasing patterns.

The objective is to analyse historical retail sales data, identify demand patterns and develop predictive models that can support better inventory planning, replenishment and operational decisions.

**Assignment Topic:** Micro Occasions Spark Quick Commerce Boom

**Domain:** Artificial Intelligence and Machine Learning – Quick Commerce and Retail Analytics

## Business Problem

Quick-commerce businesses need to maintain product availability while managing fluctuating customer demand.

Unexpected increases in demand can result in:
- Stockouts and lost sales.
- Excess inventory and wastage.
- Inefficient inventory allocation.
- Replenishment and fulfilment challenges.

This project investigates whether historical sales patterns and relevant variables can help anticipate demand surges and support better business decisions.

## Dataset Description

The project uses the **Corporación Favorita Store Sales Forecasting Dataset**, available on Kaggle.

**Dataset Source:**  
https://www.kaggle.com/competitions/store-sales-time-series-forecasting/data

The dataset contains historical grocery retail sales information from Ecuador.

- Approximately 3 million training observations.
- 54 stores.
- 33 product families.
- Historical data from January 2013 to August 2017.
- Information on transactions, promotions, stores, holidays and events.

### Main datasets used

| Dataset | Description |
|---|---|
| train.csv | Historical product sales and promotional information |
| transactions.csv | Daily transaction information by store |
| stores.csv | Store location, type and cluster information |
| holidays_events.csv | Holiday and event information |

**Important:** This dataset represents grocery retail sales in Ecuador. It is used as a proxy for studying demand patterns relevant to quick commerce. It is not actual Blinkit, Zepto or Swiggy Instamart data.

The dataset does not directly record individual customer motivations or actual spontaneous micro-occasion purchases.

## Project Methodology

The project follows these major steps:

1. Data loading and understanding.
2. Data cleaning and preprocessing.
3. Exploratory Data Analysis (EDA).
4. Feature engineering.
5. Machine learning model development.
6. Model evaluation and comparison.
7. Demand surge analysis.
8. Business interpretation and recommendations.

### Feature Engineering

Important features include:
- Day, month and weekday.
- Weekend indicators.
- Holiday and event indicators.
- Promotional information.
- Historical sales lag features.
- Rolling averages and rolling standard deviations.
- Transaction-related features.
- Store and product-family categorical variables.

Historical features are designed to use past information rather than future sales values.

## Machine Learning Models

Three regression algorithms were developed and compared:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

A chronological train-test split was used to reflect the time-series nature of the problem.

## Model Evaluation Results

The models were evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), R-squared (R²) and Weighted Absolute Percentage Error (WAPE).

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 82.25 | 255.91 | 0.963 |
| Decision Tree | 65.47 | 250.70 | 0.964 |
| Random Forest | 59.15 | 225.98 | 0.971 |

### Best Performing Model

Random Forest performed best among the three evaluated models.

- MAE: 59.15
- RMSE: 225.98
- R²: 0.971
- WAPE: 12.33%

The same-day-last-week baseline achieved an RMSE of 334.4. Random Forest reduced RMSE by approximately 32.4% compared with this baseline.

## Demand Surge Analysis

The project also examines historical demand patterns across different days and events.

| Day/Event Type | Demand Surge Rate |
|---|---:|
| Regular weekdays | 1.61% |
| Weekends | 7.67% |
| Weekday holidays | 7.39% |
| Weekend holidays | 9.74% |

A demand surge is identified using a threshold based on the previous 28 days of sales, with an additional minimum sales increase condition.

These are retrospective patterns from the available dataset. They should not be interpreted as direct evidence of individual customer motivations or actual spontaneous purchases.

## Business Applications

The findings may help quick-commerce businesses explore:
- Better inventory allocation across stores.
- Improved demand-based replenishment.
- Identification of potentially high-demand product categories.
- Preparation for weekends and holidays.
- Reduction of stockout risks.
- More informed fulfilment and operational planning.

The model is an analytical prototype and would require testing on actual quick-commerce platform data before real-world deployment.

## Technologies and Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## How to Run the Project

1. Clone or download this repository.
2. Download the Corporación Favorita dataset from Kaggle.
3. Place the required CSV files in the appropriate data folder or update the notebook file paths.
4. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

5. Open `Quick_Commerce_Demand_Forecasting_Final.ipynb` using Jupyter Notebook, JupyterLab or Google Colab.
6. Run the notebook cells sequentially.

## Project Limitations

- The dataset represents Ecuadorian grocery retail rather than Indian quick-commerce platforms.
- Actual customer-level purchase motivations and spontaneous occasions are not available.
- Historical associations do not necessarily establish causation.
- Forecasting performance may vary across stores, products and future periods.
- Hypothetical scenario simulations should not be treated as observed historical events.
- The model requires further validation using actual quick-commerce platform data before deployment.

## Responsible AI Considerations

- Use reliable and relevant data.
- Avoid interpreting correlations as causal relationships.
- Clearly communicate forecasting uncertainty.
- Monitor model performance over time.
- Avoid using predictions as the sole basis for important operational decisions.
- Maintain transparency regarding proxy data and simulation assumptions.

## References

1. Corporación Favorita Store Sales Forecasting Dataset – Kaggle: https://www.kaggle.com/competitions/store-sales-time-series-forecasting/data
2. Scikit-learn Documentation: https://scikit-learn.org/stable/
3. Pandas Documentation: https://pandas.pydata.org/docs/
4. NumPy Documentation: https://numpy.org/doc/

---

**Project Type:** Individual Academic AI/ML Application Project  
**Domain:** Quick Commerce and Retail Analytics

*This project is developed for academic and analytical purposes. The findings should not be interpreted as a production-ready demand forecasting system.*
