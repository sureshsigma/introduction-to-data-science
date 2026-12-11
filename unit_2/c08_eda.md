# Chapter 8: Variable Identification and Data Understanding

## 8.1 Why Must We Understand Variables Before Analysing Data?

Imagine a semiconductor manufacturing dataset in which each row represents a production observation and the columns contain measurements collected from a manufacturing process. The SECOM dataset is used in this textbook as the first practical dataset for exploratory data analysis and binary classification.

Before calculating averages, drawing graphs or fitting a model, a researcher must understand what each column represents. For example:

- Does a column contain a sensor measurement or an identifier?
- Is a measurement recorded as an integer or a decimal number?
- Does a numerical column represent a physical measurement, a code or a count?
- Which column records the manufacturing outcome?
- Is the outcome categorical, such as Pass or Fail?
- What does one row represent, and are any observations repeated or related?

Treating every column as an ordinary numerical variable can lead to incorrect analysis. A sensor column stored as a floating-point number is generally numerical, but a sample identifier stored as an integer is not necessarily a quantitative measurement. Similarly, the target codes 0 and 1 represent categories when they encode two quality outcomes; the numerical difference between the codes has no physical interpretation.

Variable identification and data understanding therefore form an essential step between loading a dataset and conducting EDA.

This chapter uses **SECOM as its main working example**, maintaining continuity with Chapter 7. SECOM is a semiconductor manufacturing dataset used for binary classification. It contains sensor measurements and a separate Pass/Fail outcome label. The exact column names, data types, missing-value representation and label coding should be confirmed from the downloaded file and its documentation before analysis.

The other datasets agreed for later chapters—PTST for multiclass classification and NaNbO₃ for regression—will be introduced when the textbook reaches those scientific applications. They are not needed for the main explanations in this chapter.
## 8.2 Meaning of a Variable

A **variable** is a characteristic, property or quantity that can take different values for different observational units or under different experimental conditions.

Examples include:

- Age of a participant.
- Temperature of a sample.
- Thickness of a thin film.
- Applied electric field.
- Sensor readings from manufacturing equipment.
- Type of crystal structure.
- Pass or Fail quality status.

A variable is usually represented by a column in a tabular dataset. Its values are recorded across rows.

### 8.2.1 Observation and variable

An **observation** is one recorded case or unit of analysis. A **variable** is a characteristic recorded for each observation.

Consider this small illustrative table inspired by the structure of a binary classification dataset:

| Observation ID | Sensor measurement A | Sensor measurement B | Sensor measurement C | Quality outcome |
|---|---:|---:|---:|---|
| O001 | 12.4 | 0.82 | 105.1 | Pass |
| O002 | 11.9 | 0.77 | 108.3 | Fail |
| O003 | 13.1 | 0.91 | 103.8 | Pass |
| O004 | 12.7 | 0.85 | 106.4 | Pass |

This table is an illustrative teaching example, not actual SECOM data and not a claim about the original dataset's column names or values.

- Each row represents one observation in the dataset.
- Sensor measurement columns contain numerical values.
- `Quality outcome` is a categorical variable with two classes.
- `Observation ID` identifies a row. It is not automatically a useful numerical measurement or model feature.

In the actual SECOM files, the sensor columns are represented by feature columns, while the Pass/Fail labels are supplied separately. Confirm how the feature rows correspond to the label rows before joining or analysing the files.
## 8.3 Numerical Variables

A **numerical variable** is a variable whose values represent quantities for which arithmetic operations have meaningful interpretations.

Examples include:

- Sensor readings recorded by semiconductor manufacturing equipment.
- Process measurements such as temperature or pressure, if included in a dataset and documented.
- Number of production observations.
- Number of defects recorded for a unit, if such a count is available.

Numerical variables can be divided into discrete and continuous variables.

### 8.3.1 Discrete variables

A **discrete variable** takes distinct, separate values, usually obtained by counting.

Examples:

- Number of defects recorded for a production unit.
- Number of process stages completed.
- Number of repeated tests performed on a unit.
- Number of observations in a selected group.

A count generally takes non-negative integer values such as 0, 1, 2, 3, and so on. A value such as 2.7 defects is not meaningful when defects are counted as individual objects.

### 8.3.2 Continuous variables

A **continuous variable** can, in principle, take any value within a specified interval. It is commonly obtained by measurement.

Examples:

- Sensor readings measured on a continuous scale.
- Temperature or pressure measurements, when recorded by the manufacturing process.
- Process duration.
- Other documented physical measurements.

A continuous measurement may be recorded to a limited number of decimal places because of instrument resolution. This does not make the underlying physical quantity discrete.

For example, a sensor may record a measurement as 0.5, 0.6 and 0.7. The recorded values are rounded measurements of a quantity that can vary continuously within the instrument's measurement range.

### 8.3.3 Discrete and continuous variables: comparison

| Basis | Discrete variable | Continuous variable |
|---|---|---|
| Nature | Separate countable values | Values over a continuum |
| Common source | Counting | Measurement |
| Typical values | 0, 1, 2, 3, ... | 0.51, 0.517, 0.5174, ... |
| Scientific example | Number of cycles | Temperature |
| Suitable summaries | Frequency, mode, mean where meaningful | Mean, median, standard deviation, quantiles |
| Common plots | Bar chart, frequency plot | Histogram, density plot, box plot |

A numerical code does not automatically make a variable quantitative. For example, crystal classes coded as 1, 2 and 3 are categories if the numbers are only labels.

## 8.4 Categorical Variables

A **categorical variable** records membership in a group or category. Its values describe labels or classes rather than measured amounts.

Examples:

- Pass or Fail manufacturing outcome.
- Product or process category, if recorded.
- Equipment or production-line category, if recorded.
- Defect category, if recorded.
- Experimental or batch group, if recorded.

Categorical variables are commonly divided into nominal and ordinal variables.

### 8.4.1 Nominal variables

A **nominal variable** consists of categories with no natural ranking or order.

Examples:

- Quality outcome: Pass, Fail.
- Product type: Type A, Type B, Type C.
- Equipment group: Line 1, Line 2, Line 3.
- Defect category, when the categories have no natural order.

The category labels may be represented by text or numerical codes. If Pass = 0 and Fail = 1, the values 0 and 1 are still category codes. The difference between 1 and 0 is not a physical measurement.

### 8.4.2 Ordinal variables

An **ordinal variable** consists of categories with a meaningful order, but the distances between successive categories are not necessarily equal.

Examples:

- Defect severity: Low, Medium, High.
- Qualitative rating: Poor, Fair, Good, Excellent.
- Ordered phase classification, only if the scientific classification explicitly defines such an order.

For an ordinal variable, we can say that High is above Medium, but we cannot automatically conclude that the difference between Low and Medium is equal to the difference between Medium and High.

### 8.4.3 Nominal and ordinal variables: comparison

| Basis | Nominal | Ordinal |
|---|---|---|
| Categories | Yes | Yes |
| Natural order | No | Yes |
| Meaningful ranking | No | Yes |
| Equal spacing assumed | Not applicable | No |
| Example | Pass/Fail | Low/Medium/High |
| Common summaries | Counts, proportions, mode | Counts, proportions, median category where appropriate |
| Common plots | Bar chart | Ordered bar chart |

## 8.5 Independent and Dependent Variables

In a study, variables may also be classified according to their role in the research question.

### 8.5.1 Independent variable

An **independent variable** is a variable used as an explanatory input or predictor in an analysis. In an experiment, it may be a factor that the researcher deliberately changes or controls.

Possible explanatory variables in a manufacturing study include:

- Sensor measurements describing process conditions.
- Documented process settings.
- Temperature or pressure measurements, if available.
- Equipment or batch information, when scientifically justified and appropriate for the prediction task.

The term *independent variable* does not always mean that the variable is statistically independent of every other variable. It describes its role in the research question or model.

### 8.5.2 Dependent variable

A **dependent variable** is the response or outcome that the study aims to explain, understand or predict.

Examples:

- Pass/Fail manufacturing outcome.
- A measured quality score, if one is defined.
- A defect category, if the study is designed to predict defect type.

The dependent variable may be numerical or categorical.

### 8.5.3 Example: studying semiconductor manufacturing outcome

Suppose the research question is:

**Can the sensor measurements help predict whether a manufacturing observation will be classified as Pass or Fail?**

| Variable | Possible role | Explanation |
|---|---|---|
| Sensor measurement columns | Explanatory variables | Record measured process or equipment signals |
| Pass/Fail outcome | Dependent variable / response | Quality outcome to be understood or predicted |
| Observation identifier | Identifier | Distinguishes records; it is not automatically an explanatory variable |

