
# Chapter 7: K-Nearest Neighbours (KNN)

## 1. Introduction to K-Nearest Neighbours

K-Nearest Neighbours (KNN) is a supervised machine learning algorithm used for both classification and regression problems. It is based on the principle that observations with similar characteristics are likely to have similar outcomes.

The algorithm identifies the $K$ observations in the training dataset that are closest to a new observation and uses their target values to make a prediction.

For classification, the predicted class is generally determined by majority voting among the $K$ nearest neighbours. For regression, the predicted value is generally calculated as the average of the target values of the nearest neighbours.

Unlike many other machine learning algorithms, KNN does not construct an explicit mathematical model during training. Instead, it stores the training observations and uses them when a new prediction is required.

### 1.1 An intuitive example

Consider a dataset containing information about students, including their study hours and attendance percentage. Each student is classified as either Pass or Fail.

Suppose a new student's information is available, but the final result is unknown. KNN identifies the students whose study hours and attendance percentages are most similar to those of the new student.

If most of the nearest students have passed, KNN predicts that the new student is likely to pass.

This illustrates the central idea of KNN: similar observations tend to have similar outcomes.

### 1.2 Characteristics of KNN

KNN has the following characteristics:

1. **Supervised learning:** It requires labelled training observations.
2. **Instance-based learning:** Predictions are based on stored training observations.
3. **Lazy learning:** It does not construct an explicit predictive model during the training phase.
4. **Non-parametric learning:** It does not assume a specific probability distribution or functional relationship between predictors and the target.
5. **Distance-based learning:** It uses distance measures to identify neighbouring observations.

### 1.3 Classification and regression

KNN can solve two major types of supervised learning problems.

| Problem | Prediction method | Example |
|:---|:---|:---|
| Classification | Majority voting among neighbours | Predicting whether a loan applicant will default |
| Regression | Average of neighbouring target values | Predicting house prices |

## 2. Working Principle of KNN

The KNN algorithm follows a straightforward prediction procedure.

### 2.1 Steps involved in KNN

Given a training dataset and a new observation, the algorithm performs the following steps:

1. Select the value of $K$, representing the number of nearest neighbours.
2. Calculate the distance between the new observation and every observation in the training dataset.
3. Arrange the distances in ascending order.
4. Identify the $K$ observations having the smallest distances.
5. Determine the predicted output using majority voting for classification or averaging for regression.

### 2.2 Mathematical representation

Let the training dataset contain $n$ observations, each having $p$ predictor variables.

The training dataset can be represented as:

$$
D = \{(\mathbf{x}_i,y_i):i=1,2,\ldots,n\}
$$

where:

- $\mathbf{x}_i$ represents the predictor vector for observation $i$.
- $y_i$ represents the corresponding target value.
- $n$ represents the total number of training observations.
- $p$ represents the number of predictor variables.

A new observation is represented by:

$$
\mathbf{x}_{new} =
(x_1,x_2,\ldots,x_p)
$$

The objective is to identify the $K$ training observations closest to $\mathbf{x}_{new}$.

The neighbourhood of the new observation can be represented as:

$$
N_K(\mathbf{x}_{new})
$$

This set contains the indices of the $K$ nearest training observations.

### 2.3 Why does KNN use distance?

Distance provides a numerical measure of similarity between observations.

If two observations have a small distance, they are considered more similar under the selected distance measure. If their distance is large, they are considered less similar.

For example, consider two students described by the following variables:

- Study hours per week.
- Attendance percentage.

A student studying 20 hours per week with 85% attendance may be considered more similar to a student studying 22 hours per week with 87% attendance than to a student studying 5 hours per week with 40% attendance.

KNN uses this concept of similarity to make predictions.

## 3. Distance Measures

The performance of KNN depends heavily on the distance measure used to identify neighbouring observations.

Different distance measures calculate similarity in different ways.

### 3.1 Euclidean Distance

Euclidean distance is the straight-line distance between two observations in a multidimensional space.

For two observations with $p$ predictor variables, the Euclidean distance is:

$$
d(\mathbf{x}_i,\mathbf{x}_j)
=
\sqrt{
\sum_{r=1}^{p}
(x_{ir}-x_{jr})^2
}
$$

For two-dimensional observations, the formula becomes:

$$
d(\mathbf{x}_i,\mathbf{x}_j)
=
\sqrt{
(x_{i1}-x_{j1})^2+
(x_{i2}-x_{j2})^2
}
$$

#### Numerical example

Consider two observations:

$$
A=(2,3), \qquad B=(5,7)
$$

The Euclidean distance between them is:

$$
\begin{aligned}
d(A,B)
&=
\sqrt{(5-2)^2+(7-3)^2}\\
&=
\sqrt{3^2+4^2}\\
&=
\sqrt{9+16}\\
&=
\sqrt{25}\\
&=5
\end{aligned}
$$

