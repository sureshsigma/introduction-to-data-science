# Lecture 16 — Continuous Probability Distributions: PDF, CDF, Expectation and Dispersion

## Unit I: Data Science, Probability and Probability Distribution

### 1. Learning Objectives

After studying this lecture, students should be able to:

1. Distinguish between discrete and continuous random variables.
2. Define a probability density function (PDF) and state its properties.
3. Calculate probabilities for continuous random variables using integration.
4. Define the cumulative distribution function (CDF) and explain its properties.
5. Obtain a CDF from a PDF and a PDF from a differentiable CDF.
6. Calculate probabilities using a CDF.
7. Explain mathematical expectation for discrete and continuous random variables.
8. Calculate the mean and the expectation of a function of a random variable.
9. Define variance and standard deviation and derive the shortcut formula for variance.
10. Interpret expectation and dispersion in scientific and engineering applications.
11. Calculate and visualise PDFs, CDFs, means and variances using Python.

---

## 2. Introduction: Describing a Probability Distribution

A probability distribution describes the possible values of a random variable and how probability is assigned to those values.

For a **discrete random variable**, probability is assigned to individual possible values through a probability mass function (PMF). We studied this in the previous lectures.

For a **continuous random variable**, probability is distributed over a continuous range of values. We describe this distribution using a probability density function (PDF).

To summarise a distribution, we also use:

- **Cumulative distribution function (CDF):** Gives the probability accumulated up to a specified value.
- **Expectation:** Gives the theoretical average or centre of a distribution.
- **Dispersion:** Describes the spread or variability around the mean.

These concepts are the mathematical foundation for the continuous probability distributions studied in the following lectures, including the Exponential, Weibull and Normal distributions.

### 2.1 Examples of continuous random variables

- Lifetime of an electronic component.
- Diameter of a nanoparticle.
- Temperature of a material.
- Voltage measured across a circuit.
- Time taken for a chemical reaction.

A continuous variable can take any value within an interval. For example, a measured diameter may be 20.1 nm, 20.11 nm, 20.113 nm, and so on.

---

## 3. Probability Density Function (PDF)

### 3.1 Why do we need a PDF?

Suppose \(X\) represents the lifetime of a sensor in hours. We may want to calculate:

- The probability that the sensor lasts between 100 and 150 hours.
- The probability that its lifetime exceeds 200 hours.
- The probability that it fails before 80 hours.

For a continuous random variable, we calculate probabilities over intervals rather than assigning positive probability to an exact value.

A PDF describes the density of probability across the possible values of a continuous random variable. The probability of an interval is the area under the PDF over that interval.

### 3.2 Definition of PDF

Let \(X\) be a continuous random variable. A function \(f_X(x)\) is a probability density function if it satisfies:

1. Non-negativity:

$$
f_X(x)\geq0.
$$

2. Total area equal to one:

$$
\int_{-\infty}^{\infty}f_X(x)\,dx=1.
$$

For any \(a<b\), the probability that \(X\) lies between \(a\) and \(b\) is

$$
\boxed{P(a\leq X\leq b)=\int_a^b f_X(x)\,dx}.
$$

The function \(f_X(x)\) is called a density. It is not the probability that \(X=x\).

**Geometrical interpretation:** The area under the PDF curve between \(a\) and \(b\) represents the probability that the random variable lies in that interval.

### 3.3 Important properties of a PDF

**Property 1 — Non-negativity**

$$
f_X(x)\geq0.
$$

**Property 2 — Total integral equals one**

$$
\int_{-\infty}^{\infty}f_X(x)\,dx=1.
$$

**Property 3 — Probability of an interval**

$$
P(a\leq X\leq b)=\int_a^b f_X(x)\,dx.
$$

**Property 4 — Probability at a single point**

For any fixed value \(c\),

$$
P(X=c)=\int_c^c f_X(x)\,dx=0.
$$

This does not mean that \(c\) is impossible. It means that a single point has zero probability in a continuous model.

Consequently,

$$
P(a<X<b)=P(a\leq X\leq b)
$$

for a continuous random variable.

**Property 5 — Probability lies between zero and one**

$$
0\leq\int_a^b f_X(x)\,dx\leq1.
$$

**Important:** A PDF can have a value greater than one. The requirement is that the density be non-negative and its total integral be one. Probability is represented by area, not by the height at a point.

### 3.4 Units of a PDF

A probability is dimensionless. Therefore, a PDF has units that are the reciprocal of the units of the random variable.

| Random variable | Unit of variable | Unit of PDF |
|---|---|---|
| Time | second | per second |
| Length | nanometre | per nanometre |
| Voltage | volt | per volt |
| Temperature | kelvin | per kelvin |

