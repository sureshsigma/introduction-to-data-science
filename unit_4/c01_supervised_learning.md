# Chapter 1 — Supervised Learning

## Learning objectives

After studying this chapter, students should be able to:

1. Explain the meaning and purpose of supervised learning.
2. Identify observations, features, target variables and labels in a dataset.
3. Describe how a supervised learning model learns from labelled examples.
4. Distinguish regression problems from classification problems.
5. Explain the roles of training, validation and test datasets.
6. Distinguish model training from prediction or inference.
7. Explain generalisation, overfitting and underfitting at an introductory level.
8. Identify scientific and engineering problems that can be formulated as supervised learning tasks.

## 1.1 Introduction to Supervised Learning

### 1.1.1 Why is supervised learning needed?

Scientific and engineering activities frequently produce measurements. A semiconductor laboratory, for example, may record processing temperature, deposition time, film thickness, electrical resistance and operating voltage for manufactured devices. After testing, each device may also receive a known quality outcome, such as *Pass* or *Fail*.

Suppose historical records are available for several hundred devices. Researchers may want to use the recorded measurements to estimate the quality outcome of a newly manufactured device. Performing every possible test on every new device may be expensive or time-consuming. A model that learns from previously measured and tested devices can help make an initial prediction.

This is an example of a supervised learning problem. Historical examples contain both the information supplied to the model and the corresponding outcome that the model is expected to learn to predict.

Other examples include:

- Estimating the strength of a material from its composition and processing conditions.
- Predicting crop yield from rainfall, soil characteristics and temperature.
- Estimating the probability of loan default from borrower and repayment information.
- Classifying a medical observation into one of several diagnostic categories.
- Predicting the electrical response of a component from its operating conditions.

In each case, the objective is to learn a relationship from examples for which the relevant outcome is already known.

### 1.1.2 Definition

**Supervised learning** is a type of machine learning in which a learning algorithm uses labelled examples to learn a relationship between input variables and their corresponding known outputs. The learned relationship is then used to predict outputs for new observations.

The term *supervised* refers to the availability of known output values during training. These outputs provide reference answers against which the model's predictions can be compared.

### 1.1.3 The basic learning process

A supervised learning task generally involves the following stages:

1. **Collect labelled observations:** Assemble records containing input measurements and known outcomes.
2. **Prepare the data:** Check the observations, identify input variables and define the target variable.
3. **Train a model:** Use the training observations to estimate a relationship between inputs and outputs.
4. **Evaluate the model:** Examine how well its predictions agree with known outcomes in data not used for fitting.
5. **Predict for new observations:** Apply the trained model to new inputs for which the outcome is not yet known.

```text
Historical labelled observations
              |
              v
       Input variables (X)
       Known outputs (y)
              |
              v
        Learning algorithm
              |
              v
        Trained model
              |
       New input values
              |
              v
          Prediction
```

The diagram is conceptual. Actual model development also requires decisions about data quality, evaluation, model assumptions and the intended use of predictions.

### 1.1.4 What makes a problem supervised?

A problem is suitable for supervised learning when examples are available in which the input information and the corresponding target outcome are both known.

Consider the following illustrative dataset:

| Device | Temperature (°C) | Film thickness (nm) | Quality |
|---|---:|---:|---|
| D1 | 180 | 45 | Pass |
| D2 | 210 | 38 | Fail |
| D3 | 195 | 52 | Pass |
| D4 | 225 | 35 | Fail |
| D5 | 185 | 48 | Pass |

Each row represents one device. Temperature and film thickness are input variables. Quality is the known outcome, or target.

The table is a teaching example only. It does not establish a scientifically validated relationship between these measurements and semiconductor quality. In a real application, the relevant variables and their relationship with quality would need to be established using domain knowledge and suitable experimental data.

## 1.2 Fundamentals of Supervised Learning

### 1.2.1 Inputs and outputs

A supervised learning problem can be viewed as a relationship between:

- **Inputs:** Information provided to the model.
- **Output:** The quantity or category that the model is expected to predict.