Therefore, the Euclidean distance between $A$ and $B$ is $5$ units.

### 3.2 Manhattan Distance

Manhattan distance measures the sum of the absolute differences between corresponding coordinates.

It is also called the city-block distance because it resembles movement along a grid of horizontal and vertical streets.

The Manhattan distance is:

$$
d(\mathbf{x}_i,\mathbf{x}_j)
=
\sum_{r=1}^{p}
|x_{ir}-x_{jr}|
$$

For two-dimensional observations:

$$
d(A,B)
=
|x_{i1}-x_{j1}|
+
|x_{i2}-x_{j2}|
$$

#### Numerical example

Consider:

$$
A=(2,3), \qquad B=(5,7)
$$

The Manhattan distance is:

$$
\begin{aligned}
d(A,B)
&=|5-2|+|7-3|\\
&=3+4\\
&=7
\end{aligned}
$$

Therefore, the Manhattan distance is $7$ units.

### 3.3 Minkowski Distance

Minkowski distance is a generalized distance measure that includes both Euclidean and Manhattan distances as special cases.

Its mathematical expression is:

$$
d(\mathbf{x}_i,\mathbf{x}_j)
=
\left(
\sum_{r=1}^{p}
|x_{ir}-x_{jr}|^q
\right)^{1/q}
$$

where $q$ is the order of the distance measure.

Important special cases are:

- When $q=1$, Minkowski distance becomes Manhattan distance.
- When $q=2$, Minkowski distance becomes Euclidean distance.

### 3.4 Comparison of distance measures

| Distance measure | Formula or characteristic | Common use |
|:---|:---|:---|
| Euclidean | Straight-line distance | Continuous numerical features |
| Manhattan | Sum of absolute differences | Grid-like movement and numerical features |
| Minkowski | Generalized distance | Flexible distance calculation |

The appropriate distance measure depends on the nature of the data and the problem being studied.

### 3.5 Distance calculation using Python

The following Python program calculates Euclidean, Manhattan and Minkowski distances.

```python
import numpy as np

# Two observations
A = np.array([2, 3])
B = np.array([5, 7])

# Euclidean distance
euclidean = np.sqrt(np.sum((A - B) ** 2))

# Manhattan distance
manhattan = np.sum(np.abs(A - B))

# Minkowski distance with q = 3
q = 3
minkowski = np.sum(np.abs(A - B) ** q) ** (1 / q)

print("Euclidean Distance:", euclidean)
print("Manhattan Distance:", manhattan)
print("Minkowski Distance:", minkowski)
```

Expected results:

```text
Euclidean Distance: 5.0
Manhattan Distance: 7
Minkowski Distance: 4.4979...
```

## 4. KNN Classification

KNN classification predicts the class of a new observation using the classes of its nearest neighbours.

The most common approach is majority voting.

### 4.1 Majority voting

Suppose the $K$ nearest neighbours belong to different classes.

The predicted class is the class that occurs most frequently among these neighbours.

Mathematically, the predicted class is:

$$
\hat{y}
=
\operatorname{mode}
\{y_i:i\in N_K(\mathbf{x}_{new})\}
$$

where:

- $\hat{y}$ represents the predicted class.
- $N_K(\mathbf{x}_{new})$ represents the set of nearest neighbours.
- $y_i$ represents the class of neighbour $i$.
- Mode represents the most frequently occurring class.

### 4.2 Numerical example: Majority voting

Consider a classification problem with two possible classes:

- Class A
- Class B

Suppose the five nearest neighbours of a new observation are:

| Neighbour | Distance | Class |
|:---:|---:|:---:|
| 1 | 1.2 | A |
| 2 | 1.5 | B |
| 3 | 1.8 | A |
| 4 | 2.1 | A |
| 5 | 2.5 | B |

Let $K=5$.

The number of neighbours belonging to Class A is:

$$
N_A=3
$$

The number of neighbours belonging to Class B is:

$$
N_B=2
$$

Since Class A has the highest frequency:

$$
\hat{y}=\text{Class A}
$$

Therefore, the new observation is classified as Class A.

### 4.3 Tie-breaking in majority voting

A tie occurs when two or more classes receive the same number of votes.

For example, when $K=4$:

- Class A receives two votes.
- Class B receives two votes.

In such cases, the algorithm requires a tie-breaking rule.

Possible approaches include:

1. Selecting the class associated with the closest neighbour.
2. Using distance-weighted voting.
3. Applying a predefined class-priority rule.

In practical applications, distance-weighted voting can help resolve some voting ties.

## 5. Selection of K

The value of $K$ determines the number of nearest neighbours considered during prediction.

Selecting an appropriate value of $K$ is an important part of building a KNN model.

