# Chapter 4: Decision Trees — Classification and Regression Tree (CART)

## Learning objectives

After studying this chapter, students should be able to explain decision-tree structure and recursive partitioning; calculate Gini impurity, entropy and information gain; distinguish CART from ID3 and C4.5; calculate regression split errors; explain overfitting and pruning; and implement classification and regression trees in Python.

## 4.1 Introduction to decision trees

A decision tree is a supervised-learning method that predicts an outcome by repeatedly dividing observations into groups according to input-feature values. Each division is represented by a condition. Following the conditions from the root to a terminal node gives a prediction.

A **classification tree** predicts a categorical outcome, such as default or non-default. A **regression tree** predicts a numerical outcome, such as house price or electricity consumption.

Let a dataset contain predictors $X_1,X_2,\ldots,X_p$ and response $Y$. A tree partitions the predictor space into non-overlapping regions $R_1,R_2,\ldots,R_M$. Its prediction can be represented as:

$$
\hat f(x)=\sum_{m=1}^{M}c_m I(x\in R_m)
$$

Here, $c_m$ is the prediction for region $R_m$, and $I(\cdot)$ is an indicator function. For regression, $c_m$ is commonly the mean response in the region. For classification, it represents the predicted class or class probabilities.

Applications include credit-default classification, customer segmentation, medical classification, manufacturing defect detection and house-price prediction.

## 4.2 Structure of a decision tree

The main components are:

- **Root node:** the first node, containing all training observations.
- **Internal node:** a node at which a feature condition is tested.
- **Branch:** an outcome of a test connecting nodes.
- **Leaf or terminal node:** a node that gives the prediction and is not split further.
- **Parent node:** a node divided into child nodes.
- **Child node:** a node produced by splitting a parent.
- **Tree depth:** the maximum number of edges from the root to a leaf.

Example of a simplified loan-default tree:

```text
                    Credit score < 620?
                      /           \
                    Yes            No
                    /               \
          Debt-to-income > 40%?    Non-default
              /          \
            Yes           No
             /             \
          Default       Non-default
```

The thresholds are illustrative, not universal lending rules. A fitted model estimates split points from its training data.

A shallow tree has few levels and is easier to explain but may miss patterns. A deep tree can capture more complex patterns but may fit noise.

## 4.3 Decision rules

A path from the root to a leaf can be written as an IF–THEN rule.

- IF credit score is below 620 AND debt-to-income ratio is above 40%, THEN predict default.
- IF credit score is below 620 AND debt-to-income ratio is at most 40%, THEN predict non-default.
- IF credit score is at least 620, THEN predict non-default.

For a numerical feature $X_j$, a split commonly has the form:

$$
X_j\leq s
$$

where $s$ is a threshold. It divides observations into:

$$
R_L=\{x:X_j\leq s\},\qquad R_R=\{x:X_j>s\}
$$

Categorical variables can also be split into groups of categories. In scikit-learn's standard tree estimators, categorical variables generally need to be encoded numerically before fitting.

## 4.4 Recursive partitioning

Recursive partitioning repeatedly divides the predictor space into smaller regions.

1. Place all observations in the root node.
2. Consider candidate features and split points.
3. Calculate the quality of each candidate split.
4. Select the best candidate according to the chosen criterion.
5. Divide the observations into child nodes.
6. Repeat within each child node.
7. Stop when a stopping condition is met.
8. Prune the tree if required.

Most standard tree algorithms use a **greedy** strategy: at each node, they select the best split available at that stage. They do not generally search all possible complete tree structures for a globally optimal tree.

For two numerical predictors, standard axis-aligned splits create rectangular regions in the feature space. A split on one variable creates a boundary parallel to the other variable's axis.

## 4.5 General splitting criteria

A useful split creates child nodes that are more homogeneous than the parent. In classification, homogeneity means that most observations belong to the same class. In regression, it means that response values are close together.

