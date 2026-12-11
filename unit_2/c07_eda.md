# Chapter 7: Exploratory Data Analysis (EDA)

## 7.1 Why Is Exploratory Data Analysis Necessary?

Before building a statistical or machine-learning model, a researcher must understand the data. A dataset may contain missing observations, unusual values, repeated records, variables measured on different scales, or relationships that are not immediately obvious.

Consider a semiconductor manufacturing process. Sensors and process measurement points record several measurements for each production entity. The final quality inspection classifies the entity as either **Pass** or **Fail**. Before attempting to predict this outcome, an analyst should investigate questions such as:

- How many production entities are recorded?
- How many sensor measurements are available?
- Are measurements missing?
- Are some sensor variables constant?
- Are the Pass and Fail classes equally represented?
- Do sensor measurements show unusual distributions?
- Are some sensor variables strongly related to one another?
- Do the distributions of selected measurements differ between Pass and Fail observations?

Exploratory Data Analysis (EDA) provides a systematic way to investigate these questions. It combines numerical summaries, tables and visualisations to understand the structure, quality and important patterns in a dataset.

In this chapter, the first practical investigation uses the **SECOM semiconductor manufacturing dataset**, which has a binary Pass/Fail outcome. This is the starting point for a three-dataset sequence: **SECOM** for binary classification, **PTST (Polar Topological Structure Toolkit and Database)** for multiclass classification, and **NaNbO₃ — Strain-induced lead-free morphotropic phase boundary** for regression. The same EDA framework will be applied to the latter two datasets in subsequent practical work.

## 7.2 Meaning of Exploratory Data Analysis

Exploratory Data Analysis is the process of examining, summarising and visualising data to understand its main characteristics, identify data-quality issues, discover patterns and generate questions for further statistical analysis or modelling.

EDA is called *exploratory* because the analyst investigates the data without assuming in advance that every expected pattern, relationship or distribution will be present.

EDA does not consist only of plotting graphs. It includes:

1. Understanding the context and objective of the study.
2. Inspecting the structure and dimensions of the dataset.
3. Identifying variable types.
4. Checking data quality.
5. Summarising individual variables.
6. Studying relationships between variables.
7. Investigating patterns involving several variables.
8. Recording findings and deciding what further analysis is appropriate.

### 6.2.1 Objectives of EDA

The main objectives of EDA are:

**1. Understand the dataset**

Determine the number of observations, variables, variable names, data types and general structure.

**2. Assess data quality**

Identify missing values, duplicate records, invalid entries, constant variables and unusual observations.

**3. Understand distributions**

Study the centre, spread, shape and possible outliers of numerical variables. For categorical variables, examine category frequencies and proportions.

**4. Examine relationships**

Investigate whether two or more variables vary together and whether patterns differ across groups.

**5. Identify unusual patterns**

Detect skewness, clusters, gaps, extreme values, possible measurement problems and unexpected patterns.

**6. Guide data preparation**

Decide whether missing-value treatment, transformations, scaling, encoding or feature removal may be required later.

**7. Support modelling decisions**

Understand class imbalance, possible predictors, redundancy and data limitations before selecting a modelling strategy.

**8. Communicate findings**

Present important observations through clear tables, plots and explanations.

## 7.3 Importance of EDA Before Modelling

A model is only as useful as the data and assumptions on which it is based. Starting model development without examining the data can lead to misleading conclusions.

Consider the SECOM dataset. Suppose an analyst trains a classifier without first examining the target distribution. Because failures are much less frequent than passes, a classifier that predicts every observation as Pass may achieve high overall accuracy while failing to identify defective production entities.

EDA can reveal this problem before modelling begins.

The following table summarises why EDA is important.

| Issue discovered during EDA | Why it matters before modelling |
|---|---|
| Missing values | Many algorithms cannot directly process missing observations |
| Duplicate records | Repeated observations can distort summaries and model evaluation |
| Constant features | Variables with no variation generally provide no information for distinguishing observations |
| Class imbalance | Accuracy alone may give a misleading picture of classification performance |
| Extreme values | Unusual values may represent errors, rare events or valid process behaviour |
| Strongly related features | Redundant variables may affect interpretation and some modelling procedures |
| Different measurement scales | Some algorithms may require feature scaling |
| Incorrect data types | Numerical values stored as text may not be analysed correctly |
| Data leakage | Information unavailable at prediction time can produce unrealistically optimistic results |

EDA does not automatically solve these problems. It helps the analyst identify them, understand their possible causes and select suitable next steps.

