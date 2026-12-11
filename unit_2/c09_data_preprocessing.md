# Chapter 9 — Data Preprocessing

## 9.1 Introduction to Data Preprocessing

### 9.1.1 Meaning

Data preprocessing is the process of examining, cleaning, organising and transforming raw data so that it becomes suitable for statistical analysis, visualisation or machine-learning tasks.

Data collected from experiments, sensors, surveys and industrial systems may contain missing observations, duplicate records, incorrect values, inconsistent formats and variables measured on very different scales. Directly analysing such data without checking its quality can lead to misleading conclusions.

For example, a semiconductor manufacturing dataset may contain measurements from many sensors. Some sensor readings may be missing, some may be unusually large, and different variables may have very different numerical ranges. Preprocessing helps identify these issues and prepares the data for reliable analysis.

### 9.1.2 Objectives

The main objectives of data preprocessing are to:

1. identify missing, duplicate, invalid and inconsistent data;
2. examine unusual observations and decide how they should be handled;
3. convert variables into suitable forms for analysis;
4. create useful variables from existing information;
5. improve data consistency and usability; and
6. prepare a documented, analysis-ready dataset.

### 9.1.3 General workflow

A practical preprocessing workflow is:

1. Load the dataset.
2. Inspect its dimensions, variable names and data types.
3. Check missing values and duplicate records.
4. Investigate invalid values and possible outliers.
5. Decide and apply suitable treatments.
6. Transform or encode variables where necessary.
7. Create relevant derived variables.
8. Validate the resulting dataset.
9. Save the processed data and document the decisions.

Preprocessing is not simply a sequence of automatic corrections. Each treatment should be selected after understanding the variable, the data-collection process and the purpose of the analysis.

### 9.1.4 Initial inspection using Python

```python
import pandas as pd

df = pd.read_csv("data.csv")

print("Shape:", df.shape)
print(df.head())
print(df.info())
print(df.describe(include="all"))
print("Duplicate rows:", df.duplicated().sum())
print("Missing values:\n", df.isnull().sum())
```

Here, `shape` gives the number of rows and columns, `info()` displays data types and non-missing counts, `describe()` provides summary statistics, and `isnull().sum()` counts missing values in each column.

---

## 9.2 Missing-Value Treatment

### 9.2.1 Meaning of missing values

A missing value occurs when the value of a variable is not recorded or is unavailable for an observation. Missing values may arise because of sensor failure, data-entry mistakes, non-response in surveys, communication errors or limitations in the measurement process.

In a pandas DataFrame, missing values are commonly represented by `NaN` or `None`.

### 9.2.2 Identification of missing values

```python
# Number of missing values in each column
print(df.isnull().sum())

# Percentage of missing values in each column
missing_percent = df.isnull().mean() * 100
print(missing_percent)

# Total number of missing cells
print(df.isnull().sum().sum())
```

The percentage of missing values in a variable is:

$$
\text{Missing percentage}
=
\frac{\text{Number of missing observations}}
{\text{Total observations}}\times 100
$$

For example, if 20 values are missing in a variable containing 200 observations:

$$
\text{Missing percentage}=\frac{20}{200}\times100=10\%
$$

### 9.2.3 Missing-value patterns

Missing values may occur:

- **Individually:** a small number of values are missing in otherwise complete records.
- **By variable:** one or more columns have substantial missingness.
- **By observation:** some rows have many missing values.
- **In groups or patterns:** missingness occurs together in particular variables or for particular groups of observations.

A simple visual inspection can help reveal patterns:

```python
import matplotlib.pyplot as plt

plt.figure(figsize=(10, 5))
plt.imshow(df.isnull(), aspect="auto", interpolation="none")
plt.xlabel("Variables")
plt.ylabel("Observations")
plt.title("Missing-value pattern")
plt.show()
```

### 9.2.4 Types of missing data: MCAR, MAR and MNAR

**Missing Completely At Random (MCAR):** The probability that a value is missing is unrelated to observed or unobserved data. For example, a random communication interruption causes a sensor reading to be lost, regardless of the reading or operating condition.

**Missing At Random (MAR):** Missingness is related to other observed variables, but not to the missing value itself after accounting for those observed variables. For example, a survey response may be more frequently missing among participants in a particular observed age group.

