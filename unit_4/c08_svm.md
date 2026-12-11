# Chapter 8: Support Vector Machine (SVM)

Learning Objectives

After studying this chapter, students should be able to:

1. Explain the basic idea of Support Vector Machine (SVM).
2. Identify a classification hyperplane and decision boundary.
3. Explain margins and support vectors.
4. Describe the maximum-margin principle.
5. Distinguish between hard-margin and soft-margin SVM.
6. Explain linear and nonlinear classification.
7. Describe the kernel concept and common kernel functions.
8. Understand the basic mathematical formulation of SVM.
9. Identify important SVM hyperparameters.
10. Develop and evaluate SVM classification models using Python and
 Scikit-learn.

## 1. Introduction to Support Vector Machine

Support Vector Machine (SVM) is a supervised machine learning algorithm
primarily used for classification. It can also be used for regression,
although this chapter focuses mainly on classification.

The central idea of SVM is to identify a decision boundary that
separates observations belonging to different classes. Among the
possible separating boundaries, SVM selects the one that maximizes the
margin between the classes.

The observations that determine this gap are called support vectors.

SVM is used in applications such as text classification, image
recognition, bioinformatics, fault detection, quality control and credit
risk classification.

1.1 Why is a Maximum Margin Useful?

A classifier should not only classify the training observations
correctly; it should also perform well on new observations. If two lines
separate the same training data, the line that leaves a wider gap
between the classes may be less sensitive to small changes in feature
values.

SVM formalizes this idea by maximizing the margin, subject to the
constraints of the selected SVM formulation. A large margin does not
guarantee good performance on unseen data, so validation is still
necessary.

## 2. Classification Hyperplane

A hyperplane is a decision boundary that separates observations
belonging to different classes.

For a dataset with two features, X1 and X2, the hyperplane is a straight
line:

$$
w_1 X_1 + w_2 X_2 + b = 0
$$

where w1 and w2 are weights, b is the bias or intercept, and X1 and X2
are input features.

For three features, the hyperplane is a plane in three-dimensional
space. For more than three features, the same mathematical idea applies
in a higher-dimensional feature space.

The general equation is:

$$
w^T x + b = 0
$$

Here, w is the weight vector and x is the feature vector.

## 2.1 Decision Function

For a binary classification problem, SVM commonly represents the two
classes using labels -1 and +1.

The decision function is:

$$
f(x) = w^T x + b
$$

The predicted class is determined by the sign of the decision function:

$$
\hat{y} =
\begin{cases}
+1, & \text{if } f(x) > 0 \\
-1, & \text{if } f(x) < 0
\end{cases}
$$

An observation for which $f(x)$ = 0 lies exactly on the decision boundary.
The sign determines the predicted class. The magnitude of $f(x)$ alone is
not the perpendicular distance from the hyperplane; the distance also
depends on the magnitude of w.

2.2 A Simple Interpretation

Suppose the decision boundary is:

$$
2X_1 + X_2 - 5 = 0
$$

For an observation (1, 1):

$f(x)$ = 2(1) + 1 - 5 = -2

The observation is classified as class -1.

For an observation (3, 2):

$f(x)$ = 2(3) + 2 - 5 = 3

The observation is classified as class +1.

## 3. Margin and Support Vectors

The margin is the perpendicular distance between the two margin
boundaries. Each boundary is positioned at the closest observations from
its respective class.

For a canonical linear SVM, the separating hyperplane is:

$$
w^T x + b = 0
$$

The two margin boundaries are:

$$
w^T x + b = +1
$$

and

$$
w^T x + b = -1
$$

The total margin width is:

$$
\boxed{\text{Margin width} = \frac{2}{\|w\|}}
$$

The distance from the central hyperplane to either margin boundary is
1/\|w\|.

The Euclidean norm of the weight vector is:

$$
\|w\| = \sqrt{w_1^2 + w_2^2 + \cdots + w_p^2}
$$

## 3.1 Support Vectors

Support vectors are the training observations that determine the
position of the maximum-margin decision boundary.

In a hard-margin SVM, support vectors lie exactly on the margin
boundaries. In a soft-margin SVM, support vectors may lie on the margin,
inside the margin, or even be misclassified.

Important points:

- Support vectors are generally only a subset of the training
 observations.
- Observations far from the margin usually do not determine the fitted
 boundary.
- Changing or removing a support vector can change the fitted decision
 boundary.
- A distant observation may not affect the boundary unless it becomes
 a support vector after refitting.

## 4. Worked Numerical Example: Hyperplane, Support Vectors and Margin

