# Lecture 14: Bernoulli Distribution

**Unit I: Data Science, Probability and Probability Distribution**  
**Programme:** B.Sc. Semester IV – Introduction to Data Science, Artificial Intelligence and Machine Learning

---

## 1. Learning Objectives

After studying this lecture, students should be able to:

1. Explain the meaning of a Bernoulli trial.
2. Define a Bernoulli random variable.
3. State the assumptions of a Bernoulli experiment.
4. Derive and write the probability mass function of a Bernoulli distribution.
5. Verify the properties of the Bernoulli PMF.
6. Calculate probabilities using the Bernoulli distribution.
7. Identify applications of Bernoulli models in science, engineering, banking and data science.
8. Distinguish a single Bernoulli trial from a sequence of Bernoulli trials.

## 2. Introduction

A large number of experiments have only two possible outcomes.

Examples include:

- A coin toss results in Head or Tail.
- A manufactured component passes or fails a quality test.
- A sensor detects or does not detect a signal.
- A customer defaults or does not default during a specified period.
- A medical test result is positive or negative.

When an experiment has two possible outcomes, it can often be represented using a **Bernoulli trial**.

The probability distribution associated with a random variable that represents the outcome of a single Bernoulli trial is called the **Bernoulli distribution**.

It is one of the simplest and most important discrete probability distributions. It is also the basic building block of the Binomial distribution.

## 3. Bernoulli Trial

A Bernoulli trial is a random experiment with exactly two possible outcomes, conventionally called:

- **Success**
- **Failure**

The labels success and failure are used for convenience. Success does not necessarily mean a favourable or desirable outcome. It simply identifies one of the two outcomes selected for the experiment.

Let:

$$
P(\text{Success})=p
$$

and

$$
P(\text{Failure})=1-p=q
$$

where

$$
0\leq p\leq1
$$

and

$$
q=1-p
$$

The two outcomes are mutually exclusive and exhaustive. Therefore,

$$
p+q=1
$$

### Examples of Bernoulli trials

| Experiment | Success | Failure |
|---|---|---|
| Coin toss | Head | Tail |
| Component inspection | Defective | Non-defective |
| Signal detection | Signal detected | Signal not detected |
| Loan observation | Default during defined period | No default during defined period |
| Medical screening | Positive result | Negative result |

The definition of success must be stated clearly before assigning the value of $p$.

## 4. Conditions for a Bernoulli Trial

A single experiment can be represented by a Bernoulli trial when:

1. There are exactly two possible outcomes for the defined experiment.
2. The outcomes are mutually exclusive.
3. The outcomes are exhaustive: one of them must occur.
4. The probability of success is $p$ and the probability of failure is $1-p$.

For a single Bernoulli trial, there is no requirement to assume independence from other trials. Independence becomes important when several Bernoulli trials are considered together, as in the Binomial distribution.

## 5. Definition of a Bernoulli Random Variable

A Bernoulli random variable is a discrete random variable that takes only two possible values:

$$
X=
\begin{cases}
1, & \text{if success occurs}\\
0, & \text{if failure occurs}
\end{cases}
$$

Its possible values are

$$
X\in\{0,1\}
$$

The probabilities are

$$
P(X=1)=p
$$

and

$$
P(X=0)=1-p=q
$$

The use of 1 for success and 0 for failure is a mathematical convention that makes calculations convenient.

## 6. Probability Mass Function of the Bernoulli Distribution

The probability mass function of a Bernoulli random variable is

$$
\boxed{
P(X=x)=p^x(1-p)^{1-x},\quad x\in\{0,1\}
}
$$

where $0\leq p\leq1$.

This expression gives the two probabilities.

### When $x=1$

$$
\begin{aligned}
P(X=1)
&=p^1(1-p)^0\\
&=p
\end{aligned}
$$

### When $x=0$

$$
\begin{aligned}
P(X=0)
&=p^0(1-p)^1\\
&=1-p
\end{aligned}
$$

Therefore, the Bernoulli PMF can also be written in piecewise form:

$$
p_X(x)=
\begin{cases}
1-p, & x=0\\
p, & x=1\\
0, & \text{otherwise}
\end{cases}
$$

Both forms represent the same distribution.

## 7. Verification of the PMF Properties

A valid discrete probability distribution must have non-negative probabilities and the sum of all probabilities must be one.

### Property 1: Non-negativity

Since

$$
0\leq p\leq1
$$

we also have

$$
0\leq1-p\leq1
$$

