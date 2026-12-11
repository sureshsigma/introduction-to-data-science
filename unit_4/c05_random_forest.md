# Chapter 5: Random Forest

## Learning objectives

After studying this chapter, students should be able to:

1. Explain the motivation for ensemble learning and the idea of combining multiple decision trees.
2. Describe bootstrap sampling and sampling with replacement.
3. Explain the role of random feature selection in a random forest.
4. Distinguish bagging from random forests.
5. Explain how classification and regression random forests make predictions.
6. Describe out-of-bag (OOB) observations and OOB error estimation.
7. Explain the influence of the number of trees, the number of candidate features and tree depth.
8. Discuss feature importance and its limitations.
9. Explain the advantages and limitations of random forests.
10. Implement classification and regression random forests using Python and scikit-learn.

## 5.1 Introduction to ensemble learning

An ensemble method combines the predictions of multiple learning models to produce a final prediction. The individual models are often called *base learners* or *members* of the ensemble.

The central idea is that a collection of models can produce more reliable predictions than a single model, provided that the individual models are sufficiently useful and do not make exactly the same errors.

A **random forest** is an ensemble-learning method that combines many decision trees. It uses two important sources of randomness:

- Bootstrap samples: each tree is trained using a sample drawn with replacement from the training data.
- Random feature selection: at each split, only a randomly selected subset of predictor variables is considered.

The predictions from the trees are combined. Classification commonly uses majority voting, while regression commonly uses the average of tree predictions.

Random forests are used in credit-risk analysis, customer analytics, healthcare, manufacturing, remote sensing and many other areas.

## 5.2 Why combine decision trees?

A single decision tree is easy to interpret, but its structure can be sensitive to changes in the training data. A small change in observations may result in different split points and a different tree.

This instability is one reason to combine multiple trees.

Suppose several decision trees are trained on slightly different samples. Each tree may make different errors. Combining their predictions can reduce the effect of errors made by individual trees.

The benefit is strongest when the trees are reasonably accurate and their prediction errors are not perfectly correlated.

### 5.2.1 Variance reduction intuition

Consider $B$ tree predictions for the same observation:

$$
\hat f_1(x),\hat f_2(x),\ldots,\hat f_B(x)
$$

A regression forest averages them:

$$
\hat f_{\text{RF}}(x)=\frac{1}{B}\sum_{b=1}^{B}\hat f_b(x)
$$

If the individual predictions fluctuate because of training-sample variation, averaging can reduce that variation.

For classification, the forest combines predicted classes or class probabilities. The exact voting and probability-aggregation details depend on the implementation.

## 5.3 Bootstrap sampling

Bootstrap sampling is a method of drawing samples from a dataset **with replacement**.

Suppose a training dataset contains $N$ observations:

$$
D=\{(x_1,y_1),(x_2,y_2),\ldots,(x_N,y_N)\}
$$

A bootstrap sample is formed by drawing $N$ observations from $D$ with replacement. Since sampling is with replacement, the same original observation may be selected more than once, while some observations may not be selected.

A separate bootstrap sample is generated for each tree.

### 5.3.1 Small illustration

Suppose the original dataset contains five observations:

$$
D=\{A,B,C,D,E\}
$$

One possible bootstrap sample of size five is:

$$
D_1=\{A,B,B,D,E\}
$$

Observation B appears twice, while observation C is not selected.

Another tree may receive:

$$
D_2=\{A,A,C,D,D\}
$$

The bootstrap samples differ, so the trees are trained on different versions of the original dataset.

### 5.3.2 Expected number of distinct observations

When $N$ observations are drawn with replacement from a dataset of size $N$, the probability that a particular observation is not selected in one draw is:

$$
1-\frac{1}{N}
$$

The probability that it is not selected in any of the $N$ draws is:

$$
\left(1-\frac{1}{N}\right)^N
$$

As $N$ becomes large:

$$
\left(1-\frac{1}{N}\right)^N\longrightarrow e^{-1}
\approx0.368
$$

Therefore, the expected proportion of observations not included in a bootstrap sample is approximately 36.8%. These observations are called out-of-bag observations for that tree.

The expected proportion of distinct observations included in a bootstrap sample is approximately:

$$
1-e^{-1}\approx0.632
$$

This is an approximation that becomes increasingly accurate for large $N$.