If a parent contains $N$ observations and a split creates $J$ child nodes, with $N_j$ observations in child $j$, the weighted child impurity is:

$$
I_{\text{children}}=\sum_{j=1}^{J}\frac{N_j}{N}I(j)
$$

The improvement is:

$$
\Delta I=I(\text{parent})-I_{\text{children}}
$$

A larger positive value indicates a greater reduction in impurity. Regression trees commonly use a reduction in squared prediction error.

## 4.6 The CART framework

CART stands for **Classification and Regression Trees**. It is a framework for constructing trees for categorical and numerical response variables. The methodology was developed by Leo Breiman, Jerome Friedman, Richard Olshen and Charles Stone and presented in their 1984 book *Classification and Regression Trees*.

Standard CART is characterized by:

- Recursive partitioning.
- Binary splits: every split produces two child nodes.
- Gini impurity as a common classification criterion.
- Squared-error-based splitting for standard regression trees.
- Cost-complexity pruning to control tree size.

Decision tree is a broad family of methods; CART is one particular framework within that family.

### CART, ID3 and C4.5

| Algorithm | Common splitting approach | Characteristic |
|---|---|---|
| CART | Gini for classification; squared-error reduction for standard regression | Binary splits |
| ID3 | Information gain based on entropy | Introduced by Quinlan |
| C4.5 | Gain ratio based on entropy and split information | Extension of ID3 |

Entropy and information gain are important decision-tree concepts and are included because they are part of the syllabus. However, information gain is not the defining classification criterion of standard CART.

## 4.7 Binary splitting

A binary split divides a parent node into exactly two child nodes. For a numerical predictor $X_j$ and threshold $s$:

$$
R_1=\{x:X_j\leq s\},\qquad R_2=\{x:X_j>s\}
$$

Suppose the ordered values of a predictor are:

$$
12,\ 18,\ 25,\ 31,\ 40
$$

Candidate midpoints between consecutive values are:

$$
15,\ 21.5,\ 28,\ 35.5
$$

For each candidate, the algorithm divides the observations and calculates the resulting impurity or error. It selects the split with the greatest improvement.

## 4.8 Gini impurity

Gini impurity measures class mixture in a node. If a node contains $K$ classes and $p_k$ is the proportion belonging to class $k$:

$$
G=1-\sum_{k=1}^{K}p_k^2
$$

For binary classification:

$$
G=1-p^2-(1-p)^2=2p(1-p)
$$

Gini impurity is zero for a pure node. For a binary problem, its maximum is 0.5 when the two classes are equally represented.

### Worked example: loan default

A node contains 10 applicants: 4 defaults and 6 non-defaults.

$$
p_{\text{default}}=\frac{4}{10}=0.4,\qquad
p_{\text{non-default}}=\frac{6}{10}=0.6
$$

$$
G=1-(0.4)^2-(0.6)^2=1-0.16-0.36=0.48
$$

Now suppose a candidate split produces:

| Node | Default | Non-default | Total |
|---|---:|---:|---:|
| Left | 3 | 1 | 4 |
| Right | 1 | 5 | 6 |

For the left child:

$$
G_L=1-\left(\frac{3}{4}\right)^2-\left(\frac{1}{4}\right)^2=0.375
$$

For the right child:

$$
G_R=1-\left(\frac{1}{6}\right)^2-\left(\frac{5}{6}\right)^2
=1-\frac{26}{36}\approx0.2778
$$

Weighted child impurity:

$$
G_{\text{children}}=\frac{4}{10}(0.375)+\frac{6}{10}(0.2778)
\approx0.3167
$$

Gini reduction:

$$
\Delta G=0.48-0.3167=0.1633
$$

The split has made the child nodes more homogeneous.

## 4.9 Entropy

Entropy measures uncertainty in a class distribution. For $K$ classes:

$$
H=-\sum_{k=1}^{K}p_k\log_2(p_k)
$$

A term with $p_k=0$ is treated as zero. Entropy is zero for a pure node. In binary classification, it reaches 1 bit when both classes have proportion 0.5.

