FUTURE_ML_01 — Sales & Demand Forecasting

Project Overview

This project was developed as part of the Future Interns Machine Learning Internship.

The objective is to analyse historical retail sales data, develop machine learning models to forecast future sales and demand, and generate insights that can support business planning and decision-making.

Dataset

Source: Kaggle — Superstore Sales Dataset

The dataset contains retail transaction records covering January 2014 to December 2017.

The analysis aggregates the transaction data into 48 monthly observations.

Methodology

1. Data cleaning and preprocessing.
2. Conversion of order dates into datetime format.
3. Aggregation of transaction-level data into monthly sales and demand.
4. Time-based feature engineering.
5. Chronological training and testing.
6. Model development and evaluation.
7. Walk-forward validation and error analysis.
8. Forecasting and business interpretation.

Models Explored

* Linear Regression
* Ridge Regression
* Seasonal Naive Baseline
* Ensemble Regression
* Connected sales and demand forecasting pipeline

Model Evaluation

Models were evaluated using chronological walk-forward validation.

Model	MAE	RMSE	R²
Seasonal Naive	12,509.45	15,873.46	0.563
Ridge Regression (α=1)	10,191.43	12,630.02	0.723
Ridge Regression (α=10)	9,845.85	13,104.39	0.702
Ensemble	10,344.85	12,894.40	0.712

Ridge Regression with α=10 achieved the lowest MAE, while Ridge Regression with α=1 achieved the lowest RMSE and highest R².

The results demonstrate that model selection depends on the evaluation metric and business priorities.

Forecasting

The project also generates a 12-month sales forecast for 2018 using the full historical dataset.

The forecast is based on historical patterns and should be treated as an estimate rather than guaranteed future revenue.

Business Value

The forecasting system demonstrates how historical sales and demand patterns can support:

* Inventory planning.
* Demand forecasting.
* Revenue planning.
* Identification of seasonal patterns.
* More informed business decisions.

Limitations

* The dataset contains only 48 monthly observations.
* The models primarily use time-based and historical demand features.
* External factors such as economic conditions, promotions and market changes are not included.
* Forecasts represent revenue, not profit.
* The 2018 forecast has not been verified against actual 2018 results within this project.

Tools and Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* Google Colab

Author

Future Interns Machine Learning Internship — Task 1

How to Run

1. Open `Future_Interns_Task_1.ipynb` in Google Colab or Jupyter Notebook.
2. Download the Superstore Sales Dataset from Kaggle: https://www.kaggle.com/datasets/vivek468/superstore-dataset-final
3. When the notebook requests a file upload, upload the dataset CSV file.
4. Run the notebook cells in order from top to bottom.
5. Review the charts, model evaluation results, and forecast outputs.

Note: The dataset is not stored in this repository. You must download it from the Kaggle source and upload it when running the notebook.
