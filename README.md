# Store Demand Forecasting

I used past sales to predict how many units of three products each of three stores would need over the next 30 days. The goal was to help the warehouse decide how much stock to send to each store.

## How I chose a model

I compared five models on the same 30 days of sales. I used SMAPE to measure the average percentage error. Lower scores are better.

| Model | Validation SMAPE |
|---|---:|
| Seasonal Naive (repeat last week's sales) | 19.01% |
| ARIMA | 15.40% |
| Gradient Boosting | **12.93%** |
| LSTM | 16.35% |
| GRU | 16.35% |

Gradient Boosting had the lowest error. I then tested it on another 30 days of sales. Its SMAPE was **18.42%**, and its predictions were off by **6.39 units** per product per store each day on average.

## How much stock should the warehouse send?

I assumed each store already had 20% of its expected demand in stock and needed 10% extra as a safety buffer. I calculated the order for each product before adding up the store totals.

| Store | Expected sales | Units to send |
|---|---:|---:|
| 1 | 2,442 | 2,201 |
| 2 | 3,536 | 3,184 |
| 3 | 3,067 | 2,763 |
| **Total** | **9,045** | **8,148** |

The dataset did not include current stock levels. The warehouse should check actual stock before sending these quantities.

## How to run the project

1. Open the project in VS Code and select a Python 3.11 environment.
2. Run `python -m pip install -r requirements.txt` from the project folder.
3. To start from scratch, download the [Kaggle dataset](https://www.kaggle.com/competitions/demand-forecasting-kernels-only/data) and put `train.csv` and `test.csv` in `dataset/`. The original files are excluded from Git.
4. Run the notebooks below in order. If you already have the processed data in `notebook/processed_data/`, start with notebook 2.

| Notebook | What it does |
|---|---|
| [01 Data Preprocessing](notebook/01_Data_Preprocessing.ipynb) | Checks the data, plots sales trends and splits the data by date. |
| [02 Model Building](notebook/02_Model_Building.ipynb) | Trains the models, tries different settings and saves predictions. |
| [03 Evaluation and Forecasting](notebook/03_Evaluation_and_Forecasting.ipynb) | Compares the models, forecasts sales and calculates order quantities. |

Created by [Vaishnavi Gade](https://github.com/vaishnavig90)
