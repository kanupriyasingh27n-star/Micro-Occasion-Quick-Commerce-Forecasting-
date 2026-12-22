# Dataset Documentation

## 1. Dataset Overview

This project uses the **Corporación Favorita Store Sales Forecasting Dataset**, obtained from Kaggle.
**Dataset Link:**  
https://www.kaggle.com/competitions/store-sales-time-series-forecasting/data

The dataset contains historical grocery retail sales information from Ecuador. It provides daily sales records across multiple stores and product families, along with supporting information on transactions, promotions, store characteristics and holidays.

The dataset is used to explore demand patterns and develop machine learning models for sales forecasting in a quick-commerce context.

**Important:** This is a grocery retail proxy dataset and does not represent actual sales data from Blinkit, Zepto or Swiggy Instamart.

## 2. Dataset Files

Four main CSV files are used in the project.

| File Name | Purpose |
|---|---|
| train.csv | Historical daily product-family sales and promotional information |
| transactions.csv | Daily transaction counts for individual stores |
| stores.csv | Store location, type and cluster information |
| holidays_events.csv | Holiday and event information |

### 2.1 train.csv

Contains historical sales observations at the store and product-family level.

| Column | Description |
|---|---|
| id | Unique identifier for the observation |
| date | Date of the sales observation |
| store_nbr | Store identification number |
| family | Product family/category |
| sales | Historical sales value; prediction target |
| onpromotion | Number of items on promotion |

### 2.2 transactions.csv

Contains daily transaction information for individual stores.

| Column | Description |
|---|---|
| date | Transaction date |
| store_nbr | Store identification number |
| transactions | Number of transactions recorded for the store on that date |

### 2.3 stores.csv

Contains information about the stores.

| Column | Description |
|---|---|
| store_nbr | Store identification number |
| city | City where the store is located |
| state | State where the store is located |
| type | Store type |
| cluster | Store cluster classification |

### 2.4 holidays_events.csv

Contains information about holidays and events.

| Column | Description |
|---|---|
| date | Date of the holiday or event |
| type | Type of holiday or event |
| locale | Geographic level of the event |
| locale_name | City, state or regional name |
| description | Event or holiday description |
| transferred | Indicates whether the holiday was transferred to another date |

## 3. Dataset Characteristics

- **Geographical context:** Ecuador.
- **Historical period:** January 2013 to August 2017.
- **Number of stores:** 54.
- **Number of product families:** 33.
- **Main prediction target:** Sales.

The training dataset contains approximately 3 million observations.

## 4. Data Preparation and Preprocessing

The following preparation steps were performed in the project notebook:

1. Loaded the required CSV files using Pandas.
2. Converted date columns into appropriate datetime formats.
3. Examined dataset dimensions, column types and missing values.
4. Checked for duplicate records and data inconsistencies.
5. Integrated supporting datasets using relevant store and date identifiers.
6. Prepared calendar-based variables such as weekday, month and weekend indicators.
7. Created historical sales lag features and rolling statistical features.
8. Incorporated relevant promotional, holiday and transaction information.
9. Prepared categorical variables such as store number and product family for machine learning.
10. Used chronological data splitting to respect the time-series structure.

All preprocessing and feature engineering steps are implemented in the Jupyter Notebook.

## 5. Feature Engineering

Important engineered features include:

- Calendar features: day, month and weekday.
- Weekend indicators.
- Holiday and event indicators.
- Promotional information.
- Historical sales lag features.
- Rolling sales averages.
- Rolling sales standard deviations.
- Historical transaction-related features.
- Store and product-family identifiers.

Historical sales and transaction features are designed to use past information to avoid introducing future information into model inputs.

## 6. Data Usage and Proxy Assumptions

The dataset was originally developed for grocery retail sales forecasting, not specifically for quick-commerce micro-occasion analysis.

It is used in this project as a proxy to investigate whether historical retail demand patterns can provide insights relevant to quick-commerce inventory planning.

The dataset does not directly contain:

- Individual customer purchase motivations.
- Actual spontaneous purchase occasions.
- Customer-level browsing or ordering behaviour.
- Indian quick-commerce platform sales.
- Direct cricket-event-driven purchase records.

Any hypothetical event-based demand scenarios in the project are simulations and should not be interpreted as actual historical observations.

## 7. Dataset Limitations

1. The data represents Ecuadorian grocery retail rather than Indian quick commerce.
2. Customer-level information and purchase motivations are unavailable.
3. Micro occasions cannot be directly identified from the available variables.
4. Historical relationships between holidays and sales do not establish causation.
5. Findings may not generalise to different markets, platforms or product categories.
6. Actual quick-commerce deployment would require platform-specific data and further validation.

## 8. Dataset Source and Attribution

**Dataset Name:** Corporación Favorita Store Sales Forecasting

**Provider:** Corporación Favorita / Kaggle

**Source:**  
https://www.kaggle.com/competitions/store-sales-time-series-forecasting/data

The dataset is used for academic analysis and machine learning experimentation. Users should follow the dataset's applicable terms and conditions when accessing, reusing or redistributing the original data.

---

**Related Project File:** `Quick_Commerce_Demand_Forecasting_Final.ipynb`

**Project:** Predicting Demand Surges During Micro Occasions in Quick Commerce Using Machine Learning