Consider a small dataset with two features, X1 and X2, and two classes.

- Class A is represented by y = -1.
- Class B is represented by y = +1.

4.1 Dataset

| Observation | X1 | X2 | Class (y) |
|:---|---:|---:|---:|
| A1 | 1 | 1 | -1 |
| A2 | 2 | 1 | -1 |
| A3 | 1 | 2 | -1 |
| B1 | 3 | 3 | +1 |
| B2 | 4 | 3 | +1 |
| B3 | 3 | 4 | +1 |

## 4.2 Find the Closest Class Boundaries

Calculate X1 + X2 for each observation.

| Observation | Class | X1 + X2 |
|:---|---:|---:|
| A1 | -1 | 2 |
| A2 | -1 | 3 |
| A3 | -1 | 3 |
| B1 | +1 | 6 |
| B2 | +1 | 7 |
| B3 | +1 | 7 |

The largest value in Class A is 3, while the smallest value in Class B
is 6. The two closest class boundaries are therefore:

$$
X_1 + X_2 = 3
$$

and

$$
X_1 + X_2 = 6
$$

## 4.3 Find the Separating Hyperplane

The maximum-margin separating line lies halfway between these
boundaries:

$$
X_1 + X_2 = \frac{3+6}{2}
$$

Therefore:

$$
\boxed{X_1 + X_2 = 4.5}
$$

4.4 Identify the Support Vectors

The observations lying on the two closest class boundaries are:

- A2 = (2, 1)
- A3 = (1, 2)
- B1 = (3, 3)

These are the support vectors.

 Support vector Coordinates Class Margin boundary
 ---------------- ------------- ------- -----------------
 A2 (2, 1) -1 X1 + X2 = 3
 A3 (1, 2) -1 X1 + X2 = 3
 B1 (3, 3) +1 X1 + X2 = 6

Thus, the number of support vectors is 3.

## 4.5 Calculate the Margin Width

For two parallel lines:

aX_1 + bX_2 + c₁ = 0

and

aX_1 + bX_2 + c₂ = 0

the perpendicular distance between them is:

$$
d = \frac{|c_2-c_1|}{\sqrt{a^2+b^2}}
$$

Write the two margin boundaries in standard form:

$$
X_1 + X_2 - 3 = 0
$$

$$
X_1 + X_2 - 6 = 0
$$

Here, a = 1, b = 1, c1 = -3 and c2 = -6. Substituting:

$$
d = \frac{|-6-(-3)|}{\sqrt{1^2+1^2}}
$$

$$
d = \frac{3}{\sqrt{2}} \approx 2.121
$$

The total margin width is approximately 2.121 units. The distance from
the central separating hyperplane to either margin boundary is half of
this:

$$
\frac{d}{2} = \frac{3}{2\sqrt{2}} \approx 1.061
$$

## 4.6 Express the Result in Canonical SVM Form

The separating hyperplane is:

$$
X_1 + X_2 - 4.5 = 0
$$

Multiplying this equation by 2/3 gives an equivalent equation:

$$
\frac{2}{3}X_1 + \frac{2}{3}X_2 - 3 = 0
$$

Thus:

$$
w = \left(\frac{2}{3}, \frac{2}{3}\right), \qquad b = -3
$$

The margin boundaries satisfy:

$$
w^T x + b = +1
$$

and

$$
w^T x + b = -1
$$

The margin width is:

$$
\text{Margin width} = \frac{2}{\|w\|}
$$

$$
= \frac{2}{\sqrt{\left(\frac{2}{3}\right)^2+\left(\frac{2}{3}\right)^2}}
$$

$$
= \frac{2}{\sqrt{\frac{8}{9}}}
= \frac{3}{\sqrt{2}}
\approx 2.121
$$

This agrees with the direct distance calculation.

## 5. Maximum-Margin Principle

The maximum-margin principle is the central idea of a standard SVM
classifier. If multiple hyperplanes can separate the training
observations, SVM selects the one that maximizes the distance between
the two margin boundaries.

Since the margin width is 2/\|w\|, maximizing the margin is equivalent
to minimizing \|w\|. For mathematical convenience, SVM minimizes
one-half of the squared norm:

$$
\frac{1}{2}\|w\|^2
$$

The factor one-half makes differentiation simpler and does not change
the minimizing solution.

## 6. Hard-Margin SVM

Hard-margin SVM is used when the training data are linearly separable
and every training observation can be correctly classified without
margin violations.

For observation i, the class label is yi in {-1, +1} and the feature
vector is xi. The classification constraint is:

