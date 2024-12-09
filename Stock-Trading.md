  * Example of simple strategy

   ```
    import yfinance as yf
    import numpy as np
    # Retrieve historical data for a specific ticker
    data = yf.download("AAPL", start="2020-01-01", end="2023-01-01")

    # Calculate moving averages
    data['50_MA'] = data['Close'].rolling(window=50).mean()
    data['200_MA'] = data['Close'].rolling(window=200).mean()

    # Define buy and sell signals
    buy_signal = (data['50_MA'] > data['200_MA'])
    sell_signal = (data['50_MA'] < data['200_MA'])

   # Initialize signal column
   data['Signal'] = np.where(buy_signal, 1, 0)

   # Calculate strategy returns
   data['Strategy_Returns'] = data['Signal'].shift(1) * data['Close'].pct_change()

   # Calculate cumulative returns
   cumulative_returns = (1 + data['Strategy_Returns']).cumprod() - 1
   ```

   * [Simple buy and sell based on previous days](https://github.com/ritvikmath/Time-Series-Analysis/blob/master/Stock%20Forecasting.ipynb) a simple strategy
   * How do I choose a stock 
       * [3 criteria time return and vol](https://github.com/ritvikmath/Time-Series-Analysis/blob/master/Investing.ipynb)  
   * [Backtesting ](https://github.com/ritvikmath/YouTubeVideoCode/blob/main/Backtesting.ipynb)
   * [IntraDay_MeanReversion](https://colab.research.google.com/drive/1Zw5o_WcEtyl7ggrctt8sr8_DLQZZAOqE#scrollTo=AdiLKkfnXSHJ)
   * [differentpartoftheday_corr_strategy](https://colab.research.google.com/drive/19UA4ipE9iVFOy9gS0Ni65CLPKiSx1g26#scrollTo=gmxzu951AFCI)
   * [differentpartoftheday_corr_strategy](https://colab.research.google.com/drive/19UA4ipE9iVFOy9gS0Ni65CLPKiSx1g26#scrollTo=7uQgKF8hJsiq)
   * [Stock_Market_Analysis_V1](https://colab.research.google.com/drive/1Zfrhc3ula68-wxN6fwFxl6zvwNAY-NLr#scrollTo=VJ3OEdk7Xgo2)
   * [01_Building_Strategy_Trend_Detection](https://colab.research.google.com/drive/1OWIenPEEIP0qbnMhShT_bDivMBOR0APP)
   * [MaxDrawDown](https://colab.research.google.com/drive/1GqFdVtdMy0t9RPzyH0DZr-IuCf3xo4Nz#scrollTo=incC8MLONxxy)
   * [IntradayMomentum_Polygon.](https://colab.research.google.com/drive/1WWINy83nmAMV4t88SAB5am6yhBI3Nneb)
   * [GasETF](https://colab.research.google.com/drive/1Ln3W7fb14F0-qn4BuNRT5fctapKfrEey#scrollTo=HqTgnOupNKXs&uniqifier=1)
   * [Copy of Stock Market Analysis Project SOLUTIONS](https://colab.research.google.com/drive/1tUuvABP2ve_s3sxojWu_1N37w3t8HHBj)