# Chapter 3 — Logistic Regression

## Learning Outcomes

After studying this chapter, students should be able to:

1. Explain the relationship between simple linear regression, generalised linear models and logistic regression.
2. Describe the Bernoulli distribution and its use for modelling a binary response.
3. Explain why ordinary linear regression is generally unsuitable for modelling binary-response probabilities.
4. Derive the logistic regression model using the logit link function.
5. Explain the likelihood, log-likelihood and negative log-likelihood used to estimate logistic regression coefficients.
6. Interpret logistic regression coefficients and odds ratios.
7. Describe the assumptions and important diagnostic considerations of logistic regression.
8. Explain statistical inference using standard errors, confidence intervals, Wald tests, likelihood-ratio tests and deviance.
9. Distinguish calibration from discrimination and explain the Hosmer–Lemeshow goodness-of-fit test.
10. Explain how estimated probabilities may be converted into class decisions using a threshold.
11. Fit and interpret a logistic regression model using Python.

---

## 3.1 Revisiting the Linear Regression Problem

Regression is a statistical method used to describe and estimate the relationship between a response variable and one or more explanatory variables. In simple linear regression, the response variable is quantitative and the relationship between the conditional mean of the response and a predictor is represented by a straight line.

For an observation \(i\), the simple linear regression model is

$$
Y_i=\beta_0+\beta_1X_i+\varepsilon_i,
$$

where:

where:

- $Y_i$ is the observed response (dependent) variable for the $i$-th observation;
- $X_i$ is the explanatory (independent) variable for the $i$-th observation;
- $\beta_0$ is the intercept, representing the expected value of $Y_i$ when $X_i = 0$;
- $\beta_1$ is the slope coefficient, representing the expected change in $Y_i$ for a one-unit increase in $X_i$; and
- $\varepsilon_i$ is the random error term, representing the variation in $Y_i$ not explained by the regression model.

The model describes the conditional mean as

$$
E(Y_i\mid X_i)=\beta_0+\beta_1X_i,
$$

provided that the conditional mean of the error is zero.

The coefficients \(\beta_0\) and \(\beta_1\) are unknown population parameters. They are estimated from the observed data. Once estimates are obtained, the fitted value for observation \(i\) is

$$
\hat{Y}_i=\hat{\beta}_0+\hat{\beta}_1X_i.
$$

The residual is the difference between the observed response and its fitted value:

$$
e_i=Y_i-\hat{Y}_i.
$$

A positive residual means that the observed response is greater than the fitted value, whereas a negative residual means that the fitted value is greater than the observed response.

### 3.1.1 Ordinary Least Squares

Ordinary Least Squares (OLS) estimates the regression coefficients by choosing the values that minimise the sum of squared residuals:

$$
SSE(\beta_0,\beta_1)
=
\sum_{i=1}^{n}
\left[Y_i-(\beta_0+\beta_1X_i)\right]^2.
$$

The estimated coefficients are therefore

$$
(\hat{\beta}_0,\hat{\beta}_1)
=
\underset{\beta_0,\beta_1}{\operatorname{arg\,min}}
\sum_{i=1}^{n}
\left[Y_i-(\beta_0+\beta_1X_i)\right]^2.
$$

The notation \(\operatorname{arg\,min}\) means the parameter values at which the stated expression is smallest. The squared residuals make positive and negative errors contribute positively to the objective and give larger errors a greater contribution than smaller errors.

The mean squared error is

$$
MSE=\frac{1}{n}\sum_{i=1}^{n}(Y_i-\hat{Y}_i)^2.
$$

For a fixed dataset, minimising MSE gives the same coefficient estimates as minimising SSE because the two quantities differ only by the positive constant \(1/n\).


### 3.1.2 Why Is a Loss Function Required?

A loss function quantifies the discrepancy between observed outcomes and model predictions. It provides a numerical objective that can be minimised to estimate model parameters.

In linear regression, squared-error loss is commonly used. For a single observation, the squared-error loss is

$$
L_i=(Y_i-\hat{Y}_i)^2.
$$

For all observations, the total squared-error loss is

$$
L(\boldsymbol{\beta})
=
\sum_{i=1}^{n}(Y_i-\hat{Y}_i)^2.
$$

The coefficient estimates are selected to minimise this loss. Thus, the loss function connects the model's predictions to the procedure used to estimate its parameters.

Under the classical normal-error model, where the errors are independent and normally distributed with mean zero and constant variance, minimising the sum of squared errors is also equivalent to maximising the likelihood with respect to the regression coefficients. This connection will be useful when comparing linear regression with logistic regression.

---

## 3.2 A Binary Response Problem

Not every response variable is continuous. In many practical problems, the outcome records whether an event has occurred.

Consider a lending institution interested in whether a borrower defaults on a loan during a specified observation period. The response can be coded as

$$
Y_i=
\begin{cases}
1, & \text{if borrower }i\text{ defaults},\\
0, & \text{if borrower }i\text{ does not default}.
\end{cases}
$$

The values 1 and 0 are numerical codes for two possible outcomes. They do not imply that the distance between the outcomes has the same interpretation as a one-unit difference in a continuous measurement.

Other examples of binary responses include:

- whether a manufactured component is defective;
- whether a patient experiences a specified event;
- whether a customer responds to a marketing campaign; and
- whether a transaction is identified as fraudulent.

The modelling objective is generally not just to reproduce the observed 0 or 1. It is to estimate the probability of the event for given explanatory-variable values.

Let

$$
p_i=P(Y_i=1\mid X_i),
$$

where \(X_i\) represents the explanatory information for observation \(i\). Then

$$
P(Y_i=0\mid X_i)=1-p_i.
$$

### 3.2.1 The Bernoulli Distribution

A binary random variable can be represented using a Bernoulli distribution. We write

$$
Y_i\mid X_i\sim\operatorname{Bernoulli}(p_i).
$$

Its probability mass function is

$$
P(Y_i=y_i\mid X_i)
=
p_i^{y_i}(1-p_i)^{1-y_i},
\qquad y_i\in\{0,1\}.
$$