## 5.4 Bagging: bootstrap aggregating

Bagging is short for **bootstrap aggregating**. It is an ensemble method in which multiple models are trained on different bootstrap samples and their predictions are combined.

The general bagging procedure is:

1. Draw a bootstrap sample from the training dataset.
2. Train a base model using that sample.
3. Repeat the sampling and fitting process to create multiple models.
4. Combine their predictions.

For regression, bagging commonly averages predictions:

$$
\hat f_{\text{bag}}(x)=\frac{1}{B}\sum_{b=1}^{B}\hat f_b(x)
$$

For classification, it commonly uses majority voting:

$$
\hat C(x)=\operatorname{mode}
\{\hat C_1(x),\hat C_2(x),\ldots,\hat C_B(x)\}
$$

Bagging can reduce the variance of unstable learners such as decision trees.

### 5.4.1 Bagging versus a single tree

A single tree is trained on one training dataset. A bagged ensemble trains many trees on different bootstrap samples and combines their predictions.

Bagging introduces variation through the bootstrap samples. However, the trees may still be highly similar if a few predictors dominate the splitting process.

Random forests introduce an additional source of randomness through feature selection at each split.

## 5.5 Random feature selection

Random feature selection is the second central component of a random forest.

Suppose the dataset has $p$ predictor variables. At a particular node, the algorithm randomly selects a subset of $m$ candidate predictors, where $m$ is generally smaller than $p$ for the usual random-forest setting.

The tree selects its best split only from those $m$ candidate predictors.

At another node, a different subset may be selected. Different trees also use different random samples of candidate features.

This reduces the tendency of all trees to use the same dominant predictor at their upper nodes. It can reduce similarity among trees and improve the benefit obtained by averaging or voting.

### 5.5.1 Example

Suppose a credit-risk dataset has the following six predictors:

1. Credit score
2. Debt-to-income ratio
3. Annual income
4. Number of previous defaults
5. Credit history length
6. Number of recent enquiries

If the algorithm selects three candidate predictors at a node, it might consider:

- Credit score
- Annual income
- Number of recent enquiries

At another node, it might consider:

- Debt-to-income ratio
- Previous defaults
- Credit history length

The best split is selected from the candidate variables available at that node.

The random subset is selected separately at each split, not just once for the entire tree.

## 5.6 How a random forest is constructed

A random forest combines bootstrap sampling, random feature selection, tree construction and prediction aggregation.

### 5.6.1 Training procedure

Let the training dataset contain $N$ observations and $p$ predictors. Let $B$ be the number of trees.

For each tree $b=1,2,\ldots,B$:

1. Draw a bootstrap sample of size $N$ from the training data.
2. Start constructing a decision tree using the bootstrap sample.
3. At each node, randomly select $m$ candidate predictors from the available $p$ predictors.
4. Find the best split among those candidate predictors according to the chosen splitting criterion.
5. Split the node into child nodes.
6. Continue growing the tree according to the specified stopping rules.
7. Store the fitted tree.

After all $B$ trees have been fitted, combine their predictions.

### 5.6.2 Algorithm outline

```text
Input:
    Training dataset with N observations and p predictors
    Number of trees B
    Number of candidate predictors m

For b = 1 to B:
    Draw a bootstrap sample from the training data
    Grow a decision tree:
        At each node:
            Randomly select m candidate predictors
            Find the best split among those predictors
            Split the node
        Continue until the stopping rules are met
    Store the tree

For a new observation:
    Obtain a prediction from every tree
    Combine the predictions:
        Classification: majority vote
        Regression: average

Output:
    Random forest prediction
```

### 5.6.3 Why trees are often grown deeply

Individual trees in a random forest are often allowed to grow relatively deep compared with a single decision tree that is intended for direct interpretation. The ensemble aggregation helps control variance.

However, unlimited depth is not a universal requirement. Tree depth, minimum leaf size and other controls can be tuned for the dataset and application.

## 5.7 Random forest classification

A classification random forest predicts a categorical class.

Suppose a forest contains $B$ classification trees. For a new observation $x$, each tree predicts a class:

$$
\hat C_1(x),\hat C_2(x),\ldots,\hat C_B(x)
$$

The final class is commonly the majority vote:

$$
\hat C_{\text{RF}}(x)=
\operatorname{mode}\{\hat C_1(x),\ldots,\hat C_B(x)\}
$$

### 5.7.1 Numerical voting example

Suppose a random forest contains 7 trees. For a loan applicant, the predictions are:

| Tree | Predicted class |
|---|---|
| 1 | Default |
| 2 | Non-default |
| 3 | Default |
| 4 | Default |
| 5 | Non-default |
| 6 | Default |
| 7 | Default |

The votes are:

- Default: 5
- Non-default: 2

The majority-vote prediction is **Default**.

The vote proportion for default is:

$$
\hat P(\text{Default}\mid x)=\frac{5}{7}\approx0.7143
$$

This vote proportion can be used as a forest probability estimate in a simple voting interpretation. In software, class-probability estimates are commonly obtained by averaging the class-probability estimates from the individual trees. These estimates are not automatically well calibrated.

## 5.8 Random forest regression

A regression random forest predicts a numerical response.

Suppose the forest contains $B$ regression trees. Each tree gives a prediction for the observation:

$$
\hat f_1(x),\hat f_2(x),\ldots,\hat f_B(x)
$$

The forest prediction is the average:

$$
\hat f_{\text{RF}}(x)=\frac{1}{B}\sum_{b=1}^{B}\hat f_b(x)
$$

### 5.8.1 Numerical example

Suppose five trees predict the selling price of a house, in lakh rupees:

$$
48,\ 52,\ 50,\ 55,\ 45
$$

The random forest prediction is:

$$
\hat f_{\text{RF}}(x)=\frac{48+52+50+55+45}{5}
$$

$$
\hat f_{\text{RF}}(x)=\frac{250}{5}=50
$$

The predicted house price is ₹50 lakh.

## 5.9 Out-of-bag observations and OOB error

Each bootstrap sample contains repeated observations and leaves out some original training observations. For a particular tree, observations not selected in its bootstrap sample are called **out-of-bag (OOB) observations**.

An observation can be OOB for one tree and included in the bootstrap sample of another tree.

The OOB observations for a tree can be used to obtain predictions for cases that were not used to train that particular tree.

### 5.9.1 OOB prediction

For a training observation $i$, collect predictions only from trees for which observation $i$ was OOB.

For regression, average those predictions:

$$
\hat y_i^{\text{OOB}}=
\frac{1}{B_i}\sum_{b\in\mathcal B_i}\hat f_b(x_i)
$$

where $\mathcal B_i$ is the set of trees for which observation $i$ was OOB and $B_i$ is the number of such trees.

For classification, combine the OOB tree predictions using voting or class-probability aggregation.

### 5.9.2 OOB error

For a classification problem, OOB error can be calculated as the proportion of observations whose OOB predicted class differs from the actual class:

$$
\text{OOB Error}=
\frac{1}{N}\sum_{i=1}^{N}
I(\hat y_i^{\text{OOB}}\ne y_i)
$$

For regression, an OOB mean squared error can be calculated as:

$$
\text{OOB MSE}=
\frac{1}{N}\sum_{i=1}^{N}
(y_i-\hat y_i^{\text{OOB}})^2
$$

OOB estimates provide an internal assessment of prediction error without requiring a separate validation sample for that purpose. They do not replace careful external validation, especially where observations are dependent, data are time-ordered or the intended deployment population differs from the training sample.

## 5.10 Important random forest parameters

The behaviour of a random forest depends on several hyperparameters.

| Parameter | Meaning | General effect |
|---|---|---|
| `n_estimators` | Number of trees | More trees can stabilize estimates but increase computation |
| `max_features` | Number or proportion of candidate features at each split | Controls feature randomness and tree similarity |
| `max_depth` | Maximum depth of each tree | Restricts tree complexity |
| `min_samples_split` | Minimum observations required to split a node | Larger values restrict splitting |
| `min_samples_leaf` | Minimum observations required in a leaf | Larger values produce less specific leaves |
| `bootstrap` | Whether bootstrap samples are used | Controls sampling with replacement |
| `max_samples` | Number or proportion of observations drawn for each tree when bootstrapping | Controls bootstrap sample size |
| `class_weight` | Class weighting for classification | Can adjust the influence of classes |
| `random_state` | Random seed | Helps make results reproducible |

