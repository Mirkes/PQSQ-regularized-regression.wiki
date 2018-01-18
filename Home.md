Welcome to the PQSQ-regularized-regression wiki! Here you have short introduction into PQSQ-based regression regularization method. This page also contains some Supplementary Material to the paper ["Piece-wise quadratic approximations of arbitrary error functions for fast and robust machine learning"](https://arxiv.org/pdf/1605.06276.pdf) by A.N.Gorban, E.Mirkes, A.Zinovyev.

# Brief description of the algorithm for PQSQ-based regularization method

## basic approach to regularise regression using arbitrary regularization term approximated by PQSQ function

PQSQ-based regularized regression is a solution of the following optimization problem

<img src="https://github.com/Mirkes/PQSQ-regularized-regression/blob/master/For%20paper/formulas/RegularizedRegressionPQSQ.png" height=100/>

where _N_ is the number of data points, _m_ is the number of attributes, _x_ are dependent and _y_ is independent variables, _&beta;_ are regression coefficients, _&lambda;_ is the regularization parameter, and _u_(_x_) is a piecewise quadratic function penalizing the absolute values of the regression coefficients. _u_(_x_) can imitate _L_<sub>1</sub> norm (lasso-like) or a mixture of _L_<sub>1</sub> and _L_<sub>2</sub> norm (elastic net-like) or any other penalty. Solution of this problem can be found by iterations; at each iteration a simply modified system of linear equations for usual regression is solved. Convergence of the algorithm is guaranteed by the general theory of the cones of minorant functions.

Below is an example of a PQSQ (piece-wise quadratic function of subquadratic growth) potential function _u_(_x_). _f_(_x_) is a majorant function; here it is _f_(_x_)=_x_; the potential is defined with trimming after _r_<sub>3</sub>.

<img height=300 src="https://github.com/Mirkes/PQSQ-regularized-regression/blob/master/For%20paper/PQSQpotential.png"></img>

PQSQ function can be used to approximate spheres in various metrics. For example, below are approximations of a _L_<sub>1</sub> sphere in 2D. The precision of approximation depends on the choice of intervals. In practice, using 5 intervals gives a reasonably precise approximation.

<img src='https://github.com/Mirkes/PQSQ-regularized-regression/blob/master/For%20paper/ApprL1Circle.png' height=300 />

PQSQ regularized regression works just as regularized regression based on _L_<sub>1</sub>-norm (lasso) by confining the regression coefficients to a sphere of certain radius:

<img src='https://github.com/Mirkes/PQSQ-regularized-regression/blob/master/For%20paper/PQSQLasso.png' height=400 />


## 'black hole' trick for introducing sparsity in the regression estimation

Unlike pure _L_<sub>1</sub>-based penalty, the coefficients of PQSQ-regularized regression diminish with increase of _&lambda;_ but there is nothing to shrink them to exact zero values, same as in ridge regression. However, it is relatively straightforward to modify the algorithm, to achieve sparsity of the regression solution. The 'black hole' trick consists in eliminating from regression training after each iteration all regression coefficients _&beta;<sup>k</sup>_ smaller by absolute value than a given parameter &epsilon; ('black hole radius'). Those regression coefficients which have passed the 'black hole radius' are put to zero and do not have any chance to change their values in the next iterations.

<img height=250 src="https://github.com/Mirkes/PQSQ-regularized-regression/blob/master/For%20paper/ExplainingBlackHole.png"/>

# Time performance comparison for 8 datasets of various sizes (MatLab lasso function, ordinary laptop)

<img src='https://github.com/Mirkes/PQSQ-regularized-regression/blob/master/For%20paper/TimePerformanceComparison.png' height=200  />

# Comparison with MatLab lasso function of approximation error for regularized regression for 8 datasets of different sizes

![MSE Comparison for 8 datasets](https://github.com/Mirkes/PQSQ-regularized-regression/blob/master/For%20paper/MSEComparison_full.png)

# Links to the datasets used in the PQSQ method testing (most are from UC Irvine Machine Learning Repository, Regression tasks)

[Breast cancer Wisconsin dataset](https://archive.ics.uci.edu/ml/datasets/Breast+Cancer+Wisconsin+(Prognostic))

Prostate cancer dataset: original example from [the seminal LASSO paper](http://statweb.stanford.edu/~tibs/lasso/lasso.pdf)

[ENergy Efficiency (ENB2012) dataset](https://archive.ics.uci.edu/ml/datasets/Energy+efficiency)

[Parkinsons Telemonitoring dataset](https://archive.ics.uci.edu/ml/datasets/Parkinsons+Telemonitoring)

[Communities and Crime dataset](https://archive.ics.uci.edu/ml/datasets/Communities+and+Crime). Note: 'Crime reduced' dataset has been formed by selecting each 10th row of the complete Crime matrix.

[Forest Fires dataset](https://archive.ics.uci.edu/ml/datasets/Forest+Fires)

'Random' regression example was constructed using the code from the MATLAB lasso command documentation:
<pre>
         n = 1000;
         p = 250;
         X = randn(n,p);
         beta = randn(p,1); beta0 = randn;
         Y = beta0 + X*beta + randn(n,1);
</pre>