# Covid-19-Dataset-Analysis
🦠 COVID-19 India Analysis & Forecasting

This project analyzes the spread of COVID-19 in India and applies time series forecasting (ARIMA model) to predict future confirmed cases.

📌 Features

Data cleaning & preprocessing of COVID-19 dataset (India).

Creation of Active Cases column for state-wise data.

Daily % change analysis of Confirmed, Deaths, and Recoveries.

Computation of Recovery Rate & Mortality Rate by state.

National-level time series modeling using ARIMA.

Forecasting future cases (30 days).

Visualizations for trends, predictions, and forecasts.

📂 Project Structure

├── covid19 dataset(india).csv     # Dataset used

├── covid_analysis.ipynb           # Jupyter Notebook with full code

├── README.md                      # Project documentation


📊 Methods & Metrics

Model Used: ARIMA (p,d,q = (5,1,0))

Train-Test Split: 80% training, 20% testing

Evaluation Metrics:

Mean Absolute Error (MAE)

Root Mean Squared Error (RMSE)


🛠️ Tech Stack

Python 🐍

Pandas, NumPy

Matplotlib, Seaborn

Statsmodels (ARIMA)

Scikit-learn
