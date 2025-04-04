**Questions and Answers regarding Regression**

* [[Topics in Mathematics with Applications in Finance](https://ocw.mit.edu/courses/18-s096-topics-in-mathematics-with-applications-in-finance-fall-2013/) ]
* [Applied Regression analysis](https://online.stat.psu.edu/stat462/node/179/)

* [QA examples](https://github.com/Devinterview-io/linear-regression-interview-questions),[70 Q/A](https://devinterview.io/questions/machine-learning-and-data-science/linear-regression-interview-questions/)

* [T-NSE Dim reduction](https://www.geeksforgeeks.org/ml-t-distributed-stochastic-neighbor-embedding-t-sne-algorithm/)

* [Penn State Applied Regression](https://online.stat.psu.edu/stat462/node/120/)

*  **AIC BIC**
[AIC BIC explanations](https://fastercapital.com/content/Bayesian-Information-Criterion--BIC---AIC-vs-BIC--Navigating-the-Waters-of-Statistical-Criteria.html)

[Homoscadacity](https://www.geeksforgeeks.org/homoscedasticity-in-regression/)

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


1. what is multi-colinearity?

The columns of X are not linearly independent 

if we have multicollinearity then the matrix 
$X_{nxp}$ is which is mapping from $R^p$ to $R^n$
has an image that had dimension at max $p-1$
Hence the $X^{'}X$ will map to a Dim which also $p-1$

$X$ is not full rank hence $X^{p}X$ is not full rank hence
not invertible 

The rank of (AB) = min {Rank A , Rank B}

2. What is multicollinearity and how can it affect a regression model?

if the col are linearly dependent than it is degenerate and no solution for beta

if the smallest eign-value of normalized PCA of the correlations matrix is close to zero
it is suggesting issues relating to multi-colinearity
 
The columns of X are not linearly independent 

The problem will lead to 
Unstable Coefficients or estimations of the  Coefficients and
Inflated Standard Errors since the determinant is closer to zero than the 
the variance of beta is inflated


3. Detecting Multicollinearity?

If it is full rank there is no zero eigenvalue 
hence we diagonalize the correlation matrix 
and look for eigenvalues close to zero

4.  The assumption for OLS?

*  once you have a solution since there is no multicollinearity 
we ask for the solution model to be Linear in the feature


*  $y=  X_{1xp}  \beta + \epsilon$

connect to OLS 

$E[Y|X] = X_{1xp}  \beta$

Law of Large numbers

we can do that by repeating the experiment
we will get an unbiased estimate of $\beta$

and the other way is adding more measurements

**Mean minimize Expected square error** 
if true for mean also true conditional mean so min conditional expected square error Y|X 

$\epsilon * \epsilon  = ( Y - \hat{y})^2$


If we are interested in $E[Y|X] = X_{1xp}  \beta$



we are interested in minimizing the 
Expected of the error of Y given X


 
* E[ $\epsilon$ | X]=0

$\epsilon$ is the true error of the model

* Var[ $\epsilon$ | X] $= \sigma^2$


 














