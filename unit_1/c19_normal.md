# Lecture 19 — Normal Distribution

## 1. Learning Objectives

After completing this lecture, students should be able to:

1. Explain the meaning and importance of the normal distribution.
2. Identify the parameters of a normal random variable.
3. Write the probability density function (PDF) of the normal distribution.
4. Describe the important properties and symmetry of the normal curve.
5. Calculate probabilities using the standard normal distribution.
6. Convert a normal random variable into a standard normal variable using a Z-score.
7. Use standard normal tables and Python to calculate probabilities.
8. Apply the normal distribution to suitable scientific and engineering measurements.

## 2. Introduction

The normal distribution is one of the most important continuous probability distributions in statistics. It is used to describe measurements that tend to cluster around a central value, with fewer observations occurring as we move farther from that value.

Examples of measurements that may be approximately normally distributed include:

- Measurement errors from a properly designed measurement process.
- Small variations in dimensions of manufactured components under stable conditions.
- Repeated measurements of a physical quantity.
- Certain biological and laboratory measurements.
- Noise in some measurement and signal-processing systems, under appropriate assumptions.

The normal distribution is also important because many statistical methods are based on it or on approximations to it.

The graph of the normal probability density function is a smooth, symmetric, bell-shaped curve.

*Figure description: The normal distribution is centred at its mean, with equal areas on both sides.*

## 3. Definition of the Normal Distribution

A continuous random variable $X$ is said to follow a normal distribution with mean $\mu$ and variance $\sigma^2$ if its probability density function is

$$
f_X(x)=\frac{1}{\sigma\sqrt{2\pi}}
\exp\left[-\frac{(x-\mu)^2}{2\sigma^2}\right],
\qquad -\infty<x<\infty.
$$

We write

$$
X\sim N(\mu,\sigma^2).
$$

The two parameters are:

- **Mean $\mu$:** determines the centre or location of the distribution.
- **Standard deviation $\sigma$:** determines the spread of the distribution. The variance is $\sigma^2$.

The standard deviation must be positive: $\sigma>0$.

## 4. Properties of the Normal Distribution

### 4.1 Bell-Shaped Curve

The normal PDF has a bell-shaped form. The density is highest at the mean and decreases symmetrically as the distance from the mean increases.

### 4.2 Symmetry

The normal distribution is symmetric about $x=\mu$. Therefore, the probability to the left of the mean is equal to the probability to the right:

$$
P(X<\mu)=P(X>\mu)=0.5.
$$

For a continuous random variable,

$$
P(X=\mu)=0.
$$

### 4.3 Mean, Median and Mode

For a normal distribution, the mean, median and mode are equal:

$$
\boxed{\text{Mean}=\text{Median}=\text{Mode}=\mu}.
$$

### 4.4 Total Area

The total area under the normal PDF is one:

$$
\int_{-\infty}^{\infty}f_X(x)\,dx=1.
$$

The area under the curve between two values represents the probability that the random variable lies between those values.

### 4.5 Tails

The normal curve extends indefinitely in both directions. Its tails approach the horizontal axis but do not touch it.

### 4.6 Effect of the Mean and Standard Deviation

- Changing $\mu$ shifts the curve horizontally without changing its shape.
- Increasing $\sigma$ makes the curve wider and flatter.
- Decreasing $\sigma$ makes the curve narrower and taller.

## 5. The Standard Normal Distribution

A normal random variable with mean zero and standard deviation one is called a standard normal random variable.

It is usually denoted by $Z$:

$$
Z\sim N(0,1).
$$

Its PDF is

$$
\boxed{
\phi(z)=\frac{1}{\sqrt{2\pi}}e^{-z^2/2}
},
\qquad -\infty<z<\infty.
$$

The standard normal distribution is used to calculate probabilities for any normal random variable after standardisation.

## 6. Standardisation and the Z-Score

Suppose

$$
X\sim N(\mu,\sigma^2).
$$

The standard score or Z-score is defined as

$$
\boxed{Z=\frac{X-\mu}{\sigma}}.
$$

For an observed value $x$,

$$
\boxed{z=\frac{x-\mu}{\sigma}}.
$$

