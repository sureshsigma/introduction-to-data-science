# Chapter 6 : Boosting, Gradient Boosting Machines AND XGBOOST

Two-part undergraduate learning notes

Part I: Boosting and Gradient Boosting Machines (GBM)
Part II: XGBoost — an extensive, step-by-step study

------------------------------------------------------------------------

PART I — BOOSTING AND GRADIENT BOOSTING MACHINES

1. Learning objectives

After completing Part I, students should be able to:

1.  Explain ensemble learning and distinguish bagging from boosting.
2.  Describe the sequential learning principle of boosting.
3.  Explain AdaBoost at an introductory mathematical level.
4.  Explain gradient boosting as additive modelling and optimization in
    function space.
5.  Derive pseudo-residuals for squared-error regression and binary log
    loss.
6.  Describe how regression trees are used as base learners.
7.  Explain the roles of learning rate, number of trees, tree depth and
    subsampling.
8.  Fit and assess GBM models using Python.

2. Ensemble learning: the background

An ensemble is a predictive model formed by combining several individual
models, called learners or base learners. The purpose is to obtain a
more reliable or accurate prediction than may be obtained from one
learner.

Suppose M regression models make predictions f₁(x), f₂(x), …, f_(M)(x).
An equally weighted average is

$$
\hat f(x)=\frac{1}{M}\sum_{m=1}^{M}f_m(x).
$$

For classification, predictions may be combined through majority voting
or by averaging estimated class probabilities.

Two important ensemble strategies are bagging and boosting.

2.1 Bagging

Bagging means bootstrap aggregating. Multiple training samples are
created by sampling observations with replacement from the original
training dataset. A separate learner is fitted to each sample. The
predictions are then averaged or voted.

The learners can usually be trained independently. Bagging is
particularly useful for reducing the variance of unstable learners.

Random Forest is an important example. It combines bagging with random
selection of candidate predictors at tree splits.

2.2 Boosting

Boosting builds learners sequentially. Each new learner is trained with
reference to the current ensemble, with the aim of correcting or
improving its predictions.

A general additive model can be written as

$$
F_M(x)=F_0(x)+\sum_{m=1}^{M}\eta f_m(x),
$$

where F₀(x) is the initial model, f_(m)(x) is the learner added at
iteration m, and η is the learning rate.

Unlike bagging, the boosting iterations are dependent: the learner at
the next iteration is determined using information from the current
model.

2.3 Bagging and boosting compared

  -----------------------------------------------------------------------
  Characteristic          Bagging                 Boosting
  ----------------------- ----------------------- -----------------------
  Fitting strategy        Independent learners    Sequential learners

  Main purpose            Primarily variance      Improve fit by
                          reduction               correcting current
                                                  shortcomings

  Typical data strategy   Bootstrap samples       Algorithm-dependent
                                                  weighting or
                                                  gradient-based fitting

  Combining predictions   Average or vote         Additive combination

  Parallelism             Learners can often be   Boosting rounds depend
                          trained in parallel     on previous rounds

  Examples                Random Forest           AdaBoost, GBM, XGBoost
  -----------------------------------------------------------------------

Boosting does not always outperform bagging. The result depends on the
dataset, loss function, learner complexity, noise and tuning.

3. The intuition behind boosting

Consider a model predicting house prices. An initial model may predict
the average price for every house. This gives a simple starting point
but ignores the differences between houses.

A boosting algorithm then:

1.  Builds an initial model.
2.  Measures the current model’s errors or, more generally, calculates
    the direction in which its loss can be reduced.
3.  Fits a new learner to capture that information.
4.  Adds a controlled portion of the new learner to the existing model.
5.  Repeats the process.

The final model is a sum of many relatively simple learners. In tree
boosting, the learners are usually small decision trees.

3.1 A simple residual-update example

Suppose the observed values are

y = (100, 150, 200).

The initial model predicts the mean, F₀ = (150, 150, 150). The
residuals, defined as observed minus predicted, are

r₁ = y − F₀ = (−50, 0, 50).

Suppose a small tree approximates these residuals by

f₁ = (−40, 0, 40).

For learning rate η = 0.5,

F₁ = F₀ + ηf₁

and hence

F₁ = (150, 150, 150) + 0.5(−40, 0, 40) = (130, 150, 170).

The new residuals are (−30, 0, 30). The predictions have moved towards
the observed values. This is a simplified squared-error illustration.
General gradient boosting uses negative gradients of a selected loss
function.

4. AdaBoost: adaptive boosting

AdaBoost is an early and influential boosting algorithm. It changes the
relative importance of observations across iterations.

For binary classification, suppose the class labels are coded as
y_(i) ∈ {−1, +1}. Initially, observations receive equal weights. A weak
classifier is fitted. Misclassified observations then receive greater
relative weight, encouraging the next classifier to focus more on them.

If learner m has weighted classification error ϵ_(m), its weight is

$$
\alpha_m=\frac{1}{2}\ln\left(\frac{1-\epsilon_m}{\epsilon_m}\right).
$$

The observation weights are updated according to

w_(i)^((m + 1)) = w_(i)^((m))exp (−α_(m)y_(i)h_(m)(x_(i))),

and are normalized to sum to one.

Here, h_(m)(x_(i)) is the prediction made by learner m. If an
observation is correctly classified, y_(i)h_(m)(x_(i)) = +1, so its
weight is reduced by a factor exp (−α_(m)). If it is incorrectly
classified, the product is −1, so its weight is increased by a factor
exp (α_(m)).

The final classifier is a weighted vote:

$$
H(x)=\operatorname{sign}\left(
\sum_{m=1}^{M}\alpha_m h_m(x)
\right).
$$

AdaBoost emphasizes difficult observations by changing their weights.
Gradient boosting, discussed next, uses a more general loss-minimization
framework.

5. Gradient Boosting Machines

A Gradient Boosting Machine constructs an additive predictive model by
minimizing a specified loss function.

For training observations (x_(i), y_(i)), i = 1, …, n, define the total
loss as

$$
\mathcal L(F)=\sum_{i=1}^{n}L(y_i,F(x_i)).
$$

The function L measures the discrepancy between the observed response
and the model prediction. Different tasks use different loss functions.

Examples include:

-   Squared-error loss for ordinary regression.
-   Absolute-error loss for regression less sensitive to large
    residuals.
-   Binary log loss for binary classification.
-   Multiclass log loss for multiclass classification.

The model is built in stages:

F_(m)(x) = F_(m − 1)(x) + ηf_(m)(x).

At each stage, a new learner is fitted to information derived from the
loss of the current ensemble.

6. Initial model

The initial model is usually a constant chosen to minimize the total
loss:

$$
F_0=\arg\min_c\sum_{i=1}^{n}L(y_i,c).
$$

For squared-error loss,

$$
L(y_i,F(x_i))=\frac{1}{2}(y_i-F(x_i))^2,
$$

the minimizing constant is the sample mean:

$$
F_0=\bar y=\frac{1}{n}\sum_{i=1}^{n}y_i.
$$

For absolute-error loss, a minimizing constant is a median. For binary
log loss, the initial score is related to the log-odds of the
positive-class proportion.

7. Negative gradients and pseudo-residuals

At boosting iteration m, calculate the negative derivative of the loss
with respect to the current prediction:

$$
r_{im}=
-\left[
\frac{\partial L(y_i,F(x_i))}
{\partial F(x_i)}
\right]_{F=F_{m-1}}.
$$

