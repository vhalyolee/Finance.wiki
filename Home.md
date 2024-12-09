# Summary of important info for Hedge Funds/Finance



*  An interesting person to follow is [Nick  Higham](https://nhigham.com/popular-posts/) he contributed largely to [NAG](https://support.nag.com/numeric/nl/nagdoc_24/nagdoc_fl24/html/frontmatter/manconts.html)

**How to load data in collab from Google Drive**
  *  The easiest way for me is 
   * upload the file to Google Drive
   * share the file to be public
   * take the id of the file and put in the URL

```
url = 'https://drive.google.com/uc?id= **1dJuzkpyUaaWMQZFImtPZaRCYb1DjJejY** &export=download'
df = pd.read_csv(url)

```


0. **How to get ticker data**

    ``` 
    import yfinance as yf
    from datetime import datetime
    import pandas as pd

    tickerSymbol = "GOOG"
    tdata = yf.ticker(tickerSymbol)
    tdf = tdata.history("1d",startDate="2010-1-1" ,endDate="1020-1-1")
   ```
   * Or if we want to download a few tickers at once here is an example code
    
   ```
   start = pd.to_datetime('2020-01-01')
   end   = pd.to_datetime('today')
   tickerSymbol =  "TSLA AAPL".split(" ")
   Stocks = yf.download(tickerSymbol, start, end, interval="1d")

   df= round(Stocks['Adj Close'],2)
   df = df.reset_index()  
   df['date_only'] = df['Date'].dt.date
   df = df.set_index('date_only')

   # Removing the 'Date' column
   df = df.drop(columns='Date', errors='ignore') # errors='ignore' handles the case where 'Date' might not exist

   df.head()
   ```

  ``` 
  tickers = ['AAPL', 'MSFT']
  data = yf.download(tickers, start='2021-01-01', end='2021-01-31', interval='1h')
  ```



1. How to clean data
   * Example of [NYC property sales. data cleanup ](https://colab.research.google.com/drive/1gwqEr3tuW0MMT2CqY00z6-EExreopg1D#scrollTo=2UGoDx3oSVRf) or [wage data](https://colab.research.google.com/drive/1iaeCwcO2l9OYO5YgdXmkOW5IO9QD1J7M#scrollTo=wUwBwQLHr3-j) 

1. ### PCA

   * [PCA](https://github.com/vhalyolee/Finance/wiki/PCA)





2. ### Time Series
   
[Time Series](https://github.com/vhalyolee/Finance/wiki/Time-Series)

4. **Stock Trading** 

[Stock Trading](https://github.com/vhalyolee/Finance/wiki/Stock-Trading)
  
5. Monte Carlo Method
   * Inverse Sampling
   * Metropolis Hesting and Acc/Reject [Example code for both Acc/Rej and Metropolis  Hesting](https://github.com/ritvikmath/YouTubeVideoCode/blob/main/MCMC%20Experiments.ipynb)
   * MCMC
   * [Gibbs Sampling](https://github.com/ritvikmath/YouTubeVideoCode/blob/main/Gibbs%20Sampling%20Code.ipynb)
   * [Thomson Sampling](https://github.com/ritvikmath/YouTubeVideoCode/blob/main/Thompson%20Sampling.ipynb) 
6. Python crash course
   * [Basic python](https://colab.research.google.com/drive/1i4DqKiOqtnQzNeUB1Rp2hiUGsW_sI7wy)
   * [Numpy short course](https://colab.research.google.com/drive/1c0RgA5hhLoTMLs0UpwFNKL-59_iC-fFh)
   * [Pandas](https://colab.research.google.com/drive/1lEH688EybkhU89n8tLUWLzLterIRcimm)
   * [Mathlablib Visualization](https://colab.research.google.com/drive/1ob8Xi5Gvn14iVcrC9-XleNggcvbU0G3m)
   * [Seaborn visualization](https://colab.research.google.com/drive/1uh0f9eVmvF9VTmSGm-SyRNrTheP4kFYN)
   * [Pandas Visualization](https://colab.research.google.com/drive/1FcPtxN8jMQ09I2vClg9azFx3PuPewjmI)
   * [Time Series](https://colab.research.google.com/drive/1g5b4uFHZA1RTHo-Klkz9gXydB0esGVXX)

7. ML
   * [Linear Regression](https://colab.research.google.com/drive/1YLZC2JRu4QrRa09-0ElSEc52pgnvOSo3#scrollTo=9Kp3Ka8Fy_5N) example using sklearn.linear_model
   * [Polynomial Regression](https://colab.research.google.com/drive/1zPTGq9HtbYZpYu2MOUJPvFLfMoDaXEcU) using CV not only to test to evaluate the model but also to tune the hyper par, in this case, the degree of the polynomial
   * [Regularization: Penalized regression](https://colab.research.google.com/drive/1OLqhTqjghHCP81vMd3z3YAzf84mI2RFl#scrollTo=cye_A3AJpVzr) using  the 3 types of regularization Ridge LASSO and the Elastic Net regression [including training the hyper par with CV](https://colab.research.google.com/drive/14LArxO4kfLrtg_vNPH0qkf1IjaUjo-xW#scrollTo=l6PEUKSqDDET)
   * [Logistic Regression](https://colab.research.google.com/drive/1D5c7jCP_ZO6xJScHsCZMDByLNAdauuX7#scrollTo=oHY4SBM9NUYx)
