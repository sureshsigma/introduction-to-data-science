# Chapter 2 — Introduction to Machine Learning

## Learning objectives

After studying this chapter, students should be able to:

- explain the meaning of machine learning;
- describe how a machine-learning model learns patterns from data;
- distinguish traditional rule-based programming from machine learning;
- identify observations, features and target variables in a dataset;
- explain training, validation and testing at an introductory level;
- distinguish model training from prediction or inference; and
- recognise the importance of generalisation and data quality.

## 2.1 From predictive modelling to machine learning

In the previous chapter, predictive modelling was introduced as the process of developing and using a model to estimate an unknown or future outcome.

A natural question follows: how can a model be developed when the relationship between the input variables and the outcome is not fully known?

One approach is to specify a mathematical form using statistical reasoning and estimate its parameters from data. Another approach is to use algorithms that learn patterns from examples. These data-driven approaches form an important part of **machine learning**.

For example, a semiconductor manufacturing process may generate many sensor measurements for each production unit. Engineers may not know a simple equation that combines all these measurements to predict product quality. A machine-learning algorithm can examine examples containing sensor measurements and known quality outcomes, and learn a model that may help predict the quality status of new units.

Machine learning is one family of approaches that can be used to develop predictive models. Not all predictive modelling uses machine learning, and not every machine-learning task is predictive in the sense of forecasting a future value.

## 2.2 Meaning of machine learning

**Machine learning (ML)** is a field of computing and artificial intelligence concerned with algorithms that use data or experience to improve their performance on a task.

In a typical data-driven learning task, an algorithm is supplied with examples. It identifies patterns or relationships in those examples and produces a model. The model can then be used on new data.

A simplified learning process is:

$$
\text{Data} \longrightarrow \text{Learning algorithm}
\longrightarrow \text{Trained model}
$$

The trained model can then be applied to new observations:

$$
\text{New data} \longrightarrow \text{Trained model}
\longrightarrow \text{Output}
$$

The output may be a predicted numerical value, a class, a group assignment or another result depending on the learning task.

Machine learning does not mean that a computer learns in the same way as a human being. It refers to computational procedures that adjust model parameters or structure using data according to a defined objective.

## 2.3 Traditional programming and machine learning

In traditional rule-based programming, a programmer writes explicit instructions to transform inputs into outputs.

In a typical supervised machine-learning setting, examples of inputs and desired outputs are provided to a learning algorithm. The algorithm uses these examples to construct a model.

| Aspect | Traditional rule-based programming | Supervised machine learning |
|---|---|---|
| Main input to development | Data and explicitly written rules | Data containing inputs and known outcomes |
| Main development activity | Programmer specifies logic | Algorithm estimates a model from examples |
| Result | Program implementing rules | Trained model |
| Example | A fixed rule flags temperature above a specified limit | A model learns patterns associated with equipment failure |

This is a simplified comparison. Real systems often combine programmed rules, statistical methods and machine-learning models.

### Example

Suppose an inspection system flags a product whenever a measured thickness exceeds a fixed engineering limit. This can be implemented using an explicit rule.

Now suppose product quality depends on many sensor readings and their combined patterns. A supervised learning algorithm may use historical examples with known pass/fail outcomes to estimate a classification model.

The machine-learning model does not remove the need for engineering knowledge. Domain knowledge is important when choosing variables, defining outcomes, evaluating errors and deciding how predictions should be used.

## 2.4 Data, observations, features and targets

Machine-learning datasets are commonly organised as rows and columns.

- An **observation** is one case or record, such as one material sample or one manufactured component.
- A **feature** is an input variable used by a model.
- A **target** is the outcome to be learned or estimated in a supervised learning task.
- A **dataset** is a collection of observations and their recorded variables.

Suppose a dataset contains 500 material samples. For each sample, researchers record three measurements and the measured conductivity.

| Sample | Feature 1 | Feature 2 | Feature 3 | Target: conductivity |
|---|---:|---:|---:|---:|
| 1 | 2.1 | 450 | 0.35 | 12.4 |
| 2 | 1.8 | 470 | 0.42 | 10.9 |
| 3 | 2.4 | 430 | 0.31 | 14.1 |