For example, if \(X\) is measured in seconds, then \(f_X(x)\) is measured in inverse seconds. Multiplying the density by \(dx\), which has units of seconds, produces a dimensionless probability.

---

## 4. Worked Examples on PDFs

### Example 1: Uniform density

Suppose

$$
f_X(x)=
\begin{cases}
\frac{1}{10}, & 0\leq x\leq10,\\
0, & \text{otherwise}.
\end{cases}
$$

**Step 1: Verify non-negativity.**

The density is \(1/10\) on the interval and zero elsewhere, so it is non-negative.

**Step 2: Verify total area.**

$$
\begin{aligned}
\int_{-\infty}^{\infty}f_X(x)\,dx
&=\int_0^{10}\frac{1}{10}\,dx\\
&=\frac{1}{10}[x]_0^{10}\\
&=1.
\end{aligned}
$$

Hence, this is a valid PDF.

**Step 3: Find \(P(2\leq X\leq7)\).**

$$
\begin{aligned}
P(2\leq X\leq7)
&=\int_2^7\frac{1}{10}\,dx\\
&=\frac{7-2}{10}\\
&=0.5.
\end{aligned}
$$

**Step 4: Find \(P(X>8)\).**

$$
P(X>8)=\int_8^{10}\frac{1}{10}\,dx
=\frac{10-8}{10}=0.2.
$$

### Example 2: Finding an unknown constant

Suppose

$$
f_X(x)=
\begin{cases}
kx, & 0\leq x\leq2,\\
0, & \text{otherwise}.
\end{cases}
$$

Find \(k\) so that \(f_X(x)\) is a valid PDF.

The total integral must equal one:

$$
\begin{aligned}
\int_0^2kx\,dx&=1\\
k\left[\frac{x^2}{2}\right]_0^2&=1\\
2k&=1.
\end{aligned}
$$

Therefore,

$$
\boxed{k=\frac12}.
$$

The PDF is

$$
f_X(x)=
\begin{cases}
\frac{x}{2}, & 0\leq x\leq2,\\
0, & \text{otherwise}.
\end{cases}
$$

Find \(P(1\leq X\leq2)\):

$$
\begin{aligned}
P(1\leq X\leq2)
&=\int_1^2\frac{x}{2}\,dx\\
&=\left[\frac{x^2}{4}\right]_1^2\\
&=1-\frac14\\
&=\frac34.
\end{aligned}
$$

Thus, \(P(1\leq X\leq2)=0.75\).

### Example 3: A probability below a value

For the PDF in Example 2, find \(P(X\leq1)\).

$$
\begin{aligned}
P(X\leq1)
&=\int_0^1\frac{x}{2}\,dx\\
&=\left[\frac{x^2}{4}\right]_0^1\\
&=\frac14.
\end{aligned}
$$

Therefore,

$$
P(X>1)=1-P(X\leq1)=0.75.
$$

---

## 5. Cumulative Distribution Function (CDF)

### 5.1 Definition

Let \(X\) be any random variable. Its cumulative distribution function is defined as

$$
\boxed{F_X(x)=P(X\leq x)}.
$$

The CDF gives the probability accumulated up to and including the value \(x\).

For example, if \(F_X(5)=0.70\), then \(P(X\leq5)=0.70\). This means that 70% of the probability lies at or below 5.

### 5.2 CDF of a continuous random variable

If \(X\) has PDF \(f_X(x)\), then

$$
\boxed{F_X(x)=\int_{-\infty}^{x}f_X(t)\,dt}.
$$

The variable \(t\) is a dummy integration variable.

If the PDF is non-zero only over \([a,b]\), then

$$
F_X(x)=
\begin{cases}
0, & x<a,\\
\displaystyle\int_a^x f_X(t)\,dt, & a\leq x\leq b,\\
1, & x>b.
\end{cases}
$$

Where the CDF is differentiable, the PDF is obtained by differentiating the CDF:

$$
\boxed{f_X(x)=\frac{d}{dx}F_X(x)}.
$$

Thus, integration of the PDF gives the CDF, and differentiation of the CDF gives the PDF wherever the derivative exists.

### 5.3 Properties of a CDF

**Property 1 — Bounded values**

$$
0\leq F_X(x)\leq1.
$$

**Property 2 — Non-decreasing**

If \(x_1<x_2\), then

$$
F_X(x_1)\leq F_X(x_2).
$$

Cumulative probability cannot decrease as \(x\) increases.

**Property 3 — Limit at negative infinity**

$$
\lim_{x\to-\infty}F_X(x)=0.
$$

**Property 4 — Limit at positive infinity**

$$
\lim_{x\to\infty}F_X(x)=1.
$$

**Property 5 — Right-continuity**

$$
\lim_{h\to0^+}F_X(x+h)=F_X(x).
$$

A CDF is right-continuous.