The best settings depend on the dataset and objective. They should be selected using a suitable validation strategy or cross-validation.

### 5.10.1 Number of trees

Increasing the number of trees often reduces variation in the ensemble prediction. After a sufficient number of trees, the improvement may become small.

More trees increase computation and memory requirements. The appropriate number should be checked empirically.

### 5.10.2 Number of candidate features

A smaller `max_features` value increases randomness in the split search. This can reduce correlation between trees, but may also make individual trees weaker.

A larger value allows each split to consider more predictors. In the extreme, if every predictor is considered at every split, the feature-randomization component is removed and the procedure becomes closer to bagging of trees, assuming the other settings are the same.

### 5.10.3 Tree depth and leaf size

Deeper trees can capture more detailed patterns. Larger minimum leaf sizes produce smoother, less specific predictions. These parameters influence the bias and variance of the ensemble.

## 5.11 Feature importance

Random forests can provide measures of how useful predictors were within the fitted ensemble.

### 5.11.1 Mean decrease in impurity

Impurity-based importance aggregates the weighted impurity reductions contributed by a feature across the trees in the forest.

A feature used in many influential splits may receive a high importance score.

Limitations include:

- A preference for variables with many possible split points or categories.
- Unreliable allocation of importance among correlated predictors.
- Dependence on the fitted model and training sample.
- No implication of causality.

### 5.11.2 Permutation importance

Permutation importance evaluates how much a model's predictive performance changes when the values of one feature are randomly shuffled.

Procedure:

1. Calculate a baseline performance score on a validation dataset.
2. Randomly permute the values of one predictor.
3. Recalculate the performance score.
4. Measure the decrease in performance.
5. Repeat the permutation and average the result.
6. Repeat for other predictors.

If shuffling a feature substantially reduces predictive performance, the model may rely strongly on that feature.

Permutation importance is model- and dataset-dependent. Correlated predictors can share predictive information, so shuffling one of them may not cause a large performance reduction even when the feature is useful.

## 5.12 Random forest versus decision tree and bagging

| Aspect | Single decision tree | Bagging of trees | Random forest |
|---|---|---|---|
| Number of trees | One | Many | Many |
| Bootstrap samples | Not inherent | Yes, commonly | Yes, commonly |
| Random feature subset at each split | Not inherent | Not inherent in standard bagging | Yes |
| Prediction combination | One tree prediction | Voting or averaging | Voting or averaging |
| Interpretability | Relatively high for a small tree | Lower | Lower |
| Main motivation | Interpretable partitioning | Reduce variance | Reduce variance and tree correlation |

Random forest is closely related to bagging. Its additional random feature selection aims to make the trees less correlated.

## 5.13 Advantages and limitations

### Advantages

1. **Strong general-purpose performance:** random forests often provide a useful baseline for tabular classification and regression.
2. **Reduced variance:** combining trees can reduce the instability of an individual tree.
3. **Non-linear relationships:** trees can represent non-linear patterns.
4. **Interactions:** feature interactions can be captured through successive splits.
5. **Limited scaling requirements:** numerical predictors generally do not require standardization.
6. **OOB assessment:** OOB predictions provide an internal estimate of prediction error.
7. **Feature-importance tools:** several approaches can help investigate predictor relevance.

### Limitations

1. **Lower interpretability:** a large collection of trees is harder to explain than one small tree.
2. **Computational cost:** fitting and storing many trees requires more resources.
3. **Large model size:** deployment can require more memory than a single tree.
4. **Extrapolation limitations:** regression forests generally predict within ranges represented by their terminal-node training responses and do not extrapolate trends like some parametric models.
5. **Probability calibration:** class probabilities may need calibration for applications requiring reliable probability estimates.
6. **Feature-importance bias:** impurity-based importance can favour certain predictor types.
7. **Data leakage risk:** OOB assessment does not protect against leakage already present in the feature construction or sampling process.

## 5.14 Python implementation using scikit-learn

The following examples use synthetic teaching datasets. They are not real banking or property data.

### 5.14.1 Required libraries

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

