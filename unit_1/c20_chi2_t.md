# Lecture 20 — Introduction to the Chi-Square and Student's t-Distributions

## 1. Learning Objectives

After completing this lecture, students should be able to:

1. Explain why the chi-square and Student's t-distributions are connected to the normal distribution.
2. Define the chi-square distribution in terms of independent standard normal random variables.
3. Identify the degrees of freedom of a chi-square distribution.
4. Describe the main properties and applications of the chi-square distribution.
5. Explain how the Student's t-distribution is constructed using a standard normal variable and a chi-square variable.
6. Identify the degrees of freedom and main properties of the t-distribution.
7. Distinguish between the normal distribution and the t-distribution.
8. Use Python to calculate probabilities and plot these distributions.

## 2. Introduction: Why Do We Need Other Distributions?

The normal distribution is central to statistical analysis. However, in practical statistical problems, we often need to study quantities constructed from normally distributed observations.

Two important examples are:

- The **chi-square distribution**, which arises from the sum of squares of independent standard normal random variables.
- The **Student's t-distribution**, which arises when a standard normal variable is divided by the square root of an independent chi-square variable divided by its degrees of freedom.

These distributions are important in statistical inference, particularly in problems involving sample variance, population variance and the population mean when the population standard deviation is unknown.

This lecture introduces how these distributions are built from the normal distribution. Detailed hypothesis-testing procedures are outside the scope of this introductory lecture.

## 3. A Starting Point: The Standard Normal Distribution

A standard normal random variable is written as

$$
Z\sim N(0,1).
$$

Its mean is zero and its variance is one:

$$
E(Z)=0,\qquad \operatorname{Var}(Z)=1.
$$

If \(Z_1,Z_2,\ldots,Z_n\) are independent standard normal random variables, we can construct new random variables by squaring them and adding the squared values.

This construction leads to the chi-square distribution.

## 4. Chi-Square Distribution

### 4.1 How Is the Chi-Square Distribution Derived from the Normal Distribution?

Let

$$
Z_1,Z_2,\ldots,Z_\nu
$$

be \(\nu\) independent standard normal random variables. Define

$$
Q=Z_1^2+Z_2^2+\cdots+Z_\nu^2.
$$

The random variable \(Q\) follows a chi-square distribution with \(\nu\) degrees of freedom:

$$
\boxed{Q\sim\chi^2_\nu}.
$$

Equivalently,

$$
\boxed{\chi^2_\nu=\sum_{i=1}^{\nu}Z_i^2},
$$

where the \(Z_i\)'s are independent standard normal random variables.

Thus, the chi-square distribution is obtained by **squaring independent standard normal variables and adding the squares**.

### 4.2 Understanding the Construction

Suppose two independent standard normal random variables are

$$
Z_1\sim N(0,1),\qquad Z_2\sim N(0,1).
$$

Then

$$
Q=Z_1^2+Z_2^2
$$

follows a chi-square distribution with two degrees of freedom:

$$
Q\sim\chi^2_2.
$$

If we add the squares of five independent standard normal variables, the result follows a chi-square distribution with five degrees of freedom:

$$
Q=Z_1^2+Z_2^2+Z_3^2+Z_4^2+Z_5^2
\sim\chi^2_5.
$$

The number of independent squared standard normal variables determines the degrees of freedom in this construction.

### 4.3 Probability Density Function

The PDF of a chi-square random variable with \(\nu\) degrees of freedom is

$$
f_Q(q)=
\frac{1}{2^{\nu/2}\Gamma(\nu/2)}
q^{\nu/2-1}e^{-q/2},
\qquad q>0.
$$

For \(q\leq0\), the density is zero.

Here:

- \(\nu\) is the degrees of freedom.
- \(\Gamma(\cdot)\) is the gamma function.

The PDF is included to introduce the mathematical form of the distribution. In this lecture, the main emphasis is on understanding its construction from standard normal variables and its basic properties.

### 4.4 Properties of the Chi-Square Distribution

If

$$
Q\sim\chi^2_\nu,
$$

then:

**1. Range**

$$
Q\geq0.
$$

A chi-square random variable cannot take a negative value because it is a sum of squared values.

**2. Mean**

$$
\boxed{E(Q)=\nu}
$$

**3. Variance**