**Important distinction:** EDA is not the same as data cleaning or model development. EDA investigates the data and provides evidence for decisions. Cleaning and preprocessing are subsequent actions that should be justified by the findings.

## 7.4 Dataset Structure and Dimensions

A dataset is commonly represented as a rectangular table.

- Each **row** represents an observation or record.
- Each **column** represents a variable or attribute.
- Each cell contains the value of one variable for one observation.

For example, a small manufacturing dataset may look like this:

| Production ID | Sensor A | Sensor B | Sensor C | Quality |
|---|---:|---:|---:|---|
| P001 | 12.4 | 0.85 | 101 | Pass |
| P002 | 13.1 | 0.91 | 98 | Fail |
| P003 | 11.8 | 0.79 | 105 | Pass |
| P004 | 12.7 | 0.88 | 103 | Pass |

Here:

- Rows represent production entities.
- Sensor A, Sensor B and Sensor C are explanatory variables.
- Quality is the outcome variable.

### 6.4.1 Observations and Variables

An observation is one recorded case or unit of analysis. A variable is a characteristic measured or recorded for each observation.

In the example above, P001 is one observation. Sensor A is one variable.

The number of rows indicates the number of observations, while the number of columns indicates the number of variables.

### 6.4.2 Dataset Dimensions

If a dataset contains $n$ observations and $p$ variables, its dimensions are represented by

$$
n\times p.
$$

For example, a dataset with 100 observations and 8 variables has dimensions

$$
100\times 8.
$$

The notation $n$ and $p$ is commonly used in statistics and machine learning:

- $n$ = number of observations.
- $p$ = number of variables or features.

The target variable may be counted separately from the predictor variables. Therefore, always state whether the reported number of features includes or excludes the target.

### 6.4.3 Inspecting Dataset Structure with Python

The `pandas` library is widely used for loading and inspecting tabular datasets.

```python
import pandas as pd

# Create a small example dataset
data = {
    "Sensor_A": [12.4, 13.1, 11.8, 12.7],
    "Sensor_B": [0.85, 0.91, 0.79, 0.88],
    "Sensor_C": [101, 98, 105, 103],
    "Quality": ["Pass", "Fail", "Pass", "Pass"]
}

df = pd.DataFrame(data)

# Display the dataset
print(df)

# Number of rows and columns
print("Dimensions:", df.shape)

# Number of observations
print("Rows:", df.shape[0])

# Number of variables
print("Columns:", df.shape[1])

# Column names
print("Column names:", df.columns.tolist())

# Data types
print(df.dtypes)

# First five rows
print(df.head())
```

The code above uses a small illustrative table only to explain the structure of a DataFrame. The practical analysis in the remaining sections uses the real SECOM dataset.

## 7.5 Dataset Used in This Chapter: SECOM

### 6.5.1 Background

The SECOM dataset contains measurements collected from a semiconductor manufacturing process. Modern semiconductor production processes are monitored using signals from sensors and process measurement points. These measurements may contain useful information, irrelevant information and noise.

The dataset is associated with a final Pass/Fail quality outcome. It can be used to investigate the relationship between manufacturing measurements and product quality.

The dataset was contributed by Michael McCann and Adrian Johnston to the UCI Machine Learning Repository.

### 6.5.2 Dataset Characteristics

The UCI repository describes SECOM as a multivariate semiconductor manufacturing dataset with 1,567 observations, missing values and a Pass/Fail classification outcome.

An important data-structure detail must be understood before analysis:

- The sensor matrix in `secom.data` has 1,567 rows and **590 sensor columns**.
- The separate `secom_labels.data` file contains the corresponding outcome labels and timestamps.
- The UCI catalogue reports 591 attributes in its overall dataset description. In practical loading, the 590 sensor measurements and the separate outcome information should be described separately rather than silently treating the target as a sensor column.

The class labels are:
- `-1` = Pass
- `1` = Fail

The dataset contains 1,463 Pass observations and 104 Fail observations.

| Characteristic | Description |
|---|---|
| Dataset name | SECOM |
| Application area | Semiconductor manufacturing |
| Number of observations | 1,567 |
| Sensor variables in the feature matrix | 590 |
| Target | Pass / Fail |
| Pass observations | 1,463 |
| Fail observations | 104 |
| Missing values | Present |
| Variable characteristics | Real-valued sensor measurements |
| Main analytical task | Binary classification |

The target class is highly imbalanced. The failure proportion is