### 5.1 Effect of small K

When $K$ is small, predictions depend on only a few neighbouring observations.

For example, when $K=1$, the predicted class is determined entirely by the single closest training observation.

Advantages:

- Captures local patterns.
- Can represent complex decision boundaries.

Limitations:

- Highly sensitive to noise.
- More affected by outliers.
- May produce unstable predictions.

A very small value of $K$ can lead to overfitting.

### 5.2 Effect of large K

When $K$ is large, predictions are based on a larger neighbourhood.

Advantages:

- Reduces sensitivity to individual noisy observations.
- Produces smoother decision boundaries.
- Can provide more stable predictions.

Limitations:

- May ignore local patterns.
- Can favour the majority class.
- May fail to capture important differences between observations.

A very large value of $K$ can lead to underfitting.

### 5.3 Bias-variance trade-off

The selection of $K$ involves a trade-off between bias and variance.

| Value of K | Bias | Variance | General behaviour |
|:---|:---|:---|:---|
| Small K | Low | High | Complex and sensitive predictions |
| Large K | High | Low | Smoother and less flexible predictions |

The objective is to identify a value of $K$ that provides a suitable balance between bias and variance.

### 5.4 Why is an odd value of K often preferred?

In binary classification problems, an odd value of $K$ is often selected to reduce the possibility of a voting tie.

For example:

- $K=3$ allows a majority of at least two observations.
- $K=5$ allows a majority of at least three observations.

However, selecting an odd value does not guarantee that ties will be avoided in multiclass classification problems.

### 5.5 Selecting K using cross-validation

Rather than selecting $K$ arbitrarily, different values can be evaluated using cross-validation.

The general procedure is:

1. Select a range of candidate values for $K$.
2. Divide the training data into cross-validation folds.
3. Train and evaluate the KNN model for each candidate value.
4. Calculate the average validation performance.
5. Select the value that provides the best validation performance.

For classification, accuracy or another suitable metric may be used.

For regression, metrics such as RMSE or MAE may be used.

The final test dataset should not be used to select $K$.

## 6. Distance-Weighted KNN

In ordinary KNN classification, every neighbour receives an equal vote.

However, a closer neighbour may be more relevant to the new observation than a farther neighbour.

Distance-weighted KNN addresses this issue by assigning greater importance to closer observations.

### 6.1 Weighted voting

A commonly used weighting function is:

$$
w_i=\frac{1}{d_i+\epsilon}
$$

where:

- $w_i$ represents the weight assigned to neighbour $i$.
- $d_i$ represents the distance between the new observation and neighbour $i$.
- $\epsilon$ is a small positive constant used to avoid division by zero.

Another commonly used weighting function is:

$$
w_i=\frac{1}{d_i^q}
$$

where $q$ is a positive parameter controlling how strongly distance affects the weight.

The predicted class is determined by the class with the highest total weight:

$$
\hat{y}
=
\underset{c}{\operatorname{argmax}}
\sum_{i\in N_K(\mathbf{x}_{new})}
w_i I(y_i=c)
$$

where $I(y_i=c)$ is an indicator function:

$$
I(y_i=c)=
\begin{cases}
1, & \text{if } y_i=c\\
0, & \text{otherwise}
\end{cases}
$$

### 6.2 Numerical example: Weighted KNN

Consider the following three nearest neighbours:

| Neighbour | Distance | Class |
|:---:|---:|:---:|
| 1 | 1 | A |
| 2 | 2 | B |
| 3 | 4 | B |

Let the weight be:

$$
w_i=\frac{1}{d_i}
$$

The individual weights are:

$$
w_1=\frac{1}{1}=1
$$

$$
w_2=\frac{1}{2}=0.5
$$

$$
w_3=\frac{1}{4}=0.25
$$

The total weight for Class A is:

$$
W_A=1
$$

The total weight for Class B is:

$$
W_B=0.5+0.25=0.75
$$

Since:

$$
W_A>W_B
$$

the predicted class is:

$$
\hat{y}=\text{Class A}
$$

In this example, ordinary majority voting would predict Class B because two of the three neighbours belong to Class B. Distance-weighted voting predicts Class A because the closest neighbour receives a larger weight.

## 7. KNN Regression

KNN can also be used to predict continuous numerical values.

In KNN regression, the predicted value is generally calculated as the average of the target values of the $K$ nearest neighbours.

### 7.1 Mathematical formulation

The predicted value is:

$$
\hat{y}
=
\frac{1}{K}
\sum_{i\in N_K(\mathbf{x}_{new})} y_i
$$

where:

- $\hat{y}$ represents the predicted numerical value.
- $K$ represents the number of nearest neighbours.
- $y_i$ represents the target value of neighbour $i$.

### 7.2 Numerical example