The Z-score indicates how many standard deviations an observation is above or below the mean.

- If $z>0$, the observation is above the mean.
- If $z<0$, the observation is below the mean.
- If $z=0$, the observation is equal to the mean.

### Worked Example 1 — Calculating a Z-Score

The measured output of a sensor is normally distributed with mean 50 units and standard deviation 4 units. Find the Z-score corresponding to an output of 58 units.

**Solution**

Given:

$$
\mu=50,\qquad \sigma=4,\qquad x=58.
$$

Using the Z-score formula,

$$
z=\frac{x-\mu}{\sigma}
$$

$$
=\frac{58-50}{4}
$$

$$
\boxed{z=2}.
$$

The sensor output of 58 units is two standard deviations above the mean.

## 7. Cumulative Distribution Function and Standard Normal Table

The cumulative distribution function (CDF) of a normal random variable is

$$
F_X(x)=P(X\leq x).
$$

For a normal distribution, the CDF does not have a simple expression in terms of elementary functions. Probabilities are commonly calculated using a standard normal table or statistical software.

For the standard normal variable $Z$, the CDF is written as

$$
\Phi(z)=P(Z\leq z).
$$

A standard normal table generally provides the value of $\Phi(z)$, the area to the left of $z$.

Useful probability relationships are:

**Left-tail probability**

$$
P(Z\leq z)=\Phi(z).
$$

**Right-tail probability**

$$
P(Z>z)=1-\Phi(z).
$$

**Probability between two values**

$$
P(a<Z\leq b)=\Phi(b)-\Phi(a).
$$

For a continuous distribution, the choice of strict or non-strict inequality at a single endpoint does not affect the probability.

## 8. Probability Calculations for a Normal Distribution

To calculate probabilities for $X\sim N(\mu,\sigma^2)$, first convert the required values into Z-scores.

### 8.1 Worked Example 2 — Probability Below a Value

The lifetime of a particular type of electronic component is modelled as normally distributed with mean 1000 hours and standard deviation 100 hours. Find the probability that a component has a lifetime below 1100 hours.

**Solution**

Given:

$$
\mu=1000,\qquad \sigma=100,\qquad x=1100.
$$

Standardise:

$$
z=\frac{1100-1000}{100}=1.
$$

Therefore,

$$
P(X<1100)=P(Z<1).
$$

From the standard normal table,

$$
\Phi(1)\approx0.8413.
$$

Hence,

$$
\boxed{P(X<1100)\approx0.8413}.
$$

The probability is approximately 84.13%.

### 8.2 Worked Example 3 — Probability Above a Value

For the same component lifetime distribution, find the probability that the lifetime exceeds 1200 hours.

**Solution**

$$
z=\frac{1200-1000}{100}=2.
$$

Therefore,

$$
P(X>1200)=P(Z>2).
$$

Using the standard normal table,

$$
P(Z>2)=1-\Phi(2).
$$

Since $\Phi(2)\approx0.9772$,

$$
\boxed{P(X>1200)\approx0.0228}.
$$

The probability is approximately 2.28%.

### 8.3 Worked Example 4 — Probability Between Two Values

For the same component lifetime distribution, find the probability that the lifetime lies between 900 and 1100 hours.

**Solution**

For $x=900$,

$$
z_1=\frac{900-1000}{100}=-1.
$$

For $x=1100$,

$$
z_2=\frac{1100-1000}{100}=1.
$$

Therefore,

$$
P(900<X<1100)=P(-1<Z<1).
$$

$$
=\Phi(1)-\Phi(-1).
$$

Using the standard normal table,

$$
=0.8413-0.1587.
$$

$$
\boxed{P(900<X<1100)=0.6826}.
$$

Approximately 68.26% of the component lifetimes are expected to lie between 900 and 1100 hours under this model.

## 9. The Empirical Rule: 68–95–99.7

For a normal distribution, the following approximate proportions are useful:

- About 68% of observations lie within one standard deviation of the mean.
- About 95% lie within two standard deviations of the mean.
- About 99.7% lie within three standard deviations of the mean.

These are approximate values, not exact probabilities.

