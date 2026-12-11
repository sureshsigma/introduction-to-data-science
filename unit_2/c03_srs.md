# Chapter 3: Simple Random Sampling

## 3.1 Introduction

Simple Random Sampling (SRS) is one of the basic methods of probability sampling. It is used when units are selected randomly from a clearly defined population.

For example, suppose a college has 100 students and a researcher wants to estimate their average study time. The researcher can number the students from 1 to 100 and select a required number of students using a lottery method or a computer-generated random selection.

The two forms of simple random sampling are:

1. Simple Random Sampling Without Replacement (SRSWOR).
2. Simple Random Sampling With Replacement (SRSWR).

The main objective of this chapter is to understand these methods and derive the **expected value and variance of the sample mean** under each method.

## 3.2 Meaning and Definition of SRS

Simple Random Sampling is a method of selecting a sample of size $n$ from a population of size $N$ such that the selection is made randomly and the specified possible samples have equal chances of selection.

- $N$ = population size.
- $n$ = sample size.
- SRSWOR: a selected unit is not returned to the population.
- SRSWR: a selected unit is returned to the population before the next draw.

## 3.3 Random Selection Procedure

The following steps can be used to select a random sample:

1. Identify all $N$ units in the population.
2. Assign serial numbers from $1$ to $N$.
3. Use a lottery method, random-number table, or computer-generated random numbers.
4. Select the units corresponding to the generated numbers.
5. Under SRSWR, accept repeated numbers.
6. Under SRSWOR, reject repeated numbers and continue until $n$ different units are selected.

### Example

Suppose the population contains 10 students, numbered 1 to 10, and a sample of 3 students is required.

A computer generates the numbers:

$$
3,\ 7,\ 2
$$

The selected sample is students 3, 7 and 2.

If the generated numbers are:

$$
3,\ 7,\ 3
$$

- Under SRSWR, all three selections are accepted. Student 3 appears twice.
- Under SRSWOR, the repeated 3 is rejected, and another random number is generated.

### Python illustration

```python
import random

population = list(range(1, 11))
n = 3

# Simple Random Sampling Without Replacement
sample_wor = random.sample(population, n)

# Simple Random Sampling With Replacement
sample_wr = random.choices(population, k=n)

print("SRSWOR:", sample_wor)
print("SRSWR:", sample_wr)
```

## 3.4 Notations Used in Simple Random Sampling

Consider a finite population containing $N$ units, with values:

$$
Y_1,Y_2,\ldots,Y_N
$$

The following notation will be used throughout this chapter.

| Symbol | Meaning |
|---|---|
| $N$ | Number of units in the population |
| $n$ | Number of units in the sample |
| $Y_i$ | Value of the characteristic for the $i$th population unit |
| $y_i$ | Value observed for the $i$th selected sample unit |
| $\bar{Y}$ | Population mean |
| $\bar{y}$ | Sample mean |
| $S^2$ | Population variance with denominator $N-1$ |
| $\sigma^2$ | Population variance with denominator $N$ |
| $s^2$ | Sample variance with denominator $n-1$ |

### 3.4.1 Population mean

The population mean is:

$$
\boxed{\bar{Y}=\frac{1}{N}\sum_{i=1}^{N}Y_i}
$$

### 3.4.2 Population variance

For this chapter, we primarily use the following definition of population variance:

$$
\boxed{S^2=\frac{1}{N-1}\sum_{i=1}^{N}(Y_i-\bar{Y})^2}
$$

An equivalent computational formula is:

$$
\boxed{
S^2=\frac{1}{N-1}
\left[\sum_{i=1}^{N}Y_i^2-N\bar{Y}^{\,2}\right]
}
$$

The alternative variance using denominator $N$ is:

$$
\sigma^2=\frac{1}{N}\sum_{i=1}^{N}(Y_i-\bar{Y})^2
$$

The relationship between the two definitions is:

$$
\boxed{\sigma^2=\frac{N-1}{N}S^2}
$$

