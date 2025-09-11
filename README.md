# Sales-Forecasting-by-Customer-and-Products
Given a dataset containing historical sales data, accompanying customer and product master data for pharmaceuticals giant, our goal is to create an end-to-end ML pipeline to forecast future sales and offer recommendations for business strategy based on the model's insights.

# Dataset: The datasets contain the following columns:
## synthetic_pharmaceutical_sales
	- date: Date of the transaction
	- product_id: Unique identifier for the product
	- product_name: Name of the product
	- quantity: Quantity sold
	- price: Price per unit
	- total_sales: Total sales amount (quantity * price)
	- customer_id: Unique identifier for the customer
	- customer_location: Location of the customer
## customer_table
	- customer_id
	- customer_location
	- customer_segment
	- customer_group
	- customer_channel
	- customer_type
	- trading
## product_table
	- product_id
	- product_name
	- product_category
	- product_group
	- report_group
	- product_class
	- supplier

# Approach
Over the below notebooks, we have implemented several data cleansing, preprocessing, feature-engineering, modelling, and model fine-tuning approaches.

  - v1.0 : First implementation of basic data extraction - transformation - feature engineering - modelling using RandomForestRegressor & XGBoostRegressor - understanding important features using SHAP & eli5 - establishing XGBoost model robustness
  - v1.1 : All of the above complemented by additional fine-tuning of the XGBoost model using BayesianSearch techniques
  - v1.2 : Adding GridSearch technique to further complement understanding of best hyper-parameters for the chosen XGBoost model
  - v2.0 : Added a new set of engineered features 'quantity_missing' & 'sale_occurred' which act as a proxy for indicating whether there was no sale, or whether there was actually 0 recorded sale for a given product-customer combination, on a given day. These 2 features gave a strong boost to both the models performance
  - v2.1 : Added a baseline LinearRegression model to the mix and evaluated the model robustness by stress-testing on the same rolling-origin splits to ensure that the performance is not a fluke.

## Data Integration & Cleaning:
  - The customer dataset shows a nearly equal distribution across five different locations, with customer segments and groups also being balanced. There are slight variations in the distribution of customers across different channels and types.
  - Merged the sales, customers, and products tables into one dataset
  - Removed duplicates and handled missing/invalid values (e.g. recalculated total_sales from price×quantity when needed).
  - The cleaned dataset had ~54.7K original rows across 19 columns.
  - Expanded this with time and category features to ~4.3M records (36 features) and split into training (~4.17M rows) and test (~0.16M) sets.

## Exploratory Data Analysis (EDA): 
  - Visualized key trends to inform modelling and strategy.
    - Plotted monthly sales to detect seasonality, and
    - Top 10 Products by Sales/Volume to identify best-sellers
  -   Examined sales by product category and supplier.
  -   Seasonal and cyclic sales patterns detected, indicating demand fluctuations over time.
  -   Certain products and customer segments drive higher sales volumes, suggesting focus areas for marketing and supply chain optimization.
  -   Location and channel effects are visible in sales distribution.
  -   These analyses revealed the highest-revenue products and segments, guiding where to focus effort. 

## Feature Engineering & Modelling: 
  - Grouped the data by product_id + customer_id, to treat each product–customer pair as its own series — getting one time series per product per customer. This is done with the assumption that business decisions (pricing, stocking, targeting) happen per customer (e.g., key accounts, distributors), which makes Product-Customer forecasts more actionable.
  - Created time-based features (year, month, day-of-week, is_weekend, etc.) and lag/rolling statistics (e.g. last 7/14/30-day sales and price averages) to capture temporal patterns.
  - As pricing is a dynamic feature, and this affects sales volumes (and revenue, i.e. total sales) use rolling means and lags for price as well.
  - Aimed to forecast ‘Quantity’ as it’s pure demand signal — it tells you how many units customers want, independent of price changes. If you forecast quantity, you can later multiply it by planned future prices to get revenue forecasts.
  - Trained regression models including Random Forest and XGBoost. Models compared using MAE, RMSE, R², and MAPE.
  - XGBoost achieved the best accuracy (higher R², lower MAE) and much faster training time.
  - Used a time-based split (train on all but last 3 months, test on final 3 months) to validate forecasts. Train/test feature matrices had 34 columns (after dropping date/target) and shapes (4,174,604×34 vs 162,321×34).
  - The analysis used a well-defined machine learning pipeline, including data preprocessing, exploratory data analysis, and the application of several regression models (Random Forest, XGBoost).
 
## Interpretation & Insights: 
  - Applied SHAP & eli5 for explainability.
  - Feature-importance showed that recent sales and price of an item, its product category, and customer segment are top predictors of future demand.
  - These insights help explain model decisions and build trust (e.g. price and recent sales volume push predictions up or down). 
  
## Business Recommendations: 
  - Based on the model and EDA, focus resources on top-performing products and customer segments. Allocate inventory and marketing towards the highest-revenue products identified in the Top-10 Products analysis.
  - Plan production around the seasonal peaks seen in the monthly trend.
  - Consider dynamic pricing or promotions for slower-moving items.
  - Strengthen supplier relationships for core product categories.
  - Leverage customer insights (e.g. key channels or segments) to tailor outreach.
  - Overall, use the forecast to balance supply & demand, minimize stockouts/excess, and drive sales.
 
## Deployment & Transferable Skills: 
  - This end-to-end Python workflow (pandas/Scikit-learn/XGBoost) can be ported to enterprise platforms.
  - For instance, the data joins and aggregations can be done in SQL (e.g. Azure SQL or Spark SQL in Databricks). On Azure Databricks, we could use PySpark DataFrames for scalability and MLflow for experiment tracking.
  - The XGBoost model can be deployed via Azure ML or as a REST API for real-time scoring.
  - Equivalent R workflows (using dplyr/ggplot2 and the xgboost package) could reproduce this analysis, showing language portability.
  - Finally, the output forecasts and analytics could feed into a Power BI dashboard by connecting to the data lake or SQL database, enabling interactive visual reporting for stakeholders.

## Scalability & Migration
  - The notebook demonstrates an end-to-end ML pipeline: data ingestion → preprocessing → EDA → feature engineering → model training → evaluation → explainability → forecasting.
  - Easily portable to Azure Machine Learning / Databricks via:
    - Data stored in Azure Blob Storage / Delta Lake instead of CSV.
    - Use of MLflow for experiment tracking.
    - Distributed training with Spark MLlib or Databricks ML runtime.
    - Deployment as REST API endpoints for real-time sales forecasting.