$y_i$($w^T x$_i + b) \geq 1

This represents both classes:

- If yi = +1, then $w^T x$i + b >= 1.
- If yi = -1, then $w^T x$i + b <= -1.

The hard-margin optimization problem is:

$$
\boxed{
\begin{aligned}
\min_{w,b}\quad & \frac{1}{2}\|w\|^2 \\
\text{subject to}\quad & y_i(w^T x_i+b)\geq 1,\quad i=1,2,\ldots,n
\end{aligned}
}
$$

The objective maximizes the margin, while the constraints require every
training observation to be correctly classified and to lie on or outside
its class’s margin boundary.

## 6.1 Limitations of Hard-Margin SVM

1. It requires linearly separable training data.
2. It cannot tolerate observations inside the margin or on the wrong
 side of the decision boundary.
3. A single unusual or incorrectly labelled observation can make the
 problem infeasible or strongly affect the boundary.

Soft-margin SVM addresses these limitations.

## 7. Soft-Margin SVM

Soft-margin SVM allows some observations to enter the margin or be
misclassified. It introduces a non-negative slack variable, xi, for each
training observation.

The constraints become:

$y_i$($w^T x$_i + b) \geq 1 - \xi_i

with:

\xi_i \geq 0

Interpretation:

- xi = 0: correctly classified and on or outside the margin.
- 0 < xi < 1: correctly classified but inside the margin.
- xi = 1: on the decision boundary.
- xi > 1: misclassified.

The soft-margin optimization problem is:

$$
\boxed{
\begin{aligned}
\min_{w,b,\xi}\quad &
\frac{1}{2}\|w\|^2+C\sum_{i=1}^{n}\xi_i \\
\text{subject to}\quad &
y_i(w^T x_i+b)\geq 1-\xi_i, \\
& \xi_i\geq 0,\quad i=1,2,\ldots,n
\end{aligned}
}
$$

Here, C is a positive regularization parameter controlling the trade-off
between a wide margin and margin violations.

7.1 Understanding C

Large C:

- Margin violations receive a stronger penalty.
- The model tries harder to classify training observations correctly.
- The fitted boundary may be more sensitive to the training data.

Small C:

- Margin violations receive a weaker penalty.
- The model may accept more training errors.
- A wider margin may be preferred, potentially producing a simpler
 boundary.

The best value of C should be selected using cross-validation.

## 7.2 Hard Margin versus Soft Margin

 -----------------------------------------------------------------------
 Feature Hard-Margin SVM Soft-Margin SVM
 ----------------------- ----------------------- -----------------------
 Data requirement Linearly separable Can handle overlapping
 training data training data

 Margin violations Not allowed Allowed with penalties

 Slack variables Not used Used

 Noise sensitivity Can be highly sensitive More flexible

 Practical use Special or theoretical Commonly used in
 case practice
 -----------------------------------------------------------------------

## 8. Linear and Nonlinear Classification

## 8.1 Linear Classification

A dataset is linearly separable if a straight line (in two dimensions),
plane (in three dimensions), or hyperplane (in higher dimensions) can
separate the classes without classification errors.

A linear SVM uses:

$$
f(x) = w^T x + b
$$

The decision boundary is:

$$
w^T x + b = 0
$$

## 8.2 Nonlinear Classification

Some datasets cannot be separated accurately using a straight line or
linear hyperplane in the original feature space. For example, one class
may form a circular cluster surrounded by another class.

A suitable nonlinear kernel allows SVM to represent curved decision
boundaries without explicitly calculating every transformed feature.

## 9. Kernel Concept and the Kernel Trick

A kernel is a function that measures similarity between two observations
in a feature space.

A feature transformation maps an input vector $x$ into another space:

$$
\phi(x)
$$

In that transformed space, a linear decision boundary may be sufficient:

$$
w^T \phi(x) + b = 0
$$

The kernel trick replaces inner products in the transformed space with a
kernel function:

$$
K(x_i, x_j) = \phi(x_i)^T \phi(x_j)
$$

This allows SVM to use the effect of a higher-dimensional feature
mapping without explicitly constructing all transformed features.

9.1 Intuitive Example

Imagine observations arranged in two dimensions:

- Class A points are concentrated near the centre.
- Class B points form a ring around Class A.

A straight line cannot separate the centre from the surrounding ring. A
suitable nonlinear transformation can make the classes separable in a
transformed feature space. When represented back in the original space,
the decision boundary can be curved.

10. Common Kernel Functions

## 10.1 Linear Kernel