**Important:** We will use $S^2$, with denominator $N-1$, in the main SRS variance formulas. This convention makes the formulas convenient for numerical calculations.

### 3.4.3 Sample mean

For a sample of size $n$:

$$
\boxed{\bar{y}=\frac{1}{n}\sum_{i=1}^{n}y_i}
$$

### 3.4.4 Sample variance

The sample variance is:

$$
\boxed{s^2=\frac{1}{n-1}\sum_{i=1}^{n}(y_i-\bar{y})^2}
$$

An equivalent computational formula is:

$$
\boxed{
s^2=\frac{1}{n-1}
\left[\sum_{i=1}^{n}y_i^2-n\bar{y}^{\,2}\right]
}
$$

## 3.5 SRSWOR: Simple Random Sampling Without Replacement

In SRSWOR, a selected unit is not returned to the population.

For example, if one student is selected from a class, that student is not placed back into the selection process. Therefore, the same student cannot be selected again.

### 3.5.1 Main features

- No unit can be selected more than once.
- The number of available units decreases after each draw.
- The draws are dependent.
- Every possible unordered sample of size $n$ has the same probability.

### 3.5.2 Number of possible samples

The number of possible samples of size $n$ from $N$ units is:

$$
\boxed{\binom{N}{n}=\frac{N!}{n!(N-n)!}}
$$

Since all samples are equally likely, the probability of selecting any specified unordered sample is:

$$
\boxed{P(\text{specified sample})=\frac{1}{\binom{N}{n}}}
$$

### Example

A population contains 5 units, and a sample of 2 units is selected without replacement.

$$
N=5,\qquad n=2
$$

Number of possible samples:

$$
\binom{5}{2}=\frac{5!}{2!3!}=10
$$

Therefore, the probability of selecting any one specified pair is:

$$
P(\text{specified pair})=\frac{1}{10}
$$

### 3.5.3 Probability that a particular unit is included

A particular unit can be accompanied by any $n-1$ units selected from the remaining $N-1$ units.

Number of samples containing that unit:

$$
\binom{N-1}{n-1}
$$

Total number of possible samples:

$$
\binom{N}{n}
$$

Therefore, the probability that a particular unit is included is:

$$
\begin{aligned}
P(\text{unit included})
&=\frac{\binom{N-1}{n-1}}{\binom{N}{n}}\\[4pt]
&=\frac{(N-1)!}{(n-1)!(N-n)!}
\times\frac{n!(N-n)!}{N!}\\[4pt]
&=\frac{n}{N}
\end{aligned}
$$

Hence:

$$
\boxed{\pi_i=\frac{n}{N}}
$$

## 3.6 SRSWR: Simple Random Sampling With Replacement

In SRSWR, each selected unit is returned to the population before the next draw.

Therefore:

- The population size remains $N$ at every draw.
- A unit may be selected more than once.
- The draws are independent.
- Every unit has probability $1/N$ of selection at each draw.

### 3.6.1 Number and probability of possible ordered samples

For each of the $n$ draws, there are $N$ possible units.

Therefore, the number of possible ordered sequences is:

$$
\boxed{N^n}
$$

Each ordered sequence has probability:

$$
\boxed{P(\text{specified ordered sequence})=\frac{1}{N^n}}
$$

### Example

A population contains 4 units, and 2 draws are made with replacement.

$$
N=4,\qquad n=2
$$

Number of possible ordered sequences:

$$
4^2=16
$$

Each ordered sequence has probability:

$$
\frac{1}{16}
$$

The pair $(A,A)$ is possible because the first selected unit is returned before the second draw.

## 3.7 Difference Between SRSWOR and SRSWR

| Basis | SRSWOR | SRSWR |
|---|---|---|
| Replacement | Unit is not returned | Unit is returned |
| Repetition | Not possible | Possible |
| Population size during draws | Decreases | Remains constant |
| Draws | Dependent | Independent |
| Number of ordered samples | $N!/(N-n)!$ | $N^n$ |
| Number of unordered samples | $\binom{N}{n}$ | $\binom{N+n-1}{n}$ |
| Probability of a specified unordered sample | $1/\binom{N}{n}$ | Depends on the number of orderings of that sample |

