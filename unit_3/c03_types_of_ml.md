# Chapter 3 — Types of Machine Learning

## Learning objectives

After studying this chapter, students should be able to:

- explain the broad categories of machine learning;
- distinguish supervised, unsupervised and reinforcement learning;
- explain classification and regression as supervised learning tasks;
- describe clustering as an unsupervised learning task;
- identify examples of machine-learning tasks in science and engineering; and
- select a broad learning approach based on the available data and the problem objective.

## 3.1 Introduction

Machine learning includes different approaches because learning problems do not all have the same structure.

In some problems, the dataset contains examples with known outcomes. The objective is to learn a relationship between inputs and those outcomes. In other problems, the outcomes are not supplied, and the objective is to discover structure or groups in the data. In another class of problems, an agent learns by interacting with an environment and receiving feedback.

These differences lead to three broad learning categories:

1. Supervised learning
2. Unsupervised learning
3. Reinforcement learning

The categories describe broad learning settings. Many practical systems combine more than one approach.

## 3.2 Supervised learning

**Supervised learning** is a machine-learning approach in which an algorithm learns from examples containing input features and known target values.

Each training observation contains:

- input information, represented by features $X$; and
- a known outcome, represented by target $Y$.

The algorithm uses these labelled examples to estimate a model that can produce outputs for new observations.

A general representation is:

$$
(X,Y) \longrightarrow \text{Learning algorithm}
\longrightarrow \text{Trained model}
$$

Supervised learning is commonly used for regression and classification.

### 3.2.1 Regression

Regression is a supervised learning task in which the target variable is numerical.

Examples:

- predicting electrical conductivity from material composition;
- estimating tensile strength from processing conditions;
- predicting a sensor's measured temperature;
- estimating the concentration of a substance from instrument readings.

A model estimates a numerical outcome:

$$
\widehat{Y} = f(X_1,X_2,\ldots,X_p)
$$

where $\widehat{Y}$ is the predicted numerical value and $X_1,\ldots,X_p$ are the input features.

#### Illustrative example

Suppose researchers have measurements of processing temperature and composition for a collection of material samples, along with the measured conductivity of each sample. They can use these labelled examples to develop a regression model.

For a new sample, the model estimates conductivity from its recorded input features. The predicted value should be compared with an actual measurement when one becomes available.

### 3.2.2 Classification

Classification is a supervised learning task in which the target variable represents a category or class.

Examples:

- classifying a semiconductor product as pass or fail;
- classifying a signal as normal or abnormal;
- identifying a microscopy image as belonging to one of several documented material categories;
- classifying an observation into predefined quality levels.

For a binary classification problem, a model may estimate the probability of a selected class:

$$
\widehat{P}(Y=1\mid X)
$$

A rule or threshold can be used to assign a class based on the estimated probability. The threshold should reflect the application and the relative consequences of different types of classification error.

### Regression and classification compared

| Feature | Regression | Classification |
|---|---|---|
| Target type | Numerical | Categorical |
| Example | Conductivity | Pass/fail |
| Model output | Numerical estimate | Class or class probability |
| Example scientific use | Estimate material property | Identify defective product |

## 3.3 Unsupervised learning

**Unsupervised learning** is a machine-learning approach in which an algorithm analyses input data without a supplied target label for each observation.

The objective may be to discover groups, patterns, structure or unusual observations in the data.

Unlike supervised learning, the algorithm is not trained using a known target value for each observation.

### 3.3.1 Clustering

Clustering is an unsupervised learning task that groups observations based on similarities or a chosen measure of distance.

For example, a researcher may have measurements from many material samples but no predefined category labels. A clustering algorithm may group samples with similar measured characteristics.

A cluster is a group produced by the algorithm. It does not automatically represent a scientifically established material class. Researchers must examine the variables, measurement conditions and domain meaning before interpreting the groups.

### 3.3.2 Dimensionality reduction

Dimensionality reduction aims to represent data using fewer variables or dimensions while retaining selected information or structure.

For example, a dataset may contain hundreds of sensor measurements. A dimensionality-reduction method may produce a smaller set of derived dimensions that can help visualise patterns or support further analysis.

The reduced dimensions may not have a direct physical interpretation. Interpretation depends on the method and the data.

### 3.3.3 Anomaly detection

Anomaly detection aims to identify observations that differ substantially from the dominant pattern or from an expected operating condition.

For example, an unusual combination of sensor readings in a manufacturing process may be flagged for investigation.

An anomaly is not necessarily an error or a defective product. It may represent a rare but valid condition, a measurement problem or an important event. Domain investigation is required.

## 3.4 Reinforcement learning

**Reinforcement learning** is a learning approach in which an agent learns to select actions by interacting with an environment and receiving feedback in the form of rewards or penalties.

The main elements are:

- **Agent:** the learner or decision-making system.
- **Environment:** the system or setting with which the agent interacts.
- **State:** information describing the current situation.
- **Action:** a choice made by the agent.
- **Reward:** feedback indicating the desirability of an outcome.

A simplified interaction cycle is:

$$
\text{State}
\rightarrow
\text{Agent chooses action}
\rightarrow
\text{Environment responds}
\rightarrow
\text{Reward and next state}
$$

The agent aims to learn a strategy, often called a policy, that selects actions to maximise cumulative reward over time.

### Example: process control simulation

Imagine a simulated manufacturing process in which an agent selects control actions based on the current process state. The simulation returns feedback based on product quality, energy use or process stability.

Through repeated interaction, the agent may learn a policy that achieves a defined objective. A simulation is useful for experimentation because testing arbitrary actions directly on real equipment could be unsafe or costly.

Reinforcement learning is different from supervised learning: the agent is not simply given a fixed table of correct action labels for every situation. It learns through interaction and feedback.

## 3.5 Comparison of the three broad learning approaches

| Aspect | Supervised learning | Unsupervised learning | Reinforcement learning |
|---|---|---|---|
| Training information | Features and known targets | Features without supplied target labels | Interaction with an environment and feedback |
| Main objective | Learn to predict target values | Discover structure or patterns | Learn actions or a policy to maximise reward |
| Typical tasks | Regression, classification | Clustering, dimensionality reduction, anomaly detection | Sequential decision-making and control |
| Example | Predict pass/fail status | Group similar material samples | Learn a control strategy in a simulator |

## 3.6 Choosing an approach

The choice of learning approach depends on the question and the available information.

| Research or engineering question | Available information | Broad approach |
|---|---|---|
| Predict conductivity from labelled sample measurements | Features and measured conductivity | Supervised regression |
| Predict whether a product will pass inspection | Features and known pass/fail outcomes | Supervised classification |
| Discover groups among samples with no category labels | Measurements but no target labels | Unsupervised clustering |
| Identify unusual sensor patterns | Sensor data and a definition of unusual behaviour | Anomaly detection |
| Learn a sequence of actions in a process simulator | States, actions and reward feedback | Reinforcement learning |

The table provides broad guidance. Actual method selection requires examination of data size, measurement quality, assumptions, evaluation criteria and the consequences of errors.

## 3.7 A note on labelled and unlabelled data

A **labelled dataset** contains the target or class information needed for a supervised learning task. An **unlabelled dataset** contains input observations without supplied target labels.

For example:

- A set of microscopy images with expert-assigned material categories is labelled.
- A set of microscopy images without category assignments is unlabelled.

Label creation may require expert effort, experimental measurements or quality inspection. Labels can also contain errors or disagreements. Their reliability is therefore important.

## 3.8 Evaluation depends on the learning task

Different learning tasks require different evaluation methods.

- Regression may be evaluated using measures such as mean absolute error or root mean squared error.
- Classification may be evaluated using a confusion matrix, accuracy, precision, recall and other measures appropriate to the problem.
- Clustering may be evaluated using internal measures, stability checks or comparison with suitable external information.
- Reinforcement learning may be evaluated through accumulated reward, task success, safety and performance across repeated trials.

A single measure is not suitable for every problem. For example, accuracy alone may be misleading when one class is much more common than another. Evaluation should reflect the objective and the cost of different errors.

## 3.9 Chapter summary

Machine learning can be broadly grouped into supervised, unsupervised and reinforcement learning.

Supervised learning uses examples with known target values and includes regression for numerical targets and classification for categorical targets. Unsupervised learning analyses data without supplied target labels and includes tasks such as clustering, dimensionality reduction and anomaly detection. Reinforcement learning involves an agent interacting with an environment and learning from rewards or penalties.

The appropriate approach depends on the problem objective, the available data and the way performance will be evaluated. A method's output must be interpreted in the context of the scientific or engineering problem.

## Review questions

1. Name and explain the three broad categories of machine learning.
2. What is supervised learning?
3. Distinguish regression and classification with examples.
4. What is unsupervised learning?
5. Explain clustering with a scientific example.
6. What is dimensionality reduction?
7. What is anomaly detection? Why is an anomaly not necessarily an error?
8. Explain the agent, environment, state, action and reward in reinforcement learning.
9. Distinguish labelled and unlabelled datasets.
10. Select a suitable broad learning approach for each of the following:
   - estimating conductivity from labelled measurements;
   - grouping material samples when no class labels are available;
   - predicting whether a product will fail inspection;
   - learning a control strategy in a process simulator.

## Practical and discussion activities

1. Prepare one example each of regression, classification and clustering from nanoscience or electronics.
2. Create a small labelled dataset with at least five observations and identify its features and target.
3. Describe how an unlabelled dataset of material measurements could be explored using clustering.
4. Draw a reinforcement-learning interaction diagram and label its five main elements.
5. Explain why the interpretation of clusters and anomalies requires domain knowledge.
