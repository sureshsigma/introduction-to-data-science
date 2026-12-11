# Lecture 18 — Weibull Distribution

## 1. Learning Objectives

After completing this lecture, students should be able to:

1. Explain the meaning and applications of the Weibull distribution.
2. Identify the shape and scale parameters.
3. Write and interpret the probability density function (PDF).
4. Obtain the cumulative distribution function (CDF).
5. Calculate probabilities for specified intervals.
6. Understand how the shape parameter influences the distribution.
7. Calculate the mean and variance using the standard Weibull formulas.
8. Use Python to calculate probabilities and visualise the distribution.

## 2. Introduction

The Weibull distribution is a continuous probability distribution commonly used to describe quantities such as the lifetime of a component, the time until a material fails, or the strength of a material.

It is useful in reliability studies and engineering because its shape can represent different patterns of observed lifetimes. Depending on its shape parameter, the distribution may be concentrated near zero, may resemble an exponential distribution, or may have a peak away from zero.

Examples include:

- Time until an electronic component or sensor fails.
- Strength of materials and fibres.
- Time to failure of mechanical parts.
- Lifetime analysis of devices under specified operating conditions.

The Weibull distribution is defined for non-negative values.

## 3. Parameters of the Weibull Distribution

The two-parameter Weibull distribution uses:

- **Shape parameter** $k>0$: controls the shape of the distribution.
- **Scale parameter** $\lambda>0$: determines the scale of the measured quantity.

If $X$ follows a Weibull distribution with shape $k$ and scale $\lambda$, we write

$$
X\sim \operatorname{Weibull}(k,\lambda).
$$

The units of $\lambda$ are the same as the units of $X$. The shape parameter $k$ is dimensionless.

## 4. Probability Density Function (PDF)

The probability density function of a two-parameter Weibull random variable is

$$
f_X(x)=
\begin{cases}
\displaystyle \frac{k}{\lambda}
\left(\frac{x}{\lambda}\right)^{k-1}
\exp\left[-\left(\frac{x}{\lambda}\right)^k\right],
&x\geq 0,\\[8pt]
0,&x<0.
\end{cases}
$$

Here, $k$ is the shape parameter and $\lambda$ is the scale parameter.

### 4.1 Properties of the PDF

A valid probability density function satisfies:

1. $f_X(x)\geq 0$ for every $x$.
2. The total area under the density curve is one:

$$
\int_{-\infty}^{\infty} f_X(x)\,dx=1.
$$

For the Weibull distribution,

$$
\int_0^\infty
\frac{k}{\lambda}
\left(\frac{x}{\lambda}\right)^{k-1}
e^{-(x/\lambda)^k}\,dx=1.
$$

To see this, use the substitution

$$
u=\left(\frac{x}{\lambda}\right)^k.
$$

Then

$$
du=\frac{k}{\lambda}
\left(\frac{x}{\lambda}\right)^{k-1}dx.
$$

Therefore,

$$
\int_0^\infty e^{-u}\,du
=\left[-e^{-u}\right]_0^\infty=1.
$$

Thus, the Weibull PDF is properly normalised.

### 4.2 Interpreting the Shape Parameter

The shape parameter changes the form of the density:

- $0<k<1$: the density decreases from a high value near zero.
- $k=1$: the Weibull distribution becomes the exponential distribution with scale $\lambda$.
- $k>1$: the density starts at zero, rises to a peak, and then decreases.

The scale parameter stretches or compresses the distribution along the horizontal axis. A larger scale generally corresponds to larger values of $X$.

## 5. Cumulative Distribution Function (CDF)

The cumulative distribution function is

$$
F_X(x)=P(X\leq x).
$$

For $x\geq 0$,

$$
F_X(x)=\int_0^x f_X(t)\,dt.
$$

Substituting the Weibull PDF,

$$
F_X(x)=
\int_0^x
\frac{k}{\lambda}
\left(\frac{t}{\lambda}\right)^{k-1}
e^{-(t/\lambda)^k}\,dt.
$$

Using the substitution

$$
u=\left(\frac{t}{\lambda}\right)^k,
$$

the integral becomes

$$
F_X(x)=\int_0^{(x/\lambda)^k}e^{-u}\,du.
$$

Hence,

$$
F_X(x)=1-e^{-(x/\lambda)^k}.
$$

The complete CDF is

$$
F_X(x)=
\begin{cases}
0,&x<0,\\
1-e^{-(x/\lambda)^k},&x\geq 0.
\end{cases}
$$

The CDF gives the probability that the random variable is less than or equal to a specified value.

## 6. Probability Calculations

The CDF can be used to calculate probabilities.

### 6.1 Probability of an Interval

For $0\leq a<b$,