For a normal variable $X\sim N(\mu,\sigma^2)$:

$$
P(\mu-\sigma<X<\mu+\sigma)\approx0.6827.
$$

$$
P(\mu-2\sigma<X<\mu+2\sigma)\approx0.9545.
$$

$$
P(\mu-3\sigma<X<\mu+3\sigma)\approx0.9973.
$$

The empirical rule is useful for quickly understanding the spread of a normally distributed measurement.

## 10. Derivation of Mean and Variance of the Normal Distribution

Let \(X\) be a normally distributed random variable with mean parameter \(\mu\) and standard deviation \(\sigma\).

Its probability density function is

$$
f_X(x)=\frac{1}{\sigma\sqrt{2\pi}}
\exp\left[-\frac{(x-\mu)^2}{2\sigma^2}\right].
$$

### 10.1 Derivation of the Mean

The mathematical expectation of a continuous random variable is

$$
E(X)=\int_{-\infty}^{\infty}xf_X(x)\,dx.
$$

Substituting the normal PDF,

$$
E(X)=\frac{1}{\sigma\sqrt{2\pi}}
\int_{-\infty}^{\infty}
x e^{-\frac{(x-\mu)^2}{2\sigma^2}}\,dx.
$$

Use the substitution

$$
z=\frac{x-\mu}{\sigma},
\qquad x=\mu+\sigma z,
\qquad dx=\sigma\,dz.
$$

The limits remain \(-\infty\) and \(+\infty\). Therefore,

$$
E(X)=\frac{1}{\sqrt{2\pi}}
\int_{-\infty}^{\infty}
(\mu+\sigma z)e^{-z^2/2}\,dz.
$$

Separating the terms,

$$
E(X)=
\frac{\mu}{\sqrt{2\pi}}
\int_{-\infty}^{\infty}e^{-z^2/2}\,dz
+
\frac{\sigma}{\sqrt{2\pi}}
\int_{-\infty}^{\infty}ze^{-z^2/2}\,dz.
$$

We use the standard Gaussian integral:

$$
\int_{-\infty}^{\infty}e^{-z^2/2}\,dz=\sqrt{2\pi}.
$$

Also, \(ze^{-z^2/2}\) is an odd function. Its integral over symmetric limits is therefore zero:

$$
\int_{-\infty}^{\infty}ze^{-z^2/2}\,dz=0.
$$

Thus,

$$
E(X)=\frac{\mu}{\sqrt{2\pi}}\sqrt{2\pi}+0.
$$

Hence,

$$
\boxed{E(X)=\mu}.
$$

The mean of a normal distribution is equal to its location parameter \(\mu\).

### 10.2 Derivation of Variance

The variance of a continuous random variable is

$$
\operatorname{Var}(X)=E[(X-\mu)^2].
$$

Equivalently,

$$
\operatorname{Var}(X)=
\int_{-\infty}^{\infty}(x-\mu)^2f_X(x)\,dx.
$$

Substituting the normal PDF,

$$
\operatorname{Var}(X)=
\frac{1}{\sigma\sqrt{2\pi}}
\int_{-\infty}^{\infty}
(x-\mu)^2
e^{-\frac{(x-\mu)^2}{2\sigma^2}}\,dx.
$$

Using the substitution

$$
z=\frac{x-\mu}{\sigma},
\qquad x-\mu=\sigma z,
\qquad dx=\sigma\,dz,
$$

we obtain

$$
\operatorname{Var}(X)=
\frac{1}{\sigma\sqrt{2\pi}}
\int_{-\infty}^{\infty}
\sigma^2z^2e^{-z^2/2}\sigma\,dz.
$$

Simplifying,

$$
\operatorname{Var}(X)=
\frac{\sigma^2}{\sqrt{2\pi}}
\int_{-\infty}^{\infty}z^2e^{-z^2/2}\,dz.
$$

We evaluate the integral using integration by parts.

Let

$$
u=z,\qquad dv=ze^{-z^2/2}\,dz.
$$

Then,

$$
du=dz,\qquad v=-e^{-z^2/2}.
$$

Using integration by parts,

