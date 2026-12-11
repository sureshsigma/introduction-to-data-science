# Chapter 1 — Introduction to Predictive Modelling

## Learning objectives

After studying this chapter, students should be able to:

- explain the meaning and purpose of predictive modelling;
- distinguish descriptive, diagnostic, predictive and prescriptive analytics;
- identify a prediction problem in a scientific or industrial setting;
- distinguish the target variable from predictor variables;
- differentiate classification and regression problems;
- explain the difference between prediction and causal explanation; and
- outline the broad stages involved in developing and using a predictive model.

## 1.1 Why do we need predictive modelling?

Scientific and industrial activities generate large amounts of data. Sensors record temperature, pressure, voltage and current. Laboratories record material composition, processing conditions and measured properties. Manufacturing systems record machine settings, inspection results and product quality.

Analysing these records helps us understand what has already happened. In many situations, however, we also want to estimate an outcome that has not yet been observed.

Consider the following questions:

- Can sensor measurements help identify whether a semiconductor manufacturing process is likely to produce a defective item?
- Can the measured composition and processing conditions of a material help estimate its electrical conductivity?
- Can temperature and vibration readings indicate whether a machine is likely to require maintenance?
- Can past environmental observations help estimate tomorrow's particulate concentration?

These are examples of prediction-oriented questions. Rather than merely describing existing observations, we use available information to estimate an unknown or future outcome. Predictive modelling provides a systematic way to do this.

## 1.2 Meaning of predictive modelling

**Predictive modelling** is the process of developing and using a mathematical or computational model to estimate an unknown, unobserved or future outcome from relevant information.

A predictive model identifies a relationship between available input information and an outcome of interest. Once developed, the model can be applied to new observations for which the outcome is not yet known.

A general representation is:

$$
\widehat{Y} = f(X_1, X_2, \ldots, X_p)
$$

where:

- $Y$ is the outcome or target variable;
- $X_1, X_2, \ldots, X_p$ are input or predictor variables;
- $f(\cdot)$ represents the model; and
- $\widehat{Y}$ is the predicted value of the outcome.

The hat symbol in $\widehat{Y}$ indicates an estimated or predicted value. The actual outcome $Y$ may be known for historical observations, but it is not yet known when making a prediction for a new case.

The function $f$ may be based on a statistical equation, a rule-based method or a machine-learning algorithm. Predictive modelling is therefore not limited to machine learning.

### Example: estimating material conductivity

Suppose a research team studies how material composition and processing temperature relate to electrical conductivity. Let:

- $X_1$ represent the concentration of a selected constituent;
- $X_2$ represent processing temperature; and
- $Y$ represent measured electrical conductivity.

A predictive model may estimate conductivity for a new material sample using its composition and processing temperature:

$$
\widehat{Y} = f(X_1, X_2)
$$

The model does not directly measure the new sample's conductivity. It provides an estimate based on patterns learned from previously observed samples.

## 1.3 Analytics: four broad perspectives

Data analytics is often discussed through four broad perspectives: descriptive, diagnostic, predictive and prescriptive analytics. They represent different kinds of questions that can be asked of data.

| Type of analytics | Main question | Example in a manufacturing setting |
|---|---|---|
| Descriptive | What happened? | What proportion of products failed inspection last month? |
| Diagnostic | Why might it have happened? | Which process conditions were associated with the increase in failures? |
| Predictive | What is likely to happen? | Is the next product likely to fail inspection? |
| Prescriptive | What action should be considered? | Which process adjustment may reduce the predicted risk of failure? |

### 1.3.1 Descriptive analytics

Descriptive analytics summarises historical or current data. It uses measures such as mean, median, standard deviation, frequency, percentage and graphical summaries.

For example, a laboratory may calculate the average conductivity of 100 material samples and display the distribution using a histogram.

### 1.3.2 Diagnostic analytics

Diagnostic analytics investigates patterns and possible reasons behind an observed result. It may use comparisons, cross-tabulations, correlation analysis, visualisation and statistical tests.

For example, if product failures increased during a particular production period, analysts may compare failure rates across machines, shifts or process settings.

An observed association does not automatically establish a cause. Further investigation and an appropriate study design may be required.

### 1.3.3 Predictive analytics

