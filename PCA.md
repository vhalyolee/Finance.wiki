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

    # YOUR CODE HERE
    # your solution should take advantage of the functions you have implemented above.
    ### Uncomment and modify the code below
    # first perform normalization on the digits so that they have zero mean and unit variance
    X_normalized, mean = normalize(X) # EDIT THIS
    # Then compute the data covariance matrix S
    N, D = X_normalized.shape
    
    S = 1/N*(X_normalized.T@X_normalized) # EDIT THIS
    #S = np.cov(X_normalized, rowvar=False, bias=True)
    
    # Next find eigenvalues and corresponding eigenvectors for S
    eig_vals, eig_vecs = eig(S)
    # Take the top `num_components` of eig_vals and eig_vecs,
    # This will be the corresponding principal values and components
    # Remember that the eigenvectors are the columns of the matrix `eig_vecs`
    principal_vals = eig_vals[:num_components]
    principal_components = eig_vecs[:, :num_components]

#     # Due to precision errors, the eigenvectors might come out to be complex, so only take their real parts
    principal_components = np.real(principal_components) 

    # Reconstruct the data by projecting the normalized data on the basis spanned by the principal components
    # Remember that the data points in X_normalized are arranged along the rows
    # but while projecting, we need them to be arranged along the columns
    # Notice that we have subtracted the mean from X so make sure that you add it back
    # to the reconstructed data
    P = projection_matrix(principal_components)
    reconst = ((P@X_normalized.T).T )+ mean
    return reconst, mean, principal_vals, principal_components