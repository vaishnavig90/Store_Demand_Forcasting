# Store Demand Forecasting and Inventory Optimization

1. Project Overview
This project focuses on predicting future product demand using historical sales data. The main purpose is to help warehouses decide how much stock should be supplied to each store for the next 30 days.

I implemented statistical, machine learning and deep learning models to compare their performance and identify the best model for demand forecasting.
2. Business Problem
Warehouses face two major problems while managing inventory.
- Overstocking: Excess inventory increases storage and maintenance costs.
- Understocking: Insufficient inventory leads to lost sales and customer dissatisfaction.
This project helps businesses make better inventory decisions using data-driven demand forecasting.
3. Project Objectives
- Understand historical sales patterns and trends.
- Identify weekly and monthly seasonality.
- Forecast demand for the next 30 days.
- Compare different forecasting models.
- Improve model performance through hyperparameter tuning.
- Calculate stock-out costs and recommended order quantities.
- Provide business recommendations for inventory management.

4. Technologies Used
Technology	Purpose
Python	Programming
Pandas	Data cleaning and manipulation
NumPy	Numerical calculations
Matplotlib	Data visualization
Seaborn	Statistical visualization
Scikit-learn	Machine learning and evaluation
Statsmodels	ARIMA forecasting
TensorFlow and Keras	LSTM and GRU
VS Code	Development environment
Jupyter Notebook	Model development and analysis
Git and GitHub	Version control
5. Project Implementation
Phase 1 — Data Preprocessing and Exploratory Data Analysis
File: 01_Data_Preprocessing.ipynb

In this phase, I explored the dataset and prepared it for model building.
- Loaded the training and testing datasets.
- Checked missing values and duplicate records.
- Converted the date column into datetime format.
- Checked negative and zero sales.
- Sorted records in chronological order.
- Analyzed daily sales trends.
- Identified top-selling products.
- Analyzed store-wise sales.
- Explored monthly and weekly sales patterns.
- Selected nine store-item combinations.
- Performed chronological data splitting.
- Saved processed datasets for further analysis.
Data Splitting
Dataset	Purpose
Training	All historical data except the last 60 days
Validation	Next 30 days for hyperparameter tuning
Testing	Final 30 days for performance evaluation
Chronological splitting was used to prevent future information from entering model training.
Phase 2 — Model Building and Hyperparameter Tuning
File: 02_Model_Building.ipynb

In this phase, I implemented five forecasting models and compared their performance before and after tuning.
1. Seasonal Naive Baseline
Used the previous seven days of sales to predict future demand. This model provided a benchmark for comparing advanced models.
2. ARIMA
Used historical sales and previous forecasting errors to predict future demand. Different combinations of the p, d and q parameters were tested.
3. Gradient Boosting
Created additional features to help the model understand historical sales patterns.
- Day, month and year
- Day of the week
- Previous day's sales
- Previous seven-day lag
- Previous fourteen-day lag
- Seven-day rolling average
Performed hyperparameter tuning using different numbers of trees, learning rates and maximum tree depths.
4. LSTM
Applied MinMaxScaler to normalize historical sales data. Created sequences using the previous 30 days of sales to predict the next day's demand.

Different numbers of LSTM units and training epochs were tested.
5. GRU
Implemented GRU using the same sequence preparation approach as LSTM. Compared its forecasting performance with the other models.
Phase 3 — Model Evaluation and Demand Forecasting
File: 03_Evaluation_and_Forecasting.ipynb

In this phase, I compared all models and selected the best-performing model for future forecasting.
- Loaded saved model predictions.
- Calculated evaluation metrics.
- Compared performance before and after tuning.
- Visualized model performance.
- Selected the best forecasting model.
- Evaluated the selected model on unseen test data.
- Forecasted demand for the next 30 days.
- Calculated safety stock and recommended order quantities.
- Provided business recommendations.
6. Model Performance Comparison
The following results were obtained using validation data.
Model	MAE	SMAPE	Stock-out Cost
Seasonal Naive	8.36	19.01%	₹16,610.00
ARIMA	7.55	15.56%	₹15,282.65
ARIMA Tuned	7.36	15.40%	₹15,008.10
Gradient Boosting	6.09	13.19%	₹11,772.38
Gradient Boosting Tuned	5.98	12.93%	₹11,238.24
LSTM	7.86	16.35%	₹16,357.10
LSTM Tuned	7.78	16.41%	₹15,833.79
GRU	7.93	16.49%	₹16,745.96
GRU Tuned	7.73	16.35%	₹16,160.83
7. Best Performing Model
Gradient Boosting achieved the lowest validation error among all evaluated models.
Best Hyperparameters
Parameter	Value
n_estimators	100
learning_rate	0.1
max_depth	5
Final Test Results
Metric	Result
MAE	6.39
SMAPE	18.42%
Estimated Stock-out Cost	₹5,791.68
8. Demand Forecasting and Inventory Optimization
The selected model was retrained using complete historical data to forecast demand for the next 30 days.

The following assumptions were used for inventory planning.
- Safety stock — 10% of predicted demand.
- Available inventory — 20% of predicted demand.
- Shortage cost — ₹10 per unit.
Order Quantity Formula
Order Quantity = Forecast Demand + Safety Stock − Available Stock
Store-wise Recommendations
Store	Forecast Demand	Safety Stock	Available Stock	Order Quantity
Store 1	2,442	246	487	2,201
Store 2	3,536	354	706	3,184
Store 3	3,067	308	612	2,763
Total	9,045	908	1,805	8,148
9. Key Findings
- Tuned Gradient Boosting performed best on validation data.
- Validation SMAPE decreased by approximately 32% compared with the baseline.
- Store 2 recorded the highest predicted demand.
- Item 2 had the highest predicted demand across all selected stores.
- Total expected demand was 9,045 units.
- The recommended additional order quantity was 8,148 units under the stated assumptions.
10. Business Recommendations
- Prioritize stock allocation for high-demand stores.
- Maintain sufficient safety stock to reduce shortages.
- Regularly update forecasts using recent sales data.
- Monitor inventory holding costs and stock-out costs.
- Verify actual inventory before placing orders.
11. Limitations and Future Improvements
- Include holidays, festivals, discounts and promotional information.
- Extend forecasting to all stores and products.
- Use actual inventory levels and supplier lead times.
- Evaluate model performance across multiple testing periods.
- Automate the forecasting process using data pipelines.
- Develop a Power BI dashboard for monitoring demand and inventory.
12. Conclusion
This project helped me understand the complete process of time series forecasting, from data preprocessing and feature engineering to model evaluation and inventory planning.
I gained practical experience in statistical forecasting, machine learning, deep learning and hyperparameter tuning. The project also demonstrates how forecasting results can support real-world business decisions and inventory management.

Author
Vaishnavi Gade
PGCP – Big Data Analytics | C-DAC