The numerical values are illustrative. The three feature columns are inputs, and conductivity is the target. The target's unit and the physical meaning of each feature must be specified by the study or dataset documentation.

In matrix notation, the feature data may be represented by $X$, and the target by $Y$:

$$
X =
\begin{bmatrix}
x_{11} & x_{12} & \cdots & x_{1p} \\\\
x_{21} & x_{22} & \cdots & x_{2p} \\\\
\vdots & \vdots & \ddots & \vdots \\\\
x_{n1} & x_{n2} & \cdots & x_{np}
\end{bmatrix}
$$

Here, $n$ is the number of observations and $p$ is the number of features. For a single target, $Y$ contains the corresponding outcome for each observation.

## 2.5 How does a machine-learning model learn?

The exact learning procedure depends on the algorithm. In a supervised learning task, the general process is:

1. Provide training examples containing features and known target values.
2. Select a learning algorithm and specify its settings.
3. The algorithm uses the examples to estimate model parameters.
4. The fitted model is evaluated on data not used to fit it.
5. If the performance is suitable for the intended purpose, the model may be used to make predictions on new observations.

A model can be represented generally as:

$$
\widehat{Y} = f(X;\theta)
$$

where:

- $X$ represents the input features;
- $f$ represents the model form;
- $\theta$ represents parameters estimated during training; and
- $\widehat{Y}$ represents the model output.

Training is the process of estimating or adjusting $\theta$ using the training data according to an algorithm-specific objective. Different algorithms use different model structures and optimisation procedures.

### A simple conceptual example

Imagine that a set of labelled examples contains sensor measurements for products that passed or failed inspection. During training, a supervised learning algorithm searches for patterns in the measurements that help distinguish the two classes.

After training, a new product's sensor measurements are supplied to the model. The model produces an estimated class or probability. The actual class is then established through the inspection process and can be used later to evaluate the prediction.

## 2.6 Training, validation and testing data

A model must be evaluated on observations that were not used to fit it. Otherwise, evaluation may simply reflect how well the model represents the examples it has already seen.

A dataset may be divided into three parts:

- **Training set:** used to fit the model.
- **Validation set:** used during model development to compare alternatives or tune settings.
- **Test set:** held back for a final, less biased assessment of the selected model.

A common conceptual division is shown below. The exact proportions depend on dataset size, structure and the evaluation design.

$$
\text{Complete dataset}
\rightarrow
\begin{cases}
\text{Training data}\\
\text{Validation data}\\
\text{Test data}
\end{cases}
$$

For example, a dataset might be divided into 70% training, 15% validation and 15% testing. These percentages are only an illustration, not a universal rule.

### Why must the test data be separate?

If the same observations are repeatedly used to fit and assess a model, the evaluation may become overly optimistic. A separate test set helps estimate how well the model performs on data that were not used during model development.

For time-dependent data, a random split may be inappropriate. Training on future observations and testing on earlier observations can create an unrealistic evaluation. The split should reflect how the model will be used.

## 2.7 Training and prediction (inference)

Two important activities should be distinguished:

**Training:** the algorithm uses training data to estimate the model.

**Prediction or inference:** the trained model is applied to new input data to produce an output.

For a supervised model:

$$
\text{Training: } (X_{\text{train}},Y_{\text{train}})
\longrightarrow \widehat{f}
$$

$$
\text{Prediction: } X_{\text{new}}
\longrightarrow \widehat{Y}_{\text{new}}
$$

The notation $\widehat{f}$ denotes the fitted model. The model is not normally retrained from scratch every time a new prediction is requested. In some applications, however, models are updated periodically or continuously under controlled procedures.

## 2.8 Generalisation, overfitting and underfitting

A useful machine-learning model should perform well not only on training examples but also on new observations from the intended application.

**Generalisation** refers to a model's ability to perform appropriately on previously unseen data drawn from the relevant application setting.

### Overfitting