Suppose the three nearest houses to a new house have the following selling prices:

| Neighbour | Distance | House price (₹ lakh) |
|:---:|---:|---:|
| 1 | 1.0 | 40 |
| 2 | 1.5 | 45 |
| 3 | 2.0 | 50 |

Let $K=3$.

The predicted house price is:

$$
\begin{aligned}
\hat{y}
&=\frac{40+45+50}{3}\\
&=\frac{135}{3}\\
&=45
\end{aligned}
$$

Therefore, the predicted house price is ₹45 lakh.

### 7.3 Distance-weighted KNN regression

In weighted KNN regression, the contribution of each neighbour depends on its distance.

The predicted value is:

$$
\hat{y}
=
\frac{
\sum_{i\in N_K(\mathbf{x}_{new})}w_i y_i
}{
\sum_{i\in N_K(\mathbf{x}_{new})}w_i
}
$$

where $w_i$ represents the distance-based weight of neighbour $i$.

Closer observations generally contribute more to the predicted value.

## 8. Feature Scaling in KNN

Feature scaling is an important preprocessing step in KNN.

The algorithm relies on distance calculations. Therefore, variables measured on different scales can influence the distance unequally.

### 8.1 Why is feature scaling necessary?

Consider a dataset containing two variables:

- Age, measured in years.
- Annual income, measured in rupees.

Suppose two observations differ as follows:

| Variable | Observation A | Observation B | Absolute difference |
|:---|---:|---:|---:|
| Age | 25 | 30 | 5 |
| Annual income | 300,000 | 500,000 | 200,000 |

The Euclidean distance is:

$$
d(A,B)
=
\sqrt{5^2+200000^2}
$$

The income difference dominates the distance calculation because income has a much larger numerical scale.

Consequently, age contributes very little to the calculated distance, even if it is important for the prediction problem.

Feature scaling helps bring variables to comparable scales.

### 8.2 Standardization

Standardization transforms a variable so that it has a mean of approximately zero and a standard deviation of approximately one.

The standardized value is calculated as:

$$
z=\frac{x-\mu}{\sigma}
$$

where:

- $x$ represents the original observation.
- $\mu$ represents the mean of the variable.
- $\sigma$ represents the standard deviation.
- $z$ represents the standardized value.

Standardization is commonly used when variables have different measurement scales.

### 8.3 Min-Max normalization

Min-Max normalization transforms the values of a variable into a specified range, commonly $[0,1]$.

The transformation is:

$$
x'=
\frac{x-x_{\min}}
{x_{\max}-x_{\min}}
$$

where:

- $x$ represents the original value.
- $x_{\min}$ represents the minimum value.
- $x_{\max}$ represents the maximum value.
- $x'$ represents the normalized value.

### 8.4 Comparison of scaling methods

| Method | Transformation | Main characteristic |
|:---|:---|:---|
| Standardization | $(x-\mu)/\sigma$ | Centers data around zero |
| Min-Max normalization | $(x-x_{\min})/(x_{\max}-x_{\min})$ | Scales data to a specified range |

### 8.5 Important considerations

Feature scaling should be performed carefully to avoid data leakage.

The recommended procedure is:

1. Divide the dataset into training and testing sets.
2. Fit the scaler using only the training data.
3. Transform the training data.
4. Transform the testing data using the same fitted scaler.
5. Train and evaluate the KNN model.

The test dataset must not be used to calculate the scaling parameters.

A Scikit-learn pipeline can perform these operations safely.

## 9. Model Development and Hyperparameter Tuning

Building a KNN model involves selecting suitable algorithm settings and evaluating their performance.

### 9.1 Important hyperparameters

| Hyperparameter | Description |
|:---|:---|
| `n_neighbors` | Number of nearest neighbours, $K$ |
| `weights` | Weighting method: uniform or distance-based |
| `metric` | Distance measure |
| `p` | Order of the Minkowski distance |
| `algorithm` | Search method used to identify neighbours |
| `leaf_size` | Leaf size used by tree-based neighbour-search algorithms |

### 9.2 Neighbour-search algorithms

Scikit-learn provides different methods for identifying nearest neighbours.

**Brute force:** Calculates distances between the query observation and training observations.

**KD-tree:** Organizes observations using a tree structure to support efficient nearest-neighbour searches in suitable low-dimensional datasets.

**Ball tree:** Uses hierarchical regions of the feature space to organize observations and support distance-based searches.

The effectiveness of these methods depends on dataset size, dimensionality, distance metric and data structure.

### 9.3 Hyperparameter tuning

The optimal value of $K$ and other hyperparameters can be selected using cross-validation.

For example, candidate values of $K$ may be:

$$
K\in\{1,3,5,7,9,11,15,21\}
$$