For the parent node with class proportions 0.4 and 0.6:

$$
H=-0.4\log_2(0.4)-0.6\log_2(0.6)
$$

Using $\log_2(0.4)\approx-1.3219$ and $\log_2(0.6)\approx-0.7370$:

$$
H\approx0.5288+0.4422=0.9710
$$

If all observations belong to one class, then $H=-1\log_2(1)=0$.

## 4.10 Information gain

Information gain measures the reduction in entropy after a split:

$$
IG=H(\text{parent})-\sum_{j=1}^{J}\frac{N_j}{N}H(j)
$$

Using the split from Section 4.8, the left child has proportions 3/4 and 1/4:

$$
H_L=-\frac{3}{4}\log_2\left(\frac{3}{4}\right)
-\frac{1}{4}\log_2\left(\frac{1}{4}\right)
\approx0.8113
$$

The right child has proportions 1/6 and 5/6:

$$
H_R=-\frac{1}{6}\log_2\left(\frac{1}{6}\right)
-\frac{5}{6}\log_2\left(\frac{5}{6}\right)
\approx0.6500
$$

Weighted child entropy:

$$
H_{\text{children}}=\frac{4}{10}(0.8113)+\frac{6}{10}(0.6500)
\approx0.7145
$$

Therefore:

$$
IG=0.9710-0.7145=0.2565\text{ bits}
$$

The candidate with the largest information gain is preferred by an information-gain-based algorithm. ID3 uses information gain; C4.5 uses gain ratio to address the tendency of information gain to favour splits producing many groups.

## 4.11 Gini and entropy compared

| Aspect | Gini impurity | Entropy |
|---|---|---|
| Formula | $1-\sum_k p_k^2$ | $-\sum_k p_k\log_2(p_k)$ |
| Interpretation | Class impurity | Uncertainty in bits |
| Pure node | 0 | 0 |
| Binary maximum | 0.5 | 1 |
| Common association | CART classification | ID3 and C4.5 |

Both criteria measure class impurity. They often select similar splits, but they need not produce identical trees.

## 4.12 Regression trees

A regression tree is used when the response is numerical. It partitions the predictor space into regions and assigns a numerical prediction to each terminal node.

For a squared-error regression tree, the prediction in a leaf is the mean response of the training observations in that leaf. For example, if a leaf contains prices 40, 45 and 50 lakh:

$$
\hat y=\frac{40+45+50}{3}=45\text{ lakh}
$$

The resulting prediction function is piecewise constant: all observations in the same terminal region receive the same prediction.

## 4.13 Regression splitting criteria

A common regression criterion is residual sum of squares:

$$
RSS=\sum_{i=1}^{n}(y_i-\hat y_i)^2
$$

The squared-error-minimizing prediction in a node is its mean:

$$
\hat y=\bar y=\frac{1}{n}\sum_{i=1}^{n}y_i
$$

Mean squared error is:

$$
MSE=\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat y_i)^2
$$

Mean absolute error is:

$$
MAE=\frac{1}{n}\sum_{i=1}^{n}|y_i-\hat y_i|
$$

Standard CART regression commonly uses squared-error reduction. The available criteria depend on the software implementation.

### Worked example: house prices

Consider the following observations:

| House | Area (sq. ft.) | Price (₹ lakh) |
|---|---:|---:|
| A | 600 | 30 |
| B | 700 | 35 |
| C | 800 | 40 |
| D | 1000 | 60 |
| E | 1100 | 65 |
| F | 1200 | 70 |

The parent mean is:

$$
\bar y=\frac{30+35+40+60+65+70}{6}=50
$$

The parent RSS is:

$$
RSS_P=(30-50)^2+(35-50)^2+(40-50)^2
$$
$$
\qquad +(60-50)^2+(65-50)^2+(70-50)^2=1450
$$

Consider a split at 900 square feet. The left-child mean is:

$$
\bar y_L=\frac{30+35+40}{3}=35
$$