### 5.4 Calculating probabilities using a CDF

For any random variable and \(a<b\),

$$
\boxed{P(a<X\leq b)=F_X(b)-F_X(a)}.
$$

Other useful expressions are

$$
P(X\leq a)=F_X(a),
$$

$$
P(X>a)=1-F_X(a),
$$

$$
P(X<a)=F_X(a)-P(X=a),
$$

$$
P(X\geq a)=1-F_X(a)+P(X=a).
$$

For a continuous random variable, \(P(X=a)=0\), so strict and non-strict endpoint versions have the same probability.

### 5.5 Worked example: Constructing a CDF from a PDF

Suppose

$$
f_X(x)=
\begin{cases}
\frac{x}{2}, & 0\leq x\leq2,\\
0, & \text{otherwise}.
\end{cases}
$$

For \(x<0\), \(F_X(x)=0\).

For \(0\leq x\leq2\),

$$
\begin{aligned}
F_X(x)
&=\int_0^x\frac{t}{2}\,dt\\
&=\left[\frac{t^2}{4}\right]_0^x\\
&=\frac{x^2}{4}.
\end{aligned}
$$

For \(x>2\), the total probability has been accumulated, so \(F_X(x)=1\).

Therefore,

$$
\boxed{
F_X(x)=
\begin{cases}
0, & x<0,\\
\frac{x^2}{4}, & 0\leq x\leq2,\\
1, & x>2.
\end{cases}
}
$$

Find \(P(X\leq1)\):

$$
P(X\leq1)=F_X(1)=\frac14.
$$

Find \(P(1<X\leq2)\):

$$
\begin{aligned}
P(1<X\leq2)
&=F_X(2)-F_X(1)\\
&=1-\frac14\\
&=0.75.
\end{aligned}
$$

---

## 6. CDF of a Discrete Random Variable and Empirical CDF

The CDF is defined for both discrete and continuous random variables.

For a discrete random variable,

$$
F_X(x)=P(X\leq x)=\sum_{t\leq x}P(X=t).
$$

The sum is taken over all possible values of \(X\) not exceeding \(x\).

### Example: A fair six-sided die

Let \(X\) be the number obtained when a fair die is rolled. Then \(X\in\{1,2,3,4,5,6\}\), with probability \(1/6\) at each value.

$$
F_X(x)=
\begin{cases}
0, & x<1,\\
\frac16, & 1\leq x<2,\\
\frac26, & 2\leq x<3,\\
\frac36, & 3\leq x<4,\\
\frac46, & 4\leq x<5,\\
\frac56, & 5\leq x<6,\\
1, & x\geq6.
\end{cases}
$$

For example,

$$
P(X\leq3)=F_X(3)=\frac36=0.5.
$$

Also,

$$
P(2<X\leq5)=F_X(5)-F_X(2)
=\frac56-\frac26=\frac12.
$$

### Discrete and continuous CDFs

| Feature | Discrete random variable | Continuous random variable |
|---|---|---|
| CDF shape | Step function | Continuous curve |
| Probability at a point | May be positive | Zero |
| Construction | Cumulative sum of PMF values | Integral of PDF |
| Example | Outcome of a die roll | Lifetime of a component |

A discrete CDF generally jumps at values with positive probability. A continuous random variable has a continuous CDF.

### Empirical cumulative distribution function (ECDF)

In data analysis, the population distribution is usually unknown. We can estimate cumulative probabilities using sample observations.

For observations \(x_1,x_2,\ldots,x_n\), the empirical CDF is

$$
\boxed{
F_n(x)=\frac{\text{Number of observations }\leq x}{n}
}
$$

Equivalently,

$$
F_n(x)=\frac1n\sum_{i=1}^{n}I(x_i\leq x),
$$

where the indicator \(I(x_i\leq x)\) is 1 if the condition is true and 0 otherwise.

For observations \(2,3,3,5,7\), three of the five observations are less than or equal to 3. Therefore,

$$
F_n(3)=\frac35=0.6.
$$

The ECDF is a step function because it is constructed from a finite sample.

---

## 7. Mathematical Expectation

### 7.1 Meaning of expectation

The mathematical expectation, also called the expected value or theoretical mean, is a probability-weighted average of the possible values of a random variable.

Expectation describes the central or average value of a distribution. It does not necessarily represent an outcome that can occur in a single experiment.

For example, the expected outcome of a fair six-sided die is 3.5, although a single roll cannot produce 3.5. Over a large number of rolls, the average result tends towards 3.5 under repeated independent rolls.

### 7.2 Expectation of a discrete random variable

Let \(X\) be a discrete random variable with PMF \(p_X(x)\). Its expectation is

$$
\boxed{E(X)=\sum_x x\,p_X(x)}.
$$

