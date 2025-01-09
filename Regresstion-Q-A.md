**Questions and Answers regarding Regression**

[QA examples](https://github.com/Devinterview-io/linear-regression-interview-questions)

[T-NSE Dim reduction](https://www.geeksforgeeks.org/ml-t-distributed-stochastic-neighbor-embedding-t-sne-algorithm/)

* _Is polynomial regression linear?_

Although polynomial regression fits a nonlinear model to the data, as a statistical estimation problem it is linear, in the sense that the regression function E(y | x) is linear in the unknown parameters that are estimated from the data.

_What is the relation between MSE and_ $R^2$?

$\bar{y}=\frac{1}{n}\sum_{i=1}^n y_i$

$RES_\text{res}=\sum_i (y_i - \hat{y_i})^2=\sum_i e_i^2\ $

$RES_\text{tot}=\sum_i (y_i - \bar{y})^2$




${MSE}=\frac{1}{n} \sum_{i=1}^n \left(Y_i-\hat{Y_i}\right)^2$

$R^2 = 1 - {RES_{\rm exp}\over RES_{\rm tot}}=  1 - {n*MSE\over RES_{\rm tot}}$



* **T test**

[T Test](https://www.geeksforgeeks.org/t-test-in-statistics/)

A one-sample Student's t-test is a [location test](https://en.wikipedia.org/wiki/Location_test) of whether the mean of a population has a value specified in a [null hypothesis](https://en.wikipedia.org/wiki/Null_hypothesis). I

$t = \frac{\bar{x} - \mu_0}{s/\sqrt{n}}$


* **F Test**

$F = \frac{\text{explained variance}}{\text{unexplained variance}} $

$F = \frac{\text{between-group variability}}{\text{within-group variability}} $


[F test example with Python ](https://timeseriesreasoning.com/contents/f-test-for-regression-analysis/), [another explanation ](https://www.geeksforgeeks.org/f-test/)