Its RSS is:

$$
RSS_L=(30-35)^2+(35-35)^2+(40-35)^2=50
$$

The right-child mean is:

$$
\bar y_R=\frac{60+65+70}{3}=65
$$

Its RSS is:

$$
RSS_R=(60-65)^2+(65-65)^2+(70-65)^2=50
$$

Thus:

$$
RSS_{\text{children}}=50+50=100
$$

$$
\Delta RSS=1450-100=1350
$$

Now consider a split at 750 square feet. The left group is 30, 35, with mean 32.5 and RSS 12.5. The right group is 40, 60, 65, 70, with mean 58.75:

$$
RSS_R=(40-58.75)^2+(60-58.75)^2
$$
$$
\qquad +(65-58.75)^2+(70-58.75)^2=518.75
$$

Total child RSS is $12.5+518.75=531.25$, giving a reduction of:

$$
\Delta RSS=1450-531.25=918.75
$$

The split at 900 square feet is preferred because it produces the larger RSS reduction.

## 4.14 Tree construction algorithm

A simplified greedy classification-tree algorithm is:

```text
Input: Training predictors X, class labels y, splitting criterion

1. Place all observations in the root node.
2. If a stopping condition is met:
       Make the node a leaf and assign its majority class.
3. Otherwise:
       Generate candidate feature and split-point pairs.
       For each candidate:
           Divide observations into left and right children.
           Calculate weighted child impurity.
           Calculate impurity reduction.
       Select the candidate with the greatest improvement.
       Create two child nodes.
       Apply the procedure recursively to each child.

Output: Fitted classification tree.
```

For regression, replace the classification impurity calculation with child squared-error calculation. A terminal node predicts the mean response under squared-error loss.

Common stopping conditions include maximum depth, minimum observations required to split, minimum leaf size, minimum impurity decrease and absence of a useful split.

## 4.15 Prediction using CART

For a new observation, begin at the root, evaluate its condition, follow the appropriate branch and continue until a leaf is reached.

For classification, the leaf provides a predicted class. A tree can also estimate class probabilities from the proportions of training classes in the leaf. These empirical proportions should not automatically be assumed to be calibrated probabilities.

For regression, the leaf provides a numerical prediction, commonly the mean response of training observations in that leaf.

## 4.16 Overfitting and underfitting

**Underfitting** occurs when the tree is too simple to capture important structure. It may have high training and test error.

**Overfitting** occurs when the tree captures noise or accidental patterns in the training data. A very deep tree can have low training error but poor performance on unseen observations.

A shallow tree may have high bias. A deep tree may have high variance. The goal is to select a complexity level that generalizes well.

Complexity can be controlled using maximum depth, minimum split size, minimum leaf size, minimum impurity decrease and pruning. Hyperparameters should be selected using validation data or cross-validation. The final test set should be reserved for final assessment.

## 4.17 Pruning

Pruning removes branches that do not provide sufficient predictive benefit. It can reduce variance, improve generalization and make the tree easier to interpret.

### Pre-pruning

Pre-pruning, or early stopping, restricts growth while the tree is being built. Examples include maximum depth, minimum leaf size and minimum impurity decrease. Stopping too early may prevent useful later splits.

### Post-pruning

Post-pruning first grows a relatively large tree and then removes branches that do not justify their complexity.

### Cost-complexity pruning

A common CART cost-complexity objective is:

$$
R_\alpha(T)=R(T)+\alpha|T|
$$

Here, $R(T)$ is a measure of prediction error or lack of fit, $|T|$ is the number of terminal nodes and $\alpha$ is a non-negative complexity parameter. As $\alpha$ increases, larger trees receive a stronger penalty. The parameter should be selected using validation or cross-validation.

## 4.18 Model interpretation and feature importance

A terminal node can be interpreted using the conditions along its path, the number of training observations reaching it, its class distribution or response summary, and its prediction.