The sum is taken over all possible values of \(X\).

### Example: Fair six-sided die

Each outcome has probability \(1/6\).

$$
\begin{aligned}
E(X)
&=\sum_{x=1}^{6}xP(X=x)\\
&=\frac16(1+2+3+4+5+6)\\
&=\frac{21}{6}\\
&=3.5.
\end{aligned}
$$

### 7.3 Expectation of a continuous random variable

Let \(X\) be a continuous random variable with PDF \(f_X(x)\). Its expectation is

$$
\boxed{E(X)=\int_{-\infty}^{\infty}x f_X(x)\,dx}.
$$

If the PDF is non-zero only over \([a,b]\), then

$$
E(X)=\int_a^b x f_X(x)\,dx.
$$

### Example: Continuous uniform density

Suppose

$$
f_X(x)=
\begin{cases}
\frac1{10}, & 0\leq x\leq10,\\
0, & \text{otherwise}.
\end{cases}
$$

Then

$$
\begin{aligned}
E(X)
&=\int_0^{10}x\frac1{10}\,dx\\
&=\frac1{10}\left[\frac{x^2}{2}\right]_0^{10}\\
&=5.
\end{aligned}
$$

Thus, \(E(X)=5\).

### 7.4 Expectation of a function of a random variable

For a discrete random variable,

$$
\boxed{E[g(X)]=\sum_x g(x)p_X(x)}.
$$

For a continuous random variable,

$$
\boxed{E[g(X)]=\int_{-\infty}^{\infty}g(x)f_X(x)\,dx}.
$$

This is useful for calculating moments such as \(E(X^2)\).

### Example

Suppose

| \(x\) | 1 | 2 | 3 |
|---|---:|---:|---:|
| \(P(X=x)\) | 0.2 | 0.5 | 0.3 |

Then

$$
\begin{aligned}
E(X^2)
&=\sum_x x^2P(X=x)\\
&=1^2(0.2)+2^2(0.5)+3^2(0.3)\\
&=0.2+2.0+2.7\\
&=4.9.
\end{aligned}
$$

---

## 8. Properties of Mathematical Expectation

### Property 1 — Expectation of a constant

For a constant \(c\),

$$
E(c)=c.
$$

### Property 2 — Constant multiple

For a constant \(a\),

$$
E(aX)=aE(X).
$$

### Property 3 — Addition of a constant

For a constant \(b\),

$$
E(X+b)=E(X)+b.
$$

### Property 4 — Linearity of expectation

For random variables \(X\) and \(Y\),

$$
\boxed{E(X+Y)=E(X)+E(Y)}.
$$

More generally,

$$
E(aX+bY+c)=aE(X)+bE(Y)+c.
$$

**Important:** Linearity of expectation does not require independence.

### Example: Linear transformation

If \(E(X)=5\), find \(E(3X+4)\).

$$
E(3X+4)=3E(X)+4=3(5)+4=19.
$$

---

## 9. Dispersion: Meaning and Importance

Expectation describes the centre of a distribution, but it does not describe how widely the values are spread around that centre.

Consider two datasets:

- Dataset A: 48, 49, 50, 51, 52
- Dataset B: 20, 35, 50, 65, 80

Both have mean 50, but Dataset B has much greater spread.

Dispersion measures quantify variability. Common measures include range, variance and standard deviation. In probability theory, variance and standard deviation are defined directly in terms of the probability distribution.

---

## 10. Variance of a Random Variable

Let \(X\) be a random variable with finite mean

$$
\mu=E(X).
$$

The variance is the expected squared deviation from the mean:

$$
\boxed{\operatorname{Var}(X)=E[(X-\mu)^2]}.
$$

### 10.1 Variance of a discrete random variable

$$
\boxed{\operatorname{Var}(X)=\sum_x(x-\mu)^2p_X(x)}.
$$

### 10.2 Variance of a continuous random variable

$$
\boxed{\operatorname{Var}(X)=\int_{-\infty}^{\infty}(x-\mu)^2f_X(x)\,dx}.
$$

Variance measures the average squared distance from the mean, with the average weighted by the probability distribution.

### 10.3 Shortcut formula for variance

A computationally useful formula is

$$
\boxed{\operatorname{Var}(X)=E(X^2)-[E(X)]^2}.
$$

**Derivation**

Starting with the definition,

$$
\operatorname{Var}(X)=E[(X-\mu)^2].
$$

Expand the square:

$$
\operatorname{Var}(X)=E(X^2-2\mu X+\mu^2).
$$

By linearity of expectation,

$$
\operatorname{Var}(X)=E(X^2)-2\mu E(X)+E(\mu^2).
$$

Since \(\mu\) is a constant and \(E(X)=\mu\),