These values are called pseudo-residuals. They indicate the local
direction in which the predictions should move to reduce the loss.

7.1 Squared-error regression

For

$$
L(y_i,F(x_i))=\frac{1}{2}(y_i-F(x_i))^2,
$$

differentiate with respect to F(x_(i)):

$$
\frac{\partial L}{\partial F(x_i)}
=F(x_i)-y_i.
$$

The negative gradient is therefore

r_(im) = y_(i) − F_(m − 1)(x_(i)).

For squared-error regression, the pseudo-residual is the ordinary
residual.

7.2 Binary classification with log loss

Let F(x) be the log-odds score and let

$$
p(x)=\frac{1}{1+\exp(-F(x))}.
$$

For a binary response y ∈ {0, 1}, binary log loss is

L(y, F) = −[ylog (p) + (1 − y)log (1 − p)].

Differentiating with respect to the score F gives

$$
\frac{\partial L}{\partial F}=p-y.
$$

Therefore, the negative gradient is

r = y − p.

This is the classification pseudo-residual. It is not a residual formed
by subtracting a predicted class label from the observed class.

8. Fitting trees to pseudo-residuals

A regression tree is fitted with predictors x_(i) and pseudo-residuals
r_(im) as the response. The tree partitions the predictor space into
terminal regions:

R_(1m), R_(2m), …, R_(J_(m)m).

For each region, an output value is selected to reduce the loss:

γ_(jm) = arg min_(γ)∑_(x_(i) ∈ R_(jm))L(y_(i), F_(m − 1)(x_(i)) + γ).

For squared-error loss, the optimal value is the mean residual within
the terminal region.

The updated model is

$$
F_m(x)=F_{m-1}(x)+
\eta\sum_{j=1}^{J_m}\gamma_{jm}I(x\in R_{jm}),
$$

where I(⋅) is one when the observation belongs to the region and zero
otherwise.

9. Worked GBM regression example

Consider the data:

  Observation     Study hours   Marks
  ------------- ------------- -------
  1                         1      40
  2                         2      50
  3                         3      60
  4                         4      70

The initial prediction is the mean:

$$
F_0=\frac{40+50+60+70}{4}=55.
$$

The residuals are (−15, −5, 5, 15).

Suppose a tree creates two terminal regions: observations 1 and 2 in the
first region, and observations 3 and 4 in the second region.

The first terminal-region output is

$$
\gamma_1=\frac{-15-5}{2}=-10.
$$

The second terminal-region output is

$$
\gamma_2=\frac{5+15}{2}=10.
$$

With η = 0.1, predictions in the first region become 55 + 0.1(−10) = 54.
Predictions in the second region become 55 + 0.1(10) = 56.

The updated predictions are therefore (54, 54, 56, 56). Further trees
can refine the fit.

10. GBM hyperparameters

  -----------------------------------------------------------------------
  Parameter               Meaning                 General influence
  ----------------------- ----------------------- -----------------------
  n_estimators            Number of boosting      More stages allow more
                          stages                  updates and can
                                                  increase overfitting

  learning_rate           Contribution of each    Smaller values make
                          learner                 more gradual updates

  max_depth               Maximum depth of each   Controls interaction
                          tree                    complexity

  min_samples_split       Minimum observations    Larger values restrict
                          required to split       splitting

  min_samples_leaf        Minimum observations in Larger values produce
                          a leaf                  less detailed trees

  subsample               Fraction of             Values below one
                          observations used at a  produce stochastic
                          stage                   gradient boosting

  loss                    Objective function      Determines what the
                                                  algorithm minimizes
  -----------------------------------------------------------------------

Learning rate and number of estimators should be tuned together. A
smaller learning rate often requires more trees. Tree depth controls the
complexity of the corrections made at each stage.

11. Overfitting, validation and early stopping

Training loss may continue to decline even when performance on unseen
data stops improving. This indicates overfitting.

A disciplined workflow is:

1.  Split data into training, validation and test sets, or use
    cross-validation appropriately.
2.  Fit candidate models on training data.
3.  Select hyperparameters using validation data or cross-validation.
4.  Use early stopping, where supported, to stop when validation
    performance ceases to improve.
5.  Evaluate the final selected model once on the test set.

Do not use the test set repeatedly to choose hyperparameters. Keep
preprocessing, imputation and feature selection within the training
process to prevent data leakage.

12. Python: Gradient Boosting regression
```python
    import numpy as np

    from sklearn.datasets import make_regression
    from sklearn.model_selection import train_test_split
    from sklearn.ensemble import GradientBoostingRegressor
    from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score

    X, y = make_regression(
        n_samples=1000,
        n_features=8,
        n_informative=6,
        noise=15,
        random_state=42
    )

    X_train, X_test, y_train, y_test = train_test_split(
        X, y, test_size=0.20, random_state=42
    )

    model = GradientBoostingRegressor(
        n_estimators=200,
        learning_rate=0.05,
        max_depth=2,
        min_samples_leaf=5,
        loss="squared_error",
        random_state=42
    )

    model.fit(X_train, y_train)
    predictions = model.predict(X_test)

    print("MAE:", mean_absolute_error(y_test, predictions))
    print("RMSE:", np.sqrt(mean_squared_error(y_test, predictions)))
    print("R-squared:", r2_score(y_test, predictions))
```
13. Python: Gradient Boosting classification
```python
    from sklearn.datasets import make_classification
    from sklearn.model_selection import train_test_split
    from sklearn.ensemble import GradientBoostingClassifier
    from sklearn.metrics import classification_report, confusion_matrix

    X, y = make_classification(
        n_samples=1200,
        n_features=10,
        n_informative=6,
        n_redundant=2,
        weights=[0.75, 0.25],
        random_state=42
    )

    X_train, X_test, y_train, y_test = train_test_split(
        X, y, test_size=0.20, stratify=y, random_state=42
    )

    model = GradientBoostingClassifier(
        n_estimators=150,
        learning_rate=0.05,
        max_depth=2,
        random_state=42
    )

    model.fit(X_train, y_train)

    predicted_class = model.predict(X_test)
    predicted_probability = model.predict_proba(X_test)[:, 1]

    print(confusion_matrix(y_test, predicted_class))
    print(classification_report(y_test, predicted_class))
    print("First five positive-class probabilities:")
    print(predicted_probability[:5])
```
14. Part I summary

Boosting combines learners sequentially. AdaBoost changes observation
weights to focus subsequent learners on observations that were
previously misclassified. Gradient boosting instead generalizes the
process through loss minimization: each new learner approximates the
negative gradient of the loss with respect to current predictions.

For squared-error regression, the negative gradients are ordinary
residuals. For other loss functions, they are pseudo-residuals. The
learning rate controls the size of each update, while tree complexity
and the number of boosting stages control model flexibility.

Part II develops XGBoost in much greater detail, including its
mathematical objective, gradients, Hessians, split calculations, tree
construction and prediction process.

------------------------------------------------------------------------

PART II — XGBOOST: AN EXTENSIVE, STEP-BY-STEP STUDY

15. Learning objectives for Part II

After completing Part II, students should be able to:

