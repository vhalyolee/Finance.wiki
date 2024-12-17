

1. ### PCA
   The objective is to find a low-dimensional representation of the data that is as similar to X as possible [PCA Example ](https://github.com/vhalyolee/Finance/wiki/PCA). 
   *  The key idea in PCA is to find a lower dimensional representation $\tilde{X_n}$ of $X_n$ that can be expressed using fewer basis vectors, let's say M. We assume the data is centred, which means the dataset has mean zero. And we also assume that $b_1$ to $b_D$ are orthonormal bases of $R^D$. 
   * Two of the uses of PCA are to:
      * visualize high-dimensional datasets 
      * and improve the training speed of machine learning models.
   * Realistic [Demonstration of PCA](https://www.coursera.org/learn/pca-machine-learning/ungradedLab/imI7m/optional-demonstrations-of-pca/lab?path=%2Fnotebooks%2Fweek4_pca_demonstration.ipynb)

   * PCA using a new MIT package [PCA()](https://colab.research.google.com/drive/1J8Hf1OpnHOOBcDvoMD7RLAHAITevpErr#scrollTo=DtQ-nbQbBzIc) and [PCA with SKlearn](https://colab.research.google.com/drive/1him6fUOJ_38kfhF6-ane9iHyZhBuNrM6#scrollTo=v9vo1MouF7RO) and last [PCA using a Kernel](https://colab.research.google.com/drive/1XWTtL3eotxgXoYP1XlsCIvl85GMf61uz#scrollTo=jLS2pjjXGpR7)


 
### Example of PCA code:

def PCA(X, num_components):

    """
    Args:

        X: ndarray of size (N, D), where D is the dimension of the data,
           and N is the number of datapoints
        num_components: the number of principal components to use.
    Returns:

        the reconstructed data, the sample mean of the X, principal values
        and principal components

    """

   
    
_First, perform normalization on the digits so that they have zero mean and unit variance_
    
     X_normalized, mean = normalize(X) 

_Then compute the data covariance matrix S_


    N, D = X_normalized.shape
    
    S = 1/N*(X_normalized.T@X_normalized) 

_ S = np.cov(X_normalized, rowvar=False, bias=True)_    
_Next find eigenvalues and corresponding eigenvectors for S_
_eig_vals, eig_vecs = eig(S)_
_Take the top `num_components` of eig_vals and eig_vecs,_
_This will be the corresponding principal values and components_
_Remember that the eigenvectors are the columns of the matrix `eig_vecs`_

    principal_vals = eig_vals[:num_components]
    principal_components = eig_vecs[:, :num_components]

_Due to precision errors, the eigenvectors might come out to be complex, so only take their real parts_

    principal_components = np.real(principal_components) 

_Reconstruct the data by projecting the normalized data on the basis spanned by the principal components_
_Remember that the data points in X_normalized are arranged along the rows_
_but while projecting, we need them to be arranged along the columns_
_Notice that we have subtracted the mean from X so make sure that you add it back_
_to the reconstructed data_

    P = projection_matrix(principal_components)
    reconst = ((P@X_normalized.T).T )+ mean (Dont understand why its X@PT and not XT@P )
    return reconst, mean, principal_vals, principal_components