$$
\begin{aligned}
\operatorname{Var}(X)
&=E(X^2)-2\mu^2+\mu^2\\
&=E(X^2)-\mu^2.
\end{aligned}
$$

Therefore,

$$
\boxed{\operatorname{Var}(X)=E(X^2)-[E(X)]^2}.
$$

### Example: Mean and variance from a PMF

Suppose

| \(x\) | 0 | 1 | 2 |
|---|---:|---:|---:|
| \(P(X=x)\) | 0.2 | 0.5 | 0.3 |

First, calculate the mean:

$$
\begin{aligned}
E(X)
&=0(0.2)+1(0.5)+2(0.3)\\
&=1.1.
\end{aligned}
$$

Next, calculate the second moment:

$$
\begin{aligned}
E(X^2)
&=0^2(0.2)+1^2(0.5)+2^2(0.3)\\
&=1.7.
\end{aligned}
$$

Therefore,

$$
\begin{aligned}
\operatorname{Var}(X)
&=E(X^2)-[E(X)]^2\\
&=1.7-(1.1)^2\\
&=0.49.
\end{aligned}
$$

Thus, the variance is 0.49.

---

## 11. Standard Deviation

The standard deviation is the positive square root of variance:

$$
\boxed{\sigma=\sqrt{\operatorname{Var}(X)}}.
$$

For the previous example,

$$
\sigma=\sqrt{0.49}=0.7.
$$

Variance is expressed in squared units, while standard deviation is expressed in the same units as the original random variable.

For example, if a measurement is in volts:

- Variance is in volts squared.
- Standard deviation is in volts.

Standard deviation is often easier to interpret because it uses the original measurement scale.

---

## 12. Properties of Variance

### Property 1 — Non-negativity

$$
\operatorname{Var}(X)\geq0.
$$

Variance is an expectation of a squared quantity and cannot be negative.

### Property 2 — Variance of a constant

$$
\operatorname{Var}(c)=0.
$$

A constant has no variation.

### Property 3 — Adding a constant

$$
\operatorname{Var}(X+b)=\operatorname{Var}(X).
$$

Adding a constant shifts all values but does not change their spread.

### Property 4 — Multiplying by a constant

$$
\operatorname{Var}(aX)=a^2\operatorname{Var}(X).
$$

### Property 5 — General linear transformation

$$
\boxed{\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)}.
$$

---

## 13. Variance of the Sum of Two Random Variables

For two random variables \(X\) and \(Y\),

$$
\boxed{
\operatorname{Var}(X+Y)
=\operatorname{Var}(X)+\operatorname{Var}(Y)
+2\operatorname{Cov}(X,Y)
}.
$$

Here, \(\operatorname{Cov}(X,Y)\) is the covariance between \(X\) and \(Y\).

If \(X\) and \(Y\) are independent and have finite variances, their covariance is zero. Hence,

$$
\boxed{
\operatorname{Var}(X+Y)
=\operatorname{Var}(X)+\operatorname{Var}(Y)
}.
$$

For independent random variables \(X_1,\ldots,X_n\),

$$
\operatorname{Var}\left(\sum_{i=1}^{n}X_i\right)
=\sum_{i=1}^{n}\operatorname{Var}(X_i).
$$

**Important:** Independence is a sufficient condition for covariance to be zero. In general, covariance terms must be considered when calculating the variance of a sum.

---

## 14. Coefficient of Variation

The coefficient of variation (CV) expresses standard deviation relative to the magnitude of the mean.

For a non-zero mean,

$$
\boxed{CV=\frac{\sigma}{|\mu|}\times100\%}.
$$

When the mean is positive, this is commonly written as

$$
CV=\frac{\sigma}{\mu}\times100\%.
$$

The coefficient of variation is dimensionless. It can help compare relative variability between quantities on different scales when the measurement scale has a meaningful zero and the mean is not close to zero.

### Example

Suppose:

- Process A: mean output 100 units, standard deviation 5 units.
- Process B: mean output 50 units, standard deviation 4 units.

For Process A,

$$
CV_A=\frac{5}{100}\times100=5\%.
$$

For Process B,

$$
CV_B=\frac{4}{50}\times100=8\%.
$$

Process B has greater relative variability, even though its standard deviation is smaller.

---

## 15. Scientific and Engineering Applications

### 15.1 Nanoparticle size analysis

Let \(X\) represent the diameter of nanoparticles.

- The PDF describes the density of probability across particle diameters.
- The CDF gives the probability that a particle's diameter is no greater than a specified value.
- The mean gives the theoretical average diameter.
- The standard deviation describes the spread of diameters around the mean.

For example, \(F_X(30)\) gives the modelled probability that a randomly selected particle has a diameter no greater than 30 units, provided the units and distribution model are specified.

### 15.2 Electronic component lifetime