Therefore,

$$
P(X=0)\geq0,\qquad P(X=1)\geq0
$$

### Property 2: Sum of probabilities is one

$$
\begin{aligned}
P(X=0)+P(X=1)
&=(1-p)+p\\
&=1
\end{aligned}
$$

Hence, the Bernoulli PMF is a valid probability distribution.

## 8. Example 1: Fair Coin Toss

A fair coin is tossed once. Let $X=1$ if Head occurs and $X=0$ if Tail occurs.

Since the coin is fair,

$$
p=P(X=1)=\frac12
$$

and

$$
1-p=P(X=0)=\frac12
$$

The PMF is

$$
P(X=x)=
\begin{cases}
0.5, & x=0\\
0.5, & x=1\\
0, & \text{otherwise}
\end{cases}
$$

The probability distribution is:

| $x$ | 0 | 1 |
|---|---:|---:|
| $P(X=x)$ | 0.5 | 0.5 |

The two outcomes have equal probability.

## 9. Example 2: Biased Coin Toss

A coin is tossed once. The probability of obtaining Head is 0.7.

Let $X=1$ if Head occurs and $X=0$ if Tail occurs.

Given:

$$
p=0.7
$$

Therefore,

$$
1-p=0.3
$$

The distribution is:

| $x$ | 0 | 1 |
|---|---:|---:|
| $P(X=x)$ | 0.3 | 0.7 |

Thus,

$$
P(X=1)=0.7
$$

and

$$
P(X=0)=0.3
$$

Verification:

$$
0.3+0.7=1
$$

## 10. Example 3: Semiconductor Quality Inspection

Suppose a component is selected randomly from a production process. The probability that it is defective is 0.04.

Define the random variable:

$$
X=
\begin{cases}
1, & \text{if the component is defective}\\
0, & \text{if the component is non-defective}
\end{cases}
$$

The probability of success, where success is defined as finding a defective component, is

$$
p=0.04
$$

The probability of failure is

$$
1-p=1-0.04=0.96
$$

The Bernoulli distribution is:

| $x$ | 0: Non-defective | 1: Defective |
|---|---:|---:|
| $P(X=x)$ | 0.96 | 0.04 |

Therefore,

$$
P(X=1)=0.04
$$

and

$$
P(X=0)=0.96
$$

**Interpretation:** The probability of selecting a defective component is 4%, under the stated production-process model.

## 11. Example 4: Signal Detection

Suppose a sensor detects a signal with probability 0.85 during a specified test.

Let

$$
X=
\begin{cases}
1, & \text{if the signal is detected}\\
0, & \text{if the signal is not detected}
\end{cases}
$$

Then,

$$
p=0.85,\qquad 1-p=0.15
$$

The probability distribution is:

| $x$ | 0: Not detected | 1: Detected |
|---|---:|---:|
| $P(X=x)$ | 0.15 | 0.85 |

The probability of detecting the signal is 0.85, while the probability of not detecting it is 0.15.

## 12. Graphical Representation of the Bernoulli Distribution

A Bernoulli distribution has only two possible values:

- $X=0$, with probability $1-p$.
- $X=1$, with probability $p$.

Its PMF can be represented using a bar graph with two bars.

The relative heights of the bars depend on the value of $p$.

- If $p=0.5$, both bars have equal height.
- If $p>0.5$, the bar at $X=1$ is higher.
- If $p<0.5$, the bar at $X=0$ is higher.

The two bar heights always sum to one.

## 13. Important Special Cases

### Case 1: $p=0.5$

Success and failure are equally likely.

$$
P(X=1)=P(X=0)=0.5
$$

### Case 2: $p>0.5$

Success is more likely than failure.

For example, if $p=0.8$,

$$
P(X=1)=0.8,\qquad P(X=0)=0.2
$$

### Case 3: $p<0.5$

Failure is more likely than success.

For example, if $p=0.2$,

$$
P(X=1)=0.2,\qquad P(X=0)=0.8
$$

### Case 4: Boundary values

If $p=0$, success never occurs:

$$
P(X=1)=0,\qquad P(X=0)=1
$$

If $p=1$, success always occurs:

$$
P(X=1)=1,\qquad P(X=0)=0
$$

These are degenerate cases of the Bernoulli distribution.

## 14. Mean and Variance of a Bernoulli Random Variable

The mean and variance describe the central value and variability of a random variable. Their general treatment is part of the topic of expectation and dispersion. The Bernoulli results are introduced here because they are useful properties of this distribution.