The model can be evaluated for each candidate value using the same cross-validation procedure.

The selected model should be based on an appropriate validation metric.

## 10. Model Evaluation

The evaluation of KNN depends on whether the problem involves classification or regression.

### 10.1 Classification evaluation

For KNN classification, evaluation metrics include:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix
- ROC-AUC, where applicable

These metrics are discussed in detail in Chapter 2: Model Evaluation.

For example, in a credit risk application, recall for the default class may be particularly important because failing to identify a potential defaulter can result in financial losses.

### 10.2 Regression evaluation

For KNN regression, commonly used evaluation metrics include:

**Mean Absolute Error (MAE):**

$$
MAE=
\frac{1}{n}
\sum_{i=1}^{n}|y_i-\hat{y}_i|
$$

**Mean Squared Error (MSE):**

$$
MSE=
\frac{1}{n}
\sum_{i=1}^{n}(y_i-\hat{y}_i)^2
$$

**Root Mean Squared Error (RMSE):**

$$
RMSE=\sqrt{MSE}
$$

**Coefficient of determination ($R^2$):**

$$
R^2=
1-
\frac{
\sum_{i=1}^{n}(y_i-\hat{y}_i)^2
}{
\sum_{i=1}^{n}(y_i-\bar{y})^2
}
$$

The interpretation and limitations of these metrics are covered in Chapter 2.

## 11. Python Implementation of KNN

This section demonstrates KNN using both a basic implementation and Scikit-learn.

### 11.1 Implementing KNN classification from scratch

The following program demonstrates the fundamental operations of KNN classification using NumPy.

```python
import numpy as np
from collections import Counter

# Training observations
X_train = np.array([
    [1, 2],
    [2, 3],
    [3, 3],
    [6, 5],
    [7, 7],
    [8, 6]
])

# Corresponding class labels
y_train = np.array([
    "A", "A", "A",
    "B", "B", "B"
])

# New observation
X_new = np.array([4, 4])

# Select number of neighbours
K = 3

# Calculate Euclidean distances
distances = np.sqrt(
    np.sum((X_train - X_new) ** 2, axis=1)
)

# Identify indices of K nearest neighbours
nearest_indices = np.argsort(distances)[:K]

# Extract their class labels
nearest_labels = y_train[nearest_indices]

# Majority voting
prediction = Counter(nearest_labels).most_common(1)[0][0]

print("Distances:", distances)
print("Nearest indices:", nearest_indices)
print("Nearest labels:", nearest_labels)
print("Predicted class:", prediction)
```

This implementation demonstrates the main steps involved in KNN classification:

1. Distance calculation.
2. Sorting observations according to distance.
3. Selecting the nearest neighbours.
4. Applying majority voting.

The implementation uses a simple two-dimensional numerical dataset to make the calculations understandable.

### 11.2 KNN classification using Scikit-learn

Scikit-learn provides the `KNeighborsClassifier` class for implementing KNN classification.

The following example uses a synthetic binary classification dataset.

```python
import numpy as np
import matplotlib.pyplot as plt

from sklearn.datasets import make_classification
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import Pipeline
from sklearn.neighbors import KNeighborsClassifier
from sklearn.metrics import (
    accuracy_score,
    confusion_matrix,
    classification_report,
    ConfusionMatrixDisplay
)

# Generate synthetic classification data
X, y = make_classification(
    n_samples=1000,
    n_features=2,
    n_informative=2,
    n_redundant=0,
    n_clusters_per_class=1,
    random_state=42
)

# Divide data into training and testing sets
X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.20,
    random_state=42,
    stratify=y
)

# Create KNN pipeline
knn_model = Pipeline([
    ("scaler", StandardScaler()),
    ("knn", KNeighborsClassifier(
        n_neighbors=5,
        weights="uniform",
        metric="minkowski",
        p=2
    ))
])

# Train model
knn_model.fit(X_train, y_train)

# Generate predictions
y_pred = knn_model.predict(X_test)

# Evaluate model
print("Accuracy:", accuracy_score(y_test, y_pred))

print("\nConfusion Matrix:")
print(confusion_matrix(y_test, y_pred))

print("\nClassification Report:")
print(classification_report(y_test, y_pred))

# Display confusion matrix
ConfusionMatrixDisplay.from_predictions(
    y_test,
    y_pred
)

plt.title("KNN Classification - Confusion Matrix")
plt.show()
```

**Interpretation:**

The pipeline performs standardization before applying KNN. The model uses five nearest neighbours and Euclidean distance, which corresponds to Minkowski distance with $p=2$.

The confusion matrix and classification report help evaluate the predictive performance of the model.

### 11.3 Comparing different values of K

The value of $K$ can influence the predictive performance of KNN.

The following program evaluates different values of $K$ using a validation dataset.