$$
\text{Fail proportion}
=\frac{104}{1567}\times 100
\approx 6.64\%.
$$

The pass proportion is

$$
\text{Pass proportion}
=\frac{1463}{1567}\times 100
\approx 93.36\%.
$$

These percentages are important for interpreting the dataset. They do not mean that the dataset is unsuitable; rather, they indicate that class distribution must be considered carefully.

### 6.5.3 Downloading and Loading SECOM

The UCI Machine Learning Repository provides the dataset and documentation. One convenient method of retrieving it in Python is the `ucimlrepo` package.

Install the package if it is not already available:

```bash
pip install ucimlrepo
```

Load the dataset:

```python
from ucimlrepo import fetch_ucirepo

# Fetch the SECOM dataset from UCI
secom = fetch_ucirepo(id=179)

# Separate sensor measurements and target information
X = secom.data.features
y = secom.data.targets

# Display the first observations
print(X.head())
print(y.head())

# Inspect dimensions
print("Sensor matrix shape:", X.shape)
print("Target shape:", y.shape)
```

The expected sensor matrix dimensions are

$$
1567\times 590.
$$

The target contains 1,567 corresponding labels. The package returns the dataset through its feature and target objects; inspect the returned columns rather than assuming that every version of a loading interface names them identically.

### 6.5.4 Preparing a Working DataFrame

For exploratory analysis, it is convenient to combine the sensor measurements and target into one DataFrame.

```python
import pandas as pd

# Copy the sensor measurements
df = X.copy()

# Inspect the target columns before selecting the target
print(y.head())
print(y.columns)

# Add the target values to the working DataFrame
target_column = y.columns[0]
df["Target"] = y[target_column].to_numpy()

print(df.shape)
print(df.head())
```

The target labels are originally coded as `-1` and `1`. For easier interpretation, create a descriptive target column:

```python
df["Quality"] = df["Target"].map({
    -1: "Pass",
     1: "Fail"
})

print(df[["Target", "Quality"]].head())
```

The original numeric target is retained so that the original coding is not lost.

**Data integrity check:** Before proceeding, verify that the number of sensor rows equals the number of target labels and that the target contains only the expected values.

```python
assert len(X) == len(y)
assert set(y[target_column].dropna().unique()).issubset({-1, 1})

print("Feature and target row counts match.")
print("Observed target values:", sorted(y[target_column].dropna().unique()))
```

## 7.6 Types of Data

Understanding variable types is necessary because different types of variables require different summaries and visualisations.

Broadly, data can be classified into qualitative (categorical) and quantitative (numerical) data.

### 6.6.1 Qualitative or Categorical Data

Categorical data represents groups, labels or categories.

Examples include:
- Product quality: Pass or Fail.
- Material type: Ceramic, polymer or metal.
- Academic programme: Statistics, Mathematics or Physics.
- Manufacturing shift: Morning, afternoon or night.

Categorical variables are commonly divided into nominal and ordinal variables.

**Nominal data**

Nominal categories have no natural order.

Examples:
- Semiconductor product type.
- Material category.
- Manufacturing location.

**Ordinal data**

Ordinal categories have a meaningful order, but the difference between consecutive categories is not necessarily equal.

Examples:
- Low, medium and high defect severity.
- Poor, satisfactory and excellent quality ratings.
- Small, medium and large product categories.

### 6.6.2 Quantitative or Numerical Data

Numerical data represents quantities that can be counted or measured.

**Discrete data**

Discrete data generally takes countable values, often whole numbers.

Examples:
- Number of defects.
- Number of failed components.
- Number of process interruptions.

**Continuous data**

Continuous data can take any value within a measurement interval, subject to the precision of the measuring instrument.

Examples:
- Temperature.
- Voltage.
- Pressure.
- Thickness.
- Electric field.
- Sensor measurements.

### 6.6.3 Data Types in Python and pandas

A variable's statistical type and its computer storage type are related but not identical.

For example, a category may be stored as text (`object` or `string`) or as an integer code (`int64`). An integer code does not automatically make a variable quantitative.

Common pandas data types include:

| pandas dtype | Typical interpretation |
|---|---|
| `int64` | Integer-valued data |
| `float64` | Floating-point numerical data |
| `object` | Often text or mixed values |
| `string` | Text data |
| `bool` | True/False values |
| `category` | Categorical data |
| `datetime64[ns]` | Date and time data |

Inspect the data types:

```python
print(df.dtypes)
```

Obtain a summary of numerical and non-numerical columns:

```python
print(df.info())
```