$$
K(x_i, x_j) = x_i^T x_j
$$

### 10.2 Polynomial Kernel

$$
K(x_i, x_j) = (\gamma x_i^T x_j + r)^d
$$

Here, $\gamma$ is a kernel coefficient, $r$ is a constant term (often called `coef0`), and $d$ is the polynomial degree.

10.3 Radial Basis Function (RBF) Kernel

$$
\boxed{K(x_i,x_j)=\exp(-\gamma\|x_i-x_j\|^2)}
$$

Here, gamma > 0 controls how quickly similarity decreases with distance.

- Small gamma gives each observation a broader influence and generally
 smoother boundaries.
- Large gamma gives a more localized influence and can create more
 complex boundaries.

The effect of gamma should be considered together with C and assessed
using cross-validation.

10.4 Sigmoid Kernel

$$
K(x_i, x_j) = \tanh(\gamma x_i^T x_j + r)
$$

It resembles an activation function used in neural networks. Its
suitability depends on the data and parameter settings; it is less
commonly selected than linear and RBF kernels in many practical
workflows.

## 10.5 Kernel Comparison

| Kernel | Main idea | Typical use |
|:---|:---|:---|
| Linear | Original feature inner product | Approximately linear separation |
| Polynomial | Polynomial feature interactions | Nonlinear relationships with polynomial structure |
| RBF | Similarity based on squared distance | Flexible nonlinear classification |
| Sigmoid | Hyperbolic tangent function | Selected cases where its behaviour is suitable |

## 11. Mathematical Formulation: An Introduction to the Dual Problem

The hard-margin primal optimization problem is:

$$
\begin{aligned}
\min_{w,b}\quad & \frac{1}{2}\|w\|^2 \\
\text{subject to}\quad & y_i(w^T x_i+b)\geq 1
\end{aligned}
$$

The dual formulation expresses the solution in terms of Lagrange
multipliers, denoted by $\alpha_i$.

For a hard-margin linear SVM, the dual problem is:

$$
\boxed{
\begin{aligned}
\max_{\alpha}\quad &
\sum_{i=1}^{n}\alpha_i
-\frac{1}{2}
\sum_{i=1}^{n}\sum_{j=1}^{n}
\alpha_i\alpha_j y_i y_j(x_i^T x_j) \\
\text{subject to}\quad &
\alpha_i\geq 0, \\
& \sum_{i=1}^{n}\alpha_i y_i=0
\end{aligned}
}
$$

The optimal weight vector can be expressed as:

$$
w=\sum_{i=1}^{n}\alpha_i y_i x_i
$$

The coefficients $\alpha_i$ indicate the contribution of training
observations to the decision boundary. In the standard dual solution,
observations that are not support vectors have zero multipliers; support
vectors have non-zero multipliers.

For a soft-margin SVM, the dual constraints include an upper bound:

$$
0 \leq \alpha_i \leq C
$$

The dual formulation allows the inner product to be replaced by a kernel function:

$$
x_i^T x_j \rightarrow K(x_i, x_j)
$$

This is the mathematical basis of the kernel trick. A full derivation of
the dual problem requires constrained optimization and is beyond the
main computational focus of this introductory chapter.

## 12. Multiclass Classification Using SVM

The basic SVM formulation is a binary classifier. Common multiclass
strategies include One-vs-Rest and One-vs-One.

## 12.1 One-vs-Rest (OvR)

For K classes, One-vs-Rest trains K binary classifiers. Each classifier
treats one class as the positive class and combines all remaining
classes into the negative class.

For three classes A, B and C:

- A versus (B and C).
- B versus (A and C).
- C versus (A and B).

The class with the highest decision score is selected according to the
implementation’s prediction strategy.

## 12.2 One-vs-One (OvO)

One-vs-One trains a classifier for every pair of classes. The number of
classifiers is:

$$
\frac{K(K-1)}{2}
$$

For three classes:

- A versus B.
- A versus C.
- B versus C.

Predictions are commonly combined using voting.

Scikit-learn’s SVC uses a one-vs-one strategy internally for multiclass
classification.

12.3 OvR versus OvO

| Feature | One-vs-Rest | One-vs-One |
|:---|:---|:---|
| Number of classifiers | $K$ | $K(K-1)/2$ |
| Training approach | One class against all other classes | One pair of classes at a time |
| Prediction approach | Compare classifier scores | Combine pairwise predictions |

## 13. Feature Scaling and Preprocessing

Feature scaling is particularly important for SVM.