The exact interpretation of individual sensor columns must be taken from the SECOM documentation. Do not assign physical meanings or units to sensor columns unless the source documentation provides them.

**Important:** A relationship between sensor readings and Pass/Fail outcome does not by itself prove that a sensor measurement causes a manufacturing failure. Causal conclusions require suitable experimental evidence and process knowledge.
## 8.6 Features and Target Variables in Machine Learning

In machine learning, variables are often described as **features** and **target variables**.

### 8.6.1 Features

A **feature** is an input variable supplied to a machine-learning model to help it learn a pattern or make a prediction.

Features are often represented by the matrix $X$.

If a dataset contains $n$ observations and $p$ features, then:

$$
X =
\begin{bmatrix}
x_{11} & x_{12} & \cdots & x_{1p} \\
x_{21} & x_{22} & \cdots & x_{2p} \\
\vdots & \vdots & \ddots & \vdots \\
x_{n1} & x_{n2} & \cdots & x_{np}
\end{bmatrix}
$$

Here:

- $n$ is the number of observations (rows).
- $p$ is the number of features (input columns).
- $x_{ij}$ is the value of feature $j$ for observation $i$.
- $i=1,2,\ldots,n$ indexes observations.
- $j=1,2,\ldots,p$ indexes features.

For example, if there are 100 observations and 5 selected input variables, the feature matrix has 100 rows and 5 columns.

### 8.6.2 Target variable

The **target variable** is the outcome that a supervised machine-learning model is trained to predict. It is commonly represented by $y$.

For $n$ observations, a single target variable can be written as:

$$
y =
\begin{bmatrix}
y_1 \\
y_2 \\
\vdots \\
y_n
\end{bmatrix}
$$

Here, $y_i$ is the observed target value for observation $i$.

The target may be:

- **Binary categorical:** Pass or Fail, as in the SECOM learning task.
- **Multiclass categorical:** one of several classes, as in the later PTST application.
- **Numerical:** a measured response, as in the later NaNbO₃ regression application.

The focus in this chapter is the binary target in SECOM.

### 8.6.3 Features and target in the SECOM learning task

For the initial practical work in this textbook, use SECOM as follows:

| Dataset component | Variable role | Explanation |
|---|---|---|
| Sensor measurement columns | Features | Input measurements used to describe each manufacturing observation |
| Pass/Fail label | Target | Binary outcome the model is intended to predict |
| Row or sample identifier, if present | Identifier | Used to identify or align observations; not automatically a model feature |

SECOM provides a binary classification example. The target labels in the commonly distributed UCI file are coded as -1 and +1, with the documentation identifying the two quality outcomes. When working with the downloaded files, inspect the label file and documentation and map the codes to their meanings explicitly. Do not assume that 0 and 1 are the original codes.

The other two datasets will be used later for different supervised-learning tasks:

- PTST: multiclass classification.
- NaNbO₃: regression.

They are mentioned here only to show that features and targets can take different forms in different learning problems.
### 8.6.4 A variable's role depends on the question

The same variable can be a feature in one analysis and a target in another.

For example:

- If the objective is to predict Pass/Fail outcome from sensor measurements, the sensor columns are features and the Pass/Fail label is the target.
- If the objective is to predict a different manufacturing outcome, the target must be redefined according to that question.
- A variable used as a target in one study may be a feature in another study.

Therefore, do not identify features and targets solely from column names. Define the prediction question first.

## 8.7 Units and Measurement Scales

A variable's name alone is not enough to understand it. Its unit and measurement scale determine which numerical comparisons and statistical operations are meaningful.

### 8.7.1 Units of measurement

A **unit** specifies the standard used to express the magnitude of a measured quantity.

Examples:

| Quantity | Possible unit | Meaning |
|---|---|---|
| Temperature | K or °C | Thermal condition |
| Film thickness | nm | Length |
| Electric field | V/m, kV/cm or MV/m | Electric field strength |
| Time | s or ms | Duration |

The same physical quantity can be represented in different units. Values cannot be compared directly until their units are made consistent.

For example:

$$
1\ \text{MV/m} = 10\ \text{kV/cm}
$$

A unit conversion changes the numerical representation, not the underlying physical quantity.

A percentage can be converted to a decimal by dividing by 100. For example, 1% is equivalent to 0.01. Always check whether a dataset records a percentage or a decimal fraction.

### 8.7.2 Four measurement scales

The four commonly discussed measurement scales are nominal, ordinal, interval and ratio.