**Missing Not At Random (MNAR):** Missingness depends on the missing value itself or on an unobserved factor. For example, very high measurements may be more likely to be omitted because the instrument cannot record values beyond its operating range.

These categories describe the mechanism that produces missingness. They cannot always be identified from the observed dataset alone. Knowledge of the data-collection process is important.

### 9.2.5 Methods of handling missing values

#### A. Deletion methods

**Listwise deletion** removes every row containing at least one missing value.

```python
df_deleted = df.dropna()
```

Advantages:
- Simple to apply.
- Does not insert estimated values.

Limitations:
- Reduces sample size.
- Can waste substantial information.
- Can introduce bias when missingness is not completely random.

**Column deletion** removes a variable with excessive missingness when it is not essential and cannot be recovered reliably.

```python
df_reduced = df.drop(columns=["column_name"])
```

A column should not be removed solely because it has missing values. Its scientific importance and the reason for missingness must also be considered.

#### B. Mean imputation

A missing numerical value is replaced by the arithmetic mean of the observed values.

$$
\bar{x}=\frac{1}{n}\sum_{i=1}^{n}x_i
$$

Example: for observed values 4, 6, 8 and 10,

$$
\bar{x}=\frac{4+6+8+10}{4}=7
$$

A missing value is replaced by 7.

```python
df["sensor"] = df["sensor"].fillna(df["sensor"].mean())
```

Mean imputation is easy to apply but is sensitive to extreme values. It can reduce the observed variability and may distort relationships between variables.

#### C. Median imputation

The median is the middle value after arranging observations in ascending order. For an even number of observations, it is the average of the two middle values.

Example: for 3, 5, 7, 9 and 40, the median is 7.

```python
df["sensor"] = df["sensor"].fillna(df["sensor"].median())
```

Median imputation is more resistant to extreme values than mean imputation. It is often useful for skewed numerical distributions.

#### D. Mode imputation

The mode is the most frequently occurring value. It is commonly used for categorical variables.

Example: in the categories A, A, B, A, C, the mode is A.

```python
mode_value = df["category"].mode()[0]
df["category"] = df["category"].fillna(mode_value)
```

Mode imputation may increase the frequency of the most common category and reduce apparent category diversity.

### 9.2.6 Comparison of imputation methods

| Method | Common use | Main limitation |
|---|---|---|
| Mean | Numerical data without strong skew or extreme values | Sensitive to outliers; can reduce variance |
| Median | Skewed numerical data | Does not preserve the full distribution |
| Mode | Categorical data | Increases the frequency of the dominant category |
| Deletion | Small amount of missingness under suitable conditions | Reduces sample size and may cause bias |

**Important note — Imputation must be guided by context:** Mean, median and mode imputation are not universally correct choices. The appropriate treatment depends on the business or scientific context, the definition and meaning of the variable, how and why the value became missing, the variable's distribution, and the purpose of the analysis. For example, replacing a missing income value, a missing temperature reading and a missing product-category label may require very different decisions. A missing value may itself carry information, or may indicate a process failure; blindly replacing it can hide that information or create misleading results. Understand the variable and the data-collection process before choosing an imputation method.

No single method is best for every dataset. The choice depends on the variable, missingness mechanism, amount of missing data and purpose of the analysis.

### 9.2.7 Effect of imputation on statistical summaries

Imputation changes the dataset and may affect its mean, median, variance, standard deviation, distribution and correlation.

For example, replacing many missing values with the same mean value can make observations appear more concentrated around the centre and reduce the calculated variance. Therefore, statistical summaries should be compared before and after imputation.

```python
print("Before treatment:")
print(df["sensor"].describe())

df["sensor"] = df["sensor"].fillna(df["sensor"].median())

print("After treatment:")
print(df["sensor"].describe())
```

For predictive modelling, imputation values must be calculated using the training data only and then applied to validation or test data. Calculating them using the entire dataset can cause data leakage.

---

## 9.3 Outlier Treatment

### 9.3.1 Meaning of an outlier

An outlier is an observation that is unusually far from the majority of observations in a dataset or variable.