Suppose a dataset contains annual income measured in thousands of rupees
and number of previous loan defaults ranging from 0 to 5. The numerical
scales are very different. Since SVM uses distances and inner products,
a feature with a much larger numerical scale can dominate the model.

Standardization transforms a feature using:

$$
z=\frac{x-\mu}{\sigma}
$$

where x is the original observation, mu is the feature mean, and sigma
is the feature standard deviation.

The scaler must be fitted using only the training data. The same fitted
transformation is then applied to validation and test data. A
Scikit-learn Pipeline combines scaling and SVM and helps reduce data
leakage during cross-validation.

## 14. Important SVM Hyperparameters

 -----------------------------------------------------------------------
 Hyperparameter Meaning General effect
| Parameter | Description | Effect |
|:---|:---|:---|
| $C$ | Penalty parameter for margin violations | Larger values penalize violations more strongly |
| `kernel` | Kernel function | Selects linear or nonlinear representation |
| `gamma` | Kernel coefficient for RBF and other applicable kernels | Controls the influence range |
| `degree` | Degree of the polynomial kernel | Controls polynomial complexity |
| `coef0` | Independent term in polynomial and sigmoid kernels | Influences kernel calculation |

For an RBF SVM, very large C and gamma can produce a highly flexible
model that may overfit. Very small values can produce an overly simple
model that may underfit. These are general tendencies, not guarantees.
Select values using cross-validation.

## 15. Model Development and Evaluation Workflow

A typical SVM workflow is:

1. Define the classification problem.
2. Collect and inspect the dataset.
3. Separate input features and target labels.
4. Split the data into training and test sets.
5. Build a preprocessing and SVM pipeline.
6. Select the kernel and tune hyperparameters using cross-validation.
7. Fit the selected model using the training data.
8. Predict the target classes for the test data.
9. Evaluate using suitable classification metrics.
10. Inspect errors and assess suitability for the application.

## 15.1 Model Evaluation

Use metrics introduced in the model evaluation chapter, including
confusion matrix, accuracy, precision, recall, specificity, F1-score and
ROC-AUC.

For credit risk applications, accuracy alone may be misleading when
classes are imbalanced. Consider the relative costs of false positives
and false negatives.

For SVM, decision_function provides decision scores. These can be used
for ranking and ROC-AUC calculations, but they are not automatically
calibrated probabilities. If calibrated probabilities are required,
probability calibration should be considered and evaluated separately.

## 16. Python Implementation Using Scikit-learn

16.1 Import Required Libraries
```python
 import numpy as np
 import matplotlib.pyplot as plt

 from sklearn.datasets import make_classification
 from sklearn.model_selection import train_test_split, GridSearchCV
 from sklearn.preprocessing import StandardScaler
 from sklearn.pipeline import Pipeline
 from sklearn.svm import SVC
 from sklearn.metrics import (
 accuracy_score,
 confusion_matrix,
 classification_report,
 roc_auc_score
 )
```
16.2 Create a Synthetic Classification Dataset
```python
 X, y = make_classification(
 n_samples=400,
 n_features=2,
 n_informative=2,
 n_redundant=0,
 n_repeated=0,
 n_classes=2,
 n_clusters_per_class=1,
 class_sep=1.2,
 random_state=42
 )

 print("Feature matrix shape:", X.shape)
 print("Target vector shape:", y.shape)
```
16.3 Visualize the Dataset
```python
 plt.figure(figsize=(8, 6))

 plt.scatter(
 X[y == 0, 0],
 X[y == 0, 1],
 label="Class 0",
 alpha=0.7
 )

 plt.scatter(
 X[y == 1, 0],
 X[y == 1, 1],
 label="Class 1",
 alpha=0.7
 )

 plt.xlabel("Feature 1")
 plt.ylabel("Feature 2")
 plt.title("Synthetic Binary Classification Dataset")
 plt.legend()
 plt.grid(alpha=0.3)
 plt.show()
```
16.4 Split the Dataset