1.  Explain what XGBoost is and how it relates to gradient boosting.
2.  Describe the complete training workflow of an XGBoost model.
3.  Explain the regularized objective function.
4.  Derive the first and second derivatives used by XGBoost.
5.  Explain the second-order Taylor approximation.
6.  Calculate optimal leaf weights.
7.  Calculate and interpret split gain.
8.  Trace how a tree is grown using candidate splits.
9.  Explain the roles of lambda, alpha, gamma, min_child_weight,
    max_depth, row sampling and column sampling.
10. Explain how XGBoost handles missing values in its tree learners.
11. Explain how learning rate and successive trees produce final
    predictions.
12. Distinguish regression, binary classification and multiclass
    objectives.
13. Implement XGBoost using Python and interpret its outputs.
14. Identify validation, leakage, stability and governance requirements
    in applied modelling.

16. What is XGBoost?

XGBoost means Extreme Gradient Boosting. It is a software system and
algorithmic implementation for gradient-boosted decision trees, designed
to provide effective predictive modelling with computational and
regularization improvements.

XGBoost is based on the same central additive principle as gradient
boosting:

F_(t)(x) = F_(t − 1)(x) + ηf_(t)(x).

At each boosting round, a new tree is added to the existing ensemble.
The new tree is selected to improve the objective function.

Important characteristics include:

-   A regularized objective that penalizes tree complexity and leaf
    weights.
-   Use of first- and second-order derivatives of the loss.
-   Efficient methods for evaluating candidate tree splits.
-   Row and feature subsampling options.
-   Learned default directions for missing values in supported tree
    methods.
-   Parallelization of parts of tree construction.
-   Support for regression, binary classification, multiclass
    classification and other objectives.

XGBoost is not a neural network and it is not a single decision tree. It
is an ensemble of decision trees, constructed sequentially.

17. The overall XGBoost training workflow

A useful way to understand XGBoost is to follow the complete training
process.

1.  Receive the training predictors and target.
2.  Select an objective function appropriate to the problem.
3.  Initialize the model’s prediction score.
4.  Calculate the gradient and Hessian for each training observation.
5.  Consider candidate tree splits using the aggregated gradient and
    Hessian statistics.
6.  Select a split that gives sufficient improvement in the regularized
    objective.
7.  Continue growing the tree subject to depth, child-weight and other
    constraints.
8.  Calculate the output score for each terminal leaf.
9.  Add the new tree’s contribution to the current model using the
    learning rate.
10. Repeat for the required number of boosting rounds, or stop early
    based on validation performance.
11. Use the sum of tree outputs to make predictions for new
    observations.

The important point is that XGBoost does not simply fit a decision tree
to ordinary residuals in every setting. It uses gradients and Hessians
derived from the chosen objective.


## 18. Notation Used in XGBoost

The following mathematical notation is used throughout the discussion of XGBoost.

| Symbol | Meaning |
|:---|:---|
| $n$ | Number of training observations |
| $i$ | Index of an individual observation |
| $t$ | Index of the boosting round |
| $\mathbf{x}_i$ | Predictor vector for observation $i$ |
| $y_i$ | Observed target value for observation $i$ |
| $\hat{y}_i^{(t)}$ | Prediction score for observation $i$ after boosting round $t$ |
| $f_t$ | Decision tree added at boosting round $t$ |
| $T$ | Number of leaves in a decision tree |
| $w_j$ | Output score assigned to leaf $j$ |
| $I_j$ | Set of observations assigned to leaf $j$ |
| $g_i$ | First derivative (gradient) of the loss function for observation $i$ |
| $h_i$ | Second derivative (Hessian) of the loss function for observation $i$ |
| $G_j$ | Sum of gradients for observations assigned to leaf or node $j$ |
| $H_j$ | Sum of Hessians for observations assigned to leaf or node $j$ |
| $\eta$ | Learning rate controlling the contribution of each new tree |
| $\lambda$ | L2 regularization parameter |
| $\alpha$ | L1 regularization parameter |
| $\gamma$ | Penalty associated with adding a leaf to a tree |

**Important distinction:**

- $g_i$ and $h_i$ represent derivatives calculated for an individual observation.
- $G_j$ and $H_j$ represent the corresponding sums over all observations assigned to leaf or node $j$.
- $w_j$ is the prediction score associated with leaf $j$.
- $\lambda$, $\alpha$, and $\gamma$ control different aspects of model complexity through regularization.

These notations will be used in the derivation of the regularized objective function, optimal leaf weights, and split-gain formula.


In XGBoost literature and software, the symbol α is used for L1
regularization. In the earlier AdaBoost section, $α_(m)$ represented a
learner weight. These are different quantities; their meanings depend on
the context.

19. Additive prediction model

Suppose the model has already constructed t − 1 trees. Its prediction
score for observation i is

$$
\hat y_i^{(t-1)}=\sum_{k=1}^{t-1}f_k(x_i).
$$

At round t, a new tree $f_(t)$ is added:

$$
\hat{y}_i^{(t)}
=
\hat{y}_i^{(t-1)}
+
f_t(\mathbf{x}_i)
$$

The tree maps each observation to a terminal leaf and returns that
leaf’s numerical score. If observation i is assigned to leaf j, then

$$
f_t(x_i) = w_j
$$

Therefore, each boosting round adds a leaf score to the previous
prediction score.

For a regression objective, the score can be interpreted directly as a
prediction, subject to the selected objective and any transformation.
For binary logistic classification, the score is a log-odds value and
must be transformed to obtain a probability.

20. The XGBoost objective function

At boosting round t, XGBoost aims to minimize an objective containing a
data-fit term and a regularization term:

$$
\mathcal L^{(t)}
=
\sum_{i=1}^{n}
l\left(y_i,\hat y_i^{(t)}\right)
+\Omega(f_t).
$$

Since

$\hat{y}_i^{(t)} = \hat{y}_i^{(t-1)} + f_t(\mathbf{x}_i)$,

the objective can also be written as

$$
\mathcal L^{(t)}
=
\sum_{i=1}^{n}
l\left(y_i,\hat y_i^{(t-1)}+f_t(x_i)\right)
+\Omega(f_t).
$$

The first part measures predictive error. The second part penalizes
complexity in the newly added tree.

A commonly used tree regularization expression is

$$
\Omega(f_t)=\gamma T+
\frac{1}{2}\lambda\sum_{j=1}^{T}w_j^2.
$$

Here:

-   T is the number of leaves.
-   γ penalizes the number of leaves.
-   w_(j) is the output score of leaf j.
-   λ penalizes large squared leaf scores.

With L1 regularization, an additional term can be included:

$$
\Omega(f_t)=
\gamma T+
\frac{1}{2}\lambda\sum_{j=1}^{T}w_j^2
+\alpha\sum_{j=1}^{T}|w_j|.
$$

The regularization terms discourage overly complex trees and extreme
leaf scores.

21. Why does XGBoost use a Taylor expansion?

The loss function may be nonlinear. Directly optimizing every possible
tree structure against the complete loss is difficult.

XGBoost approximates the change in loss using a second-order Taylor
expansion around the current prediction score.

For a small change f_(t)(x_(i)),

$$
l(y_i,\hat y_i^{(t-1)}+f_t(x_i))
\approx
l(y_i,\hat y_i^{(t-1)})
+g_i f_t(x_i)
+\frac{1}{2}h_i f_t^2(x_i),
$$

where

$$
g_i=
\frac{\partial l(y_i,\hat y_i^{(t-1)})}
{\partial \hat y_i^{(t-1)}}
$$

and