**Important:** Data types should be interpreted in the context of the study. A numeric identifier or encoded category should not automatically be analysed as a continuous measurement.

## 7.7 Data Quality Assessment

Data quality assessment is the systematic examination of a dataset to identify issues that may affect interpretation and later analysis.

Important aspects include:
1. Missing values.
2. Duplicate observations.
3. Constant or near-constant variables.
4. Invalid or inconsistent values.
5. Unusual observations and possible outliers.
6. Incorrect data types.
7. Inconsistent target labels.

### 6.7.1 Checking Missing Values

A missing value indicates that a measurement or record is unavailable.

Missing values may occur because:
- A sensor failed to record a measurement.
- A measurement was not applicable.
- Data transmission was interrupted.
- A record was lost during collection or storage.
- A value was not entered.

In pandas, missing numerical values are often represented by `NaN`.

Count missing values in each column:

```python
missing_count = df.isna().sum()

print(missing_count)
```

Calculate the percentage of missing values in each column:

```python
missing_percent = (df.isna().mean() * 100).round(2)

missing_summary = pd.DataFrame({
    "Missing_Count": missing_count,
    "Missing_Percent": missing_percent
})

print(missing_summary.sort_values(
    "Missing_Percent",
    ascending=False
).head(20))
```

Calculate the total number of missing cells:

```python
total_missing = df.isna().sum().sum()
print("Total missing cells:", total_missing)
```

Calculate the overall percentage of missing cells:

```python
total_cells = df.shape[0] * df.shape[1]
overall_missing_percent = total_missing / total_cells * 100

print("Overall missing percentage:",
      round(overall_missing_percent, 2))
```

**Interpretation:** Missingness should be examined column by column as well as across the complete dataset. A small overall missing percentage can hide a variable with a very large proportion of missing observations.

Do not immediately replace all missing values with zero. Zero may be a valid measurement and may have a different scientific meaning from an unrecorded value.

### 6.7.2 Checking Duplicate Records

A duplicate record is a repeated row. Duplicates may arise from repeated data entry, data merging or record-processing errors.

Count duplicate rows:

```python
duplicate_count = df.duplicated().sum()

print("Number of duplicate rows:", duplicate_count)
```

Display duplicate rows:

```python
duplicates = df[df.duplicated(keep=False)]

print(duplicates.head())
```

A duplicate should not be deleted automatically. The analyst must first determine whether it represents an accidental repetition or a legitimate repeated measurement.

### 6.7.3 Checking Constant Variables

A constant variable has the same value for every non-missing observation. Such a variable has zero variance and cannot distinguish between observations.

The number of unique values in each column can be calculated using:

```python
unique_counts = df.nunique(dropna=True)

print(unique_counts)
```

Identify columns with only one observed value:

```python
constant_columns = unique_counts[
    unique_counts <= 1
].index.tolist()

print("Constant columns:", constant_columns)
```

A variable with very few unique values is not necessarily useless. Its meaning and role must be considered before removing it.

### 6.7.4 Checking Numerical Summaries

The `describe()` method provides summary statistics for numerical variables.

```python
print(X.describe().T)
```

It commonly reports:
- Count of non-missing observations.
- Mean.
- Standard deviation.
- Minimum.
- First quartile.
- Median.
- Third quartile.
- Maximum.

These summaries can reveal suspicious values, large differences in scale, skewed distributions and possible outliers.

### 6.7.5 Checking Target Labels

For a classification dataset, the target variable must be inspected separately.

```python
print(df["Quality"].value_counts(dropna=False))
```

Calculate class percentages:

```python
class_percent = (
    df["Quality"].value_counts(normalize=True, dropna=False) * 100
).round(2)

print(class_percent)
```

The SECOM dataset contains many more Pass observations than Fail observations. This is called **class imbalance**.

Class imbalance is not a missing-data problem. It is a property of the distribution of the target variable.

## 7.8 Univariate Analysis

Univariate analysis is the examination of one variable at a time. Its purpose is to understand the distribution, centre, spread and unusual values of that variable.

The appropriate methods depend on whether the variable is numerical or categorical.

### 6.8.1 Univariate Analysis of Numerical Variables

For a numerical variable, common measures include:

**Mean**

The arithmetic mean is

$$
\bar x=\frac{1}{n}\sum_{i=1}^{n}x_i.
$$

**Median**

The median is the middle value after arranging observations in ascending order. It is less affected by extreme values than the mean.

**Mode**

The mode is the most frequently occurring value.

