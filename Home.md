# Summary of important info for Hedge Funds/Finance

1. ### PCA
   The objective is to find a low-dimensional representation of the data that is as similar to X as possible [PCA Example ](https://github.com/vhalyolee/Finance/wiki/PCA). 
   *  The key idea in PCA is to find a lower dimensional representation $\tilde{X_n}$ of $X_n$ that can be expressed using fewer basis vectors, let's say M. We assume the data is centred, which means the dataset has mean zero. And we also assume that $b_1$ to $b_D$ are orthonormal bases of $R^D$. 
   * Two of the uses of PCA are to:
      * visualize high-dimensional datasets 
      * and improve the training speed of machine learning models.
   * Realistic [Demonstration of PCA](https://www.coursera.org/learn/pca-machine-learning/ungradedLab/imI7m/optional-demonstrations-of-pca/lab?path=%2Fnotebooks%2Fweek4_pca_demonstration.ipynb)
2. ### Time Series
   * [Example ](https://github.com/ritvikmath/Time-Series-Analysis/blob/master/Time%20Series%20Data.ipynb) of cleaning and calculating **ACF** and **PACF** 
   * [Here](https://github.com/ritvikmath/Time-Series-Analysis/blob/master/Augmented%20Dickey-Fuller%20Test.ipynb) you find code for Augmented Dickey-Fuller Test 
   * [Example of MA analysis](https://github.com/ritvikmath/Time-Series-Analysis/blob/master/MA%20Model.ipynb) code and [an example for ARMA model ](https://github.com/ritvikmath/Time-Series-Analysis/blob/master/ARMA%20Model.ipynb)
      *  Here is a [Video](https://www.youtube.com/watch?v=Vyr5dthe-2s&list=PLvcbYUQ5t0UHOLnBzl46_Q6QKtFgfMGc3&index=19) that shows how to use ARAM for stock forecasting and [code](https://github.com/ritvikmath/Time-Series-Analysis/blob/master/Stock%20Forecasting.ipynb) for stock forecasting.
      * [SARIMA](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbmNreko5dktvbzRpSTZDVmhhUEFBbi1FVkNrUXxBQ3Jtc0trZlpOb2IzUnROXzAwSnYtR2RheEw0S2FQRTQxUXpQNHhsX3NOYmZ4a0prUXJjR3VJMGY2Z2RoQ3Z2QTIyZ1FUQURYaUdhNkVXZFR4aTl2V21rcEgtT2VaTm9wcWNMVWV4ZERFbERHZnpnQ2g4SHdnNA&q=https%3A%2F%2Fgithub.com%2Fritvikmath%2FTime-Series-Analysis%2Fblob%2Fmaster%2FSARIMA%2520Model.ipynb&v=Al8m6K_stfA) model include seasonality which is periodicity within a year not more 
      * [GARCH](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbnVLaE5qX2JMZGZUS1RqbTU1a0o3bGJWZ0xGQXxBQ3Jtc0tuUmt4VWV6OURCeUtzcFNISVlXOXdsM0NGbFR4dzN1SHUtelU1LWdCY2hGby1hOEQ4YVpCaWVmRm5uMGFobFV0SDIwQ1RBdUhkY0JGRkRDRi1mRzFlS3o5TjBfdlE5UFdaSHZLRWUxaVVkSmhOWFlsOA&q=https%3A%2F%2Fgithub.com%2Fritvikmath%2FTime-Series-Analysis%2Fblob%2Fmaster%2FGARCH%2520Model.ipynb&v=96nSIMS9_Y0) model is a **Generalized Auto Regression model** that takes into account not only the value of the time series from last time period but also the volatility from the previous time period the results are a model that is less bursty 
         * The point of GARCH and ARCH is to predict the volatility in future time series
         * [Here](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbWw0OHZUWC1VSFBtdXc2TVhWeVJIR0w0QjJCQXxBQ3Jtc0ttdnB3d1NmU1FZcVBzeVlvZWNPenluUklDeVU3R2pxdVFGQXdsYUVwME0xWU9GTUZGcHoyXzBDOEFGUmFIMEV5dFBmTDR0VzRMOEdDNkd6N2R2b0VaSXdCNUlKX0FEYlV6dFdVa21pM1MwS2FXTWNwYw&q=https%3A%2F%2Fgithub.com%2Fritvikmath%2FTime-Series-Analysis%2Fblob%2Fmaster%2FGARCH%2520Stock%2520Modeling.ipynb&v=NKHQiN-08S8) is an example for GRACH model for stock forcasting


