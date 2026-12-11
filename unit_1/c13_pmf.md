# Lecture 13: Introduction to Discrete Probability Distributions

**Unit I: Data Science, Probability and Probability Distribution**  
**Programme:** B.Sc. Semester IV – Introduction to Data Science, Artificial Intelligence and Machine Learning

---

## 1. Learning Objectives

After studying this lecture, students should be able to:

1. Explain the meaning of a probability distribution.
2. Describe a discrete probability distribution using its possible values and corresponding probabilities.
3. Distinguish between a discrete random variable and its probability distribution.
4. State the conditions required for a valid discrete probability distribution.
5. Construct a discrete probability distribution from an experiment or frequency table.
6. Calculate probabilities of events using a discrete probability distribution.
7. Represent a discrete probability distribution using a table and a probability bar graph.
8. Identify practical situations that can be modelled using discrete probability distributions.

## 2. Introduction

In the previous lectures, we studied random variables and the probability mass function (PMF).

A random variable assigns numerical values to the outcomes of a random experiment. A PMF assigns probabilities to the possible values of a discrete random variable.

Together, the possible values of a discrete random variable and their associated probabilities form a **discrete probability distribution**.

A probability distribution describes the way probability is allocated among the possible values of a random variable.

For example, consider the number of defective components in a batch of three components. The number of defective components can be 0, 1, 2 or 3. A discrete probability distribution specifies the probability associated with each of these possible counts.

Discrete probability distributions are widely used in scientific experiments, manufacturing, quality control, electronics, banking and data science.

## 3. Meaning of a Discrete Probability Distribution

Let $X$ be a discrete random variable with possible values

$$
x_1,x_2,\ldots,x_n
$$

A discrete probability distribution specifies the probability associated with each possible value:

$$
P(X=x_1),P(X=x_2),\ldots,P(X=x_n)
$$

The probability of each value is given by the probability mass function:

$$
p_X(x)=P(X=x)
$$

Thus, a discrete probability distribution can be represented by a list or table of possible values of $X$ and their corresponding PMF values.

### Important distinction

- **Random variable:** The numerical function defined on the outcomes of an experiment.
- **Probability mass function:** The function that gives the probability of each possible value of a discrete random variable.
- **Discrete probability distribution:** The complete assignment of probabilities to the possible values of the discrete random variable.

The PMF is the mathematical representation used to describe a discrete probability distribution.

## 4. Conditions for a Valid Discrete Probability Distribution

Suppose a discrete random variable $X$ takes possible values $x_1,x_2,\ldots,x_n$, with probabilities $p_1,p_2,\ldots,p_n$.

The distribution is valid if it satisfies the following conditions.

### Condition 1: Each probability must be non-negative

$$
\boxed{p_i\geq0}
$$

for every possible value $x_i$.

A probability cannot be negative.

### Condition 2: The sum of all probabilities must be one

$$
\boxed{\sum_{i=1}^{n}p_i=1}
$$

This condition means that the random variable must take one of its possible values with total probability one.

### Condition 3: The distribution must cover all possible values

The listed values must include every possible value of the random variable that has positive probability. Values outside the support have probability zero.

These conditions are essential when constructing or checking a discrete probability distribution.

## 5. Example 1: Number of Heads in Two Coin Tosses

Two fair coins are tossed. Let $X$ represent the number of Heads obtained.

The sample space is

$$
S=\{HH,HT,TH,TT\}
$$

The possible values of $X$ are

$$
X\in\{0,1,2\}
$$

The outcomes and corresponding values are:

| Outcome | Number of Heads ($X$) |
|---|---:|
| HH | 2 |
| HT | 1 |
| TH | 1 |
| TT | 0 |

Since the coins are fair, all four outcomes are equally likely.

Therefore,

$$
P(X=0)=\frac14
$$

$$
P(X=1)=\frac24=\frac12
$$

$$
P(X=2)=\frac14
$$

The probability distribution is:

| Number of Heads ($x$) | Probability $P(X=x)$ |
|---|---:|
| 0 | 0.25 |
| 1 | 0.50 |
| 2 | 0.25 |
| **Total** | **1.00** |

### Verification

All probabilities are non-negative, and

$$
0.25+0.50+0.25=1
$$

Therefore, this is a valid discrete probability distribution.

### Interpretation

- The probability of obtaining no Heads is 0.25.
- The probability of obtaining exactly one Head is 0.50.
- The probability of obtaining two Heads is 0.25.