**Range**

The range is

$$
\text{Range}=x_{\max}-x_{\min}.
$$

**Variance**

The sample variance is

$$
s^2=\frac{1}{n-1}\sum_{i=1}^{n}(x_i-\bar x)^2.
$$

**Standard deviation**

The sample standard deviation is

$$
s=\sqrt{s^2}.
$$

**Interquartile range**

The interquartile range is

$$
IQR=Q_3-Q_1.
$$

It measures the spread of the middle 50% of observations.

### 6.8.2 Histogram

A histogram represents the frequency distribution of a numerical variable by grouping values into intervals called bins.

It helps identify:
- The shape of the distribution.
- Concentration of observations.
- Skewness.
- Multiple peaks.
- Gaps and possible unusual values.

Python example:

```python
import matplotlib.pyplot as plt

feature = X.columns[0]

plt.figure(figsize=(8, 5))
plt.hist(X[feature].dropna(), bins=30, edgecolor="black")
plt.xlabel(feature)
plt.ylabel("Frequency")
plt.title("Histogram of a SECOM Sensor Variable")
plt.tight_layout()
plt.show()
```

The code uses the first available sensor column for demonstration. The analyst should inspect the variable name and its distribution before interpreting the plot. A sensor column name alone does not establish the physical meaning of the measurement.

### 6.8.3 Box Plot

A box plot summarises a numerical distribution using the median, quartiles and potential outlying observations.

The lower and upper ends of the box represent $Q_1$ and $Q_3$. The line inside the box represents the median.

A common rule for flagging potential outliers is:

$$
\text{Lower fence}=Q_1-1.5(IQR)
$$

$$
\text{Upper fence}=Q_3+1.5(IQR).
$$

Observations outside these fences are often marked as potential outliers. They are not automatically errors and should be investigated in context.

```python
feature = X.columns[0]

plt.figure(figsize=(8, 4))
plt.boxplot(X[feature].dropna(), vert=False)
plt.xlabel(feature)
plt.title("Box Plot of a SECOM Sensor Variable")
plt.tight_layout()
plt.show()
```

### 6.8.4 Univariate Analysis of Categorical Variables

For a categorical variable, examine the frequency and percentage of each category.

For the SECOM target:

```python
class_counts = df["Quality"].value_counts()

print(class_counts)
```

A bar chart can display the class frequencies:

```python
class_counts.plot(
    kind="bar",
    figsize=(6, 4),
    edgecolor="black"
)

plt.xlabel("Quality Class")
plt.ylabel("Number of Observations")
plt.title("SECOM Pass/Fail Class Distribution")
plt.xticks(rotation=0)
plt.tight_layout()
plt.show()
```

The bar chart makes the imbalance between Pass and Fail observations visible.

## 7.9 Bivariate Analysis

Bivariate analysis examines two variables at a time. It helps investigate whether two variables are associated and how their values vary together.

The appropriate method depends on the types of the two variables.

| Variable combination | Suitable methods |
|---|---|
| Numerical and numerical | Scatter plot, correlation |
| Numerical and categorical | Grouped summaries, box plots |
| Categorical and categorical | Contingency table, grouped bar chart |

### 6.9.1 Numerical versus Numerical

A scatter plot displays paired observations of two numerical variables.

It can help identify:
- Positive association.
- Negative association.
- No obvious association.
- Nonlinear patterns.
- Clusters.
- Potentially unusual observations.

```python
feature_1 = X.columns[0]
feature_2 = X.columns[1]

plot_data = X[[feature_1, feature_2]].dropna()

plt.figure(figsize=(7, 5))
plt.scatter(
    plot_data[feature_1],
    plot_data[feature_2],
    alpha=0.6
)

plt.xlabel(feature_1)
plt.ylabel(feature_2)
plt.title("Relationship Between Two SECOM Sensor Variables")
plt.tight_layout()
plt.show()
```

A scatter plot reveals association, not causation. A visible relationship does not establish that one sensor measurement causes changes in another.

### 6.9.2 Correlation

Correlation measures the strength and direction of a linear relationship between two numerical variables.

The Pearson correlation coefficient is

$$
r=
\frac{
\sum_{i=1}^{n}(x_i-\bar x)(y_i-\bar y)
}{
\sqrt{
\sum_{i=1}^{n}(x_i-\bar x)^2
\sum_{i=1}^{n}(y_i-\bar y)^2
}
}.
$$

Its value lies between $-1$ and $+1$.