from sklearn.ensemble import RandomForestClassifier, RandomForestRegressor
from sklearn.model_selection import train_test_split
from sklearn.metrics import (
    accuracy_score,
    classification_report,
    confusion_matrix,
    mean_absolute_error,
    mean_squared_error,
    r2_score
)
from sklearn.inspection import permutation_importance
from sklearn.tree import plot_tree
```

### 5.14.2 Classification example: loan default

```python
loan_data = pd.DataFrame({
    "credit_score": [
        580, 610, 625, 640, 660, 680, 700, 720,
        590, 615, 650, 675, 690, 710, 735, 750,
        605, 630, 655, 685, 705, 725, 745, 760,
        585, 620, 645, 670, 695, 730, 740, 755
    ],
    "debt_to_income": [
        48, 45, 42, 38, 35, 30, 28, 25,
        52, 47, 43, 39, 34, 31, 27, 22,
        50, 44, 40, 36, 32, 29, 24, 20,
        54, 46, 41, 37, 33, 26, 23, 21
    ],
    "annual_income": [
        3.2, 3.5, 4.0, 4.2, 4.5, 5.0, 5.5, 6.0,
        3.0, 3.7, 4.1, 4.4, 4.8, 5.2, 5.8, 6.5,
        3.4, 3.9, 4.3, 4.7, 5.1, 5.6, 6.2, 6.8,
        3.1, 3.8, 4.2, 4.6, 5.0, 5.7, 6.1, 6.6
    ],
    "previous_defaults": [
        2, 1, 1, 0, 0, 0, 0, 0,
        2, 2, 1, 0, 0, 0, 0, 0,
        2, 1, 0, 0, 0, 0, 0, 0,
        2, 1, 1, 0, 0, 0, 0, 0
    ],
    "default": [
        1, 1, 1, 0, 0, 0, 0, 0,
        1, 1, 1, 0, 0, 0, 0, 0,
        1, 1, 0, 0, 0, 0, 0, 0,
        1, 1, 1, 0, 0, 0, 0, 0
    ]
})

X = loan_data.drop(columns="default")
y = loan_data["default"]

X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.25,
    random_state=42,
    stratify=y
)

rf_classifier = RandomForestClassifier(
    n_estimators=300,
    max_features="sqrt",
    max_depth=None,
    min_samples_leaf=1,
    bootstrap=True,
    oob_score=True,
    random_state=42,
    n_jobs=-1
)

rf_classifier.fit(X_train, y_train)

y_pred = rf_classifier.predict(X_test)

print("Accuracy:", accuracy_score(y_test, y_pred))
print("Confusion matrix:")
print(confusion_matrix(y_test, y_pred))
print("Classification report:")
print(classification_report(y_test, y_pred, zero_division=0))
print("OOB score:", rf_classifier.oob_score_)
```

`oob_score_` reports the estimator's OOB score. For a classifier, the default score is accuracy. It is not the same as a separately calculated test-set score.

### 5.14.3 Class probabilities

```python
new_applicant = pd.DataFrame({
    "credit_score": [615],
    "debt_to_income": [46],
    "annual_income": [3.8],
    "previous_defaults": [1]
})

predicted_class = rf_classifier.predict(new_applicant)
predicted_probabilities = rf_classifier.predict_proba(new_applicant)

print("Predicted class:", predicted_class[0])
print("Class labels:", rf_classifier.classes_)
print("Class probabilities:", predicted_probabilities[0])
```

The class labels printed by `classes_` indicate the order of the probability columns.

### 5.14.4 Visualize one tree from the forest

A random forest contains many trees. For teaching, one tree can be visualized to inspect an individual member of the ensemble.

```python
one_tree = rf_classifier.estimators_[0]

plt.figure(figsize=(18, 9))
plot_tree(
    one_tree,
    feature_names=X.columns,
    class_names=["Non-default", "Default"],
    filled=True,
    rounded=True,
    max_depth=3
)
plt.title("One Tree from the Random Forest (first three levels)")
plt.tight_layout()
plt.show()
```

The displayed tree is only one member of the forest. Its prediction need not equal the final forest prediction.

### 5.14.5 Impurity-based feature importance

```python
importance = pd.Series(
    rf_classifier.feature_importances_,
    index=X.columns
).sort_values(ascending=False)

print(importance)