This expression gives the probability of either possible outcome:

- If \(y_i=1\), the expression becomes \(p_i\).
- If \(y_i=0\), the expression becomes \(1-p_i\).

The expected value and variance of a Bernoulli random variable are

$$
E(Y_i\mid X_i)=p_i
$$

and

$$
\operatorname{Var}(Y_i\mid X_i)=p_i(1-p_i).
$$

Since the response is coded as 0 or 1, its conditional expected value is exactly the conditional probability of observing 1. This makes probability estimation a natural modelling objective for a binary response.

### 3.2.2 Why Not Apply Ordinary Linear Regression Directly?

One might try to fit a linear regression model to a binary response:

$$
E(Y_i\mid X_i)=\beta_0+\beta_1X_i.
$$

Because the conditional mean of a 0–1 variable is a probability, the fitted value would be interpreted as an estimated probability. However, an unrestricted straight-line model can produce fitted values below 0 or above 1. Such values cannot be valid probabilities.

There is another issue. For a Bernoulli response, the conditional variance is

$$
\operatorname{Var}(Y_i\mid X_i)=p_i(1-p_i),
$$

which changes with $p_i$. It is therefore not generally constant across observations. This conflicts with the constant-variance assumption commonly used in the classical linear regression model.

These limitations motivate a model that relates explanatory variables to a probability while ensuring that the estimated probability remains between 0 and 1.

---

## 3.3 Generalised Linear Models

A Generalised Linear Model (GLM) extends the linear regression framework to response variables that may follow probability distributions other than the normal distribution.

A GLM has three main components.

### 3.3.1 Random Component

The random component specifies the probability distribution of the response variable. Examples include:

- Normal distribution for continuous responses in the classical linear model;
- Bernoulli distribution for binary responses;
- Binomial distribution for counts of successes in a fixed number of trials; and
- Poisson distribution for count responses.

For the binary-response problem considered here, the random component is Bernoulli:

$$
Y_i\mid X_i\sim\operatorname{Bernoulli}(p_i).
$$

### 3.3.2 Systematic Component

The systematic component is the linear predictor formed from explanatory variables:

$$
\eta_i
=
\beta_0+\beta_1X_{i1}+\beta_2X_{i2}
+\cdots+\beta_kX_{ik}.
$$

In vector notation,

$$
\eta_i=\boldsymbol{x}_i^{T}\boldsymbol{\beta},
$$

where \(\boldsymbol{x}_i\) contains the predictor values, including the intercept term, and \(\boldsymbol{\beta}\) contains the corresponding coefficients.

The linear predictor is linear in the model parameters. It need not be the same as the expected response.

### 3.3.3 Link Function

The link function connects the conditional expected response to the linear predictor. In a GLM,

$$
g(\mu_i)=\eta_i,
$$

where

$$
\mu_i=E(Y_i\mid X_i).
$$

For a Bernoulli response, \(\mu_i=p_i\). The link function transforms the probability to a scale on which a linear predictor can be used.

Different link functions are possible for binary-response models. Logistic regression uses the logit link:

$$
g(p_i)=\log\left(\frac{p_i}{1-p_i}\right).
$$

The logit maps probabilities strictly between 0 and 1 to the entire real number line. This makes it possible to model the transformed probability using a linear predictor.

---

## 3.4 Development of the Logistic Regression Model

### 3.4.1 Probability and Odds

Let \(p_i\) be the probability that the event of interest occurs. The probability of the event not occurring is \(1-p_i\).

The odds of the event are defined as the ratio of the probability that the event occurs to the probability that it does not occur:

$$
\operatorname{Odds}_i=\frac{p_i}{1-p_i}.
$$

For example, if the estimated probability of default is 0.20, then the odds of default are

$$
\frac{0.20}{1-0.20}=\frac{0.20}{0.80}=0.25.
$$

These odds can be expressed as 1 to 4: one unit of event probability for every four units of non-event probability. Odds are not the same as probability.

Taking the natural logarithm of the odds gives the log-odds:

$$
\log(\operatorname{Odds}_i)
=
\log\left(\frac{p_i}{1-p_i}\right).
$$

The log-odds can take any real value, from negative infinity to positive infinity as the probability varies between 0 and 1.

### 3.4.2 The Logit Link

The logit function is defined as

$$
\operatorname{logit}(p_i)
=
\log\left(\frac{p_i}{1-p_i}\right).
$$

Logistic regression assumes that the log-odds are a linear function of the explanatory variables:

$$
\log\left(\frac{p_i}{1-p_i}\right)
=
\beta_0+\beta_1X_{i1}+\cdots+\beta_kX_{ik}.
$$

This is the logistic regression model. It is a regression model for the log-odds of the event. The probability is obtained by applying the inverse of the logit function.

### 3.4.3 Deriving the Probability Expression

Starting from

$$
\log\left(\frac{p_i}{1-p_i}\right)=\eta_i,
$$

take the exponential of both sides:

$$
\frac{p_i}{1-p_i}=\exp(\eta_i).
$$

Multiplying both sides by \(1-p_i\),

$$
p_i=\exp(\eta_i)(1-p_i).
$$

Expanding and collecting the terms involving \(p_i\),

$$
p_i+\exp(\eta_i)p_i=\exp(\eta_i),
$$

$$
p_i[1+\exp(\eta_i)]=\exp(\eta_i).
$$

Therefore,

$$
p_i=\frac{\exp(\eta_i)}{1+\exp(\eta_i)}
=\frac{1}{1+\exp(-\eta_i)}.
$$

This is the logistic function, also called the inverse-logit function. It converts any real-valued linear predictor into a probability strictly between 0 and 1.

The modelling sequence is therefore:

1. Use the explanatory variables to calculate the linear predictor $eta_i$.
2. Interpret $\eta_i$ as the estimated log-odds.
3. Apply the inverse-logit transformation to obtain the estimated event probability $p_i$.

The fitted logistic regression model estimates a probability. A class label is not produced until a separate decision rule is applied.