- $r=+1$: perfect positive linear relationship.
- $r=-1$: perfect negative linear relationship.
- $r=0$: no linear correlation.

A correlation close to zero does not necessarily imply that two variables are independent. They may have a nonlinear relationship.

Calculate the correlation between two selected sensor variables:

```python
correlation = X[[feature_1, feature_2]].corr()

print(correlation)
```

### 6.9.3 Numerical versus Categorical

For SECOM, the sensor variables are numerical and the quality outcome is categorical.

A box plot can compare a sensor measurement across Pass and Fail groups.

```python
feature = X.columns[0]

plot_df = df[[feature, "Quality"]].dropna()

groups = [
    plot_df.loc[
        plot_df["Quality"] == category,
        feature
    ].values
    for category in ["Pass", "Fail"]
]

plt.figure(figsize=(7, 5))
plt.boxplot(groups, tick_labels=["Pass", "Fail"])
plt.xlabel("Quality")
plt.ylabel(feature)
plt.title("Sensor Measurement by Quality Class")
plt.tight_layout()
plt.show()
```

The plot can help identify whether the selected sensor variable has different distributions across the two outcome classes.

A difference in group distributions does not by itself establish predictive usefulness. The finding must be investigated further and evaluated using appropriate statistical or modelling methods.

### 6.9.4 Categorical versus Categorical

When both variables are categorical, a contingency table can summarise their joint frequencies.

For example, suppose a manufacturing dataset also contains a categorical production shift variable. A contingency table can compare Pass/Fail counts across shifts.

```python
# Example structure when a categorical Shift column is available
# contingency = pd.crosstab(df["Shift"], df["Quality"])
# print(contingency)
```

The example is conditional: the standard SECOM sensor matrix does not itself provide a documented production-shift variable. Do not assume that a variable exists unless it is present in the loaded data and its meaning is documented.

## 7.10 Multivariate Analysis

Multivariate analysis examines three or more variables together. It helps the analyst understand relationships and patterns that may not be visible when variables are considered separately.

In a high-dimensional dataset such as SECOM, multivariate analysis is especially important because many sensor variables are recorded for each production entity.

Common exploratory techniques include:
- Correlation matrices.
- Correlation heatmaps.
- Pairwise plots for a small number of selected variables.
- Grouped summaries involving several variables.
- Principal Component Analysis (PCA) as an exploratory dimension-reduction technique.

### 6.10.1 Correlation Matrix

A correlation matrix contains pairwise correlation coefficients for a set of numerical variables.

For $p$ variables, the matrix has $p$ rows and $p$ columns.

The diagonal elements are equal to 1 because each variable has perfect correlation with itself.

```python
selected_features = X.columns[:8]

corr_matrix = X[selected_features].corr()

print(corr_matrix)
```

### 6.10.2 Correlation Heatmap

A heatmap uses colour to represent the values in a matrix.

```python
import seaborn as sns

plt.figure(figsize=(10, 8))

sns.heatmap(
    corr_matrix,
    annot=True,
    cmap="coolwarm",
    center=0,
    fmt=".2f"
)

plt.title("Correlation Heatmap of Selected SECOM Variables")
plt.tight_layout()
plt.show()
```

For a dataset with hundreds of sensor variables, displaying the entire correlation matrix may be difficult to interpret. Begin with a small, clearly identified subset and expand the analysis only when needed.

### 6.10.3 Pairwise Relationships

A pair plot displays pairwise relationships among a small set of numerical variables. It can help identify clusters, correlations and unusual patterns.

```python
selected_data = X[selected_features].copy()

sns.pairplot(selected_data.dropna())
plt.show()
```

A pair plot can become crowded when too many variables are included. It is therefore more suitable for a small set of selected variables.

### 6.10.4 Principal Component Analysis as an Exploratory Tool

Principal Component Analysis (PCA) is a technique that transforms a set of potentially correlated numerical variables into a smaller set of uncorrelated variables called principal components.

The first principal component captures the largest possible variance among all linear combinations of the original variables. Each subsequent component captures the largest remaining variance subject to being orthogonal to the previous components.

PCA may help explore high-dimensional sensor data, but it requires careful preparation. Missing values must be addressed, and variables measured on different scales may need standardisation. The transformation should be fitted using training data only if it is later used in a predictive modelling pipeline.

PCA is introduced here as an exploratory technique; a full mathematical treatment can be developed in a later topic if required by the syllabus.

## 7.11 EDA Workflow

An EDA workflow is a systematic sequence of activities used to understand a dataset.