### 14.1 Mean or Expected Value

For a discrete random variable,

$$
E(X)=\sum_x xP(X=x)
$$

For a Bernoulli random variable,

$$
\begin{aligned}
E(X)
&=0(1-p)+1(p)\\
&=p
\end{aligned}
$$

Therefore,

$$
\boxed{E(X)=p}
$$

The mean of a Bernoulli random variable is equal to its probability of success.

### 14.2 Variance

The variance is

$$
\operatorname{Var}(X)=E(X^2)-[E(X)]^2
$$

Since $X$ can take only 0 and 1, we have $X^2=X$.

Therefore,

$$
E(X^2)=E(X)=p
$$

Hence,

$$
\begin{aligned}
\operatorname{Var}(X)
&=p-p^2\\
&=p(1-p)
\end{aligned}
$$

Thus,

$$
\boxed{\operatorname{Var}(X)=p(1-p)}
$$

The standard deviation is

$$
\boxed{\sigma=\sqrt{p(1-p)}}
$$

### 14.3 Example

If the probability of success is $p=0.7$, then

$$
E(X)=0.7
$$

and

$$
\operatorname{Var}(X)=0.7(1-0.7)=0.21
$$

The standard deviation is

$$
\sigma=\sqrt{0.21}\approx0.4583
$$

## 15. Applications of the Bernoulli Distribution

### 15.1 Semiconductor manufacturing

A component may be classified as defective or non-defective. If the probability of a defect is defined for a randomly selected component, the outcome can be represented by a Bernoulli random variable.

### 15.2 Nanoscience

A detection experiment may record whether a particle is detected or not detected during a specified trial. This binary outcome can be modelled using a Bernoulli random variable when the success probability is appropriately defined.

### 15.3 Electronics

A circuit test may record whether a device passes or fails a specified test. The result can be represented using 1 and 0.

### 15.4 Banking and credit risk

For a borrower observed over a defined time horizon, let $X=1$ if default occurs during that horizon and $X=0$ otherwise. A Bernoulli variable can represent this binary outcome.

The time horizon and definition of default must be specified. A Bernoulli model for one borrower outcome does not by itself describe the number of defaults in a portfolio.

### 15.5 Data science and machine learning

Binary classification problems have two possible target classes. Examples include:

- Spam or not spam.
- Fraud or not fraud.
- Defective or non-defective.
- Default or non-default.

A Bernoulli distribution can represent the probability of a binary target for a single observation.

## 16. Bernoulli Trial Versus Binomial Experiment

A Bernoulli trial describes one experiment with two possible outcomes.

A Binomial experiment involves a fixed number of Bernoulli trials and requires additional assumptions:

1. The number of trials is fixed.
2. Each trial has two possible outcomes.
3. The trials are independent.
4. The probability of success is the same for every trial.

The Binomial distribution describes the number of successes across those trials.

The detailed treatment of the Binomial distribution is provided in the next lecture.

## 17. Common Errors to Avoid

1. **Assuming success means a favourable outcome:** Success is simply the outcome selected and labelled as 1.
2. **Forgetting the complementary probability:** If success probability is $p$, failure probability is $1-p$.
3. **Using more than two outcomes:** A single Bernoulli trial has exactly two possible outcomes.
4. **Confusing one Bernoulli trial with a Binomial experiment:** Bernoulli describes one binary trial; Binomial describes the number of successes in a fixed sequence of qualifying trials.
5. **Assuming repeated trials are automatically independent:** Independence is an additional assumption for a Binomial experiment.
6. **Changing the definition of success during a problem:** The meaning of $X=1$ must remain consistent.
7. **Confusing the probability parameter with the observed outcome:** $p$ is a model parameter; $X$ is the random outcome taking value 0 or 1.

## 18. Summary

- A Bernoulli trial has exactly two possible outcomes: success and failure.
- The success probability is $p$ and the failure probability is $1-p$.
- A Bernoulli random variable takes values 1 and 0.
- Its PMF is

$$
P(X=x)=p^x(1-p)^{1-x},\qquad x\in\{0,1\}
$$

- The mean is

$$
E(X)=p
$$

- The variance is

$$
\operatorname{Var}(X)=p(1-p)
$$

- The Bernoulli distribution is used to represent binary outcomes in science, engineering, banking and machine learning.
- The Binomial distribution extends the Bernoulli model to a fixed number of independent trials with the same success probability.

## 19. Review Questions