$$
P(a<X\leq b)=F_X(b)-F_X(a).
$$

Therefore,

$$
P(a<X\leq b)
=e^{-(a/\lambda)^k}-e^{-(b/\lambda)^k}.
$$

For a continuous random variable, the probability at one exact point is zero. Thus, changing strict to non-strict inequality at an endpoint does not change the probability.

### 6.2 Worked Example 1 — Probability of Failure Before a Specified Time

Suppose the lifetime $X$, measured in hours, of a component follows a Weibull distribution with shape $k=2$ and scale $\lambda=1000$ hours. Find the probability that it fails within 500 hours.

**Solution**

Given:

$$
k=2,\qquad \lambda=1000,\qquad x=500.
$$

Using the CDF,

$$
P(X\leq 500)=1-e^{-(500/1000)^2}.
$$

$$
=1-e^{-0.25}.
$$

$$
\boxed{P(X\leq 500)\approx 0.2212}
$$

The probability of failure within 500 hours is approximately 0.2212, or 22.12%.

### 6.3 Worked Example 2 — Probability of Lifetime Between Two Values

Suppose a material's lifetime follows a Weibull distribution with $k=2$ and $\lambda=1000$ hours. Find the probability that its lifetime is between 500 and 1000 hours.

**Solution**

$$
P(500<X\leq1000)=F_X(1000)-F_X(500).
$$

$$
=e^{-(500/1000)^2}-e^{-(1000/1000)^2}.
$$

$$
=e^{-0.25}-e^{-1}.
$$

$$
\boxed{P(500<X\leq1000)\approx 0.4110}
$$

Thus, the probability is approximately 41.10%.

### 6.4 Worked Example 3 — Finding a Time for a Given Cumulative Probability

Suppose $X$ follows a Weibull distribution with $k=2$ and $\lambda=1000$ hours. Find the time $x$ such that $P(X\leq x)=0.5$.

**Solution**

Using the CDF,

$$
0.5=1-e^{-(x/1000)^2}.
$$

$$
e^{-(x/1000)^2}=0.5.
$$

Taking natural logarithms,

$$
-\left(\frac{x}{1000}\right)^2=\ln(0.5).
$$

$$
x=1000\sqrt{-\ln(0.5)}.
$$

$$
\boxed{x\approx 832.6\text{ hours}}
$$

This value is the median lifetime because half the probability lies below it.

## 7. Mean of the Weibull Distribution

The expected value of a continuous random variable is

$$
E(X)=\int_{-\infty}^{\infty}x f_X(x)\,dx.
$$

For the Weibull distribution,

$$
E(X)=\int_0^\infty x
\frac{k}{\lambda}
\left(\frac{x}{\lambda}\right)^{k-1}
e^{-(x/\lambda)^k}\,dx.
$$

Using the substitution

$$
u=\left(\frac{x}{\lambda}\right)^k,
\qquad x=\lambda u^{1/k},
$$

the integral can be expressed using the gamma function:

$$
\Gamma(a)=\int_0^\infty u^{a-1}e^{-u}\,du.
$$

This gives

$$
\boxed{E(X)=\lambda\Gamma\left(1+\frac{1}{k}\right)}.
$$

The gamma function generalises the factorial. For a positive integer $n$,

$$
\Gamma(n)=(n-1)!.
$$

## 8. Variance and Standard Deviation

The second moment of a Weibull random variable is

$$
E(X^2)=\lambda^2\Gamma\left(1+\frac{2}{k}\right).
$$

Using

$$
\operatorname{Var}(X)=E(X^2)-[E(X)]^2,
$$

we obtain

$$
\boxed{
\operatorname{Var}(X)=
\lambda^2\left[
\Gamma\left(1+\frac{2}{k}\right)
-\left\{\Gamma\left(1+\frac{1}{k}\right)\right\}^2
\right]
}.
$$

The standard deviation is the positive square root of the variance:

$$
\boxed{
\sigma_X=\lambda
\sqrt{
\Gamma\left(1+\frac{2}{k}\right)
-\left\{\Gamma\left(1+\frac{1}{k}\right)\right\}^2
}
}.
$$

### 8.1 Worked Example 4 — Mean and Variance for Shape Parameter 2

Let $X$ follow a Weibull distribution with $k=2$ and $\lambda=1000$ hours.

The mean is

$$
E(X)=1000\Gamma\left(1+\frac12\right)
=1000\Gamma\left(\frac32\right).
$$

Using $\Gamma(3/2)=\sqrt{\pi}/2$,

$$
\boxed{E(X)\approx 886.23\text{ hours}}.
$$

The variance is

$$
\operatorname{Var}(X)=1000^2
\left[
\Gamma(2)-\{\Gamma(3/2)\}^2
\right].
$$