Outliers may arise because of:
- measurement or data-entry errors;
- instrument malfunction;
- unusual but genuine experimental conditions;
- natural variation; or
- rare events in the population.

An outlier is not automatically an error. In scientific and industrial data, an unusual measurement may represent an important event that should be investigated.

### 9.3.2 Identification using the interquartile range (IQR)

The interquartile range measures the spread of the middle 50% of observations.

$$
IQR=Q_3-Q_1
$$

where:
- \(Q_1\) is the first quartile, or 25th percentile;
- \(Q_3\) is the third quartile, or 75th percentile.

The conventional lower and upper fences are:

$$
\text{Lower fence}=Q_1-1.5(IQR)
$$

$$
\text{Upper fence}=Q_3+1.5(IQR)
$$

Observations below the lower fence or above the upper fence are flagged as potential outliers.

**Numerical example**

Suppose:

$$
Q_1=20,\qquad Q_3=40
$$

Then:

$$
IQR=40-20=20
$$

$$
\text{Lower fence}=20-1.5(20)=-10
$$

$$
\text{Upper fence}=40+1.5(20)=70
$$

Values below -10 or above 70 are flagged as potential outliers by this rule.

### 9.3.3 Boxplot-based identification

A boxplot displays the median, quartiles, interquartile range and potential outliers. The box extends from \(Q_1\) to \(Q_3\), and the line inside the box represents the median. Points beyond the whiskers are displayed individually.

```python
import matplotlib.pyplot as plt

plt.boxplot(df["sensor"].dropna())
plt.ylabel("Sensor measurement")
plt.title("Boxplot for outlier inspection")
plt.show()
```

A boxplot is a useful visual screening tool, but it does not explain why an observation is unusual.

### 9.3.4 Z-score method

The Z-score expresses how many standard deviations an observation is from the mean.

$$
z=\frac{x-\bar{x}}{s}
$$

where:
- $ x $ is an individual observation;
- $ \bar{x} $ is the sample mean;
- $ s $ is the sample standard deviation.

A common screening rule flags observations with:

$$
|z|>3
$$

**Numerical example**

Suppose the mean measurement is 50, the standard deviation is 5 and an observation is 68.

$$
z=\frac{68-50}{5}=3.6
$$

Since \(|3.6|>3\), the observation is flagged for investigation.

The threshold is a heuristic, not a universal rule. The Z-score method can be misleading for strongly skewed distributions and can be influenced by the outliers it is intended to detect.

```python
x = df["sensor"]
z_score = (x - x.mean()) / x.std()

potential_outliers = df[z_score.abs() > 3]
print(potential_outliers)
```

### 9.3.5 Verification and treatment of outliers

Before changing an unusual value, investigate:
1. whether the value was entered or recorded incorrectly;
2. whether the instrument was functioning correctly;
3. whether the value is physically or scientifically possible;
4. whether it is associated with a particular operating condition; and
5. whether it is important to the research question.

Possible decisions include:

- **Retain:** Keep a valid, genuine extreme observation.
- **Correct:** Correct a value when the original measurement or record establishes the correct value.
- **Remove:** Remove a confirmed error when it cannot be corrected, documenting the reason.
- **Capping (winsorisation):** Replace extreme values beyond selected limits with the corresponding boundary values.
- **Transformation:** Apply a suitable transformation to reduce skewness or the influence of extreme values.

Capping should not be used automatically. It changes the observed data and may hide scientifically meaningful extremes.

### 9.3.6 Simple IQR-based flagging in Python

```python
x = df["sensor"].dropna()

q1 = x.quantile(0.25)
q3 = x.quantile(0.75)
iqr = q3 - q1

lower = q1 - 1.5 * iqr
upper = q3 + 1.5 * iqr

outlier_mask = (df["sensor"] < lower) | (df["sensor"] > upper)

print("Lower fence:", lower)
print("Upper fence:", upper)
print("Potential outliers:", outlier_mask.sum())
```

This code identifies potential outliers; it does not automatically delete them.

---

## 9.4 Data Transformation

### 9.4.1 Meaning

Data transformation is the process of changing the scale, format or mathematical representation of a variable while retaining the information needed for analysis.

