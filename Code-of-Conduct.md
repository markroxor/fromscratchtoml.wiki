***By committing to this repository, you promise to abide by the below mentioned strict set of rules***


**Coding Style**
* Since the name of our library is long. It is recommended to call the desired functions at import.
Eg. 
```python
    from fromscratchtoml.models import svm
```
* Use of direct imports will lead to death penalty.-
```python
    from x import *
```
  
* We are going to use our custom indentation methods. As shown below - 
```python
   expected_projection = ch.Tensor([5.2845, 2.8847, 3.8985, 2.4527, 4.2714,
                                    -3.5514, -3.0234, -4.8531, -2.8000, -5.4149])
```
* Similar code statements should be separated by a newline.
```python
    P = cvxopt.matrix(gram_matrix_xy.numpy().astype(np.double))
    q = cvxopt.matrix(-ch.ones(self.n).numpy().astype(np.double))

    G1 = cvxopt.spmatrix(-1.0, range(self.n), range(self.n))
    G2 = cvxopt.spmatrix(1, range(self.n), range(self.n))
    G = cvxopt.matrix([[G1, G2]])
```
* Line limit is set to 80.
* Possession or consumption of `print` statements is strictly prohibited in the repository premises.
* Use loggers wherever necessary with _[correct level of logging only](https://docs.python.org/2/library/logging.html#logging-levels)_
* In docstrings functions which don't have a named return variable should be `_` -
```
        Returns
        -------
        _ : pts x N-D torch.Tensor
            The multivariate distribution generated from mean and covariance matrix.

```

**Documentation**
* While implementing a `feature request` make sure to report your findings and citations at the [wiki page](https://github.com/jellAIfish/fromscratchtoml/wiki) like [this](https://github.com/jellAIfish/fromscratchtoml/wiki/SVM).
* Only - informative links to some **intuitive** blogs or YouTube videos are welcomed.
* Posting Wikipedia links will lead to death penalty.
* Every ML implementation should have a notebook associated explaining each block of code pushed. Including the relevant equations and logic. Check this awesome [notebook](http://nbviewer.jupyter.org/github/apex51/SVM/blob/master/note/SVM%20and%20SMO.ipynb).
* For using mathematical formulas in markdown, check [this.](https://oeis.org/wiki/List_of_LaTeX_mathematical_symbols)

 
**Commit messages**
* Commit messages should not include the name of file and commits should not be too often.
* Break the feature into sub-features and commit per sub-feature.
* Refrain from using the tempting command - `git add .`

**Organization**
* To get a member invite from the organisation - implement at least one medium-good difficulty feature.
* MIA or Missing In Action for over two weeks will lead to debarment from the organisation.