$$
h_i=
\frac{\partial^2 l(y_i,\hat y_i^{(t-1)})}
{\partial (\hat y_i^{(t-1)})^2}.
$$

The first derivative is the gradient. It describes the local slope of
the loss. The second derivative is the Hessian for a scalar prediction.
It describes local curvature.

Summing over observations and removing terms that do not depend on the
new tree gives the approximate objective

$$
\widetilde{\mathcal L}^{(t)}
=
\sum_{i=1}^{n}
\left[
g_i f_t(x_i)+
\frac{1}{2}h_i f_t^2(x_i)
\right]
+\Omega(f_t).
$$

This approximation is central to the XGBoost tree-scoring calculations.

21.1 Why are both derivatives useful?

The gradient indicates the direction and local strength of the desired
prediction update. The Hessian indicates curvature and helps scale that
update.

Using second-order information can provide a more informative local
approximation than using the gradient alone. The usefulness and
numerical behaviour depend on the chosen loss and objective.

22. Deriving the objective in terms of leaves

A tree assigns observations to leaves. Let $I_(j)$ denote the observations
assigned to leaf $j$. Every observation in that leaf receives the same
tree output $w_(j)$.

Therefore,

$f_t(\mathbf{x}_i) = w_j \quad \text{when } i \in I_j.$

Define the sum of gradients and Hessians in leaf $j$:

$G_j = \sum_{i \in I_j} g_i, \qquad H_j = \sum_{i \in I_j} h_i.$

Substituting the leaf outputs into the second-order objective, with L2
regularization, gives

$$
\widetilde{\mathcal L}^{(t)}
=
\sum_{j=1}^{T}
\left[
G_jw_j+
\frac{1}{2}(H_j+\lambda)w_j^2
\right]
+\gamma T.
$$

This is a major simplification. Instead of considering each observation
separately, the objective can be expressed using the gradient sum and
Hessian sum for each leaf.

23. Deriving the optimal leaf weight

For one leaf j, consider the part of the objective involving its output:

$$
Q_j(w_j)=
G_jw_j+
\frac{1}{2}(H_j+\lambda)w_j^2.
$$

Differentiate with respect to w_(j):

$$
\frac{\partial Q_j}{\partial w_j}
=
G_j+(H_j+\lambda)w_j.
$$

Set the derivative equal to zero:

$G_j + (H_j + \lambda)w_j = 0.$

Rearranging,

$(H_j + \lambda)w_j = -G_j.$

Hence the optimal leaf output is

$$
\boxed{
w_j^*=-\frac{G_j}{H_j+\lambda}
}
$$

This formula shows that the leaf output depends on the sum of gradients,
the sum of Hessians and the L2 regularization parameter.

The second derivative is

$$
\frac{\partial^2 Q_j}{\partial w_j^2}=H_j+\lambda.
$$

When this quantity is positive, the stationary point is a minimum.

23.1 Deriving the optimized leaf score

Substitute w_(j)^(*) into Q_(j)(w_(j)):

$$
Q_j(w_j^*)=
G_j\left(-\frac{G_j}{H_j+\lambda}\right)
+
\frac{1}{2}(H_j+\lambda)
\left(\frac{G_j^2}{(H_j+\lambda)^2}\right).
$$

Simplifying,

$$
Q_j(w_j^*)=
-\frac{G_j^2}{H_j+\lambda}
+\frac{1}{2}\frac{G_j^2}{H_j+\lambda}.
$$

Therefore,

$$
\boxed{
Q_j(w_j^*)=
-\frac{1}{2}
\frac{G_j^2}{H_j+\lambda}
}
$$

For a fixed tree structure, the optimized objective is

$$
\boxed{
\widetilde{\mathcal L}_{\mathrm{opt}}
=
-\frac{1}{2}
\sum_{j=1}^{T}
\frac{G_j^2}{H_j+\lambda}
+\gamma T
}
$$

Terms independent of the tree have been omitted. This expression is used
to compare candidate tree structures.

24. L1 and L2 regularization in XGBoost

The L2-only leaf weight formula is

$$
w_j^*=-\frac{G_j}{H_j+\lambda}.
$$

When L1 regularization is included, the optimal leaf output uses a
soft-thresholding operation:

$$
w_j^*=
-\frac{\operatorname{sign}(G_j)\max(|G_j|-\alpha,0)}
{H_j+\lambda}.
$$

Define the soft-thresholded gradient:

$S(G,\alpha) = \operatorname{sign}(G)\max(|G|-\alpha,\,0).$

Then

$$
w_j^*=-\frac{S(G_j,\alpha)}{H_j+\lambda}.
$$

Interpretation:

-   L1 regularization can shrink small leaf scores exactly to zero.
-   L2 regularization smoothly reduces the magnitude of leaf scores.
-   Both can help control model complexity and overfitting.

The precise objective and parameter conventions should be checked
against the selected XGBoost version and configuration.

25. Deriving the split gain

A tree is grown by considering whether a node should be split into two
child nodes.

Suppose a parent node has gradient sum G and Hessian sum H. A candidate
split creates a left child and a right child:

$G = G_L + G_R, \qquad H = H_L + H_R.$

The optimized score for the parent, ignoring constants common to both
alternatives, is

$$
-\frac{1}{2}\frac{G^2}{H+\lambda}.
$$

The combined optimized score for the two children is

$$
-\frac{1}{2}
\left[
\frac{G_L^2}{H_L+\lambda}
+
\frac{G_R^2}{H_R+\lambda}
\right].
$$

The improvement from splitting, after applying the penalty for creating
an additional leaf, is

$$
\boxed{
\operatorname{Gain}
=
\frac{1}{2}
\left[
\frac{G_L^2}{H_L+\lambda}
+
\frac{G_R^2}{H_R+\lambda}
-
\frac{G^2}{H+\lambda}
\right]-\gamma
}
$$

A split with greater gain is preferred, subject to the algorithm’s
constraints. A split that does not provide sufficient improvement may be
rejected.

25.1 Understanding each part of the gain formula

-   The left-child term measures the optimized contribution from the
    left child.
-   The right-child term measures the optimized contribution from the
    right child.
-   The parent term represents the score before splitting.
-   The factor one-half comes from the quadratic optimization.
-   The subtraction of γ penalizes the additional leaf created by the
    split.

The gain is not a classification accuracy measure. It is an improvement
in the approximate regularized training objective.

26. A complete numerical example: gradients and Hessians

Consider a binary classification problem with four observations. Suppose
the current predicted probability for every observation is $p_(i)$ = 0.5.

For binary logistic loss, using the raw log-odds score as the model
output,

$g_i = p_i - y_i, \qquad h_i = p_i(1-p_i).$

The data are:


| Observation | Target $y_i$ | Probability $p_i$ | Gradient $g_i$ | Hessian $h_i$ |
|:---:|---:|---:|---:|---:|
| A | 1 | 0.5 | -0.5 | 0.25 |
| B | 1 | 0.5 | -0.5 | 0.25 |
| C | 0 | 0.5 | 0.5 | 0.25 |
| D | 0 | 0.5 | 0.5 | 0.25 |


The total gradient is

$G = -0.5 - 0.5 + 0.5 + 0.5 = 0.$

The total Hessian is

$H = 0.25 + 0.25 + 0.25 + 0.25 = 1.$

Assume a candidate split puts A and B in the left child and C and D in
the right child.

For the left child,

$G_L = -0.5 - 0.5 = -1, \qquad H_L = 0.25 + 0.25 = 0.5.$