For example, if material strength is to be predicted from composition and processing temperature, composition and temperature are inputs, while measured strength is the output.

The output is known for the historical training observations. It is not known for the new observation for which a prediction is required.

### 1.2.2 Learning from examples

A learning algorithm examines the training examples and estimates a relationship that connects the inputs to the outputs. The resulting model is not necessarily a simple formula. Depending on the method, it may be represented by an equation, a set of decision rules, a tree, or a more complex mathematical structure.

The model is expected to capture useful patterns in the data. It should not merely reproduce the training examples by memorisation.

### 1.2.3 Predictions and errors

For a training observation, the model produces a predicted output. This prediction can be compared with the known target.

For a numerical target, an error can be expressed as:

$$
e_i = y_i - \hat{y}_i
$$

where:

- $y_i$ is the observed or known target for observation $i$;
- $\hat{y}_i$ is the model's predicted value for observation $i$;
- $e_i$ is the prediction error, using the convention observed minus predicted.

For a classification problem, the model may predict a class or a probability for each class. The prediction can then be compared with the known class label.

The way prediction errors are measured depends on the type of problem. Regression and classification use different evaluation measures, which will be studied in later chapters.

## 1.3 Dataset, Observations, Features and Target Variables

Understanding the structure of a dataset is essential before attempting to build a model.

### 1.3.1 Dataset

A **dataset** is a collection of observations organised for analysis. It is commonly represented as a table in which rows correspond to observations and columns correspond to recorded variables.

For example, a dataset of semiconductor devices may contain one row per device and columns for temperature, film thickness, voltage, resistance and quality outcome.

### 1.3.2 Observation or sample

An **observation** is one recorded case or unit in a dataset. It may represent a person, a manufactured device, a laboratory experiment, a transaction, a material sample or a time-based measurement.

In the device example, each device is one observation.

The words *observation*, *sample* and *record* are often used in related ways, although their precise meaning can depend on the subject area and study design.

### 1.3.3 Features

A **feature** is an input variable used by a model to make a prediction. Features may be numerical or categorical.

Examples of numerical features include temperature, film thickness, electrical resistance and concentration. Examples of categorical features include material type, manufacturing process category, device family and experimental treatment group.

A feature should be relevant to the prediction task and available at the time the prediction is intended to be made. A variable recorded only after the outcome occurs may not be suitable for predicting that outcome in advance.

### 1.3.4 Target variable

The **target variable** is the output that the model is intended to predict. It is also called the response variable or outcome variable in many contexts.

| Prediction task | Features | Target |
|---|---|---|
| Predict material strength | Composition, processing temperature | Strength |
| Predict device quality | Process measurements | Pass/Fail |
| Predict crop yield | Rainfall, soil measurements, temperature | Yield |
| Predict loan default | Borrower and repayment characteristics | Default status |

The target variable determines whether the task is a regression problem or a classification problem.

### 1.3.5 Label

In classification, the known target category is often called a **label**. For example, *Pass* and *Fail* are class labels. In regression, the target is a numerical value, such as material strength or crop yield.

The word *labelled data* is commonly used for supervised datasets containing known target values, including both numerical targets and categorical labels.

### 1.3.6 Feature matrix and target vector

For a dataset containing $n$ observations and $p$ features, the input data can be represented by a matrix:

$$
X =
\begin{bmatrix}
x_{11} & x_{12} & \cdots & x_{1p} \\
x_{21} & x_{22} & \cdots & x_{2p} \\
\vdots & \vdots & \ddots & \vdots \\
x_{n1} & x_{n2} & \cdots & x_{np}
\end{bmatrix}
$$

Here, $n$ is the number of observations, $p$ is the number of input features, and $x_{ij}$ is the value of feature $j$ for observation $i$.

The corresponding target values can be represented as:

$$
\mathbf{y} =
\begin{bmatrix}
y_1 \\
y_2 \\
\vdots \\
y_n
\end{bmatrix}
$$