**1. Nominal scale**

- Used to classify observations into distinct categories.
- No ranking exists.
- Example: material type or Pass/Fail status.
- Meaningful operations: counting and calculating proportions.

**2. Ordinal scale**

- Categories have a meaningful order.
- Differences between categories are not necessarily equal.
- Example: Low, Medium and High severity.
- Meaningful operations: ranking and ordered comparisons.

**3. Interval scale**

- Differences between values are meaningful and equal intervals represent equal differences.
- Zero is arbitrary and does not indicate the complete absence of the measured quantity.
- Example: temperature in degrees Celsius.
- A temperature of 20°C is not twice as hot as 10°C.

**4. Ratio scale**

- Differences and ratios are meaningful.
- A true zero indicates the absence of the measured quantity.
- Examples: mass, length, elapsed time and many physical measurements.
- A thickness of 20 nm is twice a thickness of 10 nm.

### 8.7.3 Measurement scales: summary

| Scale | Ordered? | Equal intervals? | True zero? | Example |
|---|---|---|---|---|
| Nominal | No | No | Not applicable | Material category |
| Ordinal | Yes | Not guaranteed | Not required | Severity level |
| Interval | Yes | Yes | No | Temperature in °C |
| Ratio | Yes | Yes | Yes | Thickness in nm |

A measurement scale is not the same as a data type. For example, a numerical column may contain category codes and therefore represent a nominal variable.

## 8.8 Identifying Variables in the SECOM Dataset

SECOM is a semiconductor manufacturing dataset. It is suitable for introducing variable identification because it combines many sensor measurement columns with a binary manufacturing outcome.

### 8.8.1 What should be identified?

Before analysing SECOM, students should identify the following components from the downloaded dataset and its documentation:

- The rows in the feature file and what each row represents.
- The sensor measurement columns.
- The separate label column or label file.
- The meaning of the two target classes.
- The number and pattern of missing values.
- Whether any identifier or time-related information is available.
- Whether the feature rows and target labels are aligned in the same order.

The UCI SECOM data are commonly distributed as a feature file and a separate labels file. The feature matrix contains 590 sensor variables, while the label file contains the corresponding Pass/Fail outcomes and associated time information. Check the current downloaded version and its documentation before relying on these details.

### 8.8.2 Variable dictionary for SECOM

| Dataset component | Meaning | Statistical type | Role in the initial task |
|---|---|---|---|
| Sensor measurement columns | Recorded sensor values | Numerical; individual distributions must be inspected | Features |
| Pass/Fail label | Manufacturing outcome | Categorical, nominal, binary | Target |
| Time information, if retained | Time associated with an observation | Date/time variable | Context or possible feature, depending on the question |
| Row index | Position of a record in the file | Identifier / index | Usually not a feature |

The sensor columns should not automatically be called temperature, pressure, voltage or another physical quantity. The SECOM documentation does not provide a simple physical interpretation for every sensor column. Unless a specific sensor's meaning and unit are documented, refer to it by its dataset column name or index, such as `sensor_0` or `sensor_1`, rather than inventing a physical interpretation.

### 8.8.3 Identifying the target variable

The target records the manufacturing outcome. In the commonly distributed SECOM labels file, the two class codes are -1 and +1. Consult the dataset documentation to confirm which code corresponds to Pass and which corresponds to Fail before creating readable labels.

For analysis and plotting, it may be useful to convert the documented codes into text labels such as `Pass` and `Fail`. Keep the original code mapping recorded so that the transformation is transparent and reproducible.

### 8.8.4 What one row represents

A row in the feature matrix represents one manufacturing observation with a collection of sensor measurements. The corresponding label row records the outcome for that observation.

When combining the feature and label files:

1. Check the number of rows in both files.
2. Confirm that the files are in corresponding observation order, as specified by the dataset documentation.
3. Preserve any available time information separately if it is useful.
4. Do not sort one file independently before alignment.
5. Do not assume that a row index is a unique physical sample identifier unless the documentation says so.

Correct alignment is essential. If feature rows are paired with the wrong labels, the resulting dataset will contain incorrect input–target relationships.
## 8.9 Practical: Inspecting a Dataset with Python

Python can help inspect column names, storage types, dimensions and sample values. The code below is a general workflow and should be adapted to the actual dataset file.

### 8.9.1 Load a tabular dataset