For the right child,

$G_R = 0.5 + 0.5 = 1, \qquad H_R = 0.25 + 0.25 = 0.5.$

Let $\lambda = 1$ and $\gamma = 0$. The gain is

$$
\operatorname{Gain}
=
\frac{1}{2}
\left[
\frac{(-1)^2}{0.5+1}
+
\frac{1^2}{0.5+1}
-
\frac{0^2}{1+1}
\right].
$$

Therefore,

$$
\operatorname{Gain}
=
\frac{1}{2}
\left[
\frac{1}{1.5}+\frac{1}{1.5}
\right]
\approx 0.6667.
$$

The split has positive gain under these settings.

26.1 Calculate the leaf weights

For the left child,

$$
w_L^*=-\frac{-1}{0.5+1}
\approx 0.6667.
$$

For the right child,

$$
w_R^*=-\frac{1}{0.5+1}
\approx -0.6667.
$$

The two child leaves therefore receive opposite scores. This is
sensible: the left group contains positive-class observations, while the
right group contains negative-class observations.

This example illustrates how gradients and Hessians guide the split and
leaf outputs. It is a deliberately small illustration, not a complete
production training run.

27. How XGBoost searches for a split

A tree node may contain many observations and several candidate
predictors. XGBoost must determine which feature and split threshold
produce the greatest gain.

For a numerical feature, a candidate threshold divides observations into
two groups:

-   Values less than or equal to the threshold go to one child.
-   Values greater than the threshold go to the other child.
-   Missing values are assigned according to a learned default direction
    in supported tree methods.

For each candidate split, XGBoost aggregates gradients and Hessians in
the two child groups and calculates the gain.

The algorithm selects a high-gain split that also satisfies the
applicable constraints, such as minimum child weight and maximum depth.

27.1 Conceptual split-search procedure

For a node:

1.  Calculate the total gradient G and Hessian H.
2.  For each candidate feature, consider possible split thresholds.
3.  Divide observations into left and right groups.
4.  Calculate $G_(L)$, $H_(L)$, $G_(R)$ and $H_(R)$.
5.  Calculate split gain.
6.  Check whether the split satisfies constraints.
7.  Retain the best valid split.
8.  If no split provides sufficient improvement, leave the node as a
    terminal leaf.

For efficiency, implementations use optimized data structures and
split-search algorithms rather than repeatedly recomputing every
quantity from scratch.

28. A second numerical split comparison

Suppose a parent node has

$G = 2, \qquad H = 4.$

Let $\lambda = 1$ and $\gamma = 0.1$.

Candidate split A gives:

$G_L = 1.5, \quad H_L = 2, \qquad G_R = 0.5, \quad H_R = 2.$

Its gain is

$$
\operatorname{Gain}_A=
\frac{1}{2}
\left[
\frac{1.5^2}{2+1}
+\frac{0.5^2}{2+1}
-\frac{2^2}{4+1}
\right]-0.1.
$$

Calculate the terms:

$$
\frac{1.5^2}{3}=0.75,
\qquad
\frac{0.5^2}{3}\approx0.0833,
\qquad
\frac{2^2}{5}=0.8.
$$

Thus,

$$
\operatorname{Gain}_A
=
\frac{1}{2}(0.75+0.0833-0.8)-0.1
\approx -0.0834.
$$

Candidate split A does not provide positive gain under these settings.

Candidate split B gives:

$$
G_L = 2, \quad H_L = 1, \qquad G_R = 0, \quad H_R = 3.
$$

Its gain is

$$
\operatorname{Gain}_B=
\frac{1}{2}
\left[
\frac{2^2}{1+1}
+\frac{0^2}{3+1}
-\frac{2^2}{4+1}
\right]-0.1.
$$

Therefore,

$$
\operatorname{Gain}_B=
\frac{1}{2}(2-0.8)-0.1=0.5.
$$

Candidate split B has higher gain and is preferred, provided it
satisfies all other constraints.

29. Growing a complete tree

After a split is selected, the two child nodes can be considered for
further splitting. This process continues until a stopping condition is
reached.

Common constraints include:

-   max_depth: limits the depth of the tree.
-   max_leaves: limits the number of terminal leaves in supported
    configurations.
-   min_child_weight: restricts a child from being created when its sum
    of Hessians is too small.
-   gamma: requires a minimum loss reduction for a split.
-   reg_lambda: regularizes leaf weights.
-   reg_alpha: applies L1 regularization to leaf weights.

A simplified conceptual tree-building process is:

Input: Observations reaching a node, their gradients and Hessians, and
the tree constraints.

1.  Calculate the node’s total gradient and Hessian.
2.  If a stopping condition applies, make a leaf.
3.  Otherwise, evaluate candidate splits.
4.  Choose the best valid split.
5.  If the gain is insufficient, make a leaf.
6.  Otherwise, create child nodes.
7.  Repeat the process for the children.
8.  Calculate the optimal output weight for each final leaf.

The actual implementation uses efficient tree-building methods and may
grow trees using different strategies. The conceptual procedure explains
the role of the objective and constraints.

30. Missing-value handling

Real datasets often contain missing values. XGBoost’s tree algorithms
can learn how missing observations should be directed at a split.

For a candidate split, the algorithm evaluates the assignment of missing
observations to the left or right child. The direction producing the
better objective improvement can be selected as the default direction
for missing values at that split.

This means that, for supported tree methods, missing values do not
always need to be imputed before fitting XGBoost.

However:

-   Missingness should still be investigated.
-   A missing value may represent a meaningful business process.
-   Missingness patterns can change between training and deployment.
-   Some input types or preprocessing pipelines may still require
    explicit handling.
-   Missing-value support does not eliminate the need for data-quality
    controls.

31. Row and column subsampling

XGBoost offers sampling controls that can reduce overfitting and
computational cost.

31.1 Row subsampling

subsample specifies the fraction of training observations sampled for a
boosting round.

For example, subsample=0.8 means that approximately 80% of the training
rows are sampled for a round, according to the configured sampling
method.

Row subsampling introduces randomness and can help reduce overfitting.

31.2 Column subsampling

Column subsampling selects a subset of predictors. Common controls
include:

-   colsample_bytree: fraction of features sampled for each tree.
-   colsample_bylevel: fraction sampled at each tree level.
-   colsample_bynode: fraction sampled at each split node.

These controls can reduce dependence on a small set of predictors and
may improve generalization.

32. Learning rate and sequential prediction updates

Suppose the current prediction score is $F_{t-1}(x)$. A newly constructed tree produces output $f_t(x)$. The model update is

$$
F_t(x) = F_{t-1}(x) + \eta f_t(x).
$$.
The learning rate η shrinks the contribution of each tree.

For example, suppose the current score is 0.4, the new tree output is
−0.6, and the learning rate is 0.1. The updated score is

$$
F_t(x) = 0.4 + 0.1(-0.6) = 0.34.
$$

The tree’s full output is not added; only a fraction is added.

A smaller learning rate often requires more trees. A larger learning
rate makes larger updates and can lead to overfitting if not controlled.

33. From tree scores to predicted probabilities

For binary classification with the logistic objective, the model
produces a raw score F(x), which represents log-odds.

The probability of the positive class is

$$
p(x)=\frac{1}{1+\exp(-F(x))}.
$$

For example, if the final raw score is zero,