Predictive analytics uses data and predictive models to estimate outcomes for cases of interest. It includes problem definition, data preparation, model development, evaluation, prediction and interpretation.

For example, a model may estimate whether a newly manufactured component is likely to pass or fail a quality inspection.

### 1.3.4 Prescriptive analytics

Prescriptive analytics supports decisions by evaluating possible actions in the light of objectives, constraints and predicted outcomes.

For example, if a model identifies an elevated risk of product failure, process engineers may evaluate alternative settings. The final action should also consider engineering constraints, safety and experimental evidence.

These four perspectives are useful ways to classify analytical questions. They are not necessarily four compulsory stages that every project must follow in a fixed order.

## 1.4 What makes a problem a prediction problem?

A problem is suitable for predictive modelling when there is:

1. **An outcome of interest:** the quantity or category we want to estimate.
2. **Available input information:** measurements or attributes that may help estimate the outcome.
3. **A collection of relevant observations:** historical or experimental cases that provide information about the relationship between inputs and outcomes.
4. **A defined prediction task:** a clear statement of what must be predicted, for which cases and at what point in time.
5. **A way to evaluate predictions:** observed outcomes or another defensible reference against which predictions can be assessed.

A useful problem statement identifies the unit of analysis, the target, the available predictors and the time at which a prediction must be made.

### Example: semiconductor quality prediction

Suppose a manufacturing dataset contains sensor readings and a quality outcome for each production unit.

- Unit of analysis: one production unit.
- Target: quality status, such as pass or fail.
- Predictors: sensor measurements available before the quality decision.
- Prediction task: estimate the quality status of a new production unit.
- Evaluation: compare predicted status with the subsequently observed inspection result.

The exact physical meaning and measurement units of individual sensor columns must be taken from the dataset documentation. Column numbers alone should not be assigned invented physical interpretations.

## 1.5 Target variables and predictor variables

The **target variable** is the outcome that a predictive model is designed to estimate. It is also called the response or dependent variable in many statistical contexts.

**Predictor variables** are the input variables used by the model to estimate the target. They may also be called explanatory variables, features or input variables, depending on the method and context.

For a dataset containing $n$ observations and $p$ predictors, the data can be represented as:

$$
\begin{array}{c|cccc|c}
\text{Observation} & X_1 & X_2 & \cdots & X_p & Y \\\\
\hline
1 & x_{11} & x_{12} & \cdots & x_{1p} & y_1 \\\\
2 & x_{21} & x_{22} & \cdots & x_{2p} & y_2 \\\\
\vdots & \vdots & \vdots & \ddots & \vdots & \vdots \\\\
n & x_{n1} & x_{n2} & \cdots & x_{np} & y_n
\end{array}
$$

Here, each row represents an observation, each $X_j$ represents a predictor column, and $Y$ represents the target column.

The choice of predictors must respect the intended time of prediction. Information that becomes available only after the outcome has occurred must not be used as an input for an earlier prediction. Such use can produce data leakage and misleadingly optimistic evaluation.

## 1.6 Two common prediction tasks: regression and classification

The nature of the target variable determines the broad form of the prediction task.

### 1.6.1 Regression

Regression is used when the target is a numerical quantity.

Examples include:

- predicting electrical conductivity;
- estimating tensile strength;
- predicting the temperature of a process;
- estimating the remaining useful life of a component, when expressed as a numerical duration.

A regression model produces a numerical prediction:

$$
\widehat{Y} = f(X_1, X_2, \ldots, X_p)
$$

For example, if the target is conductivity measured in a specified unit, the prediction is a numerical estimate in that unit.

### 1.6.2 Classification

Classification is used when the target represents a category or class.

Examples include:

- pass or fail;
- defective or non-defective;
- normal or abnormal operating condition;
- one of several material categories.

A classification model estimates a class or, in many methods, a probability associated with each class. For a binary outcome, a model may estimate:

$$
\widehat{P}(Y=1 \mid X)
$$

where $Y=1$ denotes one of the two classes and $X$ represents the predictor information. A decision threshold may then be used to convert the estimated probability into a class label.

The threshold should be selected with regard to the costs of different errors and the practical purpose of the model. A threshold of 0.5 is not automatically appropriate for every application.