Different variables may have very different numerical ranges. For example, one sensor may produce values between 0 and 1, while another may produce values between 0 and 10,000. Some statistical and machine-learning methods are sensitive to such differences.

### 9.4.2 Min–max normalisation

Min–max normalisation rescales values to a specified interval, commonly [0, 1].

$$
x'=\frac{x-x_{\min}}{x_{\max}-x_{\min}}
$$

where:
- $ x $ is the original observation;
- $ x_{\min} $ is the minimum observed value;
- $ x_{\max} $ is the maximum observed value;
- $ x $ is the transformed value.

**Numerical example**

Suppose a variable ranges from 10 to 50 and an observation is 30.

$$
x'=\frac{30-10}{50-10}=\frac{20}{40}=0.5
$$

The transformed value is 0.5.

```python
from sklearn.preprocessing import MinMaxScaler

scaler = MinMaxScaler()
scaled_values = scaler.fit_transform(df[["sensor"]])
```

Min–max scaling is sensitive to extreme values because the minimum and maximum determine the scale.

### 9.4.3 Standardisation

Standardisation converts a variable into values with mean approximately 0 and standard deviation approximately 1.

$$
z=\frac{x-\mu}{\sigma}
$$

where:
- $ x $ is the original observation;
- $ \mu $ is the mean used for scaling;
- $ \sigma $ is the standard deviation used for scaling;
- $ z $ is the standardised value.

**Numerical example**

If \(x=70\), \(\mu=50\) and \(\sigma=10\),

$$
z=\frac{70-50}{10}=2
$$

The observation is two standard deviations above the mean.

```python
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
standard_values = scaler.fit_transform(df[["sensor"]])
```

Standardisation is useful for methods that depend on distances or numerical optimisation, such as K-nearest neighbours, support vector machines and many regularised models. It is not necessary for every analysis or model.

### 9.4.4 Logarithmic transformation

A logarithmic transformation can reduce right-skewness and compress large values.

$$
x'=\log(x)
$$

The natural logarithm is defined for positive values. If a variable contains zero, a transformation such as \(\log(1+x)\) may be considered when it is scientifically appropriate. Negative values require a different approach; they must not be passed blindly to the ordinary logarithm.

```python
import numpy as np

df["log_value"] = np.log1p(df["positive_variable"])
```

### 9.4.5 Square-root transformation

A square-root transformation is sometimes useful for reducing right-skewness, particularly for non-negative count data.

$$
x'=\sqrt{x}
$$

```python
df["sqrt_value"] = np.sqrt(df["nonnegative_variable"])
```

The variable must be non-negative for the ordinary real-valued square root. A transformation should be chosen after examining the distribution and understanding the measurement.

### 9.4.6 Choosing a transformation

| Transformation | Main purpose | Important caution |
|---|---|---|
| Min–max scaling | Put values in a fixed range | Sensitive to extreme values |
| Standardisation | Centre and scale variables | Can still be influenced by outliers |
| Log transformation | Compress large positive values and reduce right-skewness | Ordinary log requires positive values |
| Square-root transformation | Moderate reduction of right-skewness | Ordinary square root requires non-negative values |

For predictive modelling, fit the transformation parameters using training data only. Apply the learned transformation to validation and test data without refitting.

---

## 9.5 Categorical Variable Encoding

### 9.5.1 Meaning

Categorical variables represent groups or labels rather than numerical measurements. Examples include material type, machine status, product category and pass/fail outcome.

Many algorithms require categorical inputs to be represented numerically. Encoding converts categories into numerical forms.

### 9.5.2 Label encoding

Label encoding assigns an integer to each category.

Example:

| Category | Encoded value |
|---|---:|
| Low | 0 |
| Medium | 1 |
| High | 2 |

This representation is appropriate when categories have a genuine order, such as low, medium and high. For nominal categories without order, integer codes may incorrectly suggest a ranking or distance.

### 9.5.3 Ordinal encoding

Ordinal encoding represents categories according to a meaningful order.

For example:

- Low = 1
- Medium = 2
- High = 3

The numerical order must reflect the real meaning of the categories.

### 9.5.4 One-hot encoding

One-hot encoding creates a separate binary column for each category.

Example:

| Material | Material_A | Material_B | Material_C |
|---|---:|---:|---:|
| A | 1 | 0 | 0 |
| B | 0 | 1 | 0 |
| C | 0 | 0 | 1 |

```python
encoded_df = pd.get_dummies(df, columns=["material"], dtype=int)
```

One-hot encoding is commonly used for nominal variables because it does not impose an artificial order between categories.

### 9.5.5 Encoding a binary target

A binary target such as Pass/Fail may be represented using two labels, for example:

- Fail = 0
- Pass = 1

The mapping must be documented and interpreted consistently. Encoding a target is different from encoding a predictor variable. The target must not accidentally be included among the input features.

---

## 9.6 Variable Creation and Feature Engineering

### 9.6.1 Meaning

Feature engineering is the process of creating useful variables from existing data using domain knowledge, mathematical operations or logical rules.

A newly created variable is often called a derived variable or feature.

### 9.6.2 Derived variables

A derived variable is calculated from one or more existing variables.

For example, if distance and time are available, average speed can be calculated as:

$$
\text{Average speed}=\frac{\text{Distance}}{\text{Time}}
$$

The units must be consistent. If distance is measured in kilometres and time in hours, speed is measured in kilometres per hour.

### 9.6.3 Ratio variables

A ratio compares two quantities.

For example:

$$
\text{Defect rate}=
\frac{\text{Number of defective units}}
{\text{Total units inspected}}
$$

If 12 defective units are found among 300 inspected units:

$$
\text{Defect rate}=\frac{12}{300}=0.04=4\%
$$

Ratios are useful because they can make comparisons across groups of different sizes more meaningful. The denominator must be non-zero and the ratio must have a meaningful interpretation.

### 9.6.4 Aggregated variables

Aggregation combines multiple observations or measurements into a summary, such as a total, mean, minimum, maximum or count.

For example, the average sensor reading for each production batch can be calculated using:

```python
batch_summary = df.groupby("batch_id")["sensor"].mean()
print(batch_summary)
```

### 9.6.5 Creating a new feature in pandas

```python
df["defect_rate"] = (
    df["defective_units"] / df["inspected_units"]
)
```

Before creating a feature, check the meaning, units, missing values and possible zero denominators. A feature should be scientifically or analytically justified; creating more variables does not automatically improve an analysis.

---

## 9.7 Correlation and Relationships Between Variables

### 9.7.1 Meaning of correlation

Correlation measures the strength and direction of association between two variables. It is commonly used during exploratory analysis to understand relationships and identify variables that may contain overlapping information.

Correlation does not establish causation. Two variables may be correlated because of a third variable, a common trend or coincidence.

### 9.7.2 Pearson correlation coefficient

Pearson's correlation coefficient measures the strength and direction of a linear relationship between two numerical variables.

For paired observations \(x_i\) and \(y_i\), the sample Pearson correlation is:

$$
r=
\frac{\sum_{i=1}^{n}(x_i-\bar{x})(y_i-\bar{y})}
{\sqrt{\sum_{i=1}^{n}(x_i-\bar{x})^2
\sum_{i=1}^{n}(y_i-\bar{y})^2}}
$$

where:
- \(n\) is the number of paired observations;
- \(x_i\) and \(y_i\) are the values of the two variables for observation \(i\);
- \(\bar{x}\) and \(\bar{y}\) are their sample means;
- \(r\) is the sample correlation coefficient.

The value of \(r\) lies between -1 and +1.

- \(r=+1\): perfect positive linear association.
- \(r=-1\): perfect negative linear association.
- \(r=0\): no linear association detected.

A correlation near zero does not rule out a nonlinear relationship.

### 9.7.3 Spearman rank correlation

Spearman's rank correlation measures the strength and direction of a monotonic relationship using ranks rather than the original values. It can be useful when the relationship is monotonic but not linear, or when data are unsuitable for Pearson correlation.

### 9.7.4 Correlation matrix using Python

```python
correlation_matrix = df.corr(numeric_only=True)
print(correlation_matrix)
```

A heatmap can help visualise the correlation matrix:

```python
import matplotlib.pyplot as plt

plt.figure(figsize=(10, 8))
plt.imshow(correlation_matrix, cmap="coolwarm", vmin=-1, vmax=1)
plt.colorbar(label="Correlation")
plt.title("Correlation matrix")
plt.tight_layout()
plt.show()
```