$$
p(x)=\frac{1}{1+\exp(0)}=0.5.
$$

If the raw score is positive, the estimated probability is above 0.5. If
the raw score is negative, the estimated probability is below 0.5.

The classification threshold is a separate decision. A threshold of 0.5
is common as a default, but it is not automatically appropriate for
every application.

34. XGBoost objectives

The objective parameter determines the learning task and the loss being
optimized.

Common examples include:

| Task | Common objective | Meaning |
|---|---|---|
| Regression | `reg:squarederror` | Squared-error regression |
| Binary classification | `binary:logistic` | Binary logistic probability |
| Binary classification score | `binary:logitraw` | Raw log-odds score |
| Multiclass classification | `multi:softprob` | Probability estimates for each class |
| Multiclass classification | `multi:softmax` | Predicted class index |
| Count modelling | `count:poisson` | Poisson regression objective |

The available objectives can change across versions. Consult the
documentation for the installed release.

35. XGBoost for regression

For squared-error regression, a common loss is

$$
l(y_i,\hat y_i)=\frac{1}{2}(y_i-\hat y_i)^2.
$$

The gradient with respect to the raw prediction is

$$
g_i = \hat{y}_i - y_i
$$

and the Hessian is

$h_i = 1$

Thus, the gradient is the negative of the ordinary residual. The optimal
leaf weight is calculated from the aggregated gradients and Hessians,
with regularization.

The final prediction is formed by adding the contributions of the trees,
including the appropriate initial prediction or model base score.

36. XGBoost for binary classification

For binary logistic classification, let $F_(i)$ be the raw score and

$$
p_i=\frac{1}{1+\exp(-F_i)}.
$$

The binary log-loss gradient and Hessian are

$$
g_i = p_i - y_i
$$

and

$$
h_i = p_i(1-p_i)
$$

The gradient is positive when the predicted probability is greater than
the observed binary target, and negative when the probability is too low
for a positive observation.

The Hessian is non-negative for probabilities between zero and one. It
represents the curvature of the logistic loss with respect to the raw
score.

The gradients and Hessians are aggregated within candidate leaves and
used in the leaf-weight and split-gain calculations.

37. Multiclass classification

For a problem with K classes, the model estimates a score for each
class. A softmax transformation converts the scores into probabilities:

$$
p_{ik}=
\frac{\exp(F_{ik})}
{\sum_{r=1}^{K}\exp(F_{ir})},
$$

where $F_(ik)$ is the score for observation $i$ and class $k$.

The probabilities across all classes sum to one:

$$
\sum_{k=1}^{K}p_{ik}=1.
$$

The predicted class is generally the class with the largest estimated
probability.

Multiclass boosting involves class-specific score updates and
derivatives. It is more involved than the binary case. Students should
not assume that the single binary gradient and Hessian formulas can be
applied unchanged to a multiclass objective.

38. Important XGBoost hyperparameters

 | Parameter | Meaning | Main effect |
|---|---|---|
| `n_estimators` | Number of boosting rounds in the estimator interface | Controls ensemble length |
| `learning_rate` or `eta` | Shrinkage applied to each tree | Controls update size |
| `max_depth` | Maximum depth of a tree | Controls tree complexity |
| `max_leaves` | Maximum number of leaves, where supported | Directly limits tree size |
| `min_child_weight` | Minimum sum of Hessians needed in a child | Restricts weakly supported splits |
| `gamma` | Minimum loss reduction required to make a split | Makes splitting more conservative |
| `subsample` | Row sampling fraction | Adds randomness across rows |
| `colsample_bytree` | Feature sampling fraction per tree | Adds randomness across predictors |
| `reg_lambda` | L2 leaf-weight regularization | Shrinks leaf scores |
| `reg_alpha` | L1 leaf-weight regularization | Can shrink small leaf scores to zero |
| `objective` | Learning objective | Defines the prediction task and loss |
| `eval_metric` | Evaluation metric | Monitors model performance |
| `tree_method` | Tree construction method | Selects a computational strategy |
| `max_bin` | Maximum number of bins for histogram methods | Controls approximate split representation |

38.1 min_child_weight is not simply a minimum row count

For common objectives, the Hessian is related to the curvature of the
loss. min_child_weight constrains the sum of Hessians in a child node.
It should not be interpreted as an ordinary minimum number of
observations in all cases.

38.2 gamma and lambda are different

-   gamma penalizes the creation of additional leaves by requiring
    sufficient split improvement.
-   lambda penalizes the magnitude of leaf weights through an L2 term.

A larger value of either can make the model more conservative, but they
act on different parts of the objective.

38.3 alpha and lambda are different

-   alpha controls L1 regularization.
-   lambda controls L2 regularization.

They are not interchangeable.

39. Tree construction methods and computational efficiency

XGBoost provides different tree construction methods. The available
methods and their behaviour depend on the installed version and
hardware.

-   exact: evaluates split candidates using an exact greedy approach for
    supported settings.
-   approx: uses an approximate algorithm to propose split candidates.
-   hist: uses histogram-based split finding and is commonly efficient
    for larger datasets.
-   gpu_hist appeared in older releases; GPU configuration and method
    names have evolved. Check current documentation for the installed
    version.

Histogram methods group feature values into bins and evaluate splits
using aggregated statistics. This can reduce computation and memory use
compared with considering every distinct value as a separate threshold.

The choice of tree method should consider dataset size, hardware,
missing-value patterns, reproducibility and software version.

40. Early stopping

Early stopping monitors a validation metric while trees are added. If
the metric does not improve for a specified number of rounds, training
can stop.

A correct workflow requires:

1.  A training dataset for fitting.
2.  A separate validation dataset for monitoring.
3.  A final test dataset that is not used to select the number of trees.

The best iteration is determined from validation performance. The test
dataset is then used for final assessment.

Early stopping is not a substitute for a sound validation design. For
time-dependent data, random splitting may be inappropriate; use a
time-aware split when it reflects the intended prediction setting.

41. Python installation and environment
```python 
Install XGBoost using:

    pip install xgboost

Check the installed version:

    import xgboost

    print(xgboost.__version__)
```
The examples below use the scikit-learn-compatible estimator interface.
Some parameters and early-stopping interfaces can differ across XGBoost
releases. If an argument is rejected, consult the documentation for the
installed version rather than silently changing the modelling procedure.

42. Complete Python example: XGBoost regression
```python
    import numpy as np

    from sklearn.datasets import make_regression
    from sklearn.model_selection import train_test_split
    from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score

    from xgboost import XGBRegressor

    # Create a reproducible synthetic regression dataset
    X, y = make_regression(
        n_samples=1200,
        n_features=10,
        n_informative=7,
        noise=18,
        random_state=42
    )

    X_train, X_test, y_train, y_test = train_test_split(
        X, y,
        test_size=0.20,
        random_state=42
    )

    model = XGBRegressor(
        objective="reg:squarederror",
        n_estimators=300,
        learning_rate=0.05,
        max_depth=3,
        min_child_weight=3,
        subsample=0.8,
        colsample_bytree=0.8,
        reg_lambda=1.0,
        random_state=42,
        n_jobs=-1
    )

    model.fit(X_train, y_train)

    predictions = model.predict(X_test)

    print("MAE:", mean_absolute_error(y_test, predictions))
    print("RMSE:", np.sqrt(mean_squared_error(y_test, predictions)))
    print("R-squared:", r2_score(y_test, predictions))
```
The dataset is synthetic. It is suitable for demonstrating the software
workflow, not for drawing conclusions about a real population.