Let \(T\) represent the lifetime of an electronic component.

- The PDF describes the lifetime density.
- The CDF \(F_T(t)\) gives the probability that lifetime is at most \(t\).
- The survival probability is \(P(T>t)=1-F_T(t)\).
- The mean gives the theoretical average lifetime.
- The variance and standard deviation describe variation in lifetime.

### 15.3 Measurement variation

If \(X\) represents repeated voltage or temperature measurements, the mean describes the central measurement level, while standard deviation describes the spread of readings.

A low standard deviation indicates repeatability under the measurement conditions. It does not, by itself, guarantee accuracy.

### 15.4 Data science

PDFs, CDFs, expectation and dispersion are used in:

- Exploratory data analysis.
- Statistical modelling.
- Measurement-error analysis.
- Parameter estimation.
- Simulation.
- Reliability and risk analysis.
- Machine learning models involving continuous-valued variables.

---

## 16. Python Implementation

### 16.1 Numerical integration of a PDF

Consider

$$
f_X(x)=\frac{x}{2},\quad 0\leq x\leq2.
$$

Calculate \(P(1\leq X\leq2)\) using SciPy.

```python
from scipy.integrate import quad

def pdf(x):
    if 0 <= x <= 2:
        return x / 2
    return 0

probability, error = quad(pdf, 1, 2)

print("P(1 <= X <= 2) =", probability)
print("Estimated integration error =", error)
```

Expected probability:

```text
P(1 <= X <= 2) = 0.75
```

### 16.2 Plotting a PDF

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-0.5, 2.5, 500)
y = np.where((x >= 0) & (x <= 2), x / 2, 0)

plt.plot(x, y, label="PDF: f(x) = x/2")
plt.xlabel("x")
plt.ylabel("Probability density")
plt.title("Probability Density Function")
plt.grid(True)
plt.legend()
plt.show()
```

### 16.3 Calculating a CDF

For the same PDF, the CDF is

$$
F_X(x)=
\begin{cases}
0, & x<0,\\
\frac{x^2}{4}, & 0\leq x\leq2,\\
1, & x>2.
\end{cases}
$$

```python
def cdf(x):
    if x < 0:
        return 0
    elif x <= 2:
        return x**2 / 4
    else:
        return 1

print("F(1) =", cdf(1))
print("F(1.5) =", cdf(1.5))
print("F(2) =", cdf(2))
```

Expected output:

```text
F(1) = 0.25
F(1.5) = 0.5625
F(2) = 1.0
```

### 16.4 Plotting a CDF

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-0.5, 2.5, 500)

F = np.piecewise(
    x,
    [x < 0, (x >= 0) & (x <= 2), x > 2],
    [0, lambda x: x**2 / 4, 1]
)

plt.plot(x, F, label="CDF")
plt.xlabel("x")
plt.ylabel("Cumulative probability")
plt.title("Cumulative Distribution Function")
plt.ylim(-0.05, 1.05)
plt.grid(True)
plt.legend()
plt.show()
```

### 16.5 Empirical CDF from sample data

```python
import numpy as np
import matplotlib.pyplot as plt

data = np.array([2, 3, 3, 5, 7])

sorted_data = np.sort(data)
n = len(sorted_data)
cumulative_probability = np.arange(1, n + 1) / n

plt.step(
    sorted_data,
    cumulative_probability,
    where="post",
    label="Empirical CDF"
)

plt.xlabel("Observed value")
plt.ylabel("Cumulative proportion")
plt.title("Empirical Cumulative Distribution Function")
plt.ylim(0, 1.05)
plt.grid(True)
plt.legend()
plt.show()
```

The ECDF shows the proportion of sample observations that are less than or equal to each value. It is a sample-based estimate, not necessarily the exact population CDF.

### 16.6 Mean and variance of a discrete random variable

```python
import numpy as np

x = np.array([0, 1, 2])
prob = np.array([0.2, 0.5, 0.3])

print("Total probability:", np.sum(prob))

mean = np.sum(x * prob)
mean_square = np.sum((x ** 2) * prob)
variance = mean_square - mean ** 2
standard_deviation = np.sqrt(variance)

print("Mean:", mean)
print("E(X^2):", mean_square)
print("Variance:", variance)
print("Standard deviation:", standard_deviation)
```

Expected output:

```text
Total probability: 1.0
Mean: 1.1
E(X^2): 1.7
Variance: 0.49
Standard deviation: 0.7
```

### 16.7 Mean and variance of a continuous random variable

For

$$
f_X(x)=\frac{x}{2},\quad0\leq x\leq2,
$$

calculate the first and second moments using numerical integration.

