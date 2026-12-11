# Lecture 12: Probability Mass Function (PMF)

**Unit I: Data Science, Probability and Probability Distribution**  
**Programme:** B.Sc. Semester IV – Introduction to Data Science, Artificial Intelligence and Machine Learning

---

## 1. Learning Objectives

After studying this lecture, students should be able to:

1. Define a probability mass function (PMF).
2. Explain how a PMF describes the probability distribution of a discrete random variable.
3. State and verify the properties of a PMF.
4. Construct a PMF from a sample space or a frequency table.
5. Calculate probabilities of individual values and events using a PMF.
6. Represent a PMF using a table, formula and graph.
7. Apply PMFs to scientific, engineering and data-science examples.

## 2. Introduction

In the previous lecture, we studied random variables. A random variable assigns a numerical value to each outcome of a random experiment.

After defining a discrete random variable, an important question is:

**What is the probability that the random variable takes each of its possible values?**

A probability mass function answers this question.

For a discrete random variable, the probability mass function assigns a probability to every possible value of the variable. It provides a complete description of how probability is distributed among the possible values.

For example, when two fair coins are tossed, the random variable representing the number of Heads can take the values 0, 1 and 2. A PMF gives the probability associated with each of these values.

## 3. Definition of Probability Mass Function

Let $X$ be a discrete random variable. Its probability mass function (PMF) is the function

$$
p_X(x)=P(X=x)
$$

It gives the probability that the random variable $X$ takes the value $x$.

The subscript in $p_X(x)$ indicates that the PMF belongs to random variable $X$. It is also commonly written as $p(x)$ when the random variable is clear from the context.

For every possible value $x$,

$$
p_X(x)=P(X=x)
$$

For values that the random variable cannot take,

$$
p_X(x)=0
$$

A PMF is defined for a discrete random variable.

## 4. Properties of a Probability Mass Function

A valid PMF must satisfy the following two fundamental properties.

### Property 1: Non-negativity

The probability associated with every possible value must be non-negative.

$$
\boxed{p_X(x)\geq0}
$$

A probability cannot be negative.

### Property 2: Sum of probabilities is one

The sum of the probabilities over all possible values of a discrete random variable must be equal to one.

$$
\boxed{\sum_x p_X(x)=1}
$$

For a random variable with possible values $x_1,x_2,\ldots,x_n$,

$$
p_X(x_1)+p_X(x_2)+\cdots+p_X(x_n)=1
$$

These properties ensure that the PMF represents a valid probability distribution.

### Important note

A PMF gives the probability of exact values. For a discrete random variable, probabilities of ranges or groups of values can be calculated by adding the relevant point probabilities.

For example,

$$
P(a\leq X\leq b)=\sum_{x:\,a\leq x\leq b}p_X(x)
$$

where the sum is over the possible values of $X$ in the specified interval.

## 5. Example 1: PMF of a Single Fair Coin Toss

A fair coin is tossed once.

The sample space is

$$
S=\{H,T\}
$$

Let $X$ be the number of Heads.

Then,

$$
X(H)=1,\qquad X(T)=0
$$

Since the coin is fair,

$$
P(X=0)=\frac12
$$

and

$$
P(X=1)=\frac12
$$

The PMF is

$$
p_X(x)=
\begin{cases}
\frac12, & x=0\\
\frac12, & x=1\\
0, & \text{otherwise}
\end{cases}
$$

The PMF can also be represented in a table.

| $x$ | 0 | 1 |
|---|---:|---:|
| $p_X(x)$ | 0.5 | 0.5 |

Verification:

$$
\sum_x p_X(x)=0.5+0.5=1
$$

Therefore, this is a valid PMF.

## 6. Example 2: PMF of the Number of Heads in Two Fair Coin Tosses

Two fair coins are tossed.

The sample space is

$$
S=\{HH,HT,TH,TT\}
$$

Let $X$ be the number of Heads.

| Outcome | Value of $X$ |
|---|---:|
| HH | 2 |
| HT | 1 |
| TH | 1 |
| TT | 0 |

The possible values of $X$ are

$$
X\in\{0,1,2\}
$$

The probabilities are:

For $X=0$:

$$
P(X=0)=P(TT)=\frac14
$$

For $X=1$:

$$
P(X=1)=P(HT)+P(TH)=\frac24=\frac12
$$