```python
import matplotlib.pyplot as plt

from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import Pipeline
from sklearn.neighbors import KNeighborsClassifier
from sklearn.metrics import accuracy_score

# Separate training data into training and validation sets
X_train_sub, X_val, y_train_sub, y_val = train_test_split(
    X_train,
    y_train,
    test_size=0.25,
    random_state=42,
    stratify=y_train
)

# Candidate values of K
k_values = [1, 3, 5, 7, 9, 11, 15, 21]

validation_scores = []

for k in k_values:

    model = Pipeline([
        ("scaler", StandardScaler()),
        ("knn", KNeighborsClassifier(n_neighbors=k))
    ])

    model.fit(X_train_sub, y_train_sub)

    y_val_pred = model.predict(X_val)

    score = accuracy_score(y_val, y_val_pred)

    validation_scores.append(score)

# Display validation performance
for k, score in zip(k_values, validation_scores):
    print(f"K = {k:2d}, Validation Accuracy = {score:.4f}")

# Plot performance
plt.figure(figsize=(8, 5))

plt.plot(
    k_values,
    validation_scores,
    marker="o"
)

plt.xlabel("Number of Neighbours (K)")
plt.ylabel("Validation Accuracy")
plt.title("Effect of K on KNN Classification Performance")
plt.xticks(k_values)
plt.grid(True)
plt.show()
```

The graph illustrates how validation accuracy changes with different values of $K$.

The best value of $K$ is the one that provides the highest validation accuracy in this experiment. For more reliable hyperparameter selection, cross-validation can be used.

### 11.4 KNN regression using Scikit-learn

KNN regression predicts a continuous target variable using the target values of its nearest neighbours.

The following example demonstrates house-price prediction using a synthetic dataset.

```python
import numpy as np
import matplotlib.pyplot as plt

from sklearn.datasets import make_regression
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import Pipeline
from sklearn.neighbors import KNeighborsRegressor
from sklearn.metrics import (
    mean_absolute_error,
    mean_squared_error,
    r2_score
)

# Generate synthetic regression data
X, y = make_regression(
    n_samples=1000,
    n_features=3,
    n_informative=3,
    noise=20,
    random_state=42
)

# Divide data into training and testing sets
X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.20,
    random_state=42
)

# Create KNN regression pipeline
knn_regressor = Pipeline([
    ("scaler", StandardScaler()),
    ("knn", KNeighborsRegressor(
        n_neighbors=5,
        weights="uniform",
        metric="minkowski",
        p=2
    ))
])

# Train model
knn_regressor.fit(X_train, y_train)

# Generate predictions
y_pred = knn_regressor.predict(X_test)

# Evaluate model
mae = mean_absolute_error(y_test, y_pred)
mse = mean_squared_error(y_test, y_pred)
rmse = np.sqrt(mse)
r2 = r2_score(y_test, y_pred)

print("MAE:", mae)
print("MSE:", mse)
print("RMSE:", rmse)
print("R-squared:", r2)

# Actual vs predicted plot
plt.figure(figsize=(7, 5))

plt.scatter(
    y_test,
    y_pred,
    alpha=0.6
)

plt.xlabel("Actual Values")
plt.ylabel("Predicted Values")
plt.title("KNN Regression: Actual vs Predicted")

minimum = min(y_test.min(), y_pred.min())
maximum = max(y_test.max(), y_pred.max())

plt.plot(
    [minimum, maximum],
    [minimum, maximum],
    linestyle="--"
)

plt.grid(True)
plt.show()
```

**Interpretation:**

The model uses the five nearest training observations to predict the target value.

The actual-versus-predicted plot helps assess how closely the predictions follow the observed values. Points closer to the diagonal reference line indicate smaller prediction errors.

### 11.5 Comparing feature scaling methods

Feature scaling can influence the distance calculations performed by KNN.

The following example compares KNN classification using standardization and Min-Max normalization.

```python
from sklearn.datasets import make_classification
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler, MinMaxScaler
from sklearn.pipeline import Pipeline
from sklearn.neighbors import KNeighborsClassifier
from sklearn.metrics import accuracy_score

# Generate classification dataset
X, y = make_classification(
    n_samples=1000,
    n_features=4,
    n_informative=3,
    n_redundant=1,
    random_state=42
)

# Divide data
X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.20,
    random_state=42,
    stratify=y
)

# Standardization pipeline
standard_model = Pipeline([
    ("scaler", StandardScaler()),
    ("knn", KNeighborsClassifier(n_neighbors=5))
])

# Min-Max normalization pipeline
minmax_model = Pipeline([
    ("scaler", MinMaxScaler()),
    ("knn", KNeighborsClassifier(n_neighbors=5))
])

# Train models
standard_model.fit(X_train, y_train)
minmax_model.fit(X_train, y_train)

# Generate predictions
standard_pred = standard_model.predict(X_test)
minmax_pred = minmax_model.predict(X_test)

# Compare accuracy
standard_accuracy = accuracy_score(
    y_test,
    standard_pred
)

minmax_accuracy = accuracy_score(
    y_test,
    minmax_pred
)

print("Standardization Accuracy:", standard_accuracy)
print("Min-Max Accuracy:", minmax_accuracy)
```