```python
import pandas as pd

# Replace the path with the actual dataset file.
df = pd.read_csv("your_dataset.csv")

print("First five rows:")
print(df.head())

print("\nDataset dimensions:")
print(df.shape)

print("\nColumn names:")
print(df.columns.tolist())

print("\nStored data types:")
print(df.dtypes)
```

The output of `df.shape` is a pair:

- First value: number of rows (observations).
- Second value: number of columns (variables).

### 8.9.2 Inspect the dataset structure

```python
print(df.info())

print("\nNumerical summary:")
print(df.describe())

print("\nSummary including categorical columns:")
print(df.describe(include="all"))
```

`df.dtypes` reports how values are stored in memory. It does not, by itself, establish the scientific or statistical meaning of a variable.

For example, a sample code stored as an integer may still be an identifier, not a discrete quantitative measurement.

### 8.9.3 Create a preliminary variable inventory

```python
variable_inventory = pd.DataFrame({
    "variable": df.columns,
    "stored_dtype": [str(df[col].dtype) for col in df.columns],
    "missing_count": [df[col].isna().sum() for col in df.columns],
    "unique_values": [df[col].nunique(dropna=True) for col in df.columns]
})

print(variable_inventory)
```

This inventory is a starting point. It does not automatically classify columns as nominal, ordinal, discrete, continuous, feature or target. Those classifications require scientific knowledge and the study objective.

### 8.9.4 Inspect individual variables

```python
# Replace these names with actual column names.
selected_columns = ["sensor_0", "sensor_1", "sensor_2"]

for column in selected_columns:
    if column in df.columns:
        print(f"\nVariable: {column}")
        print("Data type:", df[column].dtype)
        print("Missing values:", df[column].isna().sum())
        print("Number of unique values:", df[column].nunique())
        print(df[column].describe())
    else:
        print(f"{column} is not present in this dataset.")
```

The example column names are illustrative. Use the actual names printed by `df.columns`.

### 8.9.5 Check category values

```python
# Replace "phase" with an actual categorical column.
if "phase" in df.columns:
    print(df["phase"].value_counts(dropna=False))
```

Frequency counts help identify the categories present and whether any category is rare. They do not establish a meaningful order among categories.

## 8.10 Selecting Features and Target in SECOM: A Worked Illustration

Suppose the research question is:

**Can the sensor measurements be used to predict the Pass/Fail manufacturing outcome?**

In this formulation:

- The sensor measurement columns form the feature matrix \(X\).
- The Pass/Fail outcome forms the target vector \(y\).
- The task is binary classification because the target has two classes.

The following is a general illustration. Adjust the file paths and column handling to match the downloaded SECOM files.

```python
import pandas as pd

# Load the sensor measurements.
features = pd.read_csv(
    "secom.data",
    sep=r"\\s+",
    header=None
)

# Load the labels file.
labels = pd.read_csv(
    "secom_labels.data",
    sep=r"\\s+",
    header=None
)

# Inspect dimensions before combining.
print("Feature dimensions:", features.shape)
print("Label dimensions:", labels.shape)

# In the standard SECOM labels file:
# column 0 contains the class label;
# column 1 contains the associated timestamp.
target = labels.iloc[:, 0]

# Check that the number of feature rows matches the number of labels.
if len(features) != len(target):
    raise ValueError("Feature rows and target labels do not match.")

# Assign descriptive feature names for this analysis only.
features.columns = [f"sensor_{i}" for i in range(features.shape[1])]

# Define X and y.
X = features
y = target

print("Feature matrix shape:", X.shape)
print("Target vector shape:", y.shape)
print("Target class counts:")
print(y.value_counts(dropna=False))
```

The code uses the conventional whitespace-separated SECOM files. Verify the filenames and file format of the copy you download. The target coding should be interpreted using the accompanying dataset documentation.

Do not treat the sensor column names generated in this code as physical descriptions. They are convenient labels for analysis.

### 8.10.1 Interpreting the variable roles

| Object | Contents | Role |
|---|---|---|
| `X` | Sensor measurement columns | Features |
| `y` | Pass/Fail class code | Target |
| `labels` timestamp column, if retained | Time associated with the observation | Contextual variable |
| DataFrame row index | Row position | Index, not automatically a feature |

If a timestamp is used as a feature, the reason must be justified by the prediction objective. For example, time may capture process drift, but it may also introduce unwanted information if the evaluation design does not respect time order.

### 8.10.2 Why this is binary classification