For $X=2$:

$$
P(X=2)=P(HH)=\frac14
$$

Therefore, the PMF is

$$
p_X(x)=
\begin{cases}
\frac14, & x=0\\
\frac12, & x=1\\
\frac14, & x=2\\
0, & \text{otherwise}
\end{cases}
$$

The PMF table is

| $x$ | 0 | 1 | 2 | Total |
|---|---:|---:|---:|---:|
| $p_X(x)$ | 0.25 | 0.50 | 0.25 | 1.00 |

Verification:

$$
\sum_xp_X(x)=0.25+0.50+0.25=1
$$

The probabilities are non-negative and their sum is one. Hence, the PMF is valid.

## 7. Example 3: PMF of a Fair Six-Sided Die

A fair six-sided die is rolled once. Let $X$ denote the number appearing on the upper face.

The possible values are

$$
X\in\{1,2,3,4,5,6\}
$$

Since the die is fair, all six outcomes are equally likely.

$$
P(X=x)=\frac16,\qquad x=1,2,3,4,5,6
$$

The PMF is

$$
p_X(x)=
\begin{cases}
\frac16, & x=1,2,3,4,5,6\\
0, & \text{otherwise}
\end{cases}
$$

Verification:

$$
\sum_{x=1}^{6}p_X(x)
=6\times\frac16=1
$$

### Calculating probabilities using the PMF

The probability of obtaining an even number is

$$
\begin{aligned}
P(X\text{ is even})
&=P(X=2)+P(X=4)+P(X=6)\\
&=\frac16+\frac16+\frac16\\
&=\frac12
\end{aligned}
$$

Similarly,

$$
P(X>4)=P(X=5)+P(X=6)=\frac{2}{6}=\frac13
$$

## 8. Constructing a PMF from a Frequency Table

A PMF can be constructed from observed data by converting frequencies into relative frequencies.

Suppose a sensor is tested 20 times. Let $X$ denote the number of warning signals recorded during each test. The observed frequencies are:

| Number of warning signals, $x$ | Frequency |
|---|---:|
| 0 | 8 |
| 1 | 7 |
| 2 | 4 |
| 3 | 1 |
| Total | 20 |

The empirical probability mass function is calculated as

$$
p_X(x)=\frac{\text{Frequency of }x}{\text{Total observations}}
$$

Thus,

$$
P(X=0)=\frac{8}{20}=0.40
$$

$$
P(X=1)=\frac{7}{20}=0.35
$$

$$
P(X=2)=\frac{4}{20}=0.20
$$

$$
P(X=3)=\frac{1}{20}=0.05
$$

The resulting PMF is

| $x$ | Frequency | $p_X(x)$ |
|---|---:|---:|
| 0 | 8 | 0.40 |
| 1 | 7 | 0.35 |
| 2 | 4 | 0.20 |
| 3 | 1 | 0.05 |
| Total | 20 | 1.00 |

Verification:

$$
0.40+0.35+0.20+0.05=1
$$

This is an empirical PMF based on the observed sample. It describes the relative frequencies in the 20 tests; it does not automatically establish the exact probability distribution of the sensor in all future tests.

## 9. Finding an Unknown Constant in a PMF

Sometimes a PMF is given in terms of an unknown constant. The sum-to-one property can be used to find that constant.

### Example

Suppose the PMF of a random variable $X$ is

$$
p_X(x)=
\begin{cases}
kx, & x=1,2,3\\
0, & \text{otherwise}
\end{cases}
$$

Find the value of $k$.

**Solution**

Using the sum-to-one property,

$$
\sum_xp_X(x)=1
$$

Therefore,

$$
k(1)+k(2)+k(3)=1
$$

$$
6k=1
$$

Hence,

$$
\boxed{k=\frac16}
$$

The PMF becomes

$$
p_X(x)=
\begin{cases}
\frac{x}{6}, & x=1,2,3\\
0, & \text{otherwise}
\end{cases}
$$

The probabilities are

$$
P(X=1)=\frac16,\quad
P(X=2)=\frac13,\quad
P(X=3)=\frac12
$$

Their sum is one, and each probability is non-negative.

## 10. Calculating Probabilities of Events Using a PMF

Once the PMF is known, the probability of an event involving the random variable can be calculated by adding the probabilities of all values satisfying the event.