Stratification preserves approximately the same class proportions in
both sets.
```python
 X_train, X_test, y_train, y_test = train_test_split(
 X,
 y,
 test_size=0.25,
 random_state=42,
 stratify=y
 )

 print("Training observations:", X_train.shape[0])
 print("Testing observations:", X_test.shape[0])
```
16.5 Build a Linear SVM Pipeline
```python
 linear_svm = Pipeline([
 ("scaler", StandardScaler()),
 ("svm", SVC(kernel="linear", C=1.0))
 ])

 linear_svm.fit(X_train, y_train)

 y_pred_linear = linear_svm.predict(X_test)

 print("Linear SVM accuracy:",
 accuracy_score(y_test, y_pred_linear))

 print("\nConfusion matrix:")
 print(confusion_matrix(y_test, y_pred_linear))

 print("\nClassification report:")
 print(classification_report(y_test, y_pred_linear))
```
16.6 Build an RBF SVM Pipeline
```python
 rbf_svm = Pipeline([
 ("scaler", StandardScaler()),
 ("svm", SVC(
 kernel="rbf",
 C=1.0,
 gamma="scale"
 ))
 ])

 rbf_svm.fit(X_train, y_train)

 y_pred_rbf = rbf_svm.predict(X_test)

 print("RBF SVM accuracy:",
 accuracy_score(y_test, y_pred_rbf))

 print("\nConfusion matrix:")
 print(confusion_matrix(y_test, y_pred_rbf))

 print("\nClassification report:")
 print(classification_report(y_test, y_pred_rbf))
```
16.7 Compare Linear and RBF SVM
```python
 linear_accuracy = accuracy_score(
 y_test,
 linear_svm.predict(X_test)
 )

 rbf_accuracy = accuracy_score(
 y_test,
 rbf_svm.predict(X_test)
 )

 print("Linear SVM accuracy:", linear_accuracy)
 print("RBF SVM accuracy:", rbf_accuracy)
```
The higher test accuracy in one run does not prove that a kernel is
universally better. Model selection should use cross-validation and an
appropriate evaluation strategy.

16.8 Visualize the Decision Boundary
```python
 def plot_decision_boundary(model, X, y, title):
 x1_min, x1_max = X[:, 0].min() - 1, X[:, 0].max() + 1
 x2_min, x2_max = X[:, 1].min() - 1, X[:, 1].max() + 1

 xx1, xx2 = np.meshgrid(
 np.linspace(x1_min, x1_max, 300),
 np.linspace(x2_min, x2_max, 300)
 )

 grid = np.c_[xx1.ravel(), xx2.ravel()]
 predictions = model.predict(grid)
 predictions = predictions.reshape(xx1.shape)

 plt.figure(figsize=(8, 6))
 plt.contourf(xx1, xx2, predictions, alpha=0.25)

 plt.scatter(
 X[y == 0, 0],
 X[y == 0, 1],
 label="Class 0",
 edgecolors="black"
 )

 plt.scatter(
 X[y == 1, 0],
 X[y == 1, 1],
 label="Class 1",
 edgecolors="black"
 )

 plt.xlabel("Feature 1")
 plt.ylabel("Feature 2")
 plt.title(title)
 plt.legend()
 plt.grid(alpha=0.2)
 plt.show()

 plot_decision_boundary(
 linear_svm,
 X_train,
 y_train,
 "Linear SVM Decision Boundary"
 )

 plot_decision_boundary(
 rbf_svm,
 X_train,
 y_train,
 "RBF SVM Decision Boundary"
 )
```
The linear SVM produces a straight decision boundary. The RBF SVM can
produce a curved boundary depending on the data and hyperparameters.

16.9 Identify Support Vectors

The SVC estimator stores support vectors in the support_vectors_
attribute. Since the model is inside a pipeline, access the SVC step
first.
```python
 linear_model = linear_svm.named_steps["svm"]

 print("Number of support vectors in each class:")
 print(linear_model.n_support_)

 print("\nTotal number of support vectors:")
 print(linear_model.support_vectors_.shape[0])

 print("\nSupport vectors in the scaled feature space:")
 print(linear_model.support_vectors_)
```
These support vectors are expressed in the standardized feature space
because the SVM was trained after scaling.

16.10 Tune Hyperparameters Using Grid Search

Grid search evaluates specified hyperparameter combinations using
cross-validation.
```python
 parameter_grid = [
 {
 "svm__kernel": ["linear"],
 "svm__C": [0.1, 1, 10, 100]
 },
 {
 "svm__kernel": ["rbf"],
 "svm__C": [0.1, 1, 10, 100],
 "svm__gamma": ["scale", 0.01, 0.1, 1]
 }
 ]

 pipeline = Pipeline([
 ("scaler", StandardScaler()),
 ("svm", SVC())
 ])

 grid_search = GridSearchCV(
 estimator=pipeline,
 param_grid=parameter_grid,
 cv=5,
 scoring="accuracy",
 n_jobs=-1
 )

 grid_search.fit(X_train, y_train)

 print("Best parameters:")
 print(grid_search.best_params_)

 print("\nBest cross-validation score:")
 print(grid_search.best_score_)

 best_svm = grid_search.best_estimator_
 y_pred_best = best_svm.predict(X_test)

 print("\nTest accuracy:")
 print(accuracy_score(y_test, y_pred_best))
```
The test set should be used for final evaluation, not for selecting
hyperparameters.