### 3.4.4 Understanding the S-Shaped Logistic Curve

The inverse-logit function transforms the linear predictor $\eta$, which can take any real value, into a probability between 0 and 1:

$$
p=\frac{1}{1+\exp(-\eta)}.
$$

The graph of this function is called the logistic curve or sigmoid curve. It is S-shaped because the probability changes slowly at very low and very high values of $\eta$, and more rapidly around the middle of the curve.

```{figure} images/logistic_sigmoid_curve.png
:alt: S-shaped logistic curve showing predicted probability against the linear predictor, with probability 0.5 at a linear predictor of zero.
:width: 75%

Figure 3.1. The logistic function maps the linear predictor to an estimated probability between 0 and 1.
```

The horizontal axis represents the linear predictor $\eta$, or equivalently the modelled log-odds. The vertical axis represents the estimated event probability $p$.

Important points on the curve are:

- When $\eta = 0$, the odds are $\exp(0) = 1$, so the probability is $0.5$.
- When $\eta$ is positive, the estimated probability is greater than $0.5$.
- When $\eta$ is negative, the estimated probability is less than $0.5$.
- As $\eta$ increases without bound, the probability approaches $1$.
- As $\eta$ decreases without bound, the probability approaches $0$.

The curve approaches $0$ and $1$ but does not reach either value for any finite value of $\eta$. This property ensures that the model produces valid probabilities.

```{figure} images/logit_and_probability.png
:alt: Two-panel figure showing the straight-line relationship between the linear predictor and log-odds, and the corresponding S-shaped probability curve.
:width: 100%

Figure 3.2. The logit scale is linear in the predictors, while the probability scale has an S-shaped relationship.
```

Figure 3.2 highlights an important feature of logistic regression. The model assumes linearity between the predictors and the log-odds, not between the predictors and the probability. The inverse-logit transformation produces the nonlinear S-shaped probability curve.

The steepness of the curve around its centre depends on the scale of the linear predictor. In a model with one predictor, the coefficient determines how quickly the log-odds change as that predictor changes. The probability change for a fixed predictor increment is not constant across the curve.

**Reproducible Python code for the figures**

The following code generates both figures from the logistic and logit functions. The plots are mathematical illustrations, not empirical results from a dataset.

```python
import numpy as np
import matplotlib.pyplot as plt
from pathlib import Path

Path('images').mkdir(exist_ok=True)

# Linear predictor values
eta = np.linspace(-8, 8, 500)

# Inverse-logit (logistic) function
probability = 1 / (1 + np.exp(-eta))

# Figure 3.1: Logistic S-curve
plt.figure(figsize=(8, 5))
plt.plot(eta, probability, linewidth=2, label="Logistic function")
plt.axhline(0.5, linestyle="--", linewidth=1)
plt.axvline(0, linestyle="--", linewidth=1)
plt.scatter([0], [0.5], zorder=3)
plt.annotate(
    "(0, 0.5)",
    xy=(0, 0.5),
    xytext=(1.0, 0.38),
    arrowprops={"arrowstyle": "->"}
)
plt.xlabel("Linear predictor, eta")
plt.ylabel("Estimated probability, p")
plt.title("Logistic Function (S-shaped Curve)")
plt.xlim(-8, 8)
plt.ylim(-0.05, 1.05)
plt.grid(True)
plt.legend()
plt.tight_layout()
plt.savefig("images/logistic_sigmoid_curve.png", dpi=300)
plt.show()

# Figure 3.2: Linear log-odds and S-shaped probability
fig, axes = plt.subplots(1, 2, figsize=(11, 4.5))

axes[0].plot(eta, eta, linewidth=2)
axes[0].set_xlabel("Linear predictor, eta")
axes[0].set_ylabel("Log-odds")
axes[0].set_title("Logit scale")
axes[0].grid(True)

axes[1].plot(eta, probability, linewidth=2)
axes[1].axhline(0.5, linestyle="--", linewidth=1)
axes[1].axvline(0, linestyle="--", linewidth=1)
axes[1].set_xlabel("Linear predictor, eta")
axes[1].set_ylabel("Estimated probability, p")
axes[1].set_title("Probability scale")
axes[1].set_ylim(-0.05, 1.05)
axes[1].grid(True)

fig.suptitle("Linear Predictor and Its Inverse-Logit Transformation")
fig.tight_layout()
fig.savefig("images/logit_and_probability.png", dpi=300)
plt.show()
```

The code saves both generated images in the `images` directory. Keep this directory alongside the chapter source so that the relative figure paths resolve in the MyST project.

---

## 3.5 Loss Function and Estimation in Logistic Regression

The coefficients of a logistic regression model are not generally estimated by minimising squared errors as in ordinary least squares. Instead, they are estimated using Maximum Likelihood Estimation (MLE).

### 3.5.1 Bernoulli Likelihood for One Observation

For a binary observation $y_i$, the Bernoulli probability mass function is

$$
P(Y_i=y_i\mid X_i)
=
p_i^{y_i}(1-p_i)^{1-y_i}.
$$

When the model specifies $p_i$ as a function of the coefficients, this probability becomes a function of the unknown parameters. For an observed value $y_i$, it indicates how likely that observation is under a particular set of coefficient values.

### 3.5.2 Likelihood for the Dataset

Assuming that the observations are conditionally independent, the likelihood for $n$ observations is the product of their Bernoulli probabilities:

$$
L(\boldsymbol{\beta})
=
\prod_{i=1}^{n}
p_i^{y_i}(1-p_i)^{1-y_i}.
$$

Here, each \(p_i\) depends on the linear predictor and therefore on the coefficient vector \(\boldsymbol{\beta}\).

Maximum Likelihood Estimation chooses the coefficient values that maximise this likelihood:

$$
\hat{\boldsymbol{\beta}}
=
\underset{\boldsymbol{\beta}}{\operatorname{arg\,max}}
\ L(\boldsymbol{\beta}).
$$

### 3.5.3 Log-Likelihood

