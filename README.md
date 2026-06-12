#  Using time series analysis for sales and demand forecasting 


## 1. Introduction 
Independent publishers face financial risk due to high upfront costs and uncertain 
demand. To support better decision-making, this study explores how historical 
sales data from Nielsen BookScan can be used to generate reliable forecasts. 
Using two book datasets, sales patterns such as seasonality, trends, and volatility 
are analysed at both weekly and monthly levels. Several forecasting approaches 
are compared, including SARIMA, XGBoost, and hybrid SARIMA–LSTM models. 
Model performance is evaluated using MAE and MAPE to identify the most 
accurate method. The results provide insights that help publishers improve stock 
management, optimise reprint decisions, and identify titles with strong long-term 
sales potential.  

## 2. Dataset 
The Alchemist and The Very Hungry Caterpillar from Nielsen BookScan’s Total 
Consumer Market were selected for analysis from the ISBN dataset from 1 January 2012. The ISBN dataset includes detailed publication information such as author, 
publisher group, imprint, RRP, and publication date. The corresponding weekly 
trended dataset provides time-series sales data, enabling analysis of trends, 
seasonality, and demand fluctuations over time. 

## 3. Methods 
This study applies a structured time-series forecasting framework to analyse and 
predict book sales patterns by combining statistical and machine learning 
methods. Exploratory data analysis was first conducted to identify trends, 
seasonality, and residual behaviour in weekly sales data. The data was then 
aggregated to monthly frequency to evaluate the impact of temporal smoothing 
on forecasting accuracy. A SARIMA model was used to capture linear trends and 
seasonal patterns, while an XGBoost regression model with lag features was 
applied to model nonlinear relationships. Finally, hybrid approaches were 
developed, including a parallel SARIMA–LSTM model and a sequential SARIMA
LSTM model that predicts residual errors from SARIMA. 

## 4. Experiments and Results 
## 4.1 Data analysis 
## 4.1.1 ISBNs plot 
The plot shows a clear upward long-term trend in sales. There appears to be a 
strong seasonal pattern in the data and repeating cyclical fluctuations. Peaks and 
troughs occur at similar time intervals, suggesting seasonal demand effects or 
promotional cycles. The amplitude of fluctuations appears to increase as sales 
increase. Figure: Some plot of the data of all the ISBNs.
![Screenshot](plot_of_the_data_ISBNs.png)

## 4.1.2 Decomposition of the data for both books 
## a) Book 1 (The Very Hungry Caterpillar) 
The type of decomposition suitable for book1 is Additive. It shows constant seasonal amplitude regardless of trend level. The seasonal amplitude is relatively stable, the trend is smooth and well separated, and the Residuals are centred around zero. Figure: Additive decomposition.

![Screenshot](Additive_decomposition.png)

## b) Book 2 (The Alchemist)
Additive decomposition is suitable for Book 2. The data suggests relatively stable seasonal amplitudes over time, less dramatic spikes, and more consistent year round sales. Figure Additive decomposition. 

![Screenshot](Additive_decomposition_.png)

## 4.1.3 Best model prediction for the final 32 weeks  
## a) Book 1 
The SARIMA (1,1,1)(1,0,2)[52] model reasonably forecasts the final 32 weeks, capturing the overall seasonal pattern and staying mostly within the 95% confidence interval, but it underestimates sharp sales peaks and struggles with extreme volatility Figure: Forecast Final 32 Weeks. 
![Screenshot](Forecast_Final_32_Weeks.png)

## b) Book 2  
The SARIMA (0,1,3)(1,0,0)[52] model forecasts The Alchemist sales well, capturing overall trends and seasonality. It slightly underestimates demand spikes but remains stable, with most observations within confidence intervals Figure: Forecast final 32 weeks. 

![Screenshot](Forecast_final_32.png)

## 4.2. Machine learning and deep learning techniques  
## 4.2.1. Book 1 final 32 weeks of sales data 
## a) The predictions from XGBoost 
The The XGBoost model captures trends, growth, and recent sales well but struggles with seasonal peaks; suitable for short-term forecasting but needs more data Figure: XGBoost Forecast (Final 32 Weeks).

![Screenshot](XGBoost_Forecast.png)
## b) LSTM forecast 
LSTM prediction matches show good performance. The model fails to capture volatility; it appears to predict a flat, stable trend. Poor performance can be related to insufficient training data. XGBoost is clearly superior for this dataset. Figure:  LSTM Forecast (Final 32 Weeks).

