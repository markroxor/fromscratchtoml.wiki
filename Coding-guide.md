**By committing to this repository, you promise to abide by the below mentioned strict set of rules**



* Since the name of our library is long. It is recommended to call the desired functions at import.
Eg. 
```python
    from fromscratchtoml.models import svm
```
* Use of direct imports -
```python
    from x import *
```
will lead you to a death penalty.  
* We are going to use our custom indentation methods. As shown below - 
```python
   expected_projection = ch.Tensor([5.2845, 2.8847, 3.8985, 2.4527, 4.2714,
                                    4.6425, 5.1706, 3.3409, 5.3939, 2.7791,
                                    -2.9095, -5.3093, -4.2954, -5.7412, -3.9226,
                                    -3.5514, -3.0234, -4.8531, -2.8000, -5.4149])
```
* Similar code statements should be separated by a newline.
```python
        # create a gram matrix by taking the outer product of y
        gram_matrix_y = ch.ger(y, y)
        K = self.__create_kernel_matrix(X)
        gram_matrix_xy = gram_matrix_y * K

        P = cvxopt.matrix(gram_matrix_xy.numpy().astype(np.double))
        q = cvxopt.matrix(-ch.ones(self.n).numpy().astype(np.double))

        G1 = cvxopt.spmatrix(-1.0, range(self.n), range(self.n))
        G2 = cvxopt.spmatrix(1, range(self.n), range(self.n))
        G = cvxopt.matrix([[G1, G2]])

        h1 = cvxopt.matrix(ch.zeros(self.n).numpy().astype(np.double))
        h2 = cvxopt.matrix(ch.ones(self.n).numpy().astype(np.double) * self.C)
        h = cvxopt.matrix([[h1, h2]])
```
* Line limit is set to 80.
* Possession or consumption of `print` statements is strictly prohibited in the repository premises.
* Use loggers wherever necessary with _[correct level of logging only](https://docs.python.org/2/library/logging.html#logging-levels)_