Products of many probabilities can be numerically very small. Taking the natural logarithm converts the product into a sum. Since the logarithm is a strictly increasing function, maximising the likelihood is equivalent to maximising its logarithm.

The log-likelihood is

$$
\ell(\boldsymbol{\beta})
=
\sum_{i=1}^{n}
\left[
y_i\log(p_i)
+
(1-y_i)\log(1-p_i)
\right].
$$

The estimated coefficients maximise this log-likelihood.

### 3.5.4 Negative Log-Likelihood and Binary Cross-Entropy

Optimisation procedures are often expressed as minimisation problems. Therefore, logistic regression commonly minimises the negative log-likelihood:

$$
J(\boldsymbol{\beta})
=
-\ell(\boldsymbol{\beta})
$$

or, explicitly,

$$
J(\boldsymbol{\beta})
=
-\sum_{i=1}^{n}
\left[
y_i\log(p_i)
+
(1-y_i)\log(1-p_i)
\right].
$$

The average binary cross-entropy loss is

$$
BCE
=
-\frac{1}{n}
\sum_{i=1}^{n}
\left[
y_i\log(p_i)
+
(1-y_i)\log(1-p_i)
\right].
$$

The sum and average versions differ only by the constant $1/n$, so they have the same minimiser when no other terms are changed.

For an individual observation, the loss is

$$
L_i
=
-\left[
y_i\log(p_i)
+
(1-y_i)\log(1-p_i)
\right].
$$

If the actual outcome is 1, the loss is $-\log(p_i)$. If the actual outcome is 0, the loss is $-\log(1-p_i)$. Thus, assigning a very small probability to the outcome that actually occurs produces a large loss. This discourages confident predictions that are inconsistent with the observed outcomes.

### 3.5.5 How Are the Coefficients Obtained?

Unlike ordinary least squares in simple linear regression, logistic regression does not generally have a closed-form expression for its coefficient estimates. Numerical optimisation is used to find the coefficient values that maximise the log-likelihood or minimise the negative log-likelihood.

Methods commonly used include:

- Newton–Raphson;
- Fisher scoring, often implemented through Iteratively Reweighted Least Squares (IRLS); and
- gradient-based optimisation methods.

The optimisation procedure updates the coefficient estimates until a convergence criterion is met. Convergence means that the algorithm has reached a point at which further updates are sufficiently small according to its stopping rules. Convergence alone does not establish that the model is appropriate; model diagnostics and evaluation are still required.

---

## 3.6 Linear Regression and Logistic Regression: A Comparison of Loss Functions

Both models use explanatory variables and estimate unknown coefficients. However, they differ in the type of response, the quantity modelled, the assumed response distribution and the estimation objective.

| Aspect | Linear regression | Logistic regression |
|---|---|---|
| Typical response | Continuous | Binary |
| Response distribution | Often normal errors in the classical model | Bernoulli for a binary response |
| Modelled quantity | Conditional mean of the response | Log-odds of the event |
| Linear predictor | Linear in predictors | Linear in predictors |
| Transformation | Identity link in the standard linear model | Logit link |
| Estimation method | Commonly OLS | Maximum likelihood |
| Common objective | Sum of squared errors | Negative log-likelihood |
| Common average loss | MSE | Binary cross-entropy |
| Prediction | Numerical fitted value | Estimated probability after inverse-logit transformation |

The distinction between the loss functions follows from the probability models. Squared-error loss measures the distance between a continuous observed value and its fitted value. For a Bernoulli response, the likelihood directly represents the probability of the observed 0 or 1 outcomes. Maximising that likelihood leads to the negative log-likelihood or binary cross-entropy objective.

The two objectives should not be treated as interchangeable. In particular, logistic regression is not obtained merely by applying a threshold to the fitted values from ordinary linear regression.

---

## 3.7 Development of a Logistic Regression Model

A logistic regression analysis begins with a clearly defined response and a set of explanatory variables. The following steps describe a typical development process.

### Step 1: Define the Response

Specify the event being modelled and the observation period. For example, define whether a borrower defaults within twelve months after loan origination. The coding must be consistent: in this chapter, 1 represents the event and 0 represents the non-event.

### Step 2: Identify Explanatory Variables

Select variables that are available at the time the prediction is intended to be made and that have a defensible relationship with the outcome. In a credit-risk example, possible variables might include income, debt-to-income ratio, repayment history and loan amount. Variables that contain information from after the outcome period can cause data leakage.

### Step 3: Prepare the Data

Check data types, missing values, invalid values, duplicate records and unusual observations. Decide how categorical variables will be represented. Any preprocessing decisions that learn information from the data should be fitted using the training data only and then applied to validation or test data.

### Step 4: Specify the Model

For \(k\) explanatory variables, specify

$$
\log\left(\frac{p_i}{1-p_i}\right)
=
\beta_0+\sum_{j=1}^{k}\beta_jX_{ij}.
$$

The predictors and any transformations or interaction terms should be chosen based on subject knowledge, exploratory analysis and the modelling objective.

### Step 5: Estimate the Coefficients

Use maximum likelihood estimation to obtain coefficient estimates. Examine whether the numerical optimisation converged and whether there are warnings or signs of separation.

### Step 6: Examine the Model

Interpret coefficients, standard errors and confidence intervals. Assess model fit, potential multicollinearity, calibration and discrimination. Use a validation dataset or an appropriate resampling procedure when comparing model specifications or choosing modelling settings.

### Step 7: Evaluate on Unseen Data

After model development and any model-selection decisions are complete, evaluate the final model on data that were not used to fit or select it. This gives a more independent assessment of how the model performs on new observations.

---

## 3.8 Interpretation of Logistic Regression Coefficients

Consider a logistic regression model with one explanatory variable:

$$
\log\left(\frac{p_i}{1-p_i}\right)
=
\beta_0+\beta_1X_i.
$$

The coefficient \(\beta_1\) represents the change in the log-odds of the event associated with a one-unit increase in \(X_i\), holding other predictors constant.