The feature matrix contains the inputs, while the target vector contains the known outputs for the observations.

For the device example, if temperature and film thickness are the two features, then $p=2$. If five devices are recorded, then $n=5$.

## 1.4 Training Data and the Learning Process

### 1.4.1 What is training?

**Training** is the process through which a learning algorithm uses the training dataset to estimate the model's parameters or internal structure.

The training data contain input values and their corresponding known target values. The algorithm uses these examples to find a model that performs well according to a specified learning objective.

The exact training procedure depends on the algorithm. Some models estimate coefficients in an equation; others construct decision rules or learn a more complex representation.

### 1.4.2 Model

A **model** is the learned representation of the relationship between input features and the target variable.

A model receives input values and produces an output. The output may be a numerical prediction, a predicted category, or a probability associated with a class.

### 1.4.3 Parameters and hyperparameters

**Parameters** are quantities determined or estimated during model training. For example, in a simple linear model, the slope and intercept are parameters.

**Hyperparameters** are settings selected by the model developer, usually before or during model selection, rather than estimated directly as ordinary model parameters from the training objective. Examples include a decision tree's maximum depth and the number of neighbours used by a K-nearest neighbours model. These examples will be studied in the relevant algorithm chapters.

### 1.4.4 A simplified view of learning

$$
\text{Training data} \longrightarrow \text{Learning algorithm}
\longrightarrow \text{Trained model}
$$

The algorithm uses the training examples to determine a model that captures patterns in the data. The trained model can then be applied to new input observations.

## 1.5 Types of Supervised Learning

Supervised learning problems are commonly divided into two main types according to the nature of the target variable:

1. Regression.
2. Classification.

| Property | Regression | Classification |
|---|---|---|
| Target | Numerical quantity | Category or class |
| Typical output | A measured or estimated value | A class label or class probability |
| Example | Predict material strength | Predict Pass/Fail |
| Possible target values | Many numerical values | A finite set of classes |

A numerical code assigned to a category does not automatically make the task a regression problem. For example, coding *Fail* as 0 and *Pass* as 1 does not change the fact that the target represents categories. The meaning of the target, not merely its data type, determines the problem formulation.

## 1.6 Regression Problems

### 1.6.1 Meaning of regression

**Regression** is a supervised learning task in which the target variable is numerical and the objective is to estimate its value from one or more input features.

Examples include predicting material strength from composition and processing conditions, estimating film thickness from deposition parameters, predicting crop yield from weather and soil measurements, and estimating electrical resistance from relevant physical measurements.

### 1.6.2 Simple example

Suppose a researcher wants to estimate the strength of a material using its processing temperature. The dataset contains the processing temperature and the measured strength for previously tested samples.

- Feature: Processing temperature.
- Target: Measured material strength.
- Task: Predict a numerical strength value for a new sample.

The predicted value need not be one of the values observed in the training dataset. A regression model can estimate a value between or beyond observed values, although predictions outside the range of training data require particular caution.

### 1.6.3 Multiple features

A regression problem may use more than one input feature. For example, material strength might be estimated using composition, processing temperature, pressure and processing duration.

The model uses the available features together to estimate the numerical target. The way it combines those features depends on the regression algorithm.

Detailed regression models, mathematical derivations, evaluation measures and Python implementations are covered in the later Linear Regression and Regression Evaluation chapters.

## 1.7 Classification Problems

### 1.7.1 Meaning of classification

**Classification** is a supervised learning task in which the target variable represents a category or class. The objective is to assign a new observation to one of the predefined classes.

Examples include classifying a semiconductor device as Pass or Fail, classifying a material sample into one of several material categories, and classifying an email as spam or not spam.

### 1.7.2 Binary classification

A classification problem with two possible classes is called **binary classification**.

| Device | Temperature (°C) | Thickness (nm) | Quality |
|---|---:|---:|---|
| D1 | 180 | 45 | Pass |
| D2 | 210 | 38 | Fail |
| D3 | 195 | 52 | Pass |
| D4 | 225 | 35 | Fail |