## 3.8 Estimation of Population Mean

One important objective of sampling is to estimate the population mean $\bar{Y}$ using the sample mean $\bar{y}$.

The sample mean is:

$$
\bar{y}=\frac{1}{n}\sum_{i=1}^{n}y_i
$$

We study two properties:

1. Expected value of the sample mean.
2. Variance of the sample mean.

If:

$$
E(\bar{y})=\bar{Y}
$$

then the sample mean is called an **unbiased estimator** of the population mean.

The variance of the sample mean measures how much the sample mean varies from sample to sample.

## 3.9 Expected Value of the Sample Mean Under SRSWOR

Let $Y_i$ be the value of the $i$th population unit. Under SRSWOR, each population unit has probability $n/N$ of being included in the sample.

Let $I_i$ be an indicator variable:

$$
I_i=
\begin{cases}
1, & \text{if unit }i\text{ is selected},\\
0, & \text{if unit }i\text{ is not selected}.
\end{cases}
$$

Then the sample mean can be written as:

$$
\bar{y}=\frac{1}{n}\sum_{i=1}^{N}I_iY_i
$$

Since:

$$
E(I_i)=P(I_i=1)=\frac{n}{N}
$$

Taking expectation:

$$
\begin{aligned}
E(\bar{y})
&=E\left(\frac{1}{n}\sum_{i=1}^{N}I_iY_i\right)\\[4pt]
&=\frac{1}{n}\sum_{i=1}^{N}Y_iE(I_i)\\[4pt]
&=\frac{1}{n}\sum_{i=1}^{N}Y_i\frac{n}{N}\\[4pt]
&=\frac{1}{N}\sum_{i=1}^{N}Y_i\\[4pt]
&=\bar{Y}
\end{aligned}
$$

Therefore:

$$
\boxed{E(\bar{y})=\bar{Y}}
$$

**Conclusion:** The sample mean is an unbiased estimator of the population mean under SRSWOR.

## 3.10 Variance of the Sample Mean Under SRSWOR

Using the population variance convention:

$$
S^2=\frac{1}{N-1}\sum_{i=1}^{N}(Y_i-\bar{Y})^2
$$

the variance of the sample mean under SRSWOR is:

$$
\boxed{
\operatorname{Var}(\bar{y})
=\frac{N-n}{Nn}S^2
}
$$

The derivation is given below. The key calculation is the covariance between two different draws.

### 3.10.1 A useful identity

Since the deviations from the population mean add to zero:

$$
\sum_{i=1}^{N}(Y_i-\bar{Y})=0
$$

Squaring both sides:

$$
\left[\sum_{i=1}^{N}(Y_i-\bar{Y})\right]^2=0
$$

Expanding the square:

$$
\sum_{i=1}^{N}(Y_i-\bar{Y})^2
+
\sum_{i\neq j}(Y_i-\bar{Y})(Y_j-\bar{Y})=0
$$

But:

$$
\sum_{i=1}^{N}(Y_i-\bar{Y})^2=(N-1)S^2
$$

Therefore:

$$
\boxed{
\sum_{i\neq j}(Y_i-\bar{Y})(Y_j-\bar{Y})
=-(N-1)S^2
}
$$

This identity makes the covariance calculation much shorter.

### 3.10.2 Covariance between two different draws

Let $X_1$ and $X_2$ be the values obtained on the first and second draws under SRSWOR.

There are $N(N-1)$ ordered pairs of distinct population units. Hence:

$$
E[(X_1-\bar{Y})(X_2-\bar{Y})]
=
\frac{1}{N(N-1)}
\sum_{i\neq j}(Y_i-\bar{Y})(Y_j-\bar{Y})
$$

Using the identity derived above:

$$
\begin{aligned}
E[(X_1-\bar{Y})(X_2-\bar{Y})]
&=\frac{-(N-1)S^2}{N(N-1)}\\[4pt]
&=-\frac{S^2}{N}
\end{aligned}
$$

Since $E(X_1)=E(X_2)=\bar{Y}$, this is the covariance:

$$
\boxed{
\operatorname{Cov}(X_1,X_2)=-\frac{S^2}{N}
}
$$

The same covariance applies to any two distinct draws.

### 3.10.3 Derivation of variance of the sample mean

The sample mean is:

$$
\bar{y}=\frac{1}{n}\sum_{i=1}^{n}X_i
$$

Therefore:

$$
\operatorname{Var}(\bar{y})
=\frac{1}{n^2}
\operatorname{Var}\left(\sum_{i=1}^{n}X_i\right)
$$

Using the variance-of-a-sum formula:

$$
\operatorname{Var}\left(\sum_{i=1}^{n}X_i\right)
=
\sum_{i=1}^{n}\operatorname{Var}(X_i)
+
\sum_{i\neq j}\operatorname{Cov}(X_i,X_j)
$$

Each draw has variance:

$$
\operatorname{Var}(X_i)=\sigma^2=\frac{N-1}{N}S^2
$$

There are $n$ variance terms and $n(n-1)$ ordered covariance terms. Thus:

$$
\begin{aligned}
\operatorname{Var}(\bar{y})
&=\frac{1}{n^2}
\left[
n\frac{N-1}{N}S^2
+n(n-1)\left(-\frac{S^2}{N}\right)
\right]\\[6pt]
&=\frac{S^2}{n^2N}
\left[n(N-1)-n(n-1)\right]\\[6pt]
&=\frac{S^2}{n^2N}\left[n(N-n)\right]\\[6pt]
&=\frac{N-n}{Nn}S^2
\end{aligned}
$$

Hence:

$$
\boxed{
\operatorname{Var}(\bar{y})
=\frac{N-n}{Nn}S^2
}
$$

The standard error of the sample mean is:

$$
\boxed{
SE(\bar{y})=
\sqrt{\frac{N-n}{Nn}}\,S
}
$$

## 3.11 Expected Value of the Sample Mean Under SRSWR

Under SRSWR, each draw has probability $1/N$ of selecting any particular population unit.

For any draw $X_i$:

$$
\begin{aligned}
E(X_i)
&=\frac{1}{N}(Y_1+Y_2+\cdots+Y_N)\\
&=\bar{Y}
\end{aligned}
$$

The sample mean is:

$$
\bar{y}=\frac{1}{n}\sum_{i=1}^{n}X_i
$$

Taking expectation:

$$
\begin{aligned}
E(\bar{y})
&=\frac{1}{n}\sum_{i=1}^{n}E(X_i)\\
&=\frac{1}{n}(n\bar{Y})\\
&=\bar{Y}
\end{aligned}
$$

Therefore:

$$
\boxed{E(\bar{y})=\bar{Y}}
$$

**Conclusion:** The sample mean is also an unbiased estimator of the population mean under SRSWR.

## 3.12 Variance of the Sample Mean Under SRSWR

Under SRSWR, the draws are independent. Therefore, the covariance between different draws is zero:

$$
\operatorname{Cov}(X_i,X_j)=0,\qquad i\neq j
$$

Each draw has variance:

$$
\operatorname{Var}(X_i)=\sigma^2
=\frac{N-1}{N}S^2
$$

The sample mean is:

$$
\bar{y}=\frac{1}{n}\sum_{i=1}^{n}X_i
$$

Therefore:

$$
\begin{aligned}
\operatorname{Var}(\bar{y})
&=\frac{1}{n^2}
\operatorname{Var}\left(\sum_{i=1}^{n}X_i\right)\\[4pt]
&=\frac{1}{n^2}\sum_{i=1}^{n}\operatorname{Var}(X_i)\\[4pt]
&=\frac{1}{n^2}(n\sigma^2)\\[4pt]
&=\frac{\sigma^2}{n}\\[4pt]
&=\frac{N-1}{Nn}S^2
\end{aligned}
$$