Since $\Gamma(2)=1$ and $\Gamma(3/2)=\sqrt{\pi}/2$,

$$
\operatorname{Var}(X)
=10^6\left(1-\frac{\pi}{4}\right).
$$

$$
\boxed{\operatorname{Var}(X)\approx 214601.84\text{ hours}^2}.
$$

The standard deviation is

$$
\boxed{\sigma_X\approx 463.25\text{ hours}}.
$$

## 9. Application: Lifetime Reliability of Semiconductor and Electronic Components

The Weibull distribution is widely used in reliability analysis to study the variation in the operating lifetime of electronic and semiconductor components. Examples include LEDs, diodes, MOSFETs, integrated circuits, sensors and other electronic devices.

Even when components are manufactured using the same process, they may not fail at exactly the same operating time. Differences in material properties, microscopic defects, manufacturing conditions and operating stresses can produce variation in their lifetimes.

### 9.1 Lifetime Reliability Testing

Consider a manufacturer testing a batch of 100 LEDs under controlled operating conditions. Each LED is operated at a specified current and temperature. The operating time at which each LED reaches a predefined failure criterion is recorded.

For example, the failure criterion may be:
- Complete loss of electrical operation; or
- Reduction in luminous output below a specified acceptable level.

The recorded time-to-failure values form a lifetime dataset. A Weibull distribution can be fitted to these observations to describe the variation in LED lifetimes.

The random variable may be defined as

$$
X=\text{operating lifetime of an LED, measured in hours}.
$$

Suppose the fitted Weibull model has shape parameter $k=2$ and scale parameter $\lambda=1000$ hours. The cumulative distribution function is

$$
F_X(x)=1-e^{-(x/\lambda)^k},\qquad x\geq0.
$$

The probability that an LED fails within 500 operating hours is

$$
P(X\leq500)=1-e^{-(500/1000)^2}.
$$

$$
=1-e^{-0.25}\approx0.2212.
$$

Therefore, the estimated probability of failure within 500 hours is approximately 22.12%.

The probability that an LED operates beyond 500 hours is

$$
P(X>500)=1-P(X\leq500)
$$

$$
=e^{-0.25}\approx0.7788.
$$

Thus, approximately 77.88% of the population is expected to operate beyond 500 hours under the conditions represented by this fitted model.

### 9.2 Interpretation of the Shape and Scale Parameters

For the fitted model:

- The **shape parameter** $k=2$ controls the shape of the lifetime distribution.
- The **scale parameter** $\lambda=1000$ hours determines the time scale of the distribution.

The scale parameter is not the mean lifetime. The mean is

$$
E(X)=\lambda\Gamma\left(1+\frac{1}{k}\right).
$$

For $k=2$ and $\lambda=1000$ hours,

$$
E(X)=1000\Gamma\left(\frac32\right)
\approx886.23\text{ hours}.
$$

This illustrates how the Weibull model can be used to describe lifetime variation and calculate probabilities relevant to component reliability.

### 9.3 Practical Considerations

When analysing semiconductor or electronic component lifetimes:

1. Define the failure criterion before starting the experiment.
2. Record the operating conditions, including temperature, voltage and current.
3. Use consistent units for lifetime and the scale parameter.
4. Some components may still be operating when the test ends. These are right-censored observations and should be handled using appropriate lifetime-analysis methods rather than treated as failures at the test-end time.
5. Check whether the Weibull distribution provides a reasonable fit before using it for reliability estimates.
6. Avoid extrapolating far beyond the observed test period without additional evidence and assumptions.

The Weibull distribution is a statistical model for describing observed lifetime variation. It does not, by itself, identify the physical cause of component failure.

## 10. Weibull Distribution Using Python

Python's `scipy.stats` module provides the Weibull distribution through `weibull_min`.

For the two-parameter Weibull distribution:

- `c` represents the shape parameter $k$.
- `scale` represents the scale parameter $\lambda$.
- `loc=0` gives the usual two-parameter distribution with support beginning at zero.

### 10.1 Calculate PDF, CDF and Probabilities

```python
import numpy as np
from scipy.stats import weibull_min

# Parameters
k = 2
lam = 1000

# Create the Weibull distribution
dist = weibull_min(c=k, loc=0, scale=lam)

# PDF and CDF at x = 500 hours
x = 500

pdf_value = dist.pdf(x)
cdf_value = dist.cdf(x)

print("PDF at 500 hours:", pdf_value)
print("P(X <= 500):", cdf_value)

# Probability between 500 and 1000 hours
probability = dist.cdf(1000) - dist.cdf(500)

print("P(500 < X <= 1000):", probability)
```

### 10.2 Calculate Mean, Variance and Standard Deviation