The target has two classes: Pass and Fail.

### 1.7.3 Multiclass classification

A classification problem with more than two possible classes is called **multiclass classification**. For example, a material sample might be classified into one of three categories: Type A, Type B or Type C.

### 1.7.4 Class probabilities and predicted labels

Some classification models produce a probability or score for each class. A predicted class may then be selected using a decision rule.

For a binary classification problem, a model may estimate the probability that an observation belongs to the positive class. A threshold can be used to convert that probability into a predicted class.

The probability threshold is a modelling decision and can affect the balance between different types of classification errors. Threshold selection and its implications will be covered in the Logistic Regression and Classification Evaluation chapters.

## 1.8 Mathematical Representation of Supervised Learning

### 1.8.1 The input-output relationship

For observation $i$, let the input vector be:

$$
\mathbf{x}_i =
\begin{bmatrix}
x_{i1} \\
x_{i2} \\
\vdots \\
x_{ip}
\end{bmatrix}
$$

and let the corresponding target be $y_i$.

A general representation of the relationship is:

$$
y_i = f(\mathbf{x}_i) + \varepsilon_i
$$

where:

- $\mathbf{x}_i$ is the vector of input features for observation $i$;
- $y_i$ is the observed target;
- $f$ represents the underlying relationship between the inputs and target;
- $\varepsilon_i$ represents variation not explained by the relationship $f$.

The term $\varepsilon_i$ may include measurement error, random variation and the effects of factors not represented in the input features. Its interpretation depends on the application and modelling assumptions.

The learning algorithm does not usually know the true function $f$. It uses the available training data to estimate a model, denoted by $\hat{f}$.

The model's prediction for a new input vector is:

$$
\hat{y}_i = \hat{f}(\mathbf{x}_i)
$$

The hat symbol indicates an estimated or predicted quantity.

### 1.8.2 Training objective

A model is commonly trained by minimising an objective that measures disagreement between observed targets and model predictions. A general form is:

$$
\text{Training objective}
=
\frac{1}{n}\sum_{i=1}^{n}
L\left(y_i,\hat{f}(\mathbf{x}_i)\right)
$$

where $n$ is the number of training observations and $L$ is a loss function that measures the discrepancy between an observed target and a prediction.

The choice of loss function depends on the learning task and algorithm. Different algorithms may also include additional terms or constraints in their training objectives.

This expression gives a general mathematical view of supervised learning. The specific loss functions and optimisation procedures will be developed in the relevant model chapters.

## 1.9 Training, Validation and Test Datasets

A model should not be evaluated only on the same observations used to train it. A model may fit its training data well but perform poorly on new observations. To examine this issue, data are commonly divided into separate subsets.

### 1.9.1 Training dataset

The **training dataset** is used to fit the model. The learning algorithm uses its input features and known targets to estimate the model.

### 1.9.2 Validation dataset

The **validation dataset** is used during model development to compare candidate models, tune hyperparameters or make other model-selection decisions.

Repeatedly adapting decisions to the same validation data can make the final evaluation optimistic.

### 1.9.3 Test dataset

The **test dataset** is held aside to provide an estimate of how the selected model performs on data that were not used for fitting or model selection.

Ideally, the test set is used after the main modelling decisions have been completed. If the model is repeatedly changed in response to test-set results, the test set no longer provides an independent final evaluation.

### 1.9.4 Illustrative data split

Suppose a dataset contains 1,000 observations. One possible division is:

| Subset | Number of observations | Percentage |
|---|---:|---:|
| Training | 700 | 70% |
| Validation | 150 | 15% |
| Test | 150 | 15% |
| **Total** | **1,000** | **100%** |

This is an illustration, not a universal rule. The appropriate split depends on dataset size, data structure, class balance, time ordering and the intended application.

For a very small dataset, a separate validation set may leave too few observations for training. Cross-validation may be useful in such settings. For time-dependent data, a random split may be inappropriate because it can allow information from the future to influence a model intended to predict the past or present. These issues will be considered in later chapters.