## 16.11 Calculate ROC-AUC Using Decision Scores

For an SVM with probability=False, decision_function returns decision
scores. These can be used to calculate ROC-AUC.
```python
 decision_scores = best_svm.decision_function(X_test)
 auc = roc_auc_score(y_test, decision_scores)

 print("ROC-AUC:", auc)
```
Decision scores are not calibrated probabilities. If probability
estimates are needed, use a suitable calibration procedure and evaluate
calibration separately.

## 17. Advantages of SVM

1. Effective in high-dimensional spaces: SVM can work well when the
 number of features is large relative to the number of observations.
## 2. Maximum-margin approach: It explicitly seeks a large margin between
 classes.
## 3. Kernel flexibility: Kernel functions allow nonlinear decision
 boundaries.
## 4. Support-vector representation: The final boundary is determined by a
 subset of training observations.
5. Regularization: The parameter C controls the trade-off between
 margin width and training violations.

## 18. Limitations of SVM

## Limitations of Support Vector Machines (SVM)

1. **Feature scaling:** Differences in feature scales can strongly affect the model.

2. **Hyperparameter selection:** Choosing the kernel, $C$, and $\gamma$ may require experimentation.

3. **Training cost:** Training can become computationally expensive for very large datasets, depending on the implementation and data.

4. **Interpretability:** Nonlinear SVM models can be difficult to explain compared with simpler models.

5. **Probability estimates:** SVM decision scores are not automatically calibrated probabilities.

6. **Class imbalance:** A standard SVM may not adequately address imbalanced classes without suitable class weights, sampling, or threshold decisions.

7. **Sensitivity to noisy observations:** Poorly chosen hyperparameters and noisy labels can affect the fitted boundary.

## 19. Applications of SVM

## 19.1 Text Classification

SVM can classify documents into categories such as spam and non-spam,
positive and negative sentiment, or different subject areas. Text data
are often represented using high-dimensional numerical features, such as
word counts or TF-IDF values. Linear SVM is frequently useful in this
setting.

## 19.2 Image Classification

SVM can classify images using numerical features extracted from them.
Applications include handwriting recognition and object classification.

## 19.3 Bioinformatics

SVM has applications in biological classification problems, including
gene-expression analysis and classification of biological samples.

## 19.4 Credit Risk Classification

In credit risk analytics, SVM can classify borrowers into categories
such as lower-risk and higher-risk groups, performing and potentially
defaulting accounts, or approved and declined applications where the
target definition and data are appropriate.

Possible features include repayment history, credit utilization,
income-related variables and bureau characteristics.

Credit risk applications require attention to data leakage, class
imbalance, explainability, governance, probability calibration when
probabilities are needed, and stability across time and customer
segments. SVM should be compared with logistic regression, decision
trees and ensemble methods using suitable validation.

## 20. Important Formula Summary

 | Concept | Formula |
|:---|:---|
| Linear hyperplane | $w^T x + b = 0$ |
| Decision function | $f(x) = w^T x + b$ |
| Margin boundaries | $w^T x + b = +1$ and $w^T x + b = -1$ |
| Margin width | $\frac{2}{\|w\|}$ |
| Hard-margin objective | $\min_{w,b}\frac{1}{2}\|w\|^2$ |
| Hard-margin constraint | $y_i(w^T x_i + b) \geq 1$ |
| Soft-margin constraint | $y_i(w^T x_i + b) \geq 1 - \xi_i$ |
| Soft-margin objective | $\min_{w,b,\xi}\left[\frac{1}{2}\|w\|^2+C\sum_i\xi_i\right]$ |
| Linear kernel | $K(x_i, x_j) = x_i^T x_j$ |
| Polynomial kernel | $K(x_i, x_j) = (\gamma x_i^T x_j + r)^d$ |
| RBF kernel | $K(x_i, x_j) = \exp\left(-\gamma\|x_i-x_j\|^2\right)$ |
| Number of OvO classifiers | $\frac{K(K-1)}{2}$ |

## 21. Chapter Summary

Support Vector Machine is a supervised learning algorithm that
identifies a decision boundary between classes. Its central principle is
to maximize the margin between the two classes.

The closest observations that determine the margin are called support
vectors. For a linear SVM, the decision boundary is a hyperplane
represented by $w^T x$ + b = 0. The margin width is 2/\|w\| when the
hyperplane is expressed in canonical SVM scaling.