![Screenshot](LSTM_Forecast.png)

## 4.2.2. Book 2  
## a) The predictions from XGBoost
The XGBoost model correctly identifies upward/downward trends, captures the general sales cycle and seasonal patterns, and predictions are consistent without extreme fluctuations. But struggle with rapid changes in sales patterns, Figure: XGBoost Forecast (Final 32 Weeks).

![Screenshot](XGBoost_Forecast_.png)

## a) LSTM forecast 
The LSTM model tracks the downward adjustment after the major spike. While it still underestimates the extreme peak at the start of the forecast period, it adapts well to the post-spike sales dynamics Figure 9. 

![Screenshot](LSTM_Forecast_.png)

## 4.3  Hybrid model 
## 4.3.1 The sequential SARIMA–LSTM hybrid model 
## a) Book 1  
The sequential SARIMA–LSTM hybrid model provides usable but limited 
predictive accuracy. While it may capture general trends and seasonality, it struggles with volatility and extreme movements, reducing its Figure: SARIMA-LSTM Sequential Hybrid Forecast. 

![Screenshot](SARIMA-LSTM_Sequential.png)
## b) Book 2  
The sequential SARIMA–LSTM hybrid model delivers limited forecasting 
accuracy. While absolute errors are moderate, the high MAPE makes the model less suitable for precise stock control and investment decisions compared to stronger standalone models such as LSTM Figure: SARIMA-LSTM Sequential Hybrid Forecast. 
![Screenshot](SARIMA-LSTM_Sequential_Hybrid.png)

## 4.3.2. The parallel combination SARIMA–LSTM hybrid model 
## a) Book 1  
For Book 2, the parallel SARIMA–LSTM hybrid model provides usable but not optimal forecasts. While it captures general trends, its higher absolute error reduces reliability for precise stock and reprint planning compared to the standalone LSTM model Figure: SARIMA-LSTM parallel Hybrid Forecast.
![Screenshot](SARIMA-LSTM_parallel_Hybrid_Forecast.png)
## b) Book 2 
For Book 2, the parallel SARIMA–LSTM hybrid model performs poorly in relative terms. While it captures general sales levels, its high percentage error limits its usefulness for precise stock control and reprint planning decisions. The results indicate that combining SARIMA and LSTM forecasts through weighted averaging did not improve predictive performance. Figure: SARIMA-LSTM parallel Hybrid Forecast.

![Screenshot](SARIMA-LSTM_parallel_Hybrid_Forecast_.png)

## 4.4  Monthly prediction, the forecast horizon is 8 months 
## 4.4.1 Book 1 
Overall, the results suggest that XGBoost provides more accurate monthly 
forecasts for Book 1, making it a stronger candidate for supporting inventory 
planning and demand forecasting Figure: XGBoost and Auto ARIMA monthly forecasts. 

![Screenshot](XGBoost_and_Auto_ARIMA.png)

## 4.4.2  Book 2 
Overall, the results show that XGBoost provides more accurate monthly 
forecasts for Book 2, making it a more suitable model for supporting demand 
planning and stock management decisions Figure: XGBoost and Auto ARIMA monthly forecasts. 

![Screenshot](XGBoost_and_Auto_ARIMA_monthly_forecasts.png)

Monthly aggregation improves forecasting stability and accuracy, especially for 
Book 1 where XGBoost achieved the lowest MAPE (18.16%). However, for Book 2, 
the LSTM model captured short-term weekly patterns better, achieving the best 
overall performance (MAPE 18.72%), Table: Summary of Forecasting Results. 
![Screenshot]( Summary_of_Forecasting_Results.png)

## 5  Conclusion  
This study applied several forecasting models to analyse sales patterns for The 
Alchemist and The Very Hungry Caterpillar. The results indicate that monthly 
forecasts were generally more accurate than weekly forecasts, as aggregation 
reduced short-term fluctuations and clarified underlying trends and seasonality. 
Among the tested models, XGBoost produced the most reliable monthly 
predictions and can help publishers optimise print volumes, inventory 
management, and reordering decisions, reducing the risk of overstocking or stock 
shortages. These insights enable publishers to identify titles with strong long-term 
potential and make more informed investment and production strategies.  