### 1.9.5 Avoiding data leakage

**Data leakage** occurs when information that would not legitimately be available at prediction time influences model training or evaluation.

For example, suppose a model is intended to predict whether a device will fail before final quality testing. Including a variable that is recorded only after the final test would leak information about the outcome.

Data leakage can also occur during preprocessing. For example, if a transformation is estimated using the complete dataset before splitting, information from the validation or test data may influence the training process. In a correct workflow, preprocessing steps that learn quantities from data should be fitted using the training data and then applied to the other subsets.

A reliable evaluation requires that the separation between training, validation and test information be maintained throughout the workflow.

## 1.10 Model Prediction and Inference

### 1.10.1 Prediction

After training, the model can be used to estimate the target for an observation whose input features are available.

For example, a trained model may receive the temperature and film thickness of a newly manufactured device and produce a predicted quality class.

### 1.10.2 Inference

The process of applying a trained model to new input data to obtain predictions is commonly called **inference**.

| Training | Inference |
|---|---|
| Uses training examples with known targets | Uses new inputs for which the target is not yet known |
| Estimates model parameters or structure | Applies the fitted model |
| Produces a trained model | Produces predictions |
| Usually performed during model development | May be performed repeatedly after deployment |

### 1.10.3 Prediction is not certainty

A model prediction should not automatically be treated as a confirmed fact. Predictions are based on patterns learned from historical data and depend on data quality, model assumptions and whether new observations are sufficiently similar to the training data.

In scientific applications, predictions should be interpreted alongside measurement uncertainty, domain knowledge and the consequences of an incorrect prediction.

## 1.11 Generalisation and Model Performance

### 1.11.1 Meaning of generalisation

**Generalisation** is the ability of a trained model to make useful predictions for new observations that were not used to fit the model.

A model that performs well on its training data but poorly on independent data has not generalised effectively.

### 1.11.2 Why generalisation matters

The main purpose of supervised learning is usually to predict outcomes for observations that have not yet been seen. Therefore, performance on unseen data is more informative about practical usefulness than training performance alone.

Consider a model trained using historical semiconductor device measurements. If it performs well only on the devices used during training, it may not be reliable for newly manufactured devices.

### 1.11.3 Factors affecting generalisation

Generalisation may be affected by:

- The number and representativeness of training observations.
- The quality and accuracy of measurements.
- The relevance of selected features.
- The complexity of the model.
- The presence of noise or unusual observations.
- Differences between the training data and future data.
- Data leakage or an unsuitable evaluation procedure.

A model cannot be expected to generalise reliably when the training data do not adequately represent the conditions in which it will be used.

### 1.11.4 Model performance

Model performance refers to how well predictions meet the requirements of the task. It is measured using evaluation criteria appropriate to the target and application.

For regression, evaluation may consider the magnitude of numerical prediction errors. For classification, evaluation may consider correct and incorrect class assignments, including the different consequences of false positives and false negatives.

There is no single performance measure that is appropriate for every problem. Detailed evaluation methods are covered in the later chapters on model evaluation.

## 1.12 Overfitting and Underfitting

A supervised learning model should learn meaningful patterns without becoming unnecessarily complicated. Two important problems are overfitting and underfitting.

### 1.12.1 Underfitting

**Underfitting** occurs when a model is too simple to capture important patterns in the data.

An underfitted model may perform poorly on both training data and new data because it has not learned the relevant relationship adequately.

For example, if the relationship between two scientific variables is strongly nonlinear, an overly simple linear model may fail to represent the pattern.

### 1.12.2 Overfitting

**Overfitting** occurs when a model learns the training data too closely, including noise or accidental patterns that do not generalise to new observations.

An overfitted model may achieve very good performance on the training data but perform substantially worse on validation or test data.

For example, a highly complex model may create many small decision regions to match individual training observations. Some of these regions may represent random variation rather than a stable relationship.

### 1.12.3 Comparing the three situations