### 3.8.1 Intercept

When \(X_i=0\), the log-odds are \(\beta_0\):

$$
\log\left(\frac{p_i}{1-p_i}\right)=\beta_0.
$$

The corresponding odds are \(\exp(\beta_0)\), and the probability is

$$
p_i=\frac{1}{1+\exp(-\beta_0)}.
$$

The intercept is meaningful in the context of the predictor values. If zero is not a realistic or meaningful value for a predictor, centring or rescaling that predictor may make the intercept easier to interpret.

### 3.8.2 Slope Coefficient and Odds Ratio

For a one-unit increase in $X_i$, the log-odds change by $\beta_1$, holding other variables constant. Exponentiating the coefficient gives the odds ratio:

$$
OR=\exp(\beta_1).
$$

Interpretation:

- If $OR>1$, the odds of the event increase as the predictor increases.
- If $OR<1$, the odds of the event decrease as the predictor increases.
- If $OR=1$, the odds do not change for a one-unit increase in the predictor.

For example, if $\beta_1=0.40$, then

$$
OR=\exp(0.40)\approx 1.49.
$$

The odds are multiplied by approximately 1.49 for a one-unit increase in the predictor, holding other variables constant. This is approximately a 49% increase in odds, not a 49 percentage-point increase in probability. An odds ratio does not represent a constant change in probability.

### 3.8.3 Multiple Predictors

For multiple predictors,

$$
\log\left(\frac{p_i}{1-p_i}\right)
=
\beta_0+\beta_1X_{i1}+\cdots+\beta_kX_{ik}.
$$

The odds ratio associated with predictor $X_j$, for a one-unit increase and holding the other predictors constant, is

$$
OR_j=\exp(\beta_j).
$$

The phrase “holding the other predictors constant” is important because each coefficient describes a conditional association within the fitted model.

### 3.8.4 Categorical Predictors

A categorical predictor with $m$ categories is commonly represented using $m-1$ indicator (dummy) variables, with one category selected as the reference category.

For example, suppose employment type has three categories: salaried, self-employed and other. If salaried is the reference category, two indicator variables can be defined:

$$
X_{1i}=
\begin{cases}
1, & \text{if self-employed},\\
0, & \text{otherwise},
\end{cases}
$$

$$
X_{2i}=
\begin{cases}
1, & \text{if other},\\
0, & \text{otherwise}.
\end{cases}
$$

The coefficients for these indicators compare the log-odds for each category with the reference category, holding the other predictors constant. Their exponentials give the corresponding odds ratios.

### 3.8.5 Interaction Terms

An interaction term allows the association between one predictor and the log-odds to depend on another predictor. For two predictors, a model containing an interaction can be written as

$$
\operatorname{logit}(p_i)
=
\beta_0+\beta_1X_{1i}+\beta_2X_{2i}
+\beta_3X_{1i}X_{2i}.
$$

When an interaction is present, the effect associated with one predictor cannot be interpreted using its main-effect coefficient alone. The combined expression must be considered.

---

## 3.9 Assumptions and Modelling Considerations

Logistic regression does not require the response or the explanatory variables to be normally distributed. It also does not require normally distributed residuals in the way that classical normal linear regression does. However, it has important assumptions and modelling requirements.

### 3.9.1 Binary Outcome and Correct Response Definition

For the Bernoulli logistic regression model, each observation has one of two possible outcomes, coded 0 and 1. The event definition and observation period must be unambiguous.

### 3.9.2 Independence of Observations

The standard likelihood formulation assumes that observations are independent, conditional on the predictors. Repeated measurements from the same individual, household or institution may violate this assumption. Clustered or repeated data may require methods such as generalised estimating equations or mixed-effects logistic regression.

### 3.9.3 Appropriate Functional Form of the Logit

The standard model assumes that the log-odds are linear in the specified predictors:

$$
\operatorname{logit}(p_i)
=
\beta_0+\beta_1X_{i1}+\cdots+\beta_kX_{ik}.
$$

This does not mean that probability must change linearly with a continuous predictor. Rather, the linearity assumption applies to the log-odds scale. Nonlinear relationships may be represented using transformations, polynomial terms or splines, when justified.

### 3.9.4 Absence of Severe Multicollinearity

Predictors should not exhibit severe linear dependence. Strong multicollinearity can make coefficient estimates unstable and standard errors large, making individual coefficients difficult to interpret.

### 3.9.5 Adequate Information in the Data

The sample must contain sufficient information about both outcome categories and the predictors being estimated. A very small number of events relative to the number of parameters can lead to unstable estimates and unreliable inference. There is no single events-per-variable rule that guarantees validity in every setting; sample-size planning should consider event frequency, model complexity and the intended use.

### 3.9.6 Correct Model Specification

The predictors, transformations, interactions and response definition should represent the problem adequately. Omitted important variables, inappropriate transformations and data leakage can undermine the usefulness of the model.

---

## 3.10 Statistical Inference in Logistic Regression

The fitted coefficients are estimates based on a sample. Statistical inference helps assess the uncertainty associated with these estimates and whether the data provide evidence of an association between predictors and the response.

### 3.10.1 Standard Errors

A standard error measures the estimated sampling variability of a coefficient estimator. Smaller standard errors indicate greater precision, all else being equal. Standard errors are used to construct confidence intervals and test hypotheses about coefficients.

### 3.10.2 Wald Test

For an individual coefficient $\beta_j$, a common null hypothesis is

$$
H_0:\beta_j=0
$$

against

$$
H_1:\beta_j\ne 0.
$$

The Wald statistic is

$$
z=\frac{\hat{\beta}_j}{SE(\hat{\beta}_j)}.
$$

For sufficiently large samples, this statistic is compared with the standard normal distribution for a two-sided test. A small p-value provides evidence against the null hypothesis under the assumptions of the model and test.

A Wald test evaluates a coefficient using its estimate and standard error. It may be unreliable when estimates are poorly behaved, such as in the presence of separation or very small samples.

### 3.10.3 Confidence Interval for a Coefficient