Hence:

$$
\boxed{
\operatorname{Var}(\bar{y})
=\frac{N-1}{Nn}S^2
}
$$

The standard error is:

$$
\boxed{
SE(\bar{y})=
\sqrt{\frac{N-1}{Nn}}\,S
}
$$

## 3.13 Comparison of Expected Value and Variance

Using $S^2$ defined with denominator $N-1$:

| Property | SRSWOR | SRSWR |
|---|---|---|
| Expected value | $\bar{Y}$ | $\bar{Y}$ |
| Variance of sample mean | $\frac{N-n}{Nn}S^2$ | $\frac{N-1}{Nn}S^2$ |
| Covariance between different draws | $-\frac{S^2}{N}$ | $0$ |
| Draws | Dependent | Independent |
| Repeated units | Not allowed | Allowed |

### Which method gives smaller variance?

For SRSWOR:

$$
V(\bar{y}_{WOR})=\frac{N-n}{Nn}S^2
$$

For SRSWR:

$$
V(\bar{y}_{WR})=\frac{N-1}{Nn}S^2
$$

Since $n\geq 1$:

$$
N-n\leq N-1
$$

Therefore:

$$
\boxed{
V(\bar{y}_{WOR})\leq V(\bar{y}_{WR})
}
$$

Thus, for the same finite population and sample size, SRSWOR has variance no greater than SRSWR.

## 3.14 Finite Population Correction

The variance under SRSWOR can be written as:

$$
\operatorname{Var}(\bar{y})
=\frac{S^2}{n}\left(\frac{N-n}{N}\right)
$$

or:

$$
\boxed{
\operatorname{Var}(\bar{y})
=\frac{S^2}{n}\left(1-\frac{n}{N}\right)
}
$$

The factor:

$$
\boxed{1-\frac{n}{N}}
$$

is called the **finite population correction (FPC) for the variance**, when $S^2$ uses denominator $N-1$.

The square-root form used for the standard error is:

$$
\boxed{\sqrt{1-\frac{n}{N}}}
$$

The ratio:

$$
\frac{n}{N}
$$

is called the **sampling fraction**.

- If the sample is a small fraction of the population, the FPC is close to 1.
- If a large fraction of the population is sampled, the FPC has a greater effect.
- If $n=N$, the entire population is observed and the variance of the sample mean is zero.

## 3.15 Numerical Example 1: Calculation of Population Mean and Variance

A population consists of the following five values:

$$
2,\ 4,\ 6,\ 8,\ 10
$$

Find the population mean and population variance using denominator $N-1$.

**Step 1: Population size**

$$
N=5
$$

**Step 2: Population mean**

$$
\bar{Y}=\frac{2+4+6+8+10}{5}
=\frac{30}{5}=6
$$

**Step 3: Calculate squared deviations**

| $Y_i$ | $Y_i-\bar{Y}$ | $(Y_i-\bar{Y})^2$ |
|---:|---:|---:|
| 2 | -4 | 16 |
| 4 | -2 | 4 |
| 6 | 0 | 0 |
| 8 | 2 | 4 |
| 10 | 4 | 16 |
| **Total** | **0** | **40** |

**Step 4: Population variance**

$$
S^2=\frac{\sum(Y_i-\bar{Y})^2}{N-1}
$$

$$
S^2=\frac{40}{5-1}=\frac{40}{4}=10
$$

Therefore:

$$
\boxed{\bar{Y}=6,\qquad S^2=10}
$$

## 3.16 Numerical Example 2: Expected Value and Variance Under SRSWOR

For the population:

$$
2,\ 4,\ 6,\ 8,\ 10
$$

select a sample of size $n=2$ without replacement. Calculate the expected value and variance of the sample mean.