### Example

Suppose $X$ has the following PMF:

| $x$ | 0 | 1 | 2 | 3 |
|---|---:|---:|---:|---:|
| $p_X(x)$ | 0.10 | 0.20 | 0.30 | 0.40 |

Find:

1. $P(X=2)$
2. $P(X\leq1)$
3. $P(X>1)$
4. $P(1\leq X\leq3)$

**Solution**

1. Directly from the table,

$$
P(X=2)=0.30
$$

2. Add the probabilities for 0 and 1:

$$
P(X\leq1)=0.10+0.20=0.30
$$

3. Add the probabilities for 2 and 3:

$$
P(X>1)=0.30+0.40=0.70
$$

4. Add the probabilities for 1, 2 and 3:

$$
P(1\leq X\leq3)=0.20+0.30+0.40=0.90
$$

## 11. Graphical Representation of a PMF

A PMF is commonly represented using a bar graph.

- The horizontal axis represents the possible values of the discrete random variable.
- The vertical axis represents the probability associated with each value.
- Each bar corresponds to one possible value.
- The height of the bar is the probability of that value.

For the two-coin example:

| Number of Heads, $x$ | Probability |
|---|---:|
| 0 | 0.25 |
| 1 | 0.50 |
| 2 | 0.25 |

The bar corresponding to $x=1$ is highest because its probability is 0.50.

A PMF is not generally represented by joining the bars into a continuous curve. The variable takes distinct possible values.

## 12. Applications of PMF

### 12.1 Semiconductor quality control

Let $X$ be the number of defective chips in a small batch. A PMF can describe the probability of observing zero, one, two or more defective chips.

### 12.2 Nanoscience

Let $X$ be the number of particles detected by an instrument during a fixed observation interval. Since this is a count, it can be modelled using a discrete random variable and described by a PMF.

### 12.3 Banking and finance

Let $X$ be the number of missed instalments made by a borrower during a specified period. A PMF can describe the probability of different missed-payment counts.

### 12.4 Data science

A PMF can describe the distribution of a discrete feature or target, such as the number of transactions, number of failures or number of events recorded in a time interval.

## 13. Difference Between PMF and PDF

| PMF | PDF |
|---|---|
| Used for a discrete random variable | Used for a continuous random variable |
| Gives probability at a particular value: $P(X=x)$ | Gives probability density at a point |
| Probability at a value may be positive | Probability at one exact point is zero for a continuous distribution |
| Sum over all possible values is one | Total area under the density curve is one |
| Probabilities are obtained by adding point probabilities | Probabilities over intervals are obtained by integration |

The probability density function is discussed in the next lecture.

## 14. Common Errors to Avoid

1. **Confusing PMF and random variable:** The random variable assigns numerical values; the PMF assigns probabilities to those values.
2. **Allowing negative probabilities:** A PMF must be non-negative.
3. **Forgetting the sum-to-one condition:** The probabilities over all possible values must sum to one.
4. **Adding probabilities for values outside the event:** Include only values that satisfy the event.
5. **Treating an empirical PMF as an exact theoretical distribution:** Relative frequencies from a finite sample are estimates.
6. **Using a PMF for a continuous random variable:** A continuous random variable is described using a PDF, not a PMF.

## 15. Summary

- A probability mass function describes the probability distribution of a discrete random variable.
- It is defined as $p_X(x)=P(X=x)$.
- A valid PMF satisfies non-negativity and the sum-to-one property.
- A PMF can be represented using a formula, table or bar graph.
- Probabilities of events are obtained by adding the PMF values for the relevant outcomes.
- An empirical PMF can be estimated from observed frequencies.
- PMFs are used for count-based variables in science, engineering, finance and data science.

## 16. Review Questions

1. Define a probability mass function.
2. Write the mathematical notation for a PMF.
3. State the two fundamental properties of a PMF.
4. Explain why the sum of all PMF values must equal one.
5. Construct the PMF for the number of Heads obtained when two fair coins are tossed.
6. Construct the PMF for a fair six-sided die.
7. How can a PMF be obtained from a frequency table?
8. How is an unknown constant determined in a PMF?
9. Explain how to calculate the probability of an event using a PMF.
10. Distinguish between PMF and PDF.
11. Give two examples of PMFs from semiconductor or nanoscience applications.
12. What is the difference between an empirical PMF and a theoretical PMF?