$$
\int z^2e^{-z^2/2}\,dz
=
-ze^{-z^2/2}
+\int e^{-z^2/2}\,dz.
$$

Applying the limits,

$$
\int_{-\infty}^{\infty}z^2e^{-z^2/2}\,dz
=
\left[-ze^{-z^2/2}\right]_{-\infty}^{\infty}
+
\int_{-\infty}^{\infty}e^{-z^2/2}\,dz.
$$

The boundary term is zero because

$$
\lim_{z\to\pm\infty}ze^{-z^2/2}=0.
$$

Using the standard Gaussian integral,

$$
\int_{-\infty}^{\infty}e^{-z^2/2}\,dz=\sqrt{2\pi}.
$$

Therefore,

$$
\int_{-\infty}^{\infty}z^2e^{-z^2/2}\,dz
=\sqrt{2\pi}.
$$

Substituting this result into the variance expression,

$$
\operatorname{Var}(X)
=
\frac{\sigma^2}{\sqrt{2\pi}}\sqrt{2\pi}.
$$

Hence,

$$
\boxed{\operatorname{Var}(X)=\sigma^2}.
$$

The variance of a normal distribution is equal to the square of its standard deviation parameter.

### 10.3 Derivation of Standard Deviation

The standard deviation is the positive square root of the variance:

$$
\operatorname{SD}(X)=\sqrt{\operatorname{Var}(X)}.
$$

Therefore,

$$
\boxed{\operatorname{SD}(X)=\sigma}.
$$

### 10.4 Summary of the Results

For a normally distributed random variable \(X\sim N(\mu,\sigma^2)\):

| Measure | Result |
|---|---|
| Mean | \(E(X)=\mu\) |
| Variance | \(\operatorname{Var}(X)=\sigma^2\) |
| Standard deviation | \(\operatorname{SD}(X)=\sigma\) |

These derivations show that the two parameters of the normal distribution directly represent its mean and variance (or standard deviation).

## 11. Applications in Science, Semiconductor and Electronics

The normal distribution is useful for modelling measurement variation when the underlying process and data support an approximately symmetric, bell-shaped distribution.

### 11.1 Measurement Variation in Semiconductor Manufacturing

Repeated measurements of quantities such as wafer thickness, film thickness or critical dimensions may show small variations around a process average. Under stable process conditions, the distribution of such measurements may be approximately normal.

For example, suppose the thickness of a deposited thin film is approximately normal with mean 100 nm and standard deviation 2 nm. The Z-score can be used to assess how unusual a measured thickness is relative to the process average.

### 11.2 Electronic Measurement Noise

Some electronic measurement systems contain noise that can be modelled approximately using a normal distribution. This assumption is common in introductory measurement and signal-processing models, although actual noise may have other distributions or may contain systematic effects.

### 11.3 Repeated Laboratory Measurements

When a physical quantity is measured repeatedly under similar conditions, random measurement errors may sometimes be approximately normal. The normal model can help describe measurement uncertainty and compare observed values with the expected measurement level.

**Important:** Not every semiconductor lifetime, defect count, particle size or measurement dataset follows a normal distribution. Lifetime data are often non-negative and may be skewed; a Weibull or another lifetime model may be more suitable. Always examine the data and scientific context before selecting a distribution.

## 12. Normal Distribution Using Python

Python provides functions for the normal distribution through `scipy.stats.norm`.

### 12.1 Calculate PDF and CDF

```python
from scipy.stats import norm

# Distribution parameters
mu = 1000
sigma = 100

# Create normal distribution
dist = norm(loc=mu, scale=sigma)

# Evaluate PDF and CDF at x = 1100
x = 1100

print("PDF at x =", x, ":", dist.pdf(x))
print("P(X <= 1100):", dist.cdf(x))
```

### 12.2 Calculate Probabilities

```python
from scipy.stats import norm

mu = 1000
sigma = 100

dist = norm(loc=mu, scale=sigma)

# Probability below 1100
p_below = dist.cdf(1100)

# Probability above 1200
p_above = 1 - dist.cdf(1200)

# Probability between 900 and 1100
p_between = dist.cdf(1100) - dist.cdf(900)

print("P(X < 1100):", p_below)
print("P(X > 1200):", p_above)
print("P(900 < X < 1100):", p_between)
```