| Situation | Training performance | Performance on new data | General interpretation |
|---|---|---|---|
| Underfitting | Often poor | Often poor | Model is too simple or has not learned enough |
| Appropriate fit | Good | Good | Model captures useful patterns |
| Overfitting | Very good | Noticeably poorer | Model has learned training-specific noise or detail |

These are conceptual descriptions. Actual performance must be examined using suitable data splits and evaluation measures.

### 1.12.4 Controlling overfitting

Possible approaches include using more representative training data, restricting unnecessary model complexity, selecting suitable features, applying regularisation where appropriate, using validation data for model selection, applying pruning to decision trees and using cross-validation when suitable.

The specific methods depend on the algorithm. Tree pruning will be studied in the Decision Tree and CART chapters, while regularisation will be discussed in the relevant model chapters.

## 1.13 Scientific and Engineering Applications

Supervised learning can be applied to many scientific and engineering problems, provided that suitable labelled data are available.

### 1.13.1 Semiconductor device quality prediction

**Objective:** Predict whether a manufactured device will pass a quality test.

Possible features include process temperature, film thickness, deposition duration and electrical measurements available before the quality decision.

Target: Pass or Fail.

Problem type: Binary classification.

The features must be selected according to when the prediction is intended to be made. Measurements obtained only after the quality test should not be used to claim an early prediction.

### 1.13.2 Material property estimation

**Objective:** Estimate the strength of a material from its composition and processing conditions.

Possible features include material composition, processing temperature and processing duration.

Target: Measured strength.

Problem type: Regression.

The training dataset should contain material samples for which both the input measurements and strength values are available.

### 1.13.3 Sensor-based prediction

**Objective:** Predict a sensor's measured response from operating conditions.

Possible features include applied voltage, temperature and other controlled experimental conditions.

Target: Measured sensor response.

Problem type: Regression when the response is numerical. If the objective is to assign the sensor state to categories such as Normal, Warning or Fault, the task becomes classification.

### 1.13.4 Banking and credit risk

**Objective:** Estimate whether a borrower will experience a defined credit event within a specified observation period.

Possible features include borrower characteristics, repayment history and account information available at the time of assessment.

Target: A clearly defined future credit outcome, such as default within a specified period.

Problem type: Often binary classification.

In this application, the definition of default, observation period, data availability and timing of features must be carefully specified. A model should not use information that becomes available only after the prediction date.

### 1.13.5 Important considerations in scientific applications

Before applying supervised learning, researchers should ask:

1. Is the prediction objective clearly defined?
2. Is a suitable target variable available?
3. Are the input features measured reliably?
4. Are the training observations representative of the intended application?
5. Are the features available at the time a prediction must be made?
6. Is the model evaluated on data independent of training?
7. Are the consequences of incorrect predictions understood?

A technically accurate model is not automatically a scientifically useful model. The prediction task must be meaningful, the data must be appropriate and the results must be interpreted in context.

## 1.14 Chapter Summary

- Supervised learning is a machine learning approach in which an algorithm learns from labelled examples.
- A dataset consists of observations and recorded variables.
- Features are the input variables used to make predictions.
- The target variable is the outcome that the model is intended to predict.
- Training is the process of estimating a model from labelled training observations.
- Supervised learning problems are broadly classified as regression or classification.
- Regression predicts numerical targets, while classification predicts categories.
- A model is trained using training data and evaluated using data kept separate for validation or testing.
- Inference is the application of a trained model to new observations.
- Generalisation describes the ability to predict effectively for observations not used during training.
- Underfitting occurs when a model is too simple to capture important patterns.
- Overfitting occurs when a model learns training-specific details that do not generalise.
- Data leakage can produce misleadingly optimistic evaluation results.
- The suitability of a supervised learning model depends on the prediction objective, data quality, evaluation procedure and application context.

## 1.15 Review Questions

### A. Short-answer questions

1. Define supervised learning.
2. Why is supervised learning described as learning from labelled data?
3. What is an observation in a dataset?
4. Define a feature and a target variable.
5. Distinguish between a feature and a target variable using a scientific example.
6. What is meant by model training?
7. Distinguish model parameters from hyperparameters.
8. What is inference in machine learning?
9. Define generalisation.
10. What is data leakage?