```python
from scipy.integrate import quad
import numpy as np

def pdf(x):
    if 0 <= x <= 2:
        return x / 2
    return 0

mean, _ = quad(lambda x: x * pdf(x), 0, 2)
mean_square, _ = quad(lambda x: x**2 * pdf(x), 0, 2)

variance = mean_square - mean**2
standard_deviation = np.sqrt(variance)

print("Mean:", mean)
print("E(X^2):", mean_square)
print("Variance:", variance)
print("Standard deviation:", standard_deviation)
```

Expected theoretical values:

$$
E(X)=\frac43,\qquad E(X^2)=2,
$$

$$
\operatorname{Var}(X)=2-\left(\frac43\right)^2=\frac29,
$$

$$
\sigma=\sqrt{\frac29}=\frac{\sqrt2}{3}.
$$

---

## 17. Common Mistakes to Avoid

1. **Treating PDF height as probability:** The PDF is density. Integrate over an interval to obtain probability.
2. **Assuming a PDF must be at most one:** A density can exceed one if it is non-negative and its total integral is one.
3. **Forgetting normalisation:** A valid PDF must integrate to one over its complete range.
4. **Assigning positive probability to a single point in a continuous model:** \(P(X=c)=0\).
5. **Confusing PDF and CDF:** PDF represents density; CDF represents accumulated probability.
6. **Assuming a CDF can decrease:** A CDF is non-decreasing.
7. **Confusing \(E(X^2)\) with \([E(X)]^2\):** These are generally different.
8. **Forgetting to square the mean in the variance shortcut:** Use \(E(X^2)-[E(X)]^2\).
9. **Reporting variance in the original units:** Variance has squared units; standard deviation has the original units.
10. **Adding variances without considering covariance:** Include covariance terms unless they are known to be zero.
11. **Confusing sample summaries with population quantities:** An ECDF and sample mean/variance are estimates based on observed data; theoretical quantities are defined by the probability distribution.

---

## 18. Summary

- A PDF describes probability density for a continuous random variable.
- The probability of an interval is the area under the PDF over that interval.
- A valid PDF is non-negative and has total integral equal to one.
- The probability at a single point is zero for a continuous random variable.
- The CDF is defined by \(F_X(x)=P(X\leq x)\).
- For a continuous random variable, the CDF is obtained by integrating the PDF.
- A CDF is non-decreasing, right-continuous and bounded between zero and one.
- The CDF of a discrete random variable is generally a step function.
- The ECDF estimates cumulative probabilities from sample observations.
- Expectation is a probability-weighted average.
- The variance measures expected squared deviation from the mean.
- Standard deviation is the square root of variance and has the original measurement units.
- The coefficient of variation measures relative dispersion.
- Python can be used to calculate and visualise PDFs, CDFs, expectation and dispersion.

Key formulas:

**PDF interval probability**

$$
\boxed{P(a\leq X\leq b)=\int_a^b f_X(x)\,dx}
$$

**CDF**

$$
\boxed{F_X(x)=P(X\leq x)}
$$

**CDF from PDF**

$$
\boxed{F_X(x)=\int_{-\infty}^{x}f_X(t)\,dt}
$$

**Expectation**

$$
\boxed{E(X)=\sum_x xp_X(x)}
\quad\text{(discrete)}
$$

$$
\boxed{E(X)=\int_{-\infty}^{\infty}xf_X(x)\,dx}
\quad\text{(continuous)}
$$

**Variance and standard deviation**

$$
\boxed{
\operatorname{Var}(X)=E[(X-E(X))^2]
=E(X^2)-[E(X)]^2
}
$$

$$
\boxed{\sigma=\sqrt{\operatorname{Var}(X)}}
$$

**Coefficient of variation**

$$
\boxed{CV=\frac{\sigma}{|\mu|}\times100\%}
$$

---

## 19. Review Questions

1. Distinguish between a discrete and a continuous random variable.
2. Define a probability density function.
3. State the two main conditions for a valid PDF.
4. Explain the geometrical interpretation of probability under a PDF.
5. Why is \(P(X=c)=0\) for a continuous random variable?
6. Can a PDF have a value greater than one? Explain.
7. Define the cumulative distribution function.
8. State four properties of a CDF.
9. How is the CDF obtained from the PDF?
10. How can the PDF be obtained from the CDF?
11. Distinguish between the CDFs of discrete and continuous random variables.
12. Define the empirical CDF.
13. Define mathematical expectation.
14. State the formulas for expectation of discrete and continuous random variables.
15. Explain linearity of expectation.
16. Define variance and derive its shortcut formula.
17. Distinguish between variance and standard deviation.
18. State the effect of adding and multiplying a random variable by a constant on its variance.
19. When can variances of independent random variables be added?
20. Define the coefficient of variation.

---

## 20. Practice Problems

### Problem 1: Verify a PDF