The value 1 has the highest probability in this distribution.

## 6. Example 2: Number Appearing on a Fair Die

A fair six-sided die is rolled once. Let $X$ represent the number appearing on the upper face.

The possible values are

$$
X\in\{1,2,3,4,5,6\}
$$

Since the die is fair, each outcome has probability $\frac16$.

The distribution is:

| Value of $X$ | Probability $P(X=x)$ |
|---|---:|
| 1 | $\frac16$ |
| 2 | $\frac16$ |
| 3 | $\frac16$ |
| 4 | $\frac16$ |
| 5 | $\frac16$ |
| 6 | $\frac16$ |
| **Total** | **1** |

The probabilities are equal because the six outcomes are equally likely.

### Calculating event probabilities

The probability of obtaining an even number is

$$
\begin{aligned}
P(X\text{ is even})
&=P(X=2)+P(X=4)+P(X=6)\\
&=\frac16+\frac16+\frac16\\
&=\frac12
\end{aligned}
$$

The probability of obtaining a number greater than 4 is

$$
\begin{aligned}
P(X>4)
&=P(X=5)+P(X=6)\\
&=\frac16+\frac16\\
&=\frac13
\end{aligned}
$$

This illustrates that the probability of an event involving a discrete random variable is obtained by adding the probabilities of all values included in that event.

## 7. Example 3: Number of Defective Components

Suppose three components are inspected. Each component is classified as either defective or non-defective.

Let $X$ denote the number of defective components among the three inspected components.

The possible values are

$$
X\in\{0,1,2,3\}
$$

Suppose the probability distribution obtained from a quality-control model is:

| Number of defective components ($x$) | Probability $P(X=x)$ |
|---|---:|
| 0 | 0.60 |
| 1 | 0.25 |
| 2 | 0.10 |
| 3 | 0.05 |
| **Total** | **1.00** |

This is a valid distribution because all probabilities are non-negative and their sum is one.

### Calculating probabilities

The probability that at least one component is defective is

$$
\begin{aligned}
P(X\geq1)
&=P(X=1)+P(X=2)+P(X=3)\\
&=0.25+0.10+0.05\\
&=0.40
\end{aligned}
$$

The probability that at most one component is defective is

$$
\begin{aligned}
P(X\leq1)
&=P(X=0)+P(X=1)\\
&=0.60+0.25\\
&=0.85
\end{aligned}
$$

**Note:** The probabilities in this example are supplied as an illustrative model. They are not calculated from an assumed defect rate or independence condition.

## 8. Constructing a Discrete Probability Distribution from Data

A discrete probability distribution can be estimated from observed frequencies.

Suppose a laboratory records the number of warning signals produced by a sensor during 40 test runs.

The observed data are summarised below:

| Number of warning signals ($x$) | Frequency |
|---|---:|
| 0 | 16 |
| 1 | 14 |
| 2 | 7 |
| 3 | 3 |
| **Total** | **40** |

The relative frequency is calculated as

$$
p_X(x)=\frac{\text{Frequency of }x}{\text{Total number of observations}}
$$

For zero warning signals,

$$
P(X=0)=\frac{16}{40}=0.40
$$

For one warning signal,

$$
P(X=1)=\frac{14}{40}=0.35
$$

For two warning signals,

$$
P(X=2)=\frac{7}{40}=0.175
$$

For three warning signals,

$$
P(X=3)=\frac{3}{40}=0.075
$$

The estimated distribution is:

| Number of warning signals ($x$) | Frequency | Relative frequency |
|---|---:|---:|
| 0 | 16 | 0.400 |
| 1 | 14 | 0.350 |
| 2 | 7 | 0.175 |
| 3 | 3 | 0.075 |
| **Total** | **40** | **1.000** |

### Interpretation

- No warning signal was observed in 40% of the test runs.
- One warning signal was observed in 35% of the test runs.
- Two warning signals were observed in 17.5% of the test runs.
- Three warning signals were observed in 7.5% of the test runs.

This is an **empirical probability distribution** based on the observed 40 test runs. Relative frequencies estimate probabilities; they do not necessarily equal the exact probabilities of the underlying process.

## 9. Graphical Representation of a Discrete Probability Distribution

A discrete probability distribution can be represented using a probability bar graph.