| Feature | Regression | Classification |
|---|---|---|
| Target | Numerical | Categorical |
| Example target | Conductivity | Pass/fail status |
| Typical output | Predicted numerical value | Predicted class or class probability |

## 1.7 Prediction and explanation are not the same

Prediction and explanation are related but different objectives.

- **Prediction** focuses on estimating an outcome accurately for cases not used to develop the model.
- **Explanation** focuses on understanding relationships and the reasons an outcome occurs.

A variable may improve prediction without being a cause of the outcome. Similarly, a variable that is scientifically important may not improve prediction substantially in a particular dataset.

For example, sensor readings may help predict whether a product will fail. This does not by itself prove that changing any one sensor reading will prevent failure. The sensor may be an indicator of another underlying process condition.

Causal conclusions require suitable study designs, assumptions and domain knowledge. Predictive performance alone is not proof of causation.

## 1.8 Broad stages of a predictive modelling project

A predictive modelling project commonly includes the following activities:

1. **Define the problem:** specify the outcome, intended use, unit of analysis and prediction time.
2. **Collect and understand data:** identify data sources, variables, units, coverage and limitations.
3. **Prepare data:** examine missing values, duplicates, inconsistent records, unusual values and data types.
4. **Explore the data:** use summaries and visualisations to understand distributions and relationships.
5. **Develop a model:** select an appropriate statistical or computational approach.
6. **Evaluate the model:** assess performance using data and measures appropriate to the task.
7. **Use the model:** generate predictions for new observations.
8. **Monitor and review:** check whether data patterns and model performance change over time.

These activities may be iterative. For example, exploratory analysis may reveal a data-quality issue that requires additional preparation, or evaluation may show that the original problem definition needs revision.

At this stage, the purpose is to understand the overall workflow. The next chapter introduces machine learning and explains how some models learn patterns from data.

## 1.9 Advantages and limitations of predictive modelling

### Advantages

- It can support earlier identification of potential problems.
- It can help estimate quantities that are difficult, expensive or time-consuming to measure directly.
- It can support consistent decisions when used with suitable procedures.
- It can reveal patterns in large and complex datasets.
- It can assist planning, resource allocation and quality monitoring.

### Limitations

- Predictions depend on the quality and relevance of the data.
- Historical patterns may not continue under changed conditions.
- Biased or unrepresentative data can produce unreliable predictions.
- A model may perform well on historical data but poorly on new data.
- Predictions contain uncertainty and should not be treated as guaranteed outcomes.
- Predictive models do not automatically establish causal relationships.
- Human review, domain knowledge and responsible use remain important.

## 1.10 Chapter summary

Predictive modelling uses mathematical or computational models to estimate unknown or future outcomes from available information. A prediction problem requires a clearly defined target, suitable predictors, relevant observations and a defensible evaluation approach.

Descriptive analytics summarises what happened, diagnostic analytics investigates possible reasons, predictive analytics estimates what may happen, and prescriptive analytics supports the selection of actions. Regression is used for numerical targets, whereas classification is used for categorical targets.

Prediction is not the same as causal explanation. A model can identify useful patterns without proving that a predictor causes the outcome. Predictive modelling projects therefore require careful problem definition, data preparation, evaluation and monitoring.

## Review questions

1. Define predictive modelling.
2. Distinguish descriptive, diagnostic, predictive and prescriptive analytics with one example each.
3. What is a target variable? How does it differ from a predictor variable?
4. Explain the difference between regression and classification.
5. A researcher wants to estimate the electrical conductivity of a new material from its composition. Identify the target and possible predictors.
6. A factory wants to predict whether a product will pass or fail inspection. Is this a regression or classification problem? Explain.
7. Distinguish prediction from causal explanation.
8. What is data leakage? Why can it produce misleading model evaluation?
9. List the broad stages of a predictive modelling project.
10. State four limitations of predictive modelling.

## Practical and discussion activities

1. Identify one prediction problem from nanoscience, electronics or materials science. State its unit of analysis, target and possible predictors.
2. Classify the following targets as numerical or categorical: conductivity, product status, temperature, material type and tensile strength.
3. For a semiconductor quality dataset, discuss what information should be available at the time a prediction is made. Identify any information that would be unavailable or inappropriate as a predictor.
4. Take a familiar scientific problem and write one descriptive, one diagnostic, one predictive and one prescriptive question for it.