importance.sort_values().plot(
    kind="barh",
    figsize=(8, 5)
)
plt.xlabel("Mean decrease in impurity importance")
plt.title("Random Forest Feature Importance")
plt.tight_layout()
plt.show()
```

Treat this measure as a model-specific diagnostic, not as evidence that a predictor causes default.

### 5.14.6 Permutation importance

```python
perm_result = permutation_importance(
    rf_classifier,
    X_test,
    y_test,
    n_repeats=20,
    random_state=42,
    scoring="accuracy",
    n_jobs=-1
)

permutation_scores = pd.Series(
    perm_result.importances_mean,
    index=X.columns
).sort_values(ascending=True)

print(permutation_scores)

permutation_scores.plot(
    kind="barh",
    figsize=(8, 5)
)
plt.xlabel("Mean decrease in test accuracy")
plt.title("Permutation Feature Importance")
plt.tight_layout()
plt.show()
```

Permutation importance is calculated on the held-out test data in this demonstration. If the same test data are used repeatedly to make modelling decisions, the test set no longer provides a fully independent final assessment. For model development, use a validation set or cross-validation and reserve a final test set.

### 5.14.7 Regression example: house-price prediction

```python
house_data = pd.DataFrame({
    "area_sqft": [
        600, 650, 700, 750, 800, 850,
        950, 1000, 1050, 1100, 1150, 1200,
        1250, 1300, 1350, 1400, 1450, 1500,
        1550, 1600, 1650, 1700, 1750, 1800
    ],
    "bedrooms": [
        1, 1, 2, 2, 2, 2, 2, 2, 3, 3, 3, 3,
        3, 3, 3, 4, 4, 4, 4, 4, 4, 4, 5, 5
    ],
    "age_years": [
        15, 12, 10, 9, 8, 7, 8, 6, 7, 5, 4, 5,
        4, 3, 4, 3, 2, 2, 3, 2, 1, 2, 1, 1
    ],
    "price_lakh": [
        28, 30, 33, 35, 38, 40, 48, 50, 55, 58, 60, 63,
        66, 68, 72, 76, 79, 82, 85, 88, 91, 94, 98, 102
    ]
})

X = house_data[["area_sqft", "bedrooms", "age_years"]]
y = house_data["price_lakh"]

X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.25,
    random_state=42
)

rf_regressor = RandomForestRegressor(
    n_estimators=300,
    max_features=1.0,
    min_samples_leaf=1,
    bootstrap=True,
    oob_score=True,
    random_state=42,
    n_jobs=-1
)

rf_regressor.fit(X_train, y_train)

y_pred = rf_regressor.predict(X_test)

print("MAE:", mean_absolute_error(y_test, y_pred))
print("MSE:", mean_squared_error(y_test, y_pred))
print("RMSE:", mean_squared_error(y_test, y_pred) ** 0.5)
print("R-squared:", r2_score(y_test, y_pred))
print("OOB R-squared:", rf_regressor.oob_score_)
```

For `RandomForestRegressor`, the default OOB score is the coefficient of determination, $R^2$. The OOB score and test-set score are calculated on different prediction sets.

### 5.14.8 Compare actual and predicted prices

```python
comparison = pd.DataFrame({
    "Actual price": y_test.to_numpy(),
    "Predicted price": y_pred
})

print(comparison)

plt.figure(figsize=(7, 6))
plt.scatter(y_test, y_pred)
plt.xlabel("Actual price (₹ lakh)")
plt.ylabel("Predicted price (₹ lakh)")
plt.title("Actual versus Predicted House Prices")

minimum = min(y_test.min(), y_pred.min())
maximum = max(y_test.max(), y_pred.max())
plt.plot([minimum, maximum], [minimum, maximum], linestyle="--")