- The horizontal axis represents the possible values of the random variable.
- The vertical axis represents the corresponding probabilities.
- Each possible value is represented by a separate bar.
- The height of each bar is equal to the probability of that value.

For the two-coin example:

| Number of Heads ($x$) | Probability |
|---|---:|
| 0 | 0.25 |
| 1 | 0.50 |
| 2 | 0.25 |

The bar at $x=1$ is the highest because its probability is 0.50.

A bar graph is useful for identifying:

- The most probable value.
- Values with small probabilities.
- Whether probabilities are balanced or concentrated around certain values.
- Differences between two discrete probability distributions.

The bars represent distinct possible values. They should not be interpreted as a continuous density curve.

## 10. Common Forms of Discrete Probability Distributions

Several standard discrete probability distributions are used in probability and statistics.

### 10.1 Bernoulli Distribution

A Bernoulli random variable represents an experiment with two possible outcomes, commonly called success and failure.

Examples:

- A component passes or fails a test.
- A customer defaults or does not default during a specified period.
- A signal is detected or not detected.

The random variable takes the values 0 and 1.

The Bernoulli distribution is studied in detail in the next lecture.

### 10.2 Binomial Distribution

A binomial random variable represents the number of successes in a fixed number of independent Bernoulli trials, when the probability of success is the same in each trial.

Examples:

- Number of defective components in a fixed-size sample, under the binomial assumptions.
- Number of successful detections in a fixed number of independent attempts.
- Number of customers who respond positively in a fixed group, under an appropriate model.

The binomial distribution is studied after the Bernoulli distribution.

### 10.3 Other Discrete Distributions

Other important discrete distributions include:

- Poisson distribution — commonly used for counts of events in a fixed interval under specified assumptions.
- Geometric distribution — commonly used to model the number of independent Bernoulli trials up to the first success.
- Discrete uniform distribution — assigns equal probability to each value in a finite set.

These distributions are introduced here for awareness. The detailed syllabus treatment in this sequence focuses next on the Bernoulli and Binomial distributions.

## 11. Applications of Discrete Probability Distributions

### 11.1 Semiconductor manufacturing

Let $X$ represent the number of defective chips in a sample of devices. A discrete probability distribution can describe the likelihood of different defect counts.

### 11.2 Nanoscience

Let $X$ represent the number of particles detected by an instrument during a fixed observation interval. Since the quantity is a count, a discrete probability model may be appropriate.

### 11.3 Electronics

Let $X$ represent the number of times a circuit fails during a fixed number of test cycles. A discrete distribution can describe the probabilities of different failure counts.

### 11.4 Banking and finance

Let $X$ represent the number of missed instalments by a borrower during a specified period, or the number of defaults in a fixed portfolio. Discrete probability models can be used to study such counts.

### 11.5 Data science

Discrete probability distributions are useful for modelling count-valued features, event frequencies, categorical outcomes and binary classification targets.

The choice of distribution must be based on the data-generating process and the assumptions of the model.

## 12. Common Errors to Avoid

1. **Confusing a distribution with a single probability:** A probability distribution describes probabilities for all possible values of a random variable.
2. **Omitting possible values:** The distribution must account for all values with positive probability.
3. **Using negative probabilities:** Every probability must be non-negative.
4. **Forgetting the total:** The probabilities over all possible values must sum to one.
5. **Confusing frequency and probability:** Frequency is a count; relative frequency is frequency divided by the total number of observations.
6. **Treating empirical probabilities as exact:** Relative frequencies from a sample are estimates of underlying probabilities.
7. **Choosing a distribution without checking assumptions:** A familiar distribution should not be used automatically; its assumptions must fit the experiment or data.

## 13. Summary

- A discrete probability distribution describes the probabilities associated with all possible values of a discrete random variable.
- The PMF is used to represent the distribution mathematically.
- Every probability must be non-negative.
- The sum of probabilities over all possible values must equal one.
- Event probabilities are calculated by adding the probabilities of the relevant values.
- A distribution can be represented using a table or a probability bar graph.
- Empirical distributions can be estimated from observed relative frequencies.
- Bernoulli and Binomial distributions are important standard discrete probability distributions.

## 14. Review Questions