For example: “Applicants with credit score below 620 and debt-to-income ratio above 40% reached this leaf; 75% of training applicants in this leaf defaulted.” This describes the training data and does not guarantee the outcome for every future applicant.

Tree feature importance often sums weighted impurity reductions associated with splits on each feature. It has limitations: it can favour variables with many possible split points, distribute importance unpredictably among correlated predictors, and should not be interpreted as evidence of causation.

## 4.19 Practical applications

- **Banking:** default classification, early-warning segmentation and exploratory risk segmentation. A tree used in credit decisioning still requires validation, governance, stability, fairness and compliance review.
- **Healthcare:** patient classification using symptoms and test results, subject to clinical validation and oversight.
- **Marketing:** customer segmentation, churn analysis and campaign-response classification.
- **Engineering:** defect classification and prediction of numerical process outcomes from sensor data.

## 4.20 Python implementation using scikit-learn

The following examples use synthetic teaching data. They are not real banking or property data.

### Required libraries

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

from sklearn.tree import (
    DecisionTreeClassifier,
    DecisionTreeRegressor,
    plot_tree,
    export_text
)
from sklearn.model_selection import train_test_split
from sklearn.metrics import (
    accuracy_score,
    classification_report,
    mean_absolute_error,
    mean_squared_error,
    r2_score
)
```

### Classification: loan default

```python
loan_data = pd.DataFrame({
    "credit_score": [
        580, 610, 625, 640, 660, 680, 700, 720,
        590, 615, 650, 675, 690, 710, 735, 750,
        605, 630, 655, 685, 705, 725, 745, 760
    ],
    "debt_to_income": [
        48, 45, 42, 38, 35, 30, 28, 25,
        52, 47, 43, 39, 34, 31, 27, 22,
        50, 44, 40, 36, 32, 29, 24, 20
    ],
    "annual_income": [
        3.2, 3.5, 4.0, 4.2, 4.5, 5.0, 5.5, 6.0,
        3.0, 3.7, 4.1, 4.4, 4.8, 5.2, 5.8, 6.5,
        3.4, 3.9, 4.3, 4.7, 5.1, 5.6, 6.2, 6.8
    ],
    "default": [
        1, 1, 1, 0, 0, 0, 0, 0,
        1, 1, 1, 0, 0, 0, 0, 0,
        1, 1, 0, 0, 0, 0, 0, 0
    ]
})

X = loan_data[["credit_score", "debt_to_income", "annual_income"]]
y = loan_data["default"]

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=42, stratify=y
)

classifier = DecisionTreeClassifier(
    criterion="gini",
    max_depth=3,
    min_samples_leaf=2,
    random_state=42
)

classifier.fit(X_train, y_train)
y_pred = classifier.predict(X_test)

print("Predicted:", y_pred)
print("Actual:", y_test.to_numpy())
print("Accuracy:", accuracy_score(y_test, y_pred))
print(classification_report(y_test, y_pred, zero_division=0))
```

### Visualize the classification tree

```python
plt.figure(figsize=(16, 8))
plot_tree(
    classifier,
    feature_names=X.columns,
    class_names=["Non-default", "Default"],
    filled=True,
    rounded=True
)
plt.title("Decision Tree for Loan Default Classification")
plt.tight_layout()
plt.show()
```

### Extract decision rules

```python
print(export_text(classifier, feature_names=list(X.columns)))
```

### Predict a new applicant

```python
new_applicant = pd.DataFrame({
    "credit_score": [615],
    "debt_to_income": [46],
    "annual_income": [3.8]
})