An approximate 95% confidence interval for a coefficient is

$$
\hat{\beta}_j
\pm 1.96\,SE(\hat{\beta}_j).
$$

Exponentiating the two endpoints gives an approximate confidence interval for the odds ratio:

$$
\left[
\exp\{\hat{\beta}_j-1.96SE(\hat{\beta}_j)\},
\exp\{\hat{\beta}_j+1.96SE(\hat{\beta}_j)\}
\right].
$$

If the confidence interval for the odds ratio includes 1, the corresponding two-sided test at the 5% level will generally not reject a zero coefficient, subject to the same approximation and inferential method.

### 3.10.4 Likelihood-Ratio Test

The likelihood-ratio test compares two nested models: a restricted model and a larger model that contains all the terms in the restricted model plus one or more additional terms.

The test statistic is

$$
G^2=2\left(\ell_{\text{full}}-\ell_{\text{restricted}}\right),
$$

where $\ell_{\text{full}}$ and $\ell_{\text{restricted}}$ are the maximised log-likelihoods of the two models.

Under the null hypothesis and regularity conditions, the statistic is approximately chi-square distributed. The degrees of freedom equal the difference in the number of freely estimated parameters between the models.

A small p-value indicates that the additional terms improve the likelihood sufficiently to provide evidence in favour of the larger model. The test is particularly useful for assessing a group of predictors or comparing nested model specifications.

### 3.10.5 Deviance

For a fitted model, deviance compares its log-likelihood with the log-likelihood of a saturated model, which fits the observed data as closely as the model framework permits.

For a binomial model, the residual deviance is commonly expressed as

$$
D=2\left(\ell_{\text{saturated}}-\ell_{\text{fitted}}\right).
$$

Smaller deviance indicates a closer likelihood fit relative to the saturated model, but deviance should not be interpreted in isolation as proof of good predictive performance.

The null deviance is the deviance of a model containing only an intercept. The residual deviance is the deviance after including the fitted predictors. Their difference is the likelihood-ratio statistic for comparing the fitted model with the intercept-only model, under the usual conditions.

Deviance-based comparisons are most directly interpretable for nested models fitted to the same observations using the same response definition and likelihood framework.

---

## 3.11 Model Diagnostics: Multicollinearity, Separation and Convergence

### 3.11.1 Multicollinearity

Multicollinearity occurs when two or more explanatory variables are strongly linearly related. It can make coefficient estimates sensitive to small changes in the data and inflate standard errors.

The Variance Inflation Factor (VIF) is one diagnostic used to assess linear dependence among predictors. For predictor $X_j$, it is defined as

$$
VIF_j=\frac{1}{1-R_j^2},
$$

where $R_j^2$ is obtained by regressing $X_j$ on the other explanatory variables. A larger VIF indicates greater linear dependence with the remaining predictors. There is no universal threshold that by itself determines whether a predictor must be removed; interpretation should consider the model purpose and context.

### 3.11.2 Complete Separation

Complete separation occurs when a predictor or combination of predictors perfectly distinguishes the two outcome categories. For example, a predictor may divide all observations with $Y=1$ from all observations with $Y=0$, with no overlap.

In such a situation, the likelihood can continue to improve as one or more coefficient magnitudes increase without reaching a finite maximum-likelihood estimate. Coefficients may become extremely large, standard errors may be very large, and numerical optimisation may fail to converge.

### 3.11.3 Quasi-Complete Separation

Quasi-complete separation occurs when the predictor values separate the outcome groups partly, with some observations lying on the separating boundary. It can also lead to unstable or unbounded coefficient estimates.

### 3.11.4 Convergence Problems

A numerical optimisation algorithm may fail to converge because of separation, sparse data, poorly scaled predictors, strong multicollinearity, an overly complex model or unsuitable optimisation settings.

When convergence warnings occur, the analyst should investigate the data and model specification rather than simply increasing the maximum number of iterations. Possible responses include simplifying the model, checking sparse categories, rescaling predictors, reconsidering interactions or using an appropriate penalised estimation method. Regularisation can stabilise estimation, but it changes the estimation objective and may affect ordinary inferential interpretations.

---

## 3.12 Hosmer–Lemeshow Goodness-of-Fit Test

The Hosmer–Lemeshow test is a grouped goodness-of-fit test commonly used with binary logistic regression. It compares the observed numbers of events and non-events with the numbers expected from the fitted probabilities across groups of observations.

### 3.12.1 Basic Procedure

1. Obtain the fitted probability $\hat p_i$ for every observation.
2. Sort observations by their fitted probabilities.
3. Divide the observations into groups, often approximately ten groups when the sample size and distribution permit.
4. For each group, calculate the observed number of events and non-events.
5. Calculate the expected number of events and non-events by summing the fitted probabilities and their complements.
6. Compare observed and expected counts using the Hosmer–Lemeshow statistic.

The groups are often formed using quantiles of fitted probabilities. The actual number and size of groups can vary, especially when many observations have identical fitted probabilities or the sample is small.

### 3.12.2 Observed and Expected Counts

For group $g$, let:

- $O_{1g}$ be the observed number of events;
- $O_{0g}$ be the observed number of non-events;
- $E_{1g}$ be the expected number of events; and
- $E_{0g}$ be the expected number of non-events.

The expected event count is

$$
E_{1g}=\sum_{i\in g}\hat p_i,
$$

and the expected non-event count is

$$
E_{0g}=\sum_{i\in g}(1-\hat p_i).
$$

If $n_g$ is the number of observations in group $g$, then

$$
E_{1g}+E_{0g}=n_g.
$$

### 3.12.3 Test Statistic

A commonly used form of the Hosmer–Lemeshow statistic is

$$
\chi^2_{HL}
=
\sum_{g=1}^{G}
\left[
\frac{(O_{1g}-E_{1g})^2}{E_{1g}}
+
\frac{(O_{0g}-E_{0g})^2}{E_{0g}}
\right],
$$