A random variable \(X\) has density

$$
f_X(x)=
\begin{cases}
k, & 2\leq x\leq6,\\
0, & \text{otherwise}.
\end{cases}
$$

(a) Find \(k\).

(b) Calculate \(P(3\leq X\leq5)\).

(c) Calculate \(P(X>4)\).

### Problem 2: PDF and CDF

A random variable has PDF

$$
f_X(x)=
\begin{cases}
\frac{x}{8}, & 0\leq x\leq4,\\
0, & \text{otherwise}.
\end{cases}
$$

(a) Verify that the PDF is valid.

(b) Find its CDF.

(c) Calculate \(P(X\leq2)\).

(d) Calculate \(P(2<X\leq4)\).

### Problem 3: Discrete CDF

A fair six-sided die is rolled once. Let \(X\) be the number shown.

(a) Write the CDF as a piecewise function.

(b) Find \(P(X\leq4)\).

(c) Find \(P(2<X\leq5)\).

(d) Explain why the CDF is a step function.

### Problem 4: Empirical CDF

The observations from an experiment are

$$
4,\ 5,\ 5,\ 6,\ 8,\ 9.
$$

Construct the empirical CDF values at each distinct observed value. Find \(F_n(5)\) and interpret it.

### Problem 5: Recovering a PDF from a CDF

Suppose the CDF of a continuous random variable is

$$
F_X(x)=
\begin{cases}
0, & x<0,\\
\frac{x^2}{9}, & 0\leq x\leq3,\\
1, & x>3.
\end{cases}
$$

(a) Find the corresponding PDF for \(0<x<3\).

(b) Calculate \(P(1<X\leq2)\).

(c) Calculate \(P(X>2)\).

### Problem 6: Discrete expectation and variance

A random variable \(X\) has the following distribution:

| \(x\) | 1 | 2 | 3 | 4 |
|---|---:|---:|---:|---:|
| \(P(X=x)\) | 0.1 | 0.2 | 0.4 | 0.3 |

Calculate:

(a) \(E(X)\);

(b) \(E(X^2)\);

(c) \(\operatorname{Var}(X)\);

(d) the standard deviation.

### Problem 7: Continuous expectation and variance

A random variable has PDF

$$
f_X(x)=
\begin{cases}
\frac{x}{8}, & 0\leq x\leq4,\\
0, & \text{otherwise}.
\end{cases}
$$

Calculate:

(a) \(E(X)\);

(b) \(E(X^2)\);

(c) \(\operatorname{Var}(X)\).

### Problem 8: Linear transformation

Suppose \(E(X)=8\) and \(\operatorname{Var}(X)=9\). Find:

(a) \(E(2X+5)\);

(b) \(\operatorname{Var}(2X+5)\);

(c) the standard deviation of \(2X+5\).

### Problem 9: Coefficient of variation

Process A has mean 80 and standard deviation 4. Process B has mean 60 and standard deviation 6.

Calculate the coefficient of variation for both processes and identify which has greater relative variability.

### Problem 10: Variance of a sum

Suppose

$$
\operatorname{Var}(X)=4,\quad
\operatorname{Var}(Y)=9,\quad
\operatorname{Cov}(X,Y)=2.
$$

Calculate \(\operatorname{Var}(X+Y)\). What would the variance be if \(X\) and \(Y\) were independent with the same individual variances?

---

## 21. References and Further Reading

1. Sheldon M. Ross, *A First Course in Probability*, Pearson.
2. Walpole, Myers, Myers and Ye, *Probability and Statistics for Engineers and Scientists*, Pearson.
3. Jay L. Devore, *Probability and Statistics for the Engineering and Sciences*, Cengage Learning.
4. NumPy documentation: https://numpy.org/doc/stable/
5. SciPy documentation: https://docs.scipy.org/doc/scipy/
6. Matplotlib documentation: https://matplotlib.org/stable/

---

## 22. Syllabus Alignment Checklist

- [x] Continuous random variables: distinction from discrete variables
- [x] Probability density function: definition and properties
- [x] Probability calculations using PDF and integration
- [x] Cumulative distribution function: definition and properties
- [x] Relationship between PDF and CDF
- [x] Probability calculations using CDF
- [x] CDF of discrete random variables
- [x] Empirical cumulative distribution function
- [x] Mathematical expectation of discrete random variables
- [x] Mathematical expectation of continuous random variables
- [x] Expectation of a function of a random variable
- [x] Properties of expectation
- [x] Variance: definition and shortcut formula with derivation
- [x] Standard deviation and properties of variance
- [x] Variance of a sum and covariance
- [x] Coefficient of variation
- [x] Scientific applications and Python implementation

**End of Lecture 16 — Continuous Probability Distributions: PDF, CDF, Expectation and Dispersion**