Overfitting occurs when a model captures details or noise specific to the training data and consequently performs poorly on new data.

A highly complex model may fit the training observations extremely well but fail to generalise.

### Underfitting

Underfitting occurs when a model is too simple or insufficiently trained to capture important patterns in the data. It performs poorly even on the training data.

| Situation | Training performance | Performance on new data |
|---|---|---|
| Underfitting | Poor | Poor |
| Appropriate fit | Good | Good |
| Overfitting | Very good | Poor or substantially worse |

The objective is not simply to maximise training accuracy. The objective is to develop a model that performs reliably on relevant new observations.

## 2.9 Why data quality matters in machine learning

A learning algorithm uses the information supplied to it. Errors and limitations in the data can therefore affect the resulting model.

Important data-quality concerns include:

- missing values;
- duplicate observations;
- incorrect or inconsistent measurements;
- unusual values and outliers;
- incorrect data types;
- unrepresentative samples;
- imbalanced target classes; and
- data leakage.

For example, if a manufacturing dataset contains a large number of repeated records, the model may appear to have more independent information than it actually does. If the test set contains near-duplicates of training observations, evaluation may be misleading.

Data preparation should be guided by the scientific meaning of the variables and the intended analysis. Automatically deleting or replacing values without investigation can remove important information.

## 2.10 Applications of machine learning

Machine learning is used in many fields.

| Field | Example application | Possible task |
|---|---|---|
| Materials science | Estimate a material property from composition and process conditions | Regression |
| Semiconductor manufacturing | Identify products likely to fail quality inspection | Classification |
| Electronics | Detect abnormal behaviour from circuit measurements | Classification or anomaly detection |
| Environmental science | Estimate pollutant concentration from observations | Regression |
| Healthcare research | Support analysis of risk patterns in appropriately governed data | Classification or regression |
| Astronomy | Group objects using measured characteristics | Clustering |

The suitability of machine learning depends on the availability and quality of data, the scientific question, the evaluation method and the consequences of errors.

## 2.11 Advantages and limitations of machine learning

### Advantages

- It can identify complex patterns in large datasets.
- It can model relationships that are difficult to express using simple fixed rules.
- It can support classification, regression, clustering and other analytical tasks.
- Models can be applied repeatedly to new observations.
- Performance can be evaluated and improved using systematic procedures.

### Limitations

- Machine learning depends on the quality and representativeness of data.
- Models can overfit and fail to generalise.
- Some models are difficult to interpret.
- Biased data can produce biased results.
- Model performance can deteriorate when real-world conditions change.
- Training and deployment may require computational resources and technical expertise.
- A model's output is not automatically a scientifically valid explanation or a safe decision.

## 2.12 Chapter summary

Machine learning is a field of computing and artificial intelligence in which algorithms use data or experience to improve performance on a task. In supervised learning, examples contain input features and known target values. An algorithm uses training examples to estimate a model, which can then be applied to new observations.

Training, validation and testing serve different purposes. A model should be evaluated on data not used to fit it, and the evaluation design should reflect the intended use. Generalisation is essential: a model that performs well only on training data is not necessarily useful. Data quality, domain knowledge and responsible evaluation are central to successful machine learning.

## Review questions

1. Define machine learning.
2. Explain the difference between traditional rule-based programming and supervised machine learning.
3. What is an observation? What is a feature? What is a target variable?
4. Describe the general process by which a supervised learning algorithm develops a model.
5. Distinguish training, validation and testing datasets.
6. What is the difference between model training and prediction?
7. Explain generalisation.
8. Distinguish overfitting from underfitting.
9. Why is data quality important in machine learning?
10. Give two examples of machine-learning applications in science or engineering.

## Practical and discussion activities

1. Create a small table with at least five observations, three features and one numerical target for a hypothetical materials experiment.
2. Create a second example in which the target is categorical, such as pass/fail.
3. Explain how you would separate training and testing observations in a dataset collected over time.
4. Discuss how duplicate records or missing values could affect model development.
5. Identify one situation in which a fixed engineering rule may be preferable to a machine-learning model.