A classification problem predicts a category. In SECOM, the target represents one of two manufacturing outcomes. The model therefore learns a relationship between the sensor feature vector for an observation and its Pass/Fail class.

The target codes are labels, not measurements. Arithmetic operations on the codes themselves generally do not have a useful physical interpretation.
## 8.11 Common Errors in Variable Identification

| Common error | Why it is incorrect | Better practice |
|---|---|---|
| Treating every integer column as numerical | Some integers are category codes or identifiers | Check the column meaning and metadata |
| Treating every decimal column as continuous measurement | A decimal may be a coded score or rounded category | Check how the values were generated |
| Assuming nominal categories have an order | Category labels have no inherent ranking | Use nominal summaries and encoding |
| Assuming ordinal categories have equal spacing | The gaps between ordered categories may differ | Preserve order without assuming equal distances |
| Ignoring measurement units | Values in different units may not be directly comparable | Record and standardise units where necessary |
| Calling every input an independent variable | The term has a specific study-design meaning and does not imply statistical independence | Use explanatory variable or feature where appropriate |
| Choosing a target before defining the research question | Target selection depends on the prediction objective | State the scientific or prediction question first |
| Treating repeated measurements as independent observations | Measurements may be grouped by sample or experimental run | Inspect sample IDs, sequence and experimental design |
| Assuming column names fully explain variables | Names may be abbreviated or ambiguous | Consult the dataset documentation and metadata |

## 8.12 Summary

- A variable is a characteristic recorded across observations.
- Variables may be numerical or categorical.
- Numerical variables may be discrete or continuous.
- Categorical variables may be nominal or ordinal.
- Independent and dependent variables describe roles in a research question or experiment.
- Features are model inputs, while the target is the outcome to be predicted.
- Units and measurement scales determine which comparisons and calculations are meaningful.
- Manufacturing datasets require interpretation using process context and dataset documentation.
- In SECOM, sensor measurements are used as features and the Pass/Fail label is the target for the initial binary classification task.
- Identifiers and sequence variables require special care and should not automatically be treated as ordinary predictors.
- Python can inspect stored data types and summaries, but scientific interpretation must be performed by the analyst.

## 8.13 Review Questions

1. Define a variable and distinguish an observation from a variable.
2. Differentiate numerical and categorical variables with examples.
3. Explain the difference between discrete and continuous variables.
4. What is a nominal variable? Give two scientific examples.
5. What is an ordinal variable? Why are equal differences between categories not assumed?
6. Distinguish independent and dependent variables.
7. Explain the terms feature and target variable in supervised machine learning.
8. Distinguish a feature from an identifier.
9. Explain the four measurement scales: nominal, ordinal, interval and ratio.
10. Why must units and measurement definitions be checked before comparing numerical variables?
11. Can a variable stored as an integer be categorical? Explain with an example.
12. Why must feature rows and target labels be correctly aligned before analysing or modelling SECOM?

## 8.14 Practical Exercises

**Exercise 1: Variable classification**

Create a table containing at least ten variables from a scientific dataset. For each variable, identify its scientific meaning, stored data type, statistical type, unit and measurement scale.

**Exercise 2: Variable roles**

For the question “Can the Pass/Fail outcome be predicted using sensor measurements?”, identify the features and target. Explain why the task is binary classification.

**Exercise 3: Classification target**

For the question “Can the polar-structure category be predicted from experimental descriptors?”, identify the target and explain why the task is multiclass classification if there are more than two categories.

**Exercise 4: Python inspection**

Load a dataset into pandas. Display its dimensions, column names, stored data types, missing-value counts and number of unique values.

**Exercise 5: Scientific interpretation**

Choose three sensor variables from SECOM. Record their valid ranges, missing-value counts and scientific meanings if documented. Do not assume physical units or meanings from column names alone.

**Exercise 6: Observation structure**

Determine what one row represents in SECOM. Check how feature rows correspond to labels and whether the label file contains time information.

## 8.15 References and Further Reading

1. pandas documentation — Working with tabular data: https://pandas.pydata.org/docs/
2. scikit-learn documentation — Datasets and machine-learning terminology: https://scikit-learn.org/stable/
3. NIST/SEMATECH e-Handbook of Statistical Methods: https://www.itl.nist.gov/div898/handbook/
4. UCI Machine Learning Repository, SECOM dataset. Consult the original dataset record and accompanying files for the exact feature structure, label coding, missing-value conventions and observation details.