## 17. Practice Problems

1. A fair coin is tossed twice. Let $X$ be the number of Heads. Construct the PMF and verify its properties.
2. A fair die is rolled once. Let $X$ be the number obtained. Find $P(X\leq4)$ and $P(X\text{ is odd})$ using the PMF.
3. A random variable has the PMF

$$
p_X(x)=
\begin{cases}
kx, & x=1,2,3,4\\
0, & \text{otherwise}
\end{cases}
$$

Find $k$ and calculate $P(X\geq3)$.

4. A random variable has the following distribution:

| $x$ | 0 | 1 | 2 | 3 |
|---|---:|---:|---:|---:|
| $p_X(x)$ | 0.15 | 0.25 | 0.35 | 0.25 |

Verify that it is a valid PMF and calculate:
   - $P(X=2)$
   - $P(X\leq1)$
   - $P(X>1)$

5. In 50 tests, a sensor records 0 warnings in 20 tests, 1 warning in 18 tests, 2 warnings in 9 tests and 3 warnings in 3 tests. Construct the empirical PMF.
6. A random variable has probabilities $P(X=0)=0.2$, $P(X=1)=0.3$ and $P(X=2)=k$. Find $k$.
7. Explain why a count of defective devices is represented by a discrete random variable.

## 18. Practical Activity: PMF from a Simulation Using Python

Simulate the number of Heads in two fair coin tosses. Estimate the PMF from the simulated observations and compare it with the theoretical PMF.

```python
import numpy as np
import matplotlib.pyplot as plt

rng = np.random.default_rng(42)

# Number of experiments
n_experiments = 100_000

# Simulate two fair coin tosses per experiment
# 1 represents Head; 0 represents Tail
tosses = rng.integers(0, 2, size=(n_experiments, 2))

# Random variable: number of Heads
X = np.sum(tosses, axis=1)

# Estimate the PMF using relative frequencies
values = np.array([0, 1, 2])
counts = np.array([np.sum(X == value) for value in values])
pmf_estimated = counts / n_experiments

# Theoretical PMF
pmf_theoretical = np.array([0.25, 0.50, 0.25])

print("Value of X:", values)
print("Observed counts:", counts)
print("Estimated PMF:", pmf_estimated)
print("Theoretical PMF:", pmf_theoretical)

# Plot estimated and theoretical PMFs
width = 0.35

plt.bar(
    values - width / 2,
    pmf_estimated,
    width=width,
    label="Estimated PMF"
)

plt.bar(
    values + width / 2,
    pmf_theoretical,
    width=width,
    label="Theoretical PMF"
)

plt.xlabel("Number of Heads (X)")
plt.ylabel("Probability")
plt.title("PMF of the Number of Heads in Two Coin Tosses")
plt.xticks(values)
plt.legend()
plt.grid(axis="y", alpha=0.3)
plt.show()
```

### Tasks

1. Run the program and record the estimated PMF.
2. Verify that the estimated probabilities sum to one.
3. Compare the estimated PMF with the theoretical PMF.
4. Increase the number of experiments to 500,000.
5. Explain why the estimated PMF may differ slightly from the theoretical PMF.
6. Identify which value of $X$ has the highest probability.

**Expected theoretical PMF**

| $x$ | 0 | 1 | 2 |
|---|---:|---:|---:|
| $p_X(x)$ | 0.25 | 0.50 | 0.25 |

## 19. References

1. Sheldon Ross, *A First Course in Probability*, Pearson.
2. William Feller, *An Introduction to Probability Theory and Its Applications*, Wiley.
3. Jay L. Devore, *Probability and Statistics for the Engineering and Sciences*, Cengage.
4. Morris H. DeGroot and Mark J. Schervish, *Probability and Statistics*, Pearson.

## 20. Syllabus Coverage Checklist

- [x] Meaning and definition of probability mass function
- [x] PMF notation for a discrete random variable
- [x] Non-negativity property
- [x] Sum-to-one property
- [x] Construction of PMF from sample-space outcomes
- [x] Construction of empirical PMF from frequency data
- [x] Calculation of probabilities using a PMF
- [x] Graphical representation of a PMF
- [x] Examples and applications in science, engineering and data science