1. Define a discrete probability distribution.
2. Explain the relationship between a discrete random variable, a PMF and a discrete probability distribution.
3. State the conditions for a valid discrete probability distribution.
4. Why must the sum of all probabilities equal one?
5. Construct the distribution of the number of Heads in two fair coin tosses.
6. Explain how to calculate an event probability from a discrete probability distribution.
7. Distinguish between frequency and relative frequency.
8. What is an empirical probability distribution?
9. Give two examples of discrete probability distributions used in engineering.
10. What is a Bernoulli trial?
11. State the basic situation modelled by a Binomial distribution.
12. Why should the assumptions of a probability model be checked before applying it?

## 15. Practice Problems

1. A fair coin is tossed twice. Let $X$ be the number of Heads. Construct the probability distribution of $X$ and verify its validity.
2. A fair die is rolled once. Construct the probability distribution of the number obtained. Find:
   - $P(X\leq3)$
   - $P(X>4)$
   - $P(X\text{ is odd})$
3. A random variable $X$ has the following distribution:

| $x$ | 0 | 1 | 2 | 3 |
|---|---:|---:|---:|---:|
| $P(X=x)$ | 0.15 | 0.35 | 0.30 | 0.20 |

Verify the distribution and calculate $P(X\geq2)$.

4. A sensor produces 0, 1, 2 or 3 warning signals in repeated test runs. In 100 runs, the observed frequencies are 45, 30, 20 and 5, respectively. Construct the empirical probability distribution.
5. A discrete random variable has probabilities 0.20, 0.25, $k$ and 0.15 for its four possible values. Find $k$.
6. A batch contains a fixed number of components. Let $X$ be the number of defective components. Explain why $X$ is discrete and list the possible values if the batch contains four components.
7. Give one example where a Bernoulli model may be suitable and one example where a Binomial model may be suitable. State the assumptions that would need to be checked.

## 16. Practical Activity: Constructing and Plotting a Discrete Distribution Using Python

Use the two-coin experiment to calculate the theoretical and simulated distribution of the number of Heads.

```python
import numpy as np
import matplotlib.pyplot as plt

rng = np.random.default_rng(42)

# Number of experiments
n_experiments = 100_000

# Simulate two independent fair coin tosses per experiment.
# 1 represents Head and 0 represents Tail.
tosses = rng.integers(0, 2, size=(n_experiments, 2))

# Random variable: number of Heads
X = np.sum(tosses, axis=1)

# Possible values of X
values = np.array([0, 1, 2])

# Estimated probabilities from relative frequencies
counts = np.array([np.sum(X == value) for value in values])
estimated_probabilities = counts / n_experiments

# Theoretical probabilities
theoretical_probabilities = np.array([0.25, 0.50, 0.25])

print("Possible values:", values)
print("Observed frequencies:", counts)
print("Estimated probabilities:", estimated_probabilities)
print("Theoretical probabilities:", theoretical_probabilities)

print("Sum of estimated probabilities:",
      np.sum(estimated_probabilities))

# Plot the estimated and theoretical distributions
width = 0.35

plt.bar(
    values - width / 2,
    estimated_probabilities,
    width=width,
    label="Estimated distribution"
)

plt.bar(
    values + width / 2,
    theoretical_probabilities,
    width=width,
    label="Theoretical distribution"
)

plt.xlabel("Number of Heads (X)")
plt.ylabel("Probability")
plt.title("Discrete Probability Distribution")
plt.xticks(values)
plt.legend()
plt.grid(axis="y", alpha=0.3)
plt.show()
```

### Tasks

1. Run the program and record the estimated probabilities.
2. Verify that the estimated probabilities sum to one.
3. Compare the estimated probabilities with the theoretical probabilities.
4. Increase the number of experiments to 500,000.
5. Identify the most probable value of $X$.
6. Explain why estimated probabilities may differ slightly from theoretical probabilities.

## 17. References

1. Sheldon Ross, *A First Course in Probability*, Pearson.
2. William Feller, *An Introduction to Probability Theory and Its Applications*, Wiley.
3. Jay L. Devore, *Probability and Statistics for the Engineering and Sciences*, Cengage.
4. Morris H. DeGroot and Mark J. Schervish, *Probability and Statistics*, Pearson.

## 18. Syllabus Coverage Checklist

- [x] Meaning of a discrete probability distribution
- [x] Relationship between a discrete random variable and its PMF
- [x] Conditions for a valid discrete probability distribution
- [x] Construction from sample-space outcomes
- [x] Construction from observed frequency data
- [x] Calculation of event probabilities
- [x] Tabular and graphical representation
- [x] Introduction to standard discrete probability distributions
- [x] Applications in science, engineering and data science