### 9.7.5 Interpretation and limitations

- Correlation is a measure of association, not proof of cause and effect.
- Pearson correlation primarily describes linear association.
- Extreme observations can strongly influence Pearson correlation.
- Correlation can be misleading when important subgroups are combined.
- Missing-value treatment can affect calculated correlations.
- In a dataset with many variables, a large number of pairwise correlations may arise by chance.

In a high-dimensional dataset such as SECOM, correlation analysis can help identify strongly associated sensor variables. However, correlation alone is not enough to decide which variables should be removed.

---

## 9.8 Preparation of an Analysis-Ready Dataset

### 9.8.1 Meaning

An analysis-ready dataset is a dataset that has been inspected, cleaned, consistently formatted and prepared for the intended analysis. It should retain the information needed for the research question and have documented preprocessing decisions.

### 9.8.2 Final validation checks

Before analysis, check:

1. Are variable names clear and consistent?
2. Are data types appropriate?
3. Have missing values been examined and treated appropriately?
4. Have duplicate records been investigated?
5. Are values within plausible ranges?
6. Have potential outliers been reviewed?
7. Have categorical variables been encoded correctly, if required?
8. Are derived variables correctly calculated?
9. Are units and measurement definitions documented?
10. Has the target variable been kept separate from predictor variables?

### 9.8.3 A simple validation example

```python
print("Dataset dimensions:", df.shape)
print("Missing values:\n", df.isnull().sum())
print("Duplicate rows:", df.duplicated().sum())
print("Data types:\n", df.dtypes)
print("Summary statistics:\n", df.describe(include="all"))

# Check whether any missing values remain
print("Total missing cells:", df.isnull().sum().sum())
```

A dataset should not be described as fully clean merely because the code runs without errors. Validation also requires checking whether the values make sense in the context of the study.

### 9.8.4 Preprocessing and data leakage

Data leakage occurs when information that would not legitimately be available at the time of prediction is used during model development.

For example, suppose a dataset is divided into training and test sets. If the mean and standard deviation used for scaling are calculated from the complete dataset before splitting, information from the test set has influenced preprocessing.

A safer sequence is:

1. Split the data into training and test sets.
2. Fit the imputer, scaler or other learned preprocessing operation on the training data.
3. Transform the training data.
4. Apply the same fitted operation to the test data.
5. Evaluate the model on the transformed test data.

This principle also applies to feature selection and other preprocessing steps that learn information from the data.

### 9.8.5 Saving the processed dataset

```python
df.to_csv("processed_data.csv", index=False)
```

The original raw dataset should be retained separately. Save the processed dataset under a different name and maintain a record of the steps applied.

---

## 9.9 Integrated Scientific Dataset Exploration

The concepts in this chapter can be combined in a single practical exercise using a scientific or industrial dataset.

The SECOM dataset is an example of semiconductor manufacturing data containing sensor measurements and a Pass/Fail outcome. Its sensor variables are commonly supplied as numerical columns. The dataset contains missing values and a large number of variables, making it useful for demonstrating preprocessing challenges.

The sensor columns in the commonly distributed dataset do not all have clear physical descriptions or units in the data file. Students should therefore refer to the dataset documentation and must not invent physical meanings for individual sensor columns.

### Suggested practical workflow

**Step 1: Load and inspect the data**

```python
import pandas as pd

data = pd.read_csv("secom.data", sep=r"\s+", header=None)

print(data.shape)
print(data.head())
print(data.info())
```

**Step 2: Examine missing values**

```python
missing_count = data.isnull().sum()
missing_percent = data.isnull().mean() * 100

missing_summary = pd.DataFrame({
    "missing_count": missing_count,
    "missing_percent": missing_percent
})

print(missing_summary)
```

**Step 3: Examine distributions and potential outliers**

```python
column = data.columns[0]

print(data[column].describe())

import matplotlib.pyplot as plt

plt.hist(data[column].dropna(), bins=30)
plt.xlabel("Sensor value")
plt.ylabel("Frequency")
plt.title("Distribution of a sensor variable")
plt.show()

plt.boxplot(data[column].dropna())
plt.title("Boxplot of a sensor variable")
plt.show()
```

