# Lab 3:  SINGULAR VALUE DECOMPOSITION (SVD)
by Nataliia Vytska

---

1. **What are the main stages of SVD decomposition and how can this method be applied to solving the problem of selecting recommendations for a specific user?**

    1) Calculate V (Right-singular vectors):
    - Compute the matrix A<sup>T</sup>A. This results in a square, symmetric matrix whose eigenvectors form the basis for V.
    - Find the eigenvalues λi and corresponding eigenvectors vi of A<sup>T</sup>A.
    - Normalize these eigenvectors to form a set of orthonormal vectors.
    - Construct the matrix V by arranging these normalized eigenvectors as its columns, ensuring they correspond to their respective eigenvalues in descending order.

    2) Calculate Σ (Singular values):
   - The singular values σi of A are the square roots of the non-negative eigenvalues λi of \(A^{T}A\).
   - Construct the matrix Σ as a rectangular diagonal matrix with the σi values on the diagonal, typically arranged in descending order. 
   - The size of Σ must match the dimensions of the original matrix A.
   
   3) Calculate U (Left-singular vectors):
   - Compute the matrix  AA<sup>T</sup> to find its eigenvectors, or, more directly, use the relationship Avi=σiui to find the ui vectors.
   - Calculate the normalized left-singular vectors using the formula ui=Avi/σi for all non-zero singular values.
   - If the number of non-zero singular values is less than the dimension of U (which can happen if the matrix is not full rank), find the remaining orthonormal vectors that form a basis for the null space of A<sup>T</sup>.
   - Construct the matrix U by arranging these normalized vectors as its columns.
   
   In recommendation system:
   
   - Each row represents a unique user.
   - Each column represents a unique item (e.g., a movie, product, or song).
   - The entry A ij contains the rating user i gave to item j.

2. **In which fields is SVD applied?**

   1) Data Science and Machine Learning
   - SVD is the mathematical core of Principal Component Analysis (PCA).
   - Recommendation system: it is a key technique in collaborative filtering (like the famous Netflix Prize solution).
   - Feature Extraction
   2) Computer Vision and Image Processing
   - Image Compression
   - Image Denoising/Restoration
   - Face Recognition (Eigenfaces)
   3) Other Scientific and Engineering Domains

3. **How does the choice of parameter k in SVD decomposition affect the result?**
   
   In collaborative filtering, k represents the number of latent factors (hidden interests or features) the model uses to characterize users and items.
   If there will be too small choice of k, the result will be over-simplified and underfitting. If there will be too many k it will capture noise and outliers.
   The optimal value of k is typically determined empirically by running the model for various k values and selecting the one that minimizes the prediction error.

4. **What are the main advantages and disadvantages of SVD?**
   
   *Advantages:*
   
   - SVD provides the best possible low-rank approximation for a given matrix A.
   - It effectively identifies the most significant patterns (latent factors) and discards noise and redundancy.
   - Robustness and Stability.

   *Disadvantages:*
   
   - High Computational Cost
   - Memory Usage
   - Difficulty Handling Sparse Data (Standard SVD)
   

---

AI Usage: preparation for theory