The following workflow will be used for the SECOM binary classification example.

### Step 1: Understand the problem

Understand the manufacturing context and the meaning of the Pass/Fail target.

Questions:
- What does one row represent?
- What is being measured?
- What does Pass mean?
- What does Fail mean?
- What is the purpose of the analysis?

### Step 2: Load the data

Load the sensor matrix and target labels. Preserve the original target coding and inspect the data-loading output.

### Step 3: Inspect structure and dimensions

Check:
- Number of rows.
- Number of sensor columns.
- Target dimensions.
- Column names.
- Data types.
- First and last observations.

### Step 4: Assess data quality

Check:
- Missing values.
- Duplicate observations.
- Constant variables.
- Invalid or unexpected values.
- Target-label consistency.

### Step 5: Analyse individual variables

Use descriptive statistics, histograms, box plots and frequency tables to understand individual variables.

### Step 6: Analyse relationships between variables

Use scatter plots, correlation coefficients, grouped summaries and box plots to investigate relationships.

### Step 7: Explore several variables together

Use correlation matrices, heatmaps and selected pair plots. For high-dimensional data, work with a manageable and clearly documented subset.

### Step 8: Record findings

Summarise important observations, data limitations and possible next steps.

### Step 9: Plan subsequent preparation

Decide whether missing-value treatment, feature removal, transformation, scaling or other preparation is justified. Do not perform these operations automatically without considering the data and the analytical objective.

### Step 10: Preserve a reproducible workflow

Keep the analysis code, data-source information, decisions and generated plots organised so that the analysis can be repeated.

## 7.12 A Compact Initial EDA Script for SECOM

The following script brings together the initial inspection steps. It is not a complete replacement for the detailed analysis in the preceding sections; it provides a reproducible starting point.

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from ucimlrepo import fetch_ucirepo

# 1. Load dataset
secom = fetch_ucirepo(id=179)

X = secom.data.features.copy()
y = secom.data.targets.copy()

# 2. Validate dimensions
print("Sensor matrix:", X.shape)
print("Target matrix:", y.shape)

assert len(X) == len(y)

# 3. Combine features and target
target_column = y.columns[0]

df = X.copy()
df["Target"] = y[target_column].to_numpy()
df["Quality"] = df["Target"].map({
    -1: "Pass",
     1: "Fail"
})

# 4. Inspect structure
print(df.head())
print(df.info())
print(df.describe().T)

# 5. Check data quality
print("Duplicate rows:", df.duplicated().sum())

missing_summary = pd.DataFrame({
    "Missing_Count": df.isna().sum(),
    "Missing_Percent": (df.isna().mean() * 100).round(2)
})

print(missing_summary.sort_values(
    "Missing_Percent",
    ascending=False
).head(20))

# 6. Check target distribution
print(df["Quality"].value_counts())
print(df["Quality"].value_counts(normalize=True) * 100)

# 7. Plot target distribution
sns.countplot(data=df, x="Quality")
plt.title("SECOM Pass/Fail Distribution")
plt.tight_layout()
plt.show()

# 8. Plot one sensor distribution
feature = X.columns[0]

sns.histplot(X[feature].dropna(), bins=30, kde=True)
plt.title(f"Distribution of {feature}")
plt.tight_layout()
plt.show()

# 9. Plot one sensor against quality
plot_df = df[[feature, "Quality"]].dropna()