print("Predicted class:", classifier.predict(new_applicant)[0])
print("Class probabilities:", classifier.predict_proba(new_applicant)[0])
```

### Regression: house-price prediction

```python
house_data = pd.DataFrame({
    "area_sqft": [
        600, 650, 700, 750, 800, 850,
        950, 1000, 1050, 1100, 1150, 1200,
        1250, 1300, 1350, 1400, 1450, 1500
    ],
    "bedrooms": [
        1, 1, 2, 2, 2, 2, 2, 2, 3,
        3, 3, 3, 3, 3, 3, 4, 4, 4
    ],
    "age_years": [
        15, 12, 10, 9, 8, 7, 8, 6, 7,
        5, 4, 5, 4, 3, 4, 3, 2, 2
    ],
    "price_lakh": [
        28, 30, 33, 35, 38, 40, 48, 50, 55,
        58, 60, 63, 66, 68, 72, 76, 79, 82
    ]
})

X = house_data[["area_sqft", "bedrooms", "age_years"]]
y = house_data["price_lakh"]

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=42
)

regressor = DecisionTreeRegressor(
    criterion="squared_error",
    max_depth=3,
    min_samples_leaf=2,
    random_state=42
)

regressor.fit(X_train, y_train)
y_pred = regressor.predict(X_test)

print("Predicted:", y_pred)
print("Actual:", y_test.to_numpy())
print("MAE:", mean_absolute_error(y_test, y_pred))
print("MSE:", mean_squared_error(y_test, y_pred))
print("RMSE:", mean_squared_error(y_test, y_pred) ** 0.5)
print("R-squared:", r2_score(y_test, y_pred))
```

### Visualize the regression tree

```python
plt.figure(figsize=(16, 8))
plot_tree(
    regressor,
    feature_names=X.columns,
    filled=True,
    rounded=True,
    precision=2
)
plt.title("Decision Tree for House-Price Regression")
plt.tight_layout()
plt.show()
```

### Cost-complexity pruning

```python
path = regressor.cost_complexity_pruning_path(X_train, y_train)

for alpha, impurity in zip(path.ccp_alphas, path.impurities):
    print(f"alpha={alpha:.5f}, total leaf impurity={impurity:.5f}")
```

The following illustrates how training and test errors can change across candidate pruning values. For formal model selection, use cross-validation within the training data; do not repeatedly tune against the final test set.

```python
candidate_alphas = np.unique(path.ccp_alphas)
models = []

for alpha in candidate_alphas:
    model = DecisionTreeRegressor(
        random_state=42,
        ccp_alpha=alpha
    )
    model.fit(X_train, y_train)
    models.append(model)

train_errors = [
    mean_squared_error(y_train, model.predict(X_train))
    for model in models
]
test_errors = [
    mean_squared_error(y_test, model.predict(X_test))
    for model in models
]

