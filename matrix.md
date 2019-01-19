### Define

**Matrix()**

build an empty matrix

**Matrix(int r, int c)**

build a r*c matrix

**Matrix(const Matrix &m)**

build a copy of m

**Matrix(int n, double \*d, int direction)**

build a matrix base on array d:
* direction=Matrix::VERTICAL build a 1*n matrix
* direction=Matrix::HORIZON build a n*1 matrix
* direction=Matrix::DIAGONAL build a n*n matrix

**Matrix::Make(int r, int c, initializer_list<double> il)**

return a r*c matrix by the elements il

**Matrix::Zero(int r, int c)**

return a r*c zero matrix

**Matrix::Identity(int n)**

return a n*n identity matrix

**Matrix::Random(int r, int c)**

return a r*c matrix with random elements in [0,1)

**Matrix::Diag(const Matrix &m)**

return a diagonal matrix, with vector m (one of the size of the row or column of m must be 1)

### Member

**int row, col**

number of row and column. do not change them directly.

### Operator

**Matrix + Matrix**

**Matrix - Matrix**

**Matrix \* Matrix**

**double \* Matrix**

**Matrix \* double**

basic operation

**Matrix | Matrix**

**Matrix & Matrix**

merge two matrix, left and right, up and down respectively

### Member function

**int gauss(Matrix &m, int mode)**

apply Gauss elimination on the current matrix, do the same column operation on m, and return the rank.
* mode = Matrix::GAUSS_UPPER only apply Gauss elimination until current matrix is an upper matrix
* mode = Matrix::GAUSS_DIAGONAL only apply Gauss elimination until current matrix is a diagonal matrix
* mode = Matrix:: GAUSS_UNIT apply Gauss elimination until current matrix is an unit matrix

**int rank()**

return the rank

**double det()**

return the det

**double trace()**

return the trace

**Matrix transpose()**

return the transpose

**bool invertible(Matrix &m)**

check if the current matrix is invertible, if yes, m is the inverse

**Matrix Inverse()**

return the inverse of current matrix (make sure it is invertible)

**Matrix submatrix(int x0, int y0, int x1, int y1)**

return the submatrix [x0, x1] * [y0, y1] of the current matrix

**double max()**

return the maximum element

**double min()**

return the minimum element

**double sum()**

return the sum of all elements

**double mean()**

return the average of all elements

**double var()**

return the variance of all elements

**double std()**

return the standard deviation of all elements

**Matrix prefixsum()**

return the prefix sum of the current matrix

**double norm(double p)**

return p-norm of the current matrix

**bool symmetric()**

check if the current matrix is symmetric

**void eigen_greatest(double &lambda, Matrix &v)**

return the greatest eigenvalue and corresponding eigenvector, using [power iteration](https://en.wikipedia.org/wiki/Power_iteration)

**void eigen_nearest(double miu, double &lambda, Matrix &v)**

return the nearest eigenvalue and corresponding eigenvector from miu, using [inverse iteration](https://en.wikipedia.org/wiki/Inverse_iteration)

**void evd(double &lambda, Matrix &v)**

eigenvalue decomposition, using [Jacobi eigenvalue algorithm](https://en.wikipedia.org/wiki/Jacobi_eigenvalue_algorithm). After the decomposition, the current matrix equals v * Matrix::Diag(lambda) * v.transpose().

**void svd(Matrix &u, Matrix &sigma, Matrix &v)**

singular value decomposition. After the decomposition, the current matrix equals u * sigma * v.transpose()