sns.boxplot(data=plot_df, x="Quality", y=feature)
plt.title(f"{feature} by Quality Class")
plt.tight_layout()
plt.show()
```

The script intentionally does not impute missing values, remove observations, delete features or balance the classes. Those decisions should follow a documented investigation.

## 7.13 Important Precautions During EDA

1. **Do not treat missing values as zero.** Zero may be a valid measurement.
2. **Do not remove outliers automatically.** Investigate whether they are errors or meaningful extreme observations.
3. **Do not remove constant features without checking the context.** Confirm that the feature is genuinely constant and understand whether it is useful for the study.
4. **Do not interpret encoded categories as continuous measurements.** Understand what the values represent.
5. **Do not rely only on accuracy when classes are imbalanced.** Inspect the target distribution and consider appropriate evaluation measures later.
6. **Do not assume correlation implies causation.** Correlation describes association, not a causal mechanism.
7. **Do not use information from the test set to make preprocessing decisions.** In predictive modelling, transformations and feature-selection decisions must be learned from training data and then applied to validation or test data.
8. **Do not assume sensor column names reveal physical meaning.** Consult the dataset documentation before assigning scientific interpretations.
9. **Do not silently discard timestamps or identifiers.** Determine whether they have a role in ordering, grouping or data validation.
10. **Record every important decision.** A reproducible EDA process should explain what was checked and why.

## 7.14 Summary

Exploratory Data Analysis is an essential stage of statistical investigation and machine-learning preparation. It helps researchers understand the dataset, assess its quality, study distributions and investigate relationships among variables.

The main components covered in this chapter are:

- Meaning and objectives of EDA.
- Importance of EDA before modelling.
- Dataset structure and dimensions.
- Qualitative and quantitative data types.
- Data-quality assessment.
- Univariate analysis.
- Bivariate analysis.
- Multivariate analysis.
- A systematic EDA workflow.

The SECOM dataset provides a practical binary classification example involving semiconductor manufacturing measurements and a Pass/Fail outcome. It contains missing values and an imbalanced target distribution, making it useful for demonstrating why careful data investigation is necessary before modelling.

The same EDA framework will subsequently be applied to the PTST multiclass classification dataset and the NaNbO₃ regression dataset.

## 7.15 Review Questions

1. Define Exploratory Data Analysis.
2. State the main objectives of EDA.
3. Explain why EDA should be performed before model development.
4. What is an observation? What is a variable?
5. Explain the meaning of dataset dimensions $n\times p$.
6. Distinguish between nominal and ordinal data.
7. Distinguish between discrete and continuous numerical data.
8. What are missing values? Give four possible reasons for their occurrence.
9. Explain how duplicate records and constant variables can be identified using pandas.
10. Define univariate analysis and describe two suitable graphical methods.
11. What is bivariate analysis? Explain the use of a scatter plot.
12. Define Pearson's correlation coefficient and state its range.
13. What is a correlation matrix?
14. Explain how a box plot can be used to compare a numerical variable across Pass and Fail groups.
15. What is class imbalance? Why is it important in the SECOM dataset?
16. List the main stages of an EDA workflow.
17. Why should outliers not be removed automatically?
18. Distinguish between EDA and data preprocessing.

## 7.16 Practical Exercises

**Exercise 1: Dataset inspection**

Load the SECOM dataset and report:
1. Number of observations.
2. Number of sensor variables.
3. Dimensions of the target.
4. First five observations.
5. Data types of the variables.

**Exercise 2: Target distribution**

Calculate the number and percentage of Pass and Fail observations. Display the result using a frequency table and bar chart. Explain whether the target is balanced.

**Exercise 3: Missing-value investigation**

Calculate the number and percentage of missing values for every sensor variable. Identify the five variables with the highest missing-value percentages. Do not replace missing values in this exercise.

**Exercise 4: Numerical summaries**

Calculate the mean, median, standard deviation, minimum and maximum for five selected sensor variables. Compare the summaries and comment on differences in scale and distribution.

**Exercise 5: Univariate visualisation**

Draw a histogram and box plot for three selected sensor variables. Describe their distributions and identify any potential unusual observations.

**Exercise 6: Bivariate analysis**

Select two sensor variables and draw a scatter plot. Calculate their Pearson correlation coefficient and interpret the direction and strength of the linear association.

**Exercise 7: Sensor measurement and quality**

Select one sensor variable and compare its distribution between Pass and Fail observations using side-by-side box plots. Explain what the plot suggests and what it does not establish.

**Exercise 8: Multivariate analysis**

Select eight sensor variables. Calculate their correlation matrix and display it using a heatmap. Identify pairs with relatively high positive or negative correlations.

**Exercise 9: EDA report**

Prepare a short report containing:
1. Dataset description.
2. Dataset dimensions.
3. Target distribution.
4. Data-quality findings.
5. Univariate findings.
6. Bivariate findings.
7. Multivariate findings.
8. Limitations and recommended next steps.

## 7.17 References and Dataset Source

1. McCann, M. and Johnston, A. (2008). *SECOM*. UCI Machine Learning Repository. DOI: [10.24432/C54305](https://doi.org/10.24432/C54305).
2. McKinney, W. (2022). *Python for Data Analysis* (3rd ed.). O'Reilly Media.
3. VanderPlas, J. (2016). *Python Data Science Handbook*. O'Reilly Media.
4. pandas documentation: https://pandas.pydata.org/docs/
5. Matplotlib documentation: https://matplotlib.org/stable/
6. Seaborn documentation: https://seaborn.pydata.org/
7. UCI Machine Learning Repository: https://archive.ics.uci.edu/