plt.tight_layout()
plt.show()
```

Points close to the diagonal line represent predictions close to the observed prices.

## 5.15 Practical considerations in credit-risk applications

Random forests can be useful for exploratory modelling and prediction in credit-risk analytics. However, a high predictive score alone is not sufficient for a production credit-risk model.

Important considerations include:

- **Target definition:** define default and the performance window consistently.
- **Data leakage:** exclude information that would not be available at the prediction date.
- **Class imbalance:** assess whether the default class is under-represented and select suitable evaluation and training strategies.
- **Temporal validation:** consider out-of-time validation when the model will be used to predict future applicants or accounts.
- **Probability calibration:** assess whether predicted probabilities correspond to observed event frequencies.
- **Explainability:** consider how model outputs and important predictors will be explained to users and reviewers.
- **Stability:** assess performance and predictor behaviour across time and relevant customer segments.
- **Governance:** document data, assumptions, limitations, validation and monitoring.

For credit decisions, model selection must also consider applicable legal, regulatory, fairness and institutional requirements.

## 5.16 Chapter summary

- Ensemble learning combines multiple models to produce a final prediction.
- Random forests combine many decision trees.
- Each tree is commonly trained on a bootstrap sample drawn with replacement.
- At each split, a random subset of predictors is considered.
- Classification forests commonly use majority voting.
- Regression forests commonly average tree predictions.
- Bootstrap samples leave out observations; these are out-of-bag observations for the corresponding tree.
- OOB predictions can provide an internal estimate of prediction error.
- The number of trees, candidate features, depth and leaf size influence model behaviour.
- Feature importance can be estimated using impurity reduction or permutation methods, but both require careful interpretation.
- Random forests often improve the stability of a single decision tree, at the cost of interpretability and additional computation.

## 5.17 Review questions and exercises

### A. Conceptual questions

1. What is ensemble learning?
2. What is a random forest?
3. Why can a single decision tree be unstable?
4. Explain bootstrap sampling with replacement.
5. What is the expected approximate proportion of observations left out of a bootstrap sample?
6. Explain bagging and state how random forests extend it.
7. What is random feature selection?
8. Why are random feature subsets selected at each split?
9. How does a classification random forest make its final prediction?
10. How does a regression random forest make its final prediction?
11. What are out-of-bag observations?
12. Explain OOB error estimation.
13. What is the effect of increasing the number of trees?
14. Explain the role of `max_features`.
15. Differentiate impurity-based and permutation feature importance.
16. State four advantages and four limitations of random forests.

### B. Numerical problems

**Problem 1 — Bootstrap sampling:** A dataset contains 8 observations. Explain how a bootstrap sample of size 8 is formed. Give one possible bootstrap sample and identify repeated and omitted observations.

**Problem 2 — Expected OOB proportion:** Derive the probability that a particular observation is omitted from a bootstrap sample of size $N$ drawn from $N$ observations. Evaluate the limiting proportion as $N$ becomes large.

**Problem 3 — Classification voting:** Seven trees predict the following classes for one observation: A, B, A, A, B, A, B. Find the majority-vote prediction and the vote proportion for each class.

**Problem 4 — Regression averaging:** Five regression trees predict 42, 46, 50, 54 and 58. Calculate the random forest prediction.

**Problem 5 — OOB error:** For 10 observations, the OOB predictions are correct for 8 observations and incorrect for 2. Calculate the OOB classification error.

### C. Python assignments

1. Create a classification dataset with at least four predictors. Fit a `RandomForestClassifier`.
2. Compare the test performance of a single decision tree and a random forest using the same train-test split.
3. Fit random forests with different values of `n_estimators`. Observe how the OOB score changes.
4. Change `max_features` and compare model performance.
5. Fit a `RandomForestRegressor` for a numerical response and compare its predictions with those from a single regression tree.
6. Calculate impurity-based and permutation feature importance. Discuss why the rankings may differ.
7. Write a short report explaining the model's strengths, limitations and suitability for the selected dataset.

## 5.18 References and further reading

1. Breiman, L. (2001). Random forests. *Machine Learning*, 45, 5–32. https://doi.org/10.1023/A:1010933404324
2. Breiman, L. (1996). Bagging predictors. *Machine Learning*, 24, 123–140. https://doi.org/10.1007/BF00058655
3. James, G., Witten, D., Hastie, T., Tibshirani, R., and Taylor, J. *An Introduction to Statistical Learning*. https://www.statlearning.com/
4. Hastie, T., Tibshirani, R., and Friedman, J. *The Elements of Statistical Learning*. https://hastie.su.domains/ElemStatLearn/
5. Scikit-learn documentation. Ensemble methods: https://scikit-learn.org/stable/modules/ensemble.html
6. Scikit-learn API. `RandomForestClassifier`: https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html
7. Scikit-learn API. `RandomForestRegressor`: https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestRegressor.html
8. Scikit-learn documentation. Permutation feature importance: https://scikit-learn.org/stable/modules/permutation_importance.html
