This study was performed on the 30 companies included in the Training and Testing folders in this directory, out of which three (OIL,UNIONBANK,SUPREMEINDIA) were excluded due to non-stationarity or returns. Calculations were done based on the daily Adjusted close prices from Yahoo finance website through April 2013- March 2018, which was divided into training and test set.

Throughout the study, ARMA and ARIMA are used interchangeably, as differencing was found
to be 0 for each stock when the best fit ARIMA model was chosen.

### SOFTWARE TOOLS USED
Python and R were used during the course of this study. The ARMA model, portfolio optimiza-
tion, and various tests were performed using R and Recurrent neural network, back testing
framework of portfolio weights was built using python. R packages such as tseries, forecast,
and python libraries such as keras, pandas, numpy, matplotlib were used.

To try out the RNN code, it is recomended to first study about RNN implementations from the References Link.
The data preprocessing code may be run in parts on the data as per requirement. For example if the RNN says that there are NaNs present then only that code snippet from the data preprocessing file should be sufficient. 

It is also recommended that Jupyter notebooks or Spyder be used for ease of understanding. 