### B. Conceptual questions

1. Explain the supervised learning process using an example from semiconductor manufacturing.
2. Why should a model not be evaluated only on its training data?
3. Explain the difference between regression and classification with two examples of each.
4. Why does assigning numerical codes to categories not necessarily make a problem a regression task?
5. Explain the roles of training, validation and test datasets.
6. What is the difference between overfitting and underfitting?
7. Explain why a model prediction should not automatically be treated as a confirmed scientific result.
8. Give an example of data leakage in an engineering prediction problem and explain why it is problematic.

### C. Problem-formulation exercises

For each situation below, identify the likely input features, target variable and whether the problem is regression or classification.

1. Predicting the tensile strength of a material from its composition and processing temperature.
2. Predicting whether a semiconductor device will pass or fail a quality inspection.
3. Estimating crop yield from rainfall, soil measurements and temperature.
4. Classifying a material sample into one of four predefined categories.
5. Predicting whether a borrower will default within a specified future period.

### D. Application and discussion

1. Select a scientific or engineering problem from your area of interest. Describe how it could be formulated as a supervised learning problem.
2. Identify at least three possible features and one target variable for your selected problem.
3. Explain what historical data would be required to train a model for this problem.
4. Discuss two possible consequences of making an incorrect prediction in your selected application.

## 1.16 Practical Learning Activities

### Activity 1: Identify features and targets

Consider a hypothetical dataset containing the following columns:

- Sample ID
- Material composition
- Processing temperature
- Processing duration
- Film thickness
- Measured electrical resistance
- Quality status

Tasks:

1. Identify the observation represented by each row.
2. Identify possible input features for predicting quality status.
3. Identify the target variable.
4. State whether predicting quality status is a regression or classification task.
5. Suggest a numerical target that could be predicted using the same dataset, if an appropriate measurement were available.

### Activity 2: Formulate a prediction problem

Choose one application from semiconductor science, nanotechnology, electronics, materials science or another scientific field.

Prepare a short report containing:

1. The prediction objective.
2. The unit of observation.
3. At least three candidate features.
4. The target variable.
5. Whether the task is regression or classification.
6. The historical data required.
7. One possible source of data leakage.
8. One limitation of the proposed prediction task.

### Activity 3: Training, validation and test data

A dataset contains 2,000 labelled observations.

1. Propose a possible training, validation and test split.
2. Calculate the number of observations assigned to each subset.
3. Explain why the test dataset should be kept separate during model development.
4. Explain why a random split may not be appropriate for every time-dependent dataset.

## Key Terminology

| Term | Meaning |
|---|---|
| Supervised learning | Learning a relationship from labelled examples |
| Dataset | Collection of observations and variables |
| Observation | One recorded case or unit |
| Feature | Input variable used for prediction |
| Target variable | Output that the model is intended to predict |
| Label | Known class or target value associated with an observation |
| Training | Process of fitting a model using training data |
| Model | Learned representation used to produce predictions |
| Parameter | Quantity estimated during model fitting |
| Hyperparameter | Model setting selected during model development |
| Regression | Prediction of a numerical target |
| Classification | Prediction of a categorical target |
| Validation dataset | Data used for model selection and tuning |
| Test dataset | Data reserved for final performance evaluation |
| Inference | Applying a trained model to new inputs |
| Generalisation | Ability to perform well on new observations |
| Overfitting | Learning training-specific details that do not generalise |
| Underfitting | Failing to capture important patterns |
| Data leakage | Use of information that improperly influences training or evaluation |

## Suggested References for Further Reading

1. James, G., Witten, D., Hastie, T., Tibshirani, R. and Taylor, J. *An Introduction to Statistical Learning: With Applications in Python*. Springer.
2. Géron, A. *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow*. O'Reilly Media.
3. Bishop, C. M. *Pattern Recognition and Machine Learning*. Springer.