1. Define a Bernoulli trial.
2. What are the two possible outcomes of a Bernoulli trial?
3. Define a Bernoulli random variable.
4. Write the PMF of the Bernoulli distribution.
5. What is the relationship between success probability and failure probability?
6. Verify that the Bernoulli PMF is a valid probability distribution.
7. Explain the meaning of the parameter $p$.
8. Find the mean and variance of a Bernoulli random variable.
9. Distinguish between a Bernoulli trial and a Binomial experiment.
10. Give four practical examples of Bernoulli random variables.
11. Why must the definition of success be stated clearly?
12. Does a single Bernoulli trial require an assumption of independence from other trials? Explain.

## 20. Practice Problems

1. A fair coin is tossed once. Define a Bernoulli random variable for obtaining Head and write its PMF.
2. A biased coin has probability 0.65 of showing Head. Find the probability of Tail and write the distribution.
3. The probability that a component is defective is 0.03. Define a Bernoulli random variable with success representing a defective component. Find its mean and variance.
4. A sensor detects a signal with probability 0.9. Find the probability that it does not detect the signal.
5. A borrower has an estimated probability of default of 0.08 over a specified period. Define a Bernoulli random variable for default and calculate its mean and variance.
6. If $X$ follows a Bernoulli distribution with $p=0.4$, calculate $P(X=0)$ and $P(X=1)$.
7. If the variance of a Bernoulli random variable is 0.16 and $p=0.2$, check whether the given variance is correct.
8. Explain whether the following can be represented as a single Bernoulli trial:
   - A device passes or fails a specified test.
   - The number of defective devices in a batch of ten.
   - A sensor detects or does not detect a signal in one specified measurement.

## 21. Practical Activity: Simulating a Bernoulli Distribution Using Python

Simulate a Bernoulli experiment in which success occurs with probability $p=0.7$.

```python
import numpy as np
import matplotlib.pyplot as plt

rng = np.random.default_rng(42)

# Probability of success
p = 0.7

# Number of independent simulated trials
n = 100_000

# Generate Bernoulli outcomes:
# 1 = success, 0 = failure
X = rng.binomial(n=1, p=p, size=n)

# Estimate probabilities using relative frequencies
values = np.array([0, 1])
counts = np.array([np.sum(X == value) for value in values])
estimated_probabilities = counts / n

# Theoretical probabilities
theoretical_probabilities = np.array([1 - p, p])

print("Possible values:", values)
print("Observed counts:", counts)
print("Estimated probabilities:", estimated_probabilities)
print("Theoretical probabilities:", theoretical_probabilities)

# Estimate mean and variance
print("Simulated mean:", np.mean(X))
print("Theoretical mean:", p)

print("Simulated variance:", np.var(X))
print("Theoretical variance:", p * (1 - p))

# Plot the distribution
plt.bar(
    values,
    estimated_probabilities,
    width=0.5,
    label="Estimated probabilities"
)

plt.xlabel("X (0 = Failure, 1 = Success)")
plt.ylabel("Probability")
plt.title("Bernoulli Distribution (p = 0.7)")
plt.xticks(values)
plt.ylim(0, 1)
plt.legend()
plt.grid(axis="y", alpha=0.3)
plt.show()
```

### Tasks

1. Run the program with $p=0.7$.
2. Compare the estimated probabilities with the theoretical probabilities.
3. Change $p$ to 0.5 and observe the distribution.
4. Change $p$ to 0.2 and observe the distribution.
5. Increase the number of trials to 500,000.
6. Compare the simulated mean and variance with their theoretical values.
7. Explain why the simulated results may differ slightly from the theoretical values.

## 22. References

1. Sheldon Ross, *A First Course in Probability*, Pearson.
2. William Feller, *An Introduction to Probability Theory and Its Applications*, Wiley.
3. Jay L. Devore, *Probability and Statistics for the Engineering and Sciences*, Cengage.
4. Morris H. DeGroot and Mark J. Schervish, *Probability and Statistics*, Pearson.

## 23. Syllabus Coverage Checklist

- [x] Meaning of a Bernoulli trial
- [x] Success and failure outcomes
- [x] Bernoulli random variable and its possible values
- [x] Probability mass function of the Bernoulli distribution
- [x] Properties and verification of the PMF
- [x] Examples and numerical applications
- [x] Mean and variance of a Bernoulli random variable
- [x] Applications in science, engineering and data science
- [x] Relationship between Bernoulli trials and the Binomial distribution