### 12.3 Calculate a Z-Score

```python
from scipy.stats import norm

mu = 50
sigma = 4
x = 58

z = (x - mu) / sigma

print("Z-score:", z)
print("Cumulative probability:", norm.cdf(z))
```

### 12.4 Plot the Normal PDF

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import norm

mu = 1000
sigma = 100

x = np.linspace(mu - 4*sigma, mu + 4*sigma, 500)
y = norm.pdf(x, loc=mu, scale=sigma)

plt.plot(x, y)
plt.xlabel("Measurement")
plt.ylabel("Probability density")
plt.title("Normal Probability Density Function")
plt.grid(True)
plt.show()
```

### 12.5 Compare Normal Distributions with Different Standard Deviations

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import norm

mu = 0
x = np.linspace(-6, 6, 500)

for sigma in [0.5, 1, 2]:
    y = norm.pdf(x, loc=mu, scale=sigma)
    plt.plot(x, y, label=f"Standard deviation = {sigma}")

plt.xlabel("x")
plt.ylabel("Probability density")
plt.title("Effect of Standard Deviation on the Normal Curve")
plt.legend()
plt.grid(True)
plt.show()
```

Observe that all three distributions have the same mean, but their spreads differ.

## 13. Common Mistakes

1. Confusing variance $\sigma^2$ with standard deviation $\sigma$.
2. Using the variance instead of the standard deviation in the Z-score formula.
3. Forgetting to standardise values before using a standard normal table.
4. Confusing the left-tail probability $\Phi(z)$ with the right-tail probability $1-\Phi(z)$.
5. Treating a PDF value as a probability. Probabilities are areas under the curve.
6. Assuming that every real-world dataset follows a normal distribution.
7. Forgetting that the total area under the normal PDF is one.

## 14. Summary

- The normal distribution is a continuous, symmetric, bell-shaped probability distribution.
- It is specified by the mean $\mu$ and standard deviation $\sigma$.
- Its PDF is

$$
f_X(x)=\frac{1}{\sigma\sqrt{2\pi}}
e^{-(x-\mu)^2/(2\sigma^2)}.
$$

- The mean, median and mode are equal.
- The standard normal distribution has mean zero and standard deviation one.
- The Z-score is

$$
Z=\frac{X-\mu}{\sigma}.
$$

- The standard normal CDF is used to calculate probabilities.
- The empirical rule gives approximate proportions within one, two and three standard deviations.
- Python can be used to calculate probabilities and plot normal distributions.

## 15. Review Questions

1. Define the normal distribution.
2. State the two parameters of a normal distribution.
3. Write the PDF of a normal random variable.
4. State four properties of the normal curve.
5. What is a standard normal distribution?
6. Define the Z-score.
7. What is the relationship between the mean, median and mode of a normal distribution?
8. State the 68–95–99.7 empirical rule.
9. How do you calculate the probability that a normal random variable lies between two values?
10. Give two scientific or engineering applications of the normal distribution.

## 16. Practice Problems

1. Let $X\sim N(50,5^2)$. Calculate the Z-score for $x=60$.
2. A measurement follows $N(100,10^2)$. Find the probability that it is less than 110.
3. A component dimension follows $N(20,0.2^2)$ mm. Find the probability that its dimension lies between 19.8 mm and 20.2 mm.
4. A sensor output follows a normal distribution with mean 75 units and standard deviation 3 units. Find the probability that the output exceeds 81 units.
5. Use Python to plot normal distributions with mean 0 and standard deviations 0.5, 1 and 2. Compare their spreads.

## 17. References

1. Walpole, R. E., Myers, R. H., Myers, S. L., and Ye, K. *Probability and Statistics for Engineers and Scientists*. Pearson.
2. Montgomery, D. C., and Runger, G. C. *Applied Statistics and Probability for Engineers*. Wiley.
3. Devore, J. L. *Probability and Statistics for Engineering and the Sciences*. Cengage.
4. SciPy documentation. `scipy.stats.norm`.

---

**End of Lecture 19 — Normal Distribution**