The comparison demonstrates that different scaling methods may produce different predictive results. The most suitable approach should be selected using validation data.

## 12. Advantages and Limitations of KNN

### 12.1 Advantages

1. **Simple to understand:** The underlying concept of finding similar observations is straightforward.
2. **Easy to implement:** KNN can be implemented using a few mathematical operations.
3. **No explicit training phase:** It does not require extensive parameter estimation during training.
4. **Supports classification and regression:** The same fundamental algorithm can solve both types of problems.
5. **Non-parametric:** It does not require an assumption about the functional form of the relationship between predictors and the target.
6. **Flexible decision boundaries:** It can represent complex patterns when the data and parameter selection are suitable.

### 12.2 Limitations

1. **Computationally expensive prediction:** A brute-force implementation calculates distances to many or all training observations for each query.
2. **Memory requirements:** The training dataset must generally be stored for future predictions.
3. **Sensitivity to feature scaling:** Variables with larger numerical scales can dominate distance calculations.
4. **Sensitivity to irrelevant features:** Uninformative variables can affect the distance calculation and reduce predictive performance.
5. **Curse of dimensionality:** In high-dimensional feature spaces, distances may become less informative.
6. **Sensitivity to noise:** Small values of $K$ can produce unstable predictions when the training data contain noisy observations.
7. **Class imbalance:** Majority voting can favour the dominant class.
8. **Selection of K:** Model performance depends on selecting suitable hyperparameters.

### 12.3 Curse of dimensionality

The curse of dimensionality refers to problems that arise when the number of predictor variables becomes very large.

As dimensionality increases, the feature space becomes increasingly sparse. Consequently, observations may become relatively far apart, and the distinction between near and far neighbours can become less meaningful.

This can reduce the effectiveness of distance-based algorithms such as KNN.

Possible approaches to address this problem include:

- Feature selection.
- Principal Component Analysis (PCA).
- Removing irrelevant or redundant predictors.
- Domain-based feature engineering.

## 13. Applications of KNN

KNN is used in different areas where similarity between observations is useful for prediction.

### 13.1 Healthcare

KNN can be used to classify patients based on clinical measurements.

For example, a patient may be classified into a risk category using information such as age, blood pressure, glucose level and other clinical variables.

### 13.2 Financial services

KNN can support financial classification and prediction tasks.

Possible applications include:

- Credit risk classification.
- Customer segmentation.
- Fraud detection.
- Identification of customers with similar financial behaviour.

### 13.3 Recommendation systems

KNN can identify users with similar preferences or products with similar characteristics.

Recommendations can then be generated using the behaviour of similar users or the characteristics of similar products.

### 13.4 Pattern recognition

KNN can be applied to image classification, handwriting recognition and other pattern-recognition problems.

### 13.5 Credit risk applications

Consider a bank that wants to classify new loan applicants into risk categories using historical applicant data.

The training dataset may contain variables such as:

- Applicant age.
- Monthly income.
- Existing debt.
- Credit utilization.
- Number of previous delinquencies.
- Previous repayment behaviour.

KNN can identify historical applicants with similar characteristics and use their observed outcomes to classify a new applicant.

However, practical credit risk applications require careful treatment of class imbalance, feature selection, data leakage, model validation, interpretability and regulatory requirements.

KNN should not automatically be considered suitable for production credit decisions merely because it provides reasonable predictive accuracy.

## 14. Chapter Summary

K-Nearest Neighbours is a supervised, non-parametric and instance-based machine learning algorithm used for classification and regression.

The key concepts covered in this chapter are:

1. KNN predicts outcomes using the nearest observations in the training dataset.
2. Distance measures determine the similarity between observations.
3. Euclidean, Manhattan and Minkowski distances are commonly used.
4. Classification generally uses majority voting.
5. Regression generally uses averaging of neighbouring target values.
6. Weighted KNN gives greater importance to closer observations.
7. The selection of $K$ influences model complexity and predictive performance.
8. Feature scaling is important because KNN relies on distance calculations.
9. Cross-validation can be used to select suitable hyperparameters.
10. KNN is simple and flexible but can become computationally expensive and less effective in high-dimensional datasets.

### Important formulas

**Euclidean distance:**

$$
d(\mathbf{x}_i,\mathbf{x}_j)
=
\sqrt{
\sum_{r=1}^{p}
(x_{ir}-x_{jr})^2
}
$$