where $G$ is the number of groups. Under the conventional approximation, the reference chi-square distribution has $G-2$ degrees of freedom. This approximation relies on the test's usual grouping and large-sample conditions; it should not be treated as exact for every dataset or grouping scheme.

### 3.12.4 Hypotheses and Interpretation

The hypotheses are commonly expressed as:

- $H_0$: There is no evidence of lack of fit between the observed and expected event frequencies across the groups.
- $H_1$: The observed and expected frequencies differ more than would be expected under the null model.

A small p-value provides evidence against the null hypothesis and suggests lack of fit in the grouped comparison.

A large p-value means that the test has not detected a statistically significant difference between observed and expected frequencies. It does **not** prove that the model is correct, that its probabilities are perfectly calibrated, or that it will predict well on new data.

### 3.12.5 Limitations

The result depends on how observations are grouped. Different grouping choices can produce different results. The test can have limited power in small samples and may detect small discrepancies in very large samples. It should therefore be considered alongside calibration plots, other diagnostics and evaluation on unseen data.

The Hosmer–Lemeshow test assesses a form of goodness of fit; it is not a measure of ranking or discrimination. It should not be confused with ROC-AUC, KS or Gini.

---

## 3.13 Predicted Probabilities, Calibration and Discrimination

The fitted logistic regression model produces an estimated probability for each observation:

$$
\hat p_i
=
\frac{1}{1+\exp(-\hat\eta_i)}.
$$

These probabilities can be used in several ways. They may be interpreted directly, used to rank observations, grouped into risk bands or passed to a decision rule. Their usefulness depends not only on the ranking of observations but also on whether the probability values are reliable.

### 3.13.1 Calibration

Calibration concerns agreement between predicted probabilities and observed event frequencies. For example, among a sufficiently large group of observations each assigned a predicted event probability close to 0.20, a well-calibrated model would have an observed event frequency close to 20%.

Calibration can be examined using a calibration plot that compares average predicted probabilities with observed event proportions across groups. Calibration should ideally also be examined on data not used to fit the model.

### 3.13.2 Discrimination

Discrimination concerns the model's ability to assign higher predicted probabilities to observations that experience the event than to observations that do not. Ranking measures such as ROC-AUC assess discrimination.

A model can discriminate well but be poorly calibrated. For example, it may rank higher-risk observations above lower-risk observations while systematically overestimating their actual event probabilities. Conversely, calibration and discrimination answer different questions and should not be treated as interchangeable.

Detailed measures such as ROC-AUC, KS and Gini are covered in Chapter 2, *Model Evaluation*.

---

## 3.14 Converting Predicted Probabilities into Class Decisions

A predicted probability is not itself a class label. If a practical task requires a 0 or 1 decision, a threshold must be specified.

Let \(\hat p_i\) be the estimated probability of the event and let \(t\) be the chosen threshold. The classification rule is

$$
\hat Y_i=
\begin{cases}
1, & \text{if }\hat p_i\geq t,\\
0, & \text{if }\hat p_i<t.
\end{cases}
$$

For example, with a threshold of 0.50:

- A predicted probability of 0.72 is assigned to class 1.
- A predicted probability of 0.31 is assigned to class 0.

The threshold of 0.50 is a common default, not a universal optimum. The appropriate threshold depends on the purpose of the decision, the consequences of false-positive and false-negative decisions, the prevalence of the event and any operational constraints.

In a credit-risk setting, a lender may use a probability estimate as a measure of risk, while the final lending decision may also depend on policy rules, affordability, regulatory requirements and other information. A threshold-based class decision is therefore a downstream use of the model output, not the model's underlying regression equation.

Threshold selection should be performed using training or validation data, or through a suitable resampling procedure. The final test data should be kept separate until the modelling and threshold-selection decisions have been completed.

---

## 3.15 Practical Implementation of Logistic Regression Using Python

This practical demonstrates the main steps in fitting a logistic regression model, obtaining probabilities and evaluating predictions. The example uses a small illustrative binary-response dataset so that the code can be run independently. The values are instructional and do not represent real borrowers or an empirical credit-risk study.

### 3.15.1 Import Libraries and Create the Dataset

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

from sklearn.model_selection import train_test_split
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import (
    confusion_matrix,
    classification_report,
    roc_auc_score,
    roc_curve,
    log_loss
)

# Illustrative data: default = 1, no default = 0
data = pd.DataFrame({
    "debt_to_income": [
        12, 18, 22, 25, 28, 31, 35, 38, 40, 43,
        45, 48, 50, 53, 56, 59, 62, 65, 68, 72,
        15, 20, 27, 33, 37, 42, 47, 52, 58, 64
    ],
    "late_payments": [
        0, 0, 0, 0, 1, 0, 1, 0, 1, 1,
        0, 1, 1, 1, 2, 1, 2, 2, 3, 3,
        0, 0, 1, 0, 1, 1, 0, 2, 2, 3
    ],
    "default": [
        0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
        0, 0, 0, 1, 0, 1, 1, 1, 1, 1,
        0, 0, 0, 0, 0, 0, 0, 1, 1, 1
    ]
})

X = data[["debt_to_income", "late_payments"]]
y = data["default"]
```

### 3.15.2 Split the Data

The data are divided into training and test subsets. Stratification helps preserve the approximate event proportion in each subset. For a real analysis, the dataset must be large enough to support such a split and contain sufficient examples of both outcomes.

```python
X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.30,
    random_state=42,
    stratify=y
)
```

### 3.15.3 Fit the Logistic Regression Model

Standardisation is included in a pipeline. The scaler is fitted only on the training data, which helps prevent information from the test data entering the preprocessing step.

```python
model = Pipeline([
    ("scaler", StandardScaler()),
    ("logistic", LogisticRegression(max_iter=2000))
])

model.fit(X_train, y_train)
```

The default `LogisticRegression` estimator in scikit-learn uses regularisation. This practical therefore demonstrates a regularised logistic regression fit, rather than an unpenalised maximum-likelihood fit. The penalty and its strength should be considered when interpreting coefficients. For conventional coefficient inference, a separately specified statistical model can be fitted using a suitable package such as `statsmodels`.

### 3.15.4 Obtain Predicted Probabilities

```python
probabilities = model.predict_proba(X_test)[:, 1]