43. Complete Python example: XGBoost binary classification
```python
    from sklearn.datasets import make_classification
    from sklearn.model_selection import train_test_split
    from sklearn.metrics import classification_report, confusion_matrix

    from xgboost import XGBClassifier

    X, y = make_classification(
        n_samples=1500,
        n_features=12,
        n_informative=7,
        n_redundant=2,
        weights=[0.80, 0.20],
        random_state=42
    )

    X_train, X_test, y_train, y_test = train_test_split(
        X, y,
        test_size=0.20,
        stratify=y,
        random_state=42
    )

    model = XGBClassifier(
        objective="binary:logistic",
        eval_metric="logloss",
        n_estimators=300,
        learning_rate=0.05,
        max_depth=3,
        min_child_weight=3,
        subsample=0.8,
        colsample_bytree=0.8,
        reg_lambda=1.0,
        random_state=42,
        n_jobs=-1
    )

    model.fit(X_train, y_train)

    predicted_class = model.predict(X_test)
    predicted_probability = model.predict_proba(X_test)[:, 1]

    print("Confusion matrix:")
    print(confusion_matrix(y_test, predicted_class))

    print("Classification report:")
    print(classification_report(y_test, predicted_class))

    print("First five positive-class probabilities:")
    print(predicted_probability[:5])
```
44. Early stopping example

The following example uses separate training, validation and test sets.
XGBoost’s scikit-learn API has changed across releases, so verify the
early-stopping argument placement against the installed version.
```python
    from xgboost import XGBClassifier
    from sklearn.datasets import make_classification
    from sklearn.model_selection import train_test_split

    X, y = make_classification(
        n_samples=1500,
        n_features=12,
        n_informative=7,
        random_state=42
    )

    X_train, X_temp, y_train, y_temp = train_test_split(
        X, y,
        test_size=0.30,
        stratify=y,
        random_state=42
    )

    X_valid, X_test, y_valid, y_test = train_test_split(
        X_temp, y_temp,
        test_size=0.50,
        stratify=y_temp,
        random_state=42
    )

    model = XGBClassifier(
        n_estimators=1000,
        learning_rate=0.03,
        max_depth=3,
        eval_metric="logloss",
        early_stopping_rounds=30,
        random_state=42
    )

    model.fit(
        X_train,
        y_train,
        eval_set=[(X_valid, y_valid)],
        verbose=False
    )

    print("Best iteration:", model.best_iteration)
    print("Test score:", model.score(X_test, y_test))
```
Do not use the test data as the early-stopping evaluation set. Doing so
would make the test set part of model selection.

45. Feature importance and interpretation

XGBoost provides several feature-importance summaries. Common measures
include:

-   Weight: how often a feature is used in a split.
-   Gain: the improvement in the objective associated with splits using
    the feature.
-   Cover: a measure based on the observations or Hessian weight
    associated with those splits.

Example:
```python
    import pandas as pd

    importance = model.feature_importances_

    importance_table = pd.DataFrame({
        "feature": [f"feature_{i}" for i in range(len(importance))],
        "importance": importance
    }).sort_values("importance", ascending=False)

    print(importance_table)
```
The exact interpretation of feature_importances_ depends on the
estimator and importance type exposed by the installed version. For
detailed importance types, use the XGBoost booster interface and consult
the version-specific documentation.

Importance is not causation. Correlated predictors may share or compete
for importance. A feature can also appear important because of leakage,
data-quality problems or sampling artefacts.

Permutation importance on held-out data can provide a complementary
measure of how predictive performance changes when a feature is
disrupted.

46. GBM, XGBoost and Random Forest compared

| Aspect | Random Forest | Classical GBM | XGBoost |
|---|---|---|---|
| Ensemble strategy | Bagging | Boosting | Boosting |
| Tree construction | Trees fitted independently | Trees fitted sequentially | Trees fitted sequentially |
| Main training signal | Bootstrap samples and random features | Negative gradients of the loss | First- and second-order derivatives |
| Tree combination | Averaging or voting | Additive model | Additive model |
| Regularization | Mainly through tree and sampling controls | Shrinkage and tree controls | Explicit leaf and tree penalties, along with other controls |
| Parallelism | Trees can often be fitted independently | Sequential boosting rounds | Efficient parallel operations within tree construction |
| Typical strength | Robust baseline with variance reduction | Flexible, loss-based additive learning | Efficient, regularized boosted trees |

No algorithm is universally best. A fair comparison requires the same
data split, leakage-safe preprocessing and suitable tuning procedures.

47. XGBoost in credit risk analytics

XGBoost can be used for a range of credit-risk prediction problems, such
as:

-   Application default-risk ranking.
-   Behavioural risk prediction.
-   Collections prioritization.
-   Early-warning models.
-   Fraud-related classification, where the target and use case are
    appropriately defined.

For a credit-risk application, the modelling design is at least as
important as the algorithm.

47.1 Target definition

Define the event carefully. For example, specify what constitutes
default, the prediction horizon, the observation date and the
performance window.

47.2 Point-in-time predictor availability

Only use information that would have been available at the prediction
date. A variable created after default or after the decision being
modelled can leak the target.

47.3 Time-aware validation

Credit portfolios change over time. An out-of-time validation sample can
help assess whether the model generalizes to a later period.

47.4 Class imbalance

Default events may be less frequent than non-default events. Consider
appropriate metrics, class weighting, sampling and threshold selection.
Do not assume that overall accuracy is sufficient.

47.5 Calibration

A model that ranks customers well may still produce probabilities that
do not match observed event frequencies. Assess calibration when
probabilities are used in downstream decisions.

47.6 Explainability and governance

Document data, target definitions, model development, validation,
limitations, monitoring and intended use. Feature importance alone is
not a complete explanation of an individual prediction.

48. Common misunderstandings about XGBoost

Misunderstanding 1: XGBoost is just a Random Forest.
Correction: Random Forest primarily uses bagging, while XGBoost uses
sequential boosting.

Misunderstanding 2: XGBoost always fits trees to ordinary residuals.
Correction: It uses gradients and Hessians derived from the chosen loss.
For squared-error regression, the gradient is closely related to the
residual; for logistic classification, the derivatives have a different
form.

Misunderstanding 3: A larger number of trees always improves the model.
Correction: More trees can overfit. Validation and early stopping are
important.

Misunderstanding 4: gamma and lambda do the same thing.
Correction: gamma penalizes additional leaves through the split
requirement; lambda penalizes leaf-weight magnitude.

Misunderstanding 5: min_child_weight is always a minimum number of rows.
Correction: It constrains the sum of Hessians in a child, so its meaning
depends on the objective.

Misunderstanding 6: Feature importance identifies causes.
Correction: Feature importance is a predictive summary, not causal
evidence.

Misunderstanding 7: Missing-value support means data cleaning is
unnecessary.
Correction: Missingness still needs investigation, documentation and
monitoring.

49. Part II summary

XGBoost builds an additive ensemble of decision trees. At each boosting
round, it calculates first- and second-order derivatives of the selected
loss with respect to the current prediction scores. It uses these
quantities to evaluate candidate splits and determine leaf outputs.

The regularized objective contains a data-fit term and penalties for
tree complexity and leaf-weight magnitude. Under the L2-only
formulation, the optimal leaf output is