**Step 4: Demonstrate an appropriate missing-value treatment**

For demonstration, median imputation can be applied to one selected numerical column. The choice should be justified after inspecting the distribution.

```python
cleaned = data.copy()

selected_column = cleaned.columns[0]
median_value = cleaned[selected_column].median()

cleaned[selected_column] = cleaned[selected_column].fillna(median_value)
```

**Step 5: Compare before and after**

```python
print("Original summary:")
print(data[selected_column].describe())

print("After imputation:")
print(cleaned[selected_column].describe())
```

**Step 6: Explore relationships**

```python
correlation = cleaned.corr(numeric_only=True)
print(correlation.iloc[:5, :5])
```

This is a demonstration workflow, not a complete prescription for cleaning every SECOM variable. In a full analysis, each variable should be examined, and preprocessing decisions should be documented.

---

## 9.10 Preparation of an EDA and Preprocessing Report

A concise report should communicate what was found in the raw data, what changes were made and how the processed dataset differs from the original.

A suitable report may contain:

1. **Dataset description:** source, purpose, number of observations and variables.
2. **Initial data assessment:** dimensions, data types, missing values and duplicates.
3. **Missing-value analysis:** patterns, percentages and treatment decisions.
4. **Outlier analysis:** methods used, potential unusual observations and decisions.
5. **Transformations:** scaling, standardisation or other transformations applied.
6. **Encoding and feature creation:** variables encoded or derived and the reasons.
7. **Relationship analysis:** important correlations or other observed relationships.
8. **Final validation:** remaining missing values, data types and consistency checks.
9. **Limitations:** assumptions, information not available and possible effects of preprocessing.

A good report explains why a method was selected. It should not merely list Python commands.

---

## 9.11 Chapter Summary

Data preprocessing converts raw data into a form suitable for reliable analysis. It involves inspecting data quality, identifying missing values, investigating outliers, transforming numerical variables, encoding categorical variables, creating useful features and validating the final dataset.

The most important principles are:

- Understand the data before changing it.
- Do not replace every missing value using the same method without justification.
- Do not automatically delete every outlier.
- Select transformations according to the variable and analytical method.
- Use encoding methods that respect the meaning and order of categories.
- Create features only when they have a meaningful interpretation.
- Remember that correlation does not imply causation.
- Avoid data leakage by fitting learned preprocessing operations on training data only.
- Retain the original data and document every important preprocessing decision.

---

## Review Questions

1. Define data preprocessing and explain why it is required.
2. What are missing values? Explain four possible causes.
3. Distinguish between MCAR, MAR and MNAR.
4. Explain listwise deletion, mean imputation, median imputation and mode imputation.
5. Why can mean imputation reduce the variance of a variable?
6. Define an outlier. Explain how the IQR method identifies potential outliers.
7. Calculate the lower and upper fences when \(Q_1=15\) and \(Q_3=35\).
8. What is a Z-score? Find the Z-score for \(x=80\), mean \(=50\) and standard deviation \(=10\).
9. Explain min–max normalisation and standardisation with formulas.
10. When are logarithmic and square-root transformations useful?
11. Distinguish between ordinal encoding and one-hot encoding.
12. What is feature engineering? Give two examples.
13. Define Pearson's correlation coefficient and state its range.
14. Why does correlation not establish causation?
15. What is data leakage? How can it be avoided during preprocessing?

## Practical Exercises

1. Load a numerical dataset and report its dimensions, data types and summary statistics.
2. Identify missing values in each variable and calculate their percentages.
3. Apply mean and median imputation to a numerical variable. Compare the mean, median and standard deviation before and after treatment.
4. Identify potential outliers using the IQR method and display them using a boxplot.
5. Calculate Z-scores and compare the observations flagged by the Z-score and IQR methods.
6. Apply min–max scaling and standardisation to a numerical variable. Compare the transformed values.
7. Encode a categorical variable using one-hot encoding.
8. Create a meaningful derived variable from two existing variables.
9. Calculate and visualise a correlation matrix for selected numerical variables.
10. Prepare a short preprocessing report describing the decisions made and the limitations of the processed dataset.