**Manhattan distance:**

$$
d(\mathbf{x}_i,\mathbf{x}_j)
=
\sum_{r=1}^{p}
|x_{ir}-x_{jr}|
$$

**Minkowski distance:**

$$
d(\mathbf{x}_i,\mathbf{x}_j)
=
\left(
\sum_{r=1}^{p}
|x_{ir}-x_{jr}|^q
\right)^{1/q}
$$

**KNN classification:**

$$
\hat{y}
=
\operatorname{mode}
\{y_i:i\in N_K(\mathbf{x}_{new})\}
$$

**KNN regression:**

$$
\hat{y}
=
\frac{1}{K}
\sum_{i\in N_K(\mathbf{x}_{new})}y_i
$$

**Standardization:**

$$
z=\frac{x-\mu}{\sigma}
$$

**Min-Max normalization:**

$$
x'=
\frac{x-x_{\min}}
{x_{\max}-x_{\min}}
$$

## 15. Exercises

### Part A: Multiple-Choice Questions

**1. K-Nearest Neighbours is primarily classified as which type of learning algorithm?**

(a) Unsupervised learning

(b) Supervised learning

(c) Reinforcement learning

(d) Deep learning

**2. Which distance measure calculates the straight-line distance between two observations?**

(a) Manhattan distance

(b) Euclidean distance

(c) Hamming distance

(d) Cosine similarity

**3. What happens when the value of $K$ is extremely small?**

(a) The model always underfits.

(b) The model becomes insensitive to noise.

(c) The model may become sensitive to noise and overfit.

(d) The model does not require training data.

**4. Which technique is commonly used to bring numerical features to comparable scales?**

(a) Encoding

(b) Feature scaling

(c) Data duplication

(d) Data aggregation

**5. In KNN classification, the predicted class is generally determined using:**

(a) Regression coefficients

(b) Majority voting

(c) Gradient descent

(d) Principal components

### Part B: Conceptual Questions

1. Define K-Nearest Neighbours. Explain its working principle.
2. Explain the difference between instance-based learning and model-based learning.
3. Differentiate between Euclidean distance and Manhattan distance.
4. Explain the role of $K$ in KNN classification.
5. What is the bias-variance trade-off in KNN?
6. Explain distance-weighted KNN.
7. Why is feature scaling important in KNN?
8. Explain the curse of dimensionality.
9. Discuss the advantages and limitations of KNN.
10. Explain the applications of KNN in financial services.

### Part C: Numerical Problems

**1. Euclidean distance**

Calculate the Euclidean distance between the following observations:

$$
A=(3,4), \qquad B=(6,8)
$$

**2. Manhattan distance**

Calculate the Manhattan distance between:

$$
A=(2,5), \qquad B=(7,9)
$$

**3. Minkowski distance**

Calculate the Minkowski distance of order $q=3$ between:

$$
A=(1,2), \qquad B=(4,6)
$$

**4. KNN classification**

A new observation has the following three nearest neighbours:

| Neighbour | Distance | Class |
|:---:|---:|:---:|
| 1 | 1.0 | A |
| 2 | 1.5 | B |
| 3 | 2.0 | A |

Using $K=3$, determine the predicted class using majority voting.

**5. Weighted KNN**

Consider the following observations:

| Neighbour | Distance | Class |
|:---:|---:|:---:|
| 1 | 1 | A |
| 2 | 2 | B |
| 3 | 4 | B |

Using the weight function $w_i=1/d_i$, determine the predicted class using weighted voting.

**6. KNN regression**

The target values of the three nearest neighbours are:

$$
y_1=30,\qquad y_2=40,\qquad y_3=50
$$

Calculate the predicted value using ordinary KNN regression with $K=3$.

**7. Standardization**

A variable has a mean of $50$ and a standard deviation of $10$.

Calculate the standardized value of an observation equal to $70$.

**8. Min-Max normalization**

The minimum and maximum values of a variable are $10$ and $90$, respectively.

Calculate the normalized value of an observation equal to $50$ using Min-Max normalization.

### Part D: Python Programming Exercises

1. Write a Python program to calculate Euclidean distance between two observations without using a predefined distance function.
2. Write a Python program to calculate Manhattan distance between two observations.
3. Implement KNN classification from scratch using NumPy.
4. Implement KNN classification using Scikit-learn.
5. Compare the classification performance of KNN for $K=1,3,5,7,9$.
6. Implement KNN regression using Scikit-learn.
7. Compare KNN classification using standardization and Min-Max normalization.
8. Plot the validation accuracy for different values of $K$.
9. Compare uniform and distance-weighted KNN classification.
10. Investigate the effect of increasing the number of predictor variables on KNN performance.