$$
w_j^*=-\frac{G_j}{H_j+\lambda}.
$$

The split gain is

$$
\operatorname{Gain}
=
\frac{1}{2}
\left[
\frac{G_L^2}{H_L+\lambda}
+
\frac{G_R^2}{H_R+\lambda}
-
\frac{G^2}{H+\lambda}
\right]-\gamma.
$$

These expressions explain how XGBoost evaluates leaves and candidate
splits. Tree constraints, sampling, shrinkage and validation further
control the learning process.

A student who understands the objective, derivatives, leaf-weight
derivation, split-gain calculation and sequential prediction updates has
the mathematical foundation needed to understand XGBoost rather than
treating it as a black-box Python function.

50. Review questions

Conceptual questions

1.  What does XGBoost stand for?
2.  Why is XGBoost classified as a boosting algorithm?
3.  How does XGBoost differ from Random Forest?
4.  What is the role of the objective function?
5.  Why does XGBoost use a second-order Taylor approximation?
6.  What is the difference between a gradient and a Hessian?
7.  What are $G_(j$) and $H_(j)$?
8.  Explain the meaning of the optimal leaf-weight formula.
9.  What does split gain measure?
10. Explain the difference between gamma and lambda.
11. Explain the roles of alpha and lambda.
12. Why is min_child_weight related to Hessians?
13. How can XGBoost handle missing values?
14. What is the role of row and column subsampling?
15. Why should early stopping use a validation set rather than the test
    set?
16. Why does feature importance not imply causality?

Numerical exercises


## Exercises: Gradient Boosting and XGBoost

### Exercise 1: Gradient and Hessian

For binary logistic loss, an observation has target $y = 1$ and predicted probability $p = 0.8$.

Calculate the gradient and Hessian using:

$$
g = p-y
$$

$$
h = p(1-p)
$$

### Exercise 2: Aggregated Gradients and Hessians

A leaf contains four observations with the following gradients and Hessians:

- Gradients: $(-0.4, -0.2, 0.3, 0.1)$
- Hessians: $(0.16, 0.20, 0.21, 0.24)$

Calculate the sum of gradients and the sum of Hessians:

$$
G = \sum_{i \in I_j} g_i
$$

$$
H = \sum_{i \in I_j} h_i
$$

### Exercise 3: Optimal Leaf Weight

For a leaf, the aggregated gradient is $G = -2.4$, the aggregated Hessian is $H = 1.6$, and the L2 regularization parameter is $\lambda = 0.4$.

Calculate the optimal leaf weight using:

$$
w^* = -\frac{G}{H+\lambda}
$$

### Exercise 4: Split Gain

A parent node has the following aggregated statistics:

- Gradient: $G = 2$
- Hessian: $H = 4$

A candidate split produces the following left and right child statistics:

| Node | Gradient | Hessian |
|:---|---:|---:|
| Parent | 2 | 4 |
| Left child | 2 | 1 |
| Right child | 0 | 3 |

Let $\lambda = 1$ and $\gamma = 0.1$.

Calculate the split gain using:

$$
\begin{aligned}
\text{Gain} = \frac{1}{2}\Bigg[
&\frac{G_L^2}{H_L+\lambda}
+\frac{G_R^2}{H_R+\lambda}\\
&-\frac{G^2}{H+\lambda}
\Bigg]-\gamma
\end{aligned}
$$

Determine whether the candidate split should be accepted based on its gain.

### Exercise 5: Learning-Rate Update

The current prediction score is $F_{t-1}(x) = 0.25$.

A newly constructed tree produces an output of $f_t(x) = -0.5$, and the learning rate is $\eta = 0.2$.

Calculate the updated prediction score using:

$$
F_t(x) = F_{t-1}(x) + \eta f_t(x)
$$

### Exercise 6: Probability Transformation

A binary classifier produces a raw prediction score of $F = 1.2$.

Calculate the positive-class probability using the logistic transformation:

$$
p = \frac{1}{1+\exp(-F)}
$$

Express the final probability as a decimal and percentage.

### Exercise 7: Understanding Regularization in XGBoost

Explain the effect of increasing the following XGBoost regularization parameters:

1. `reg_lambda` (L2 regularization).
2. `reg_alpha` (L1 regularization).
3. `gamma` (minimum loss reduction required for a split).

In your answer, discuss how increasing these parameters may affect:

- Leaf weights.
- Tree complexity.
- Number of terminal leaves.
- Model overfitting.

### Exercise 8: Conceptual Understanding of XGBoost

Answer the following questions:

1. Why does XGBoost use both first-order gradients and second-order Hessians?
2. What is the role of the learning rate in boosting?
3. Why are decision trees added sequentially in Gradient Boosting?
4. What is the difference between a gradient and an aggregated gradient?
5. Why does XGBoost penalize the number of leaves in a tree?
6. How does regularization help control model complexity?
7. What is the difference between a raw prediction score and a predicted probability in binary classification?
8. Why can increasing the number of boosting rounds eventually lead to overfitting?



Python assignments

1.  Fit an XGBRegressor and compare it with a RandomForestRegressor on
    the same training and test data.
2.  Fit an XGBClassifier and examine predicted probabilities.
3.  Change learning_rate while adjusting n_estimators. Compare
    validation performance.
4.  Compare max_depth values and explain the effect on model complexity.
5.  Compare subsample and colsample_bytree settings.
6.  Examine feature importance using gain and permutation importance.
7.  Construct a dataset with missing values and examine how XGBoost
    handles them. Compare with a clearly documented imputation pipeline.
8.  Use early stopping with a validation set. Keep the test set
    untouched until final evaluation.
9.  Create a time-ordered dataset and compare random validation with
    out-of-time validation.
10. Identify a leakage variable and demonstrate how it can produce
    misleadingly strong performance.

51. References and further reading

1.  Friedman, J. H. (2001). Greedy Function Approximation: A Gradient
    Boosting Machine. The Annals of Statistics, 29(5), 1189–1232.
    https://doi.org/10.1214/aos/1013203451
2.  Friedman, J. H. (2002). Stochastic Gradient Boosting. Computational
    Statistics & Data Analysis, 38(4), 367–378.
    https://doi.org/10.1016/S0167-9473(01)00065-2
3.  Freund, Y., and Schapire, R. E. (1997). A Decision-Theoretic
    Generalization of On-Line Learning and an Application to Boosting.
    Journal of Computer and System Sciences, 55(1), 119–139.
    https://doi.org/10.1006/jcss.1997.1504
4.  Chen, T., and Guestrin, C. (2016). XGBoost: A Scalable Tree Boosting
    System. Proceedings of the 22nd ACM SIGKDD International Conference
    on Knowledge Discovery and Data Mining, 785–794.
    https://doi.org/10.1145/2939672.2939785
5.  James, G., Witten, D., Hastie, T., Tibshirani, R., and Taylor, J. An
    Introduction to Statistical Learning. https://www.statlearning.com/
6.  Hastie, T., Tibshirani, R., and Friedman, J. The Elements of
    Statistical Learning. https://hastie.su.domains/ElemStatLearn/
7.  Scikit-learn documentation: Ensemble methods and gradient boosting.
    https://scikit-learn.org/stable/modules/ensemble.html
8.  XGBoost official documentation. https://xgboost.readthedocs.io/
9.  XGBoost Python API documentation.
    https://xgboost.readthedocs.io/en/stable/python/python_api.html
