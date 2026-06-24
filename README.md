# AI-ML-DEVELOPERS-HUB-INTERNSHIP STOCK PREDICTION 
## Task 2 Objective

The objective of this task is to predict the next day's closing price of a stock using Machine Learning. We download two years of real Apple stock data from Yahoo Finance using the yfinance library. This data includes Open, High, Low, Close, and Volume for every trading day.
We then create a target column called Next_Close which represents tomorrow's closing price and train two Machine Learning models on this data — Linear Regression. The data is split into 80% for training and 20% for testing, keeping the time order intact so the model never trains on future data.

Finally, we evaluate both models using MAE and R2 Score and plot a chart comparing actual vs predicted prices to visually see how well the model performed.
**Model Used:**
linear regression
****KEY FINDINGS****
The Linear Regression model was able to accurately predict the next day's closing price of Apple stock using Open, High, Low, Volume, and Close as input featur…The Linear Regression model was able to accurately predict the next day's closing price of Apple stock using Open, High, Low, Volume, and Close as input features, with the predicted prices closely matching the actual prices on the chart
****Data set used**
The dataset used in this project is googl historical stock market data downloaded from Yahoo Finance using the yfinance library, containing two years of daily Open, High, Low, Close, and Volume values from January 2024 to June 2026.