results = X_test.copy()
results["actual"] = y_test
results["predicted_probability"] = probabilities

print(results)
```

The second column of `predict_proba` corresponds to class 1 because the target classes are 0 and 1. These values are estimated probabilities of the event.

### 3.15.5 Apply a Threshold

```python
threshold = 0.50

predicted_class = (probabilities >= threshold).astype(int)

results["predicted_class"] = predicted_class
print(results)
```

The threshold is applied after probabilities have been estimated. Changing the threshold can change the predicted classes without changing the fitted logistic regression coefficients or probabilities.

### 3.15.6 Evaluate the Predictions

The following code reports a confusion matrix, classification metrics and log loss. These evaluation measures are explained in detail in Chapter 2, *Model Evaluation*.

```python
print("Confusion matrix:")
print(confusion_matrix(y_test, predicted_class))

print("\nClassification report:")
print(classification_report(
    y_test,
    predicted_class,
    zero_division=0
))

print("ROC-AUC:", roc_auc_score(y_test, probabilities))
print("Log loss:", log_loss(y_test, probabilities))
```

Log loss evaluates the predicted probabilities, whereas the confusion matrix and classification report evaluate class decisions at the selected threshold. ROC-AUC evaluates ranking discrimination across thresholds. These measures answer different questions.

### 3.15.7 Plot the ROC Curve

```python
fpr, tpr, thresholds = roc_curve(y_test, probabilities)
auc_value = roc_auc_score(y_test, probabilities)

plt.figure(figsize=(7, 5))
plt.plot(fpr, tpr, label=f"Logistic regression (AUC = {auc_value:.3f})")
plt.plot([0, 1], [0, 1], linestyle="--", label="No-skill reference")
plt.xlabel("False Positive Rate")
plt.ylabel("True Positive Rate")
plt.title("ROC Curve")
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.show()
```

The ROC curve displays the true-positive rate against the false-positive rate across possible thresholds. Refer to Chapter 2 for the detailed interpretation of ROC curves and AUC.

### 3.15.8 Important Practical Notes

- The illustrative dataset is small and is intended only to demonstrate the workflow. Its test-set metrics will be unstable and should not be used to make substantive claims.
- In a real project, use a sufficiently large and representative dataset.
- If observations are time-dependent, a chronological split may be more appropriate than a random split.
- Keep all preprocessing, feature selection and threshold selection within the training/validation process.
- Do not use the final test set to repeatedly select models or thresholds.
- For statistical inference, use an inferential model and examine its assumptions and diagnostics. Predictive modelling software and inferential software may use different estimation defaults.

---

## 3.16 Summary

Logistic regression extends the regression framework to binary-response problems. A binary outcome can be represented using a Bernoulli distribution, with the conditional probability of the event as its expected value. The ordinary linear regression model is generally unsuitable for directly modelling this probability because its fitted values are not restricted to the interval from 0 to 1 and the Bernoulli variance changes with the probability.

The Generalised Linear Model framework addresses this by combining a random component, a systematic component and a link function. Logistic regression uses a Bernoulli random component, a linear predictor and the logit link. It models the log-odds as a linear function of explanatory variables. Applying the inverse-logit transformation converts the linear predictor into an estimated probability.

The coefficients are estimated using maximum likelihood. The corresponding minimisation objective is the negative log-likelihood, commonly expressed as binary cross-entropy. This differs from the squared-error loss commonly used in ordinary least squares regression.

The fitted coefficients can be interpreted on the log-odds scale, and their exponentials give odds ratios. Statistical inference may use standard errors, confidence intervals, Wald tests and likelihood-ratio tests. Model assessment should consider specification, multicollinearity, separation, convergence, goodness of fit, calibration and discrimination.

Finally, logistic regression estimates probabilities. A class label is obtained only after a threshold or another decision rule is applied. The choice of threshold depends on the purpose and consequences of the decision.

---

## Review Questions

1. What is a loss function? Explain how the squared-error loss is used in linear regression.
2. Define a binary response variable and give two practical examples.
3. What is a Bernoulli distribution? State its probability mass function, expected value and variance.
4. Why is ordinary linear regression generally unsuitable for modelling a binary-response probability?
5. Explain the random, systematic and link components of a Generalised Linear Model.
6. Define odds and log-odds. How are they related to probability?
7. Derive the inverse-logit expression from the logit model.
8. Why does logistic regression use maximum likelihood estimation?
9. Derive the negative log-likelihood for a Bernoulli response.
10. Explain why binary cross-entropy assigns a large loss to a confident incorrect prediction.
11. Compare the loss functions used in linear regression and logistic regression.
12. Interpret a logistic regression coefficient and its corresponding odds ratio.
13. Explain how categorical predictors are represented using indicator variables.
14. State important assumptions and modelling considerations of logistic regression.
15. Distinguish the Wald test from the likelihood-ratio test.
16. What are null deviance and residual deviance?
17. Explain complete separation and its effect on coefficient estimation.
18. Describe the Hosmer–Lemeshow goodness-of-fit test and state its limitations.
19. Distinguish calibration from discrimination.
20. Why is a classification threshold required after estimating probabilities? Why may 0.50 not be the most appropriate threshold?

---

## Practical Exercises

1. Modify the illustrative dataset by adding another explanatory variable. Fit the model again and compare the estimated probabilities.
2. Change the classification threshold from 0.50 to 0.30 and 0.70. Observe how the predicted classes and confusion matrices change.
3. Print the fitted logistic regression coefficients. Explain the direction of each coefficient, taking account of the standardisation performed in the pipeline.
4. Compare log loss at different probability predictions and explain why a probability-based loss differs from accuracy.
5. Identify the limitations of using a small illustrative dataset for model evaluation. Explain why a larger, representative dataset and an independent test set are required.