From the previous example:

$$
N=5,\quad n=2,\quad \bar{Y}=6,\quad S^2=10
$$

**Step 1: Expected value**

$$
E(\bar{y})=\bar{Y}=6
$$

**Step 2: Variance**

Use:

$$
\operatorname{Var}(\bar{y})=\frac{N-n}{Nn}S^2
$$

Substitute:

$$
\begin{aligned}
\operatorname{Var}(\bar{y})
&=\frac{5-2}{5\times2}\times10\\[4pt]
&=\frac{3}{10}\times10\\[4pt]
&=3
\end{aligned}
$$

**Step 3: Standard error**

$$
SE(\bar{y})=\sqrt{3}\approx1.732
$$

Therefore:

$$
\boxed{
E(\bar{y})=6,\quad
\operatorname{Var}(\bar{y})=3
}
$$

## 3.17 Numerical Example 3: Expected Value and Variance Under SRSWR

Use the same population:

$$
2,\ 4,\ 6,\ 8,\ 10
$$

A sample of size $n=2$ is selected with replacement.

Given:

$$
N=5,\quad n=2,\quad \bar{Y}=6,\quad S^2=10
$$

**Step 1: Expected value**

$$
E(\bar{y})=\bar{Y}=6
$$

**Step 2: Variance**

Use:

$$
\operatorname{Var}(\bar{y})=\frac{N-1}{Nn}S^2
$$

Substitute:

$$
\begin{aligned}
\operatorname{Var}(\bar{y})
&=\frac{5-1}{5\times2}\times10\\[4pt]
&=\frac{4}{10}\times10\\[4pt]
&=4
\end{aligned}
$$

**Step 3: Standard error**

$$
SE(\bar{y})=\sqrt{4}=2
$$

Therefore:

$$
\boxed{
E(\bar{y})=6,\quad
\operatorname{Var}(\bar{y})=4
}
$$

### Comparison

| Measure | SRSWOR | SRSWR |
|---|---:|---:|
| Expected value | 6 | 6 |
| Variance | 3 | 4 |
| Standard error | 1.732 | 2 |

Both methods produce an unbiased sample mean. In this example, SRSWOR has a smaller variance.

## 3.18 Numerical Example 4: Direct Verification by Listing Samples

Consider the population:

$$
U=\{2,4,6,8\}
$$

Select a sample of size 2 by SRSWOR.

**Step 1: List all possible samples**

$$
\{2,4\},\{2,6\},\{2,8\},
\{4,6\},\{4,8\},\{6,8\}
$$

There are:

$$
\binom{4}{2}=6
$$

possible samples.

**Step 2: Calculate each sample mean**

| Sample | Sample mean |
|---|---:|
| $\{2,4\}$ | 3 |
| $\{2,6\}$ | 4 |
| $\{2,8\}$ | 5 |
| $\{4,6\}$ | 5 |
| $\{4,8\}$ | 6 |
| $\{6,8\}$ | 7 |

**Step 3: Calculate expected value**

The population mean is:

$$
\bar{Y}=\frac{2+4+6+8}{4}=5
$$

Since all six samples are equally likely:

$$
\begin{aligned}
E(\bar{y})
&=\frac{3+4+5+5+6+7}{6}\\
&=\frac{30}{6}\\
&=5
\end{aligned}
$$

Therefore:

$$
E(\bar{y})=\bar{Y}=5
$$

**Step 4: Calculate variance directly**

$$
\begin{aligned}
\operatorname{Var}(\bar{y})
&=\frac{1}{6}\left[(3-5)^2+(4-5)^2+(5-5)^2\right.\\
&\qquad\left.+(5-5)^2+(6-5)^2+(7-5)^2\right]\\
&=\frac{4+1+0+0+1+4}{6}\\
&=\frac{10}{6}\\
&=\frac{5}{3}
\end{aligned}
$$

Now verify using the formula.

Population variance:

$$
S^2=\frac{(2-5)^2+(4-5)^2+(6-5)^2+(8-5)^2}{4-1}
$$

$$
S^2=\frac{9+1+1+9}{3}=\frac{20}{3}
$$

Using SRSWOR:

$$
\begin{aligned}
\operatorname{Var}(\bar{y})
&=\frac{N-n}{Nn}S^2\\
&=\frac{4-2}{4\times2}\times\frac{20}{3}\\
&=\frac{1}{4}\times\frac{20}{3}\\
&=\frac{5}{3}
\end{aligned}
$$

The direct calculation and the formula give the same result.

## 3.19 Formula Summary

For quick reference, remember the following formulas. Here, $S^2$ is defined with denominator $N-1$.

| Quantity | SRSWOR | SRSWR |
|---|---|---|
| Number of ordered samples | $\frac{N!}{(N-n)!}$ | $N^n$ |
| Number of unordered samples | $\binom{N}{n}$ | $\binom{N+n-1}{n}$ |
| Probability of a specified unordered sample | $\frac{1}{\binom{N}{n}}$ | Depends on repetitions |
| Expected value of sample mean | $\bar{Y}$ | $\bar{Y}$ |
| Variance of sample mean | $\frac{N-n}{Nn}S^2$ | $\frac{N-1}{Nn}S^2$ |
| Standard error | $\sqrt{\frac{N-n}{Nn}}S$ | $\sqrt{\frac{N-1}{Nn}}S$ |
| Covariance between two different draws | $-\frac{S^2}{N}$ | $0$ |

## 3.20 Review Questions

1. Define Simple Random Sampling.
2. Explain the procedure for selecting a random sample.
3. Distinguish between SRSWR and SRSWOR.
4. How many samples of size $n$ can be selected from a population of size $N$ under SRSWOR?
5. What is the probability of selecting a specified unordered sample under SRSWOR?
6. Derive the probability that a particular unit is included under SRSWOR.
7. Define population mean and population variance.
8. Derive the expected value of the sample mean under SRSWOR.
9. Derive the variance of the sample mean under SRSWOR.
10. Why is the covariance between two different draws negative under SRSWOR?
11. Derive the expected value of the sample mean under SRSWR.
12. Derive the variance of the sample mean under SRSWR.
13. What is the finite population correction?
14. Compare the variances of the sample mean under SRSWR and SRSWOR.

## 3.21 Practice Problems

**Problem 1**

A population consists of:

$$
4,\ 6,\ 8,\ 10,\ 12
$$

Calculate:

a. Population mean $\bar{Y}$.

b. Population variance $S^2$, using denominator $N-1$.

c. Expected value of the sample mean for a sample of size 2 under SRSWOR.

d. Variance of the sample mean under SRSWOR.

e. Variance of the sample mean under SRSWR.

**Problem 2**

A population contains 8 units. A sample of 3 units is selected by SRSWOR.

a. Find the number of possible samples.

b. Find the probability of selecting a specified sample.

c. Find the probability that a particular unit is included in the sample.

**Problem 3**

A population has 10 units. Four draws are made under SRSWR.

a. Find the number of possible ordered sequences.

b. Find the probability of a specified ordered sequence.

c. Explain why repeated units are allowed.

**Problem 4**

A finite population has $N=20$ units and population variance $S^2=25$, using denominator $N-1$. A sample of size $n=5$ is selected.

Calculate:

a. Variance of the sample mean under SRSWOR.

b. Variance of the sample mean under SRSWR.

c. Standard error under both methods.

**Problem 5**

For the population:

$$
U=\{1,3,5,7\}
$$

list all possible unordered samples of size 2 under SRSWOR. Calculate the sample mean for each sample and verify that the average of these sample means is equal to the population mean.

## 3.22 Suggested Reference

Shalabh, *Sampling Theory*, Chapter 2: Simple Random Sampling, IIT Kanpur course notes. The definitions, notation, selection procedures, and main sampling-mean results in this chapter are organised with reference to this material.