Hard-margin SVM requires perfect separation of the training
observations. Soft-margin SVM introduces slack variables and the penalty
parameter C to allow margin violations.

When a linear boundary is not suitable, kernel functions such as
polynomial and RBF kernels allow SVM to model nonlinear class
boundaries. Feature scaling is important because SVM relies on feature
magnitudes, distances and inner products.

Scikit-learn provides SVM implementations through SVC. A practical
workflow should combine preprocessing, cross-validation, hyperparameter
tuning and evaluation on held-out data.

## 22. Review Questions and Exercises

A. Multiple-Choice Questions

1. What is the main objective of a standard maximum-margin SVM?

A. Minimize the number of input features.

B. Maximize the margin between the classes.

C. Maximize the number of support vectors.

D. Minimize the number of observations.

2. Which observations determine the position of the SVM decision
boundary?

A. All observations equally.

B. Only observations far from the boundary.

C. Support vectors.

D. Only incorrectly classified observations.

3. The margin width of a canonical linear SVM is:

A. $\|w\|$

B. $\frac{1}{\|w\|}$

C. $\frac{2}{\|w\|}$

D. $\|w\|^2$

4. Which parameter controls the penalty for margin violations in
soft-margin SVM?

A. gamma

B. C

C. degree

D. coef0

5. Which kernel is commonly used for flexible nonlinear classification?

A. RBF kernel

B. Linear kernel only

C. Identity kernel

D. No kernel

6. Why is feature scaling important in SVM?

A. It increases the number of observations.

B. It removes the target variable.

C. Distances and inner products can be affected by feature scales.

D. It guarantees 100% accuracy.

7. Which Scikit-learn class is commonly used for SVM classification?

A. LinearRegression

B. KMeans

C. SVC

D. PCA

8. How many one-vs-one classifiers are required for K classes?

A. K

B. K squared

C. K(K-1)/2

D. K+1

B. Short-Answer Questions

1. Define a classification hyperplane.
2. What are support vectors?
3. Explain the maximum-margin principle.
4. Distinguish between a decision boundary and a margin boundary.
5. Explain the difference between hard-margin and soft-margin SVM.
6. What is the purpose of slack variables?
7. Explain the role of parameter C.
8. What is a kernel function?
9. Explain the kernel trick in simple terms.
10. Why should features be standardized before fitting many SVM models?
11. Compare linear and RBF kernels.
12. Distinguish between One-vs-Rest and One-vs-One classification.

C. Numerical Exercises

## 1. Margin calculation

A linear SVM has weight vector:

w = (3, 4)

Calculate:

a. The Euclidean norm of w.

b. The total margin width.

c. The distance from the decision boundary to either margin boundary.

2. Hyperplane interpretation

Consider the hyperplane:

2X_1 + X_2 - 6 = 0

Calculate the decision function for observations (1,1), (2,2) and (4,2).
Identify the predicted class using the sign of the decision function.

3. Number of multiclass classifiers

Calculate the number of One-vs-One binary classifiers required for:

a. 3 classes.

b. 4 classes.

c. 6 classes.

D. Python Exercises

1. Generate a binary classification dataset using `make_classification()` from Scikit-learn.
2. Train an SVM classifier using a linear kernel.
3. Standardize the features using StandardScaler.
4. Train another SVM classifier using an RBF kernel.
5. Compare the test accuracy of the two models.
6. Display the confusion matrix and classification report.
7. Extract and display the support vectors.
8. Visualize the decision boundaries of the linear and RBF models.
9. Use GridSearchCV to tune C and gamma.
10. Compare the selected model using accuracy and ROC-AUC.

E. Application-Based Exercise

A financial institution wants to classify loan applicants into two
categories based on historical application and repayment information.
Available features include applicant income, existing debt, credit
utilization, number of previous delinquencies and credit history length.

Answer the following:

1. How can SVM be used to build a binary classification model?
2. Why should the features be standardized?
3. What is the role of the kernel function?
4. How would you select the value of C?
5. Which evaluation metrics would you use if the default class is
 relatively rare?
6. Why might probability calibration and model explainability be
 important before using the model in a real lending decision?

## 23. Further Reading

- Scikit-learn Support Vector Machines:
 https://scikit-learn.org/stable/modules/svm.html
- Scikit-learn SVC API:
 https://scikit-learn.org/stable/modules/generated/sklearn.svm.SVC.html
- Scikit-learn preprocessing:
 https://scikit-learn.org/stable/modules/preprocessing.html