plt.figure(figsize=(9, 5))
plt.plot(candidate_alphas, train_errors, marker="o", label="Training MSE")
plt.plot(candidate_alphas, test_errors, marker="o", label="Test MSE")
plt.xlabel("Cost-complexity parameter (ccp_alpha)")
plt.ylabel("Mean squared error")
plt.title("Effect of Cost-complexity Pruning")
plt.legend()
plt.tight_layout()
plt.show()
```

## 4.21 Advantages and limitations

### Advantages

1. Rules can be communicated and interpreted.
2. Trees can represent non-linear relationships.
3. Interactions can be captured through successive splits.
4. Numerical predictors generally do not require standardization.
5. Both classification and regression are supported.

### Limitations

1. Small data changes can produce different trees.
2. Deep trees can overfit.
3. Regression predictions are piecewise constant.
4. Greedy construction does not guarantee a globally optimal tree.
5. Axis-aligned splits may need many nodes for some patterns.
6. Leaf-based class probabilities may not be calibrated.
7. Feature importance is not causal evidence.

Random forests and gradient-boosted trees combine multiple trees and can improve predictive performance, although they are less directly interpretable than a single small tree.

## 4.22 Chapter summary

- A decision tree predicts an outcome through sequential feature-based conditions.
- The root contains the initial observations; internal nodes test conditions; branches represent outcomes; leaves provide predictions.
- Recursive partitioning divides the predictor space into smaller regions.
- CART uses binary recursive splits.
- Gini impurity is a common classification criterion in CART.
- Entropy measures uncertainty, while information gain measures entropy reduction; these are associated especially with ID3 and C4.5.
- Regression trees commonly reduce squared prediction error and predict the mean response in a leaf.
- Deep trees can overfit; stopping rules and pruning control complexity.
- Cost-complexity pruning balances fit against the number of terminal nodes.
- Scikit-learn provides estimators for classification and regression trees.

## 4.23 Review questions and exercises

### A. Conceptual questions

1. Define a decision tree and distinguish classification from regression trees.
2. Differentiate root, internal, branch and leaf nodes.
3. Explain recursive partitioning.
4. Why is tree construction described as greedy?
5. Explain binary splitting with an example.
6. Define Gini impurity and state its maximum for binary classification.
7. Define entropy and explain what entropy zero means.
8. Define information gain.
9. Distinguish CART, ID3 and C4.5.
10. Why can a deep tree overfit?
11. Differentiate pre-pruning and post-pruning.
12. Explain cost-complexity pruning.
13. How does a regression tree make a numerical prediction?
14. State four advantages and four limitations of decision trees.

### B. Numerical problems

**Problem 1 — Gini:** A node contains 12 observations: 5 Class A and 7 Class B. Calculate class proportions and Gini impurity.

**Problem 2 — Weighted Gini:** A parent contains 20 observations: 8 Class A and 12 Class B. A split creates a left child with 6 Class A and 2 Class B, and a right child with 2 Class A and 10 Class B. Calculate parent Gini, child Ginis, weighted child Gini and Gini reduction.

**Problem 3 — Entropy:** A node contains 10 observations: 3 Class A and 7 Class B. Calculate entropy using base-2 logarithms.

**Problem 4 — Information gain:** A parent contains 16 observations: 8 Class A and 8 Class B. A split creates a left child with 6 Class A and 2 Class B and a right child with 2 Class A and 6 Class B. Calculate parent entropy, child entropies, weighted child entropy and information gain.

**Problem 5 — Regression split:** The response values are:

$$
10,\ 12,\ 14,\ 20,\ 22,\ 24
$$

A split creates groups (10, 12, 14) and (20, 22, 24). Calculate the parent mean and RSS, each child mean and RSS, total child RSS and RSS reduction.

**Problem 6 — Decision rules:** A tree has root condition age below 30. The left child tests income below ₹3 lakh; the right child tests credit score below 650. Write an IF–THEN rule for every terminal path using class labels supplied by your instructor.

### C. Python assignments

1. Create a binary classification dataset with at least three predictors. Fit and visualize a `DecisionTreeClassifier`.
2. Extract text-based decision rules from the fitted tree.
3. Fit a `DecisionTreeRegressor` and compare actual and predicted values.
4. Fit trees with different maximum depths and compare training and test errors.
5. Generate a cost-complexity pruning path and examine how leaf count changes with `ccp_alpha`.
6. Interpret the root split, terminal rules and limitations of your final model.

## 4.24 References and further reading

1. Breiman, L., Friedman, J. H., Olshen, R. A., and Stone, C. J. (1984). *Classification and Regression Trees*. Wadsworth International Group.
2. Quinlan, J. R. (1986). Induction of decision trees. *Machine Learning*, 1, 81–106. https://doi.org/10.1007/BF00116251
3. Quinlan, J. R. (1993). *C4.5: Programs for Machine Learning*. Morgan Kaufmann.
4. James, G., Witten, D., Hastie, T., Tibshirani, R., and Taylor, J. *An Introduction to Statistical Learning*. https://www.statlearning.com/
5. Hastie, T., Tibshirani, R., and Friedman, J. *The Elements of Statistical Learning*. https://hastie.su.domains/ElemStatLearn/
6. Scikit-learn documentation, Decision Trees: https://scikit-learn.org/stable/modules/tree.html
7. Scikit-learn API, `DecisionTreeClassifier`: https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html
8. Scikit-learn API, `DecisionTreeRegressor`: https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeRegressor.html