$$
\boxed{\operatorname{Var}(Q)=2\nu}
$$

**4. Shape**

The chi-square distribution is generally right-skewed, especially for small degrees of freedom. As the degrees of freedom increase, its shape becomes less skewed and more symmetric.

**5. Degrees of freedom**

The degrees of freedom determine the shape and spread of the distribution.

### 4.5 Example: Constructing a Chi-Square Variable

Suppose three independent standard normal values are observed:

$$
Z_1=0.5,\qquad Z_2=-1,\qquad Z_3=2.
$$

Construct the corresponding sum of squares:

$$
Q=Z_1^2+Z_2^2+Z_3^2.
$$

$$
Q=(0.5)^2+(-1)^2+(2)^2
$$

$$
=0.25+1+4
$$

$$
\boxed{Q=5.25}.
$$

The sum of squares of three independent standard normal random variables follows a chi-square distribution with three degrees of freedom.

The calculation above illustrates the construction. A single observed value such as 5.25 is one realised value of the chi-square random variable.

## 5. Connection Between the Chi-Square Distribution and Sample Variance

One important reason for studying the chi-square distribution is its relationship with sample variance.

Suppose

$$
X_1,X_2,\ldots,X_n
$$

are independent observations from a normal population with mean \(\mu\) and variance \(\sigma^2\).

The sample mean is

$$
\bar X=\frac{1}{n}\sum_{i=1}^{n}X_i.
$$

The sample variance is

$$
S^2=\frac{\sum_{i=1}^{n}(X_i-\bar X)^2}{n-1}.
$$

For a random sample from a normal population, the following result holds:

$$
\boxed{
\frac{(n-1)S^2}{\sigma^2}\sim\chi^2_{n-1}
}
$$

This is a fundamental result in statistical inference.

It shows that when observations come from a normal population, a suitably standardised sample variance follows a chi-square distribution with \(n-1\) degrees of freedom.

The degrees of freedom are \(n-1\) because the deviations from the sample mean satisfy the constraint

$$
\sum_{i=1}^{n}(X_i-\bar X)=0.
$$

Once the first \(n-1\) deviations are known, the final deviation is determined by this constraint. Therefore, only \(n-1\) deviations are free to vary independently.

**Important:** This chi-square result for sample variance relies on the assumption that the sampled population is normally distributed.

## 6. Applications of the Chi-Square Distribution

The chi-square distribution is used in statistical inference, including:

- Inference about the variance of a normally distributed population.
- Constructing confidence intervals for a population variance.
- Chi-square goodness-of-fit procedures.
- Tests of association or independence in contingency tables.

The goodness-of-fit and independence procedures use chi-square statistics formed from differences between observed and expected frequencies. Their detailed derivations and testing procedures are separate topics.

## 7. Student's t-Distribution

### 7.1 Why Do We Need the t-Distribution?

When estimating a population mean, the population standard deviation \(\sigma\) is often unknown. In that situation, we estimate it using the sample standard deviation \(S\).

If the population is normal, the standardised sample mean using the known population standard deviation has a standard normal distribution:

$$
Z=\frac{\bar X-\mu}{\sigma/\sqrt n}\sim N(0,1).
$$

But when \(\sigma\) is unknown, we replace it with \(S\). The resulting statistic is

$$
T=\frac{\bar X-\mu}{S/\sqrt n}.
$$

This statistic does not generally follow a standard normal distribution. If the sample comes from a normal population, it follows Student's t-distribution with \(n-1\) degrees of freedom.

The t-distribution therefore accounts for the additional uncertainty introduced by estimating the population standard deviation from the sample.

### 7.2 How Is the t-Distribution Derived from the Normal Distribution?

The mathematical construction of the t-distribution is as follows.

Let

$$
Z\sim N(0,1)
$$

and independently let

$$
Q\sim\chi^2_\nu.
$$

Define

$$
\boxed{
T=\frac{Z}{\sqrt{Q/\nu}}
}.
$$

Then \(T\) follows Student's t-distribution with \(\nu\) degrees of freedom:

$$
\boxed{T\sim t_\nu}.
$$

In words:

1. Start with a standard normal random variable \(Z\).
2. Take an independent chi-square random variable \(Q\) with \(\nu\) degrees of freedom.
3. Divide \(Z\) by the square root of \(Q/\nu\).
4. The resulting random variable follows a t-distribution with \(\nu\) degrees of freedom.

Since the chi-square distribution itself is constructed from independent squared standard normal variables, the t-distribution is also ultimately connected to the normal distribution.

### 7.3 The t-Statistic for a Sample Mean

For a random sample from a normal population, the statistic

$$
\boxed{
T=\frac{\bar X-\mu}{S/\sqrt n}
}
$$

follows a t-distribution with

$$
\boxed{\nu=n-1}
$$

degrees of freedom.

Here:

- \(\bar X\) is the sample mean.
- \(\mu\) is the population mean being considered.
- \(S\) is the sample standard deviation.
- \(n\) is the sample size.
- \(S/\sqrt n\) is the estimated standard error of the sample mean.

This is the basis for using the t-distribution when making inferences about a population mean with unknown population standard deviation, under the normal-population assumption.

### 7.4 Properties of the t-Distribution

If

$$
T\sim t_\nu,
$$

then:

1. The distribution is continuous and symmetric about zero.
2. Its mean is zero when \(\nu>1\).
3. Its variance is

$$
\operatorname{Var}(T)=\frac{\nu}{\nu-2},
\qquad \nu>2.
$$

4. It has heavier tails than the standard normal distribution for finite degrees of freedom.
5. As the degrees of freedom increase, the t-distribution approaches the standard normal distribution.

### 7.5 Understanding the Degrees of Freedom

The degrees of freedom determine the shape of the t-distribution.

- With small degrees of freedom, the tails are heavier.
- With larger degrees of freedom, the tails become thinner.
- For very large degrees of freedom, the t-distribution is close to the standard normal distribution.

The heavier tails reflect the additional uncertainty from estimating the population standard deviation using the sample.

## 8. Difference Between the Standard Normal and t-Distributions

| Feature | Standard normal distribution | Student's t-distribution |
|---|---|---|
| Mean | 0 | 0, when degrees of freedom exceed 1 |
| Variance | 1 | \(\nu/(\nu-2)\), when \(\nu>2\) |
| Shape | Symmetric, bell-shaped | Symmetric, bell-shaped |
| Tails | Relatively thinner | Heavier for finite degrees of freedom |
| Parameter | No degrees-of-freedom parameter | Degrees of freedom \(\nu\) |
| Common use | Standardisation when population SD is known | Inference about a mean when population SD is unknown, under normality |

## 9. Worked Example — Calculating a t-Statistic

A random sample of 10 observations is taken from a normally distributed population. The sample mean is 52, the sample standard deviation is 6, and the population mean under consideration is 50.

Calculate the t-statistic and identify its degrees of freedom.

**Solution**

Given:

$$
n=10,\quad \bar X=52,\quad S=6,\quad \mu=50.
$$

The t-statistic is

$$
T=\frac{\bar X-\mu}{S/\sqrt n}.
$$

Substituting:

$$
T=\frac{52-50}{6/\sqrt{10}}
$$

$$
=\frac{2}{1.8974}
$$

$$
\boxed{T\approx1.054}.
$$

The degrees of freedom are

$$
\nu=n-1=10-1.
$$

$$
\boxed{\nu=9}.
$$

Under the assumption of a normal population, this statistic is evaluated using a t-distribution with 9 degrees of freedom.

## 10. Visualising the Distributions Using Python

Python's `scipy.stats` module provides functions for the chi-square and Student's t-distributions.

### 10.1 Plot Chi-Square Distributions

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import chi2

x = np.linspace(0, 30, 500)

for df in [2, 5, 10, 20]:
    y = chi2.pdf(x, df=df)
    plt.plot(x, y, label=f"df = {df}")

plt.xlabel("x")
plt.ylabel("Probability density")
plt.title("Chi-Square Distributions")
plt.legend()
plt.grid(True)
plt.show()
```

Observe how the shape changes as the degrees of freedom increase.

### 10.2 Plot t-Distributions and the Standard Normal Distribution

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import t, norm

x = np.linspace(-4, 4, 500)

plt.plot(x, norm.pdf(x), label="Standard normal")

for df in [2, 5, 10, 30]:
    plt.plot(x, t.pdf(x, df=df), label=f"t, df = {df}")

plt.xlabel("x")
plt.ylabel("Probability density")
plt.title("Standard Normal and Student's t-Distributions")
plt.legend()
plt.grid(True)
plt.show()
```

