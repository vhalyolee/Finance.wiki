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



** How to clean data **
  Example of [NYC property sales. data cleanup ](https://colab.research.google.com/drive/1gwqEr3tuW0MMT2CqY00z6-EExreopg1D#scrollTo=2UGoDx3oSVRf) or [wage data](https://colab.research.google.com/drive/1iaeCwcO2l9OYO5YgdXmkOW5IO9QD1J7M#scrollTo=wUwBwQLHr3-j) 

1.  [PCA](https://github.com/vhalyolee/Finance/wiki/PCA)

2. [Time Series](https://github.com/vhalyolee/Finance/wiki/Time-Series)

3. [Stock Trading](https://github.com/vhalyolee/Finance/wiki/Stock-Trading)
  
5. [Monte Carlo methods](https://github.com/vhalyolee/Finance/wiki/Monte-Carlo-Methods)
   

6. [Python Howto Page](https://github.com/vhalyolee/Finance/wiki/Python-Howto)
  

7. [ML](https://github.com/vhalyolee/Finance/wiki/Machine-Learning)
   