```python
mean, variance = dist.stats(moments="mv")
standard_deviation = np.sqrt(variance)

print("Mean:", mean)
print("Variance:", variance)
print("Standard deviation:", standard_deviation)
```

### 10.3 Plot the Weibull PDF

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import weibull_min

k = 2
lam = 1000

dist = weibull_min(c=k, loc=0, scale=lam)

x = np.linspace(0, 2500, 500)
pdf = dist.pdf(x)

plt.plot(x, pdf)
plt.xlabel("Lifetime (hours)")
plt.ylabel("Probability density")
plt.title("Weibull Probability Density Function")
plt.grid(True)
plt.show()
```

### 10.4 Compare Different Shape Parameters

The following code compares the PDF for different shape parameters while keeping the scale fixed.

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import weibull_min

lam = 1000
x = np.linspace(0, 2500, 500)

for k in [0.8, 1, 2, 3]:
    pdf = weibull_min.pdf(x, c=k, loc=0, scale=lam)
    plt.plot(x, pdf, label=f"Shape k = {k}")

plt.xlabel("Lifetime (hours)")
plt.ylabel("Probability density")
plt.title("Effect of Shape Parameter on Weibull Distribution")
plt.legend()
plt.grid(True)
plt.show()
```

Observe how the shape of the curve changes as $k$ changes. When $k=1$, the curve corresponds to an exponential distribution. For $k>1$, the density has a peak away from zero.

## 11. Common Mistakes

1. Confusing the shape parameter $k$ with the scale parameter $\lambda$.
2. Treating the scale parameter as the mean. In general, the mean is $\lambda\Gamma(1+1/k)$, not simply $\lambda$.
3. Forgetting that the Weibull distribution is defined for $x\geq0$ in its standard two-parameter form.
4. Using the PDF value directly as a probability. Probabilities over intervals are calculated by integrating the PDF or taking differences of CDF values.
5. Mixing units. If lifetime is measured in hours, the scale parameter must also be in hours.
6. Assuming every lifetime or material-strength dataset follows a Weibull distribution without checking whether the model is appropriate.

## 12. Summary

- The Weibull distribution is a continuous distribution used in lifetime, reliability and material-strength studies.
- It has two parameters: shape $k$ and scale $\lambda$.
- Its PDF is

$$
f_X(x)=\frac{k}{\lambda}
\left(\frac{x}{\lambda}\right)^{k-1}
e^{-(x/\lambda)^k},\qquad x\geq0.
$$

- Its CDF is

$$
F_X(x)=1-e^{-(x/\lambda)^k},\qquad x\geq0.
$$

- The mean is

$$
E(X)=\lambda\Gamma\left(1+\frac{1}{k}\right).
$$

- The variance is

$$
\operatorname{Var}(X)=\lambda^2
\left[
\Gamma\left(1+\frac{2}{k}\right)
-\Gamma^2\left(1+\frac{1}{k}\right)
\right].
$$

- When $k=1$, the Weibull distribution reduces to the exponential distribution with scale $\lambda$.

## 13. Review Questions

1. What is a Weibull distribution?
2. State the two parameters of the two-parameter Weibull distribution.
3. Write the PDF and CDF of the Weibull distribution.
4. What is the role of the shape parameter?
5. What is the role of the scale parameter?
6. What happens when the shape parameter is equal to one?
7. Write the formula for the mean of a Weibull random variable.
8. Write the formula for the variance of a Weibull random variable.
9. Give two applications of the Weibull distribution.
10. In SciPy, which arguments represent the shape and scale parameters?

## 14. Practice Problems

1. A component lifetime follows a Weibull distribution with $k=2$ and $\lambda=1500$ hours. Find the probability that it fails within 1000 hours.
2. A material's lifetime follows a Weibull distribution with $k=3$ and $\lambda=1200$ hours. Find the probability that its lifetime lies between 600 and 1200 hours.
3. For a Weibull distribution with $k=2$ and $\lambda=800$, calculate the mean using the gamma-function formula.
4. For $k=1$ and $\lambda=500$, write the corresponding exponential PDF.
5. Use Python to plot Weibull PDFs for $k=0.5$, $k=1$, $k=2$ and $k=3$, keeping $\lambda=1000$ fixed. Describe the differences in the curves.

## 15. References

1. Walpole, R. E., Myers, R. H., Myers, S. L., and Ye, K. *Probability and Statistics for Engineers and Scientists*. Pearson.
2. Montgomery, D. C., and Runger, G. C. *Applied Statistics and Probability for Engineers*. Wiley.
3. NIST/SEMATECH. *e-Handbook of Statistical Methods*, sections on reliability and life data analysis.
4. SciPy documentation. `scipy.stats.weibull_min`.

---

**End of Lecture 18 — Weibull Distribution**