Observe that the t-distribution has heavier tails for small degrees of freedom. As the degrees of freedom increase, its curve approaches the standard normal curve.

### 10.3 Calculate Probabilities Using Python

```python
from scipy.stats import chi2, t

# Chi-square probability
chi_square_probability = chi2.cdf(5.25, df=3)

# t-distribution probability
t_probability = t.cdf(1.054, df=9)

print("Chi-square CDF:", chi_square_probability)
print("t-distribution CDF:", t_probability)
```

## 11. Important Assumptions and Cautions

1. The standard construction of a chi-square variable uses independent standard normal random variables.
2. The sample-variance result involving a chi-square distribution assumes a random sample from a normal population.
3. The usual one-sample t-statistic has a t-distribution when the sample is drawn from a normal population and the population standard deviation is estimated using the sample standard deviation.
4. The chi-square and t-distributions are not interchangeable with the normal distribution.
5. Degrees of freedom are essential when selecting or calculating probabilities from these distributions.

## 12. Summary

- The chi-square distribution is formed by adding the squares of independent standard normal random variables:

$$
Q=\sum_{i=1}^{\nu}Z_i^2\sim\chi^2_\nu.
$$

- Its degrees of freedom are equal to the number of independent squared standard normal variables in this construction.
- Its mean is \(\nu\), and its variance is \(2\nu\).
- For a random sample from a normal population:

$$
\frac{(n-1)S^2}{\sigma^2}\sim\chi^2_{n-1}.
$$

- The t-distribution is constructed by dividing a standard normal variable by the square root of an independent chi-square variable divided by its degrees of freedom:

$$
T=\frac{Z}{\sqrt{Q/\nu}}\sim t_\nu.
$$

- For a normal population with unknown standard deviation, the sample-mean statistic follows a t-distribution with \(n-1\) degrees of freedom.
- The t-distribution has heavier tails than the standard normal distribution for finite degrees of freedom and approaches it as the degrees of freedom increase.

## 13. Review Questions

1. How is a chi-square random variable constructed from standard normal random variables?
2. What is meant by the degrees of freedom of a chi-square distribution?
3. State the mean and variance of a chi-square distribution with \(\nu\) degrees of freedom.
4. Why is the chi-square distribution useful in the study of sample variance?
5. State the relationship between sample variance and the chi-square distribution for a normal population.
6. Why is the t-distribution needed when the population standard deviation is unknown?
7. How is a t-distributed random variable constructed from a standard normal and a chi-square random variable?
8. State the degrees of freedom for the one-sample t-statistic.
9. Why does the t-distribution have heavier tails than the standard normal distribution?
10. What happens to the t-distribution as the degrees of freedom increase?

## 14. Practice Problems

1. Let \(Z_1,Z_2,Z_3,Z_4\) be independent standard normal random variables. State the distribution of \(Q=Z_1^2+Z_2^2+Z_3^2+Z_4^2\).
2. If \(Q\sim\chi^2_8\), calculate its mean and variance.
3. A random sample of size 12 is drawn from a normal population. State the degrees of freedom of the chi-square variable associated with the sample variance.
4. A random sample of size 16 has sample mean 25 and sample standard deviation 4. Calculate the t-statistic for testing against a population mean of 23, and state the degrees of freedom.
5. Use Python to plot chi-square distributions with 2, 5, 10 and 20 degrees of freedom.
6. Use Python to compare the standard normal distribution with t-distributions having 2, 5, 10 and 30 degrees of freedom.

## 15. References

1. Walpole, R. E., Myers, R. H., Myers, S. L., and Ye, K. *Probability and Statistics for Engineers and Scientists*. Pearson.
2. Montgomery, D. C., and Runger, G. C. *Applied Statistics and Probability for Engineers*. Wiley.
3. Devore, J. L. *Probability and Statistics for Engineering and the Sciences*. Cengage.
4. SciPy documentation: `scipy.stats.chi2` and `scipy.stats.t`.

---

**End of Lecture 20 — Introduction to the Chi-Square and Student's t-Distributions**
