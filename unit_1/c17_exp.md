# Lecture 17 — Exponential Distribution

## Unit I: Data Science, Probability and Probability Distribution

### 1. Learning Objectives

After studying this lecture, students should be able to:

1. Explain the meaning and applications of the exponential distribution.
2. Identify situations in which an exponential model may be appropriate.
3. Write and interpret the PDF and CDF of an exponential random variable.
4. Calculate probabilities involving waiting time and lifetime.
5. Derive the mean and variance of the exponential distribution.
6. Explain the memoryless property of the exponential distribution.
7. Calculate exponential probabilities and visualise the distribution using Python.

---

## 2. Introduction

The exponential distribution is a continuous probability distribution commonly used to model waiting times and lifetimes.

Examples include:

- Waiting time until a radioactive decay event in an idealised constant-rate model.
- Waiting time for a service request.
- Lifetime of an electronic component when an exponential model is appropriate.

The exponential distribution is particularly useful when events occur independently at a constant average rate over time. The assumptions behind the model must be considered before applying it to real data.

Let \(X\) denote a non-negative continuous random variable representing a waiting time or lifetime.

---

## 3. Definition and Probability Density Function

A random variable \(X\) is said to follow an exponential distribution with rate parameter \(\lambda\), where \(\lambda>0\), if its PDF is

$$
\boxed{
f_X(x)=
\begin{cases}
\lambda e^{-\lambda x}, & x\geq0,\\
0, & x<0.
\end{cases}
}
$$

We write

$$
X\sim\operatorname{Exponential}(\lambda).
$$

Here:

- \(x\) is the waiting time or lifetime.
- \(\lambda\) is the rate parameter.
- \(e\) is the mathematical constant approximately equal to 2.71828.
- \(\lambda\) represents the average event rate per unit time.

If time is measured in hours, the unit of \(\lambda\) is per hour.

**Parameter interpretation:** A larger \(\lambda\) means events occur at a higher rate, so the expected waiting time is shorter.

---

## 4. Verification of the PDF

A valid PDF must be non-negative and its integral over the complete range must equal one.

### 4.1 Non-negativity

For \(x\geq0\), both \(\lambda\) and \(e^{-\lambda x}\) are positive because \(\lambda>0\). Hence,

$$
f_X(x)=\lambda e^{-\lambda x}\geq0.
$$

For \(x<0\), the density is zero. Therefore, the PDF is non-negative everywhere.

### 4.2 Total integral

$$
\begin{aligned}
\int_{-\infty}^{\infty}f_X(x)\,dx
&=\int_0^\infty\lambda e^{-\lambda x}\,dx\\
&=\left[-e^{-\lambda x}\right]_0^\infty\\
&=0-(-1)\\
&=1.
\end{aligned}
$$

Therefore, the exponential function is a valid PDF.

---

## 5. Cumulative Distribution Function

The CDF is defined as

$$
F_X(x)=P(X\leq x).
$$

For a continuous random variable,

$$
F_X(x)=\int_{-\infty}^{x}f_X(t)\,dt.
$$

For the exponential distribution, consider two cases.

### Case 1: \(x<0\)

Since the random variable cannot take negative values,

$$
F_X(x)=0.
$$

### Case 2: \(x\geq0\)

$$
\begin{aligned}
F_X(x)
&=\int_0^x\lambda e^{-\lambda t}\,dt\\
&=\left[-e^{-\lambda t}\right]_0^x\\
&=1-e^{-\lambda x}.
\end{aligned}
$$

Therefore, the CDF is

$$
\boxed{
F_X(x)=
\begin{cases}
0, & x<0,\\
1-e^{-\lambda x}, & x\geq0.
\end{cases}
}
$$

This gives the probability that the waiting time is no greater than \(x\).

---

## 6. Probability Calculations

For \(X\sim\operatorname{Exponential}(\lambda)\), the following formulas are useful. Use the CDF and the complement rule to calculate the required probabilities.

### 7.1 Probability that the waiting time is at most \(a\)

$$
\boxed{P(X\leq a)=1-e^{-\lambda a}},\quad a\geq0.
$$

### 7.2 Probability that the waiting time exceeds \(a\)

Using the complement rule,

$$
\begin{aligned}
P(X>a)&=1-P(X\leq a)\\
&=1-F_X(a)\\
&=e^{-\lambda a}.
\end{aligned}
$$

### 7.3 Probability that the waiting time lies between \(a\) and \(b\)

For \(0\leq a<b\),

$$
\begin{aligned}
P(a<X\leq b)
&=F_X(b)-F_X(a)\\
&=(1-e^{-\lambda b})-(1-e^{-\lambda a})\\
&=e^{-\lambda a}-e^{-\lambda b}.
\end{aligned}
$$

Therefore,

$$
\boxed{P(a<X\leq b)=e^{-\lambda a}-e^{-\lambda b}}.
$$

---

## 7. Example 1: Waiting Time for a Service

Suppose the average rate of arrivals at a service counter is 3 customers per hour. Assume the waiting time follows an exponential distribution with

$$
\lambda=3\text{ per hour}.
$$

Let \(X\) be the waiting time in hours. Find the probability that the next customer arrives within 10 minutes.

### Step 1: Convert time into hours

$$
10\text{ minutes}=\frac{10}{60}=\frac16\text{ hour}.
$$

### Step 2: Apply the CDF

$$
\begin{aligned}
P\left(X\leq\frac16\right)
&=1-e^{-3(1/6)}\\
&=1-e^{-0.5}\\
&\approx1-0.6065\\
&=0.3935.
\end{aligned}
$$

Therefore,

$$
\boxed{P(X\leq10\text{ minutes})\approx0.3935}.
$$

There is approximately a 39.35% probability that the next arrival occurs within 10 minutes.

---

## 8. Example 2: Lifetime of an Electronic Component

Suppose the lifetime \(T\) of an electronic component follows an exponential distribution with rate parameter

$$
\lambda=0.002\text{ per hour}.
$$

Find the probability that the component operates for more than 500 hours.

### Solution

The required probability can be calculated using the complement of the CDF:

$$
P(T>500)=1-F_T(500).
$$

Substituting \(\lambda=0.002\),

$$
\begin{aligned}
P(T>500)
&=1-(1-e^{-0.002(500)})\\
&=e^{-1}\\
&\approx0.3679.
\end{aligned}
$$

Therefore,

$$
\boxed{P(T>500)\approx0.3679}.
$$

Under this model, the probability that the component operates beyond 500 hours is approximately 36.79%.

---

## 9. Example 3: Probability Within a Time Interval

Suppose \(X\) follows an exponential distribution with rate

$$
\lambda=0.5\text{ per minute}.
$$

Find the probability that the waiting time is between 1 and 3 minutes.

### Solution

Use

$$
P(a<X\leq b)=e^{-\lambda a}-e^{-\lambda b}.
$$

Here, \(a=1\), \(b=3\), and \(\lambda=0.5\).

$$
\begin{aligned}
P(1<X\leq3)
&=e^{-0.5(1)}-e^{-0.5(3)}\\
&=e^{-0.5}-e^{-1.5}\\
&\approx0.6065-0.2231\\
&=0.3834.
\end{aligned}
$$

Therefore,

$$
\boxed{P(1<X\leq3)\approx0.3834}.
$$

---

## 10. Mean of the Exponential Distribution

The mean of a continuous random variable is

$$
E(X)=\int_{-\infty}^{\infty}x f_X(x)\,dx.
$$

For the exponential distribution,

$$
E(X)=\int_0^\infty x\lambda e^{-\lambda x}\,dx.
$$

Using integration by parts, let

$$
u=x,\qquad dv=\lambda e^{-\lambda x}\,dx.
$$

Then

$$
du=dx,\qquad v=-e^{-\lambda x}.
$$

Therefore,

$$
\begin{aligned}
E(X)
&=\left[-xe^{-\lambda x}\right]_0^\infty
+\int_0^\infty e^{-\lambda x}\,dx\\
&=0+\left[-\frac{1}{\lambda}e^{-\lambda x}\right]_0^\infty\\
&=\frac{1}{\lambda}.
\end{aligned}
$$

Thus,

$$
\boxed{E(X)=\frac{1}{\lambda}}.
$$

**Interpretation:** The mean waiting time is the reciprocal of the event rate.

For example, if the average rate is 4 events per hour, the mean waiting time is

$$
E(X)=\frac14\text{ hour}=15\text{ minutes}.
$$

---

## 11. Variance and Standard Deviation

The variance is

$$
\operatorname{Var}(X)=E(X^2)-[E(X)]^2.
$$

First, calculate the second moment:

$$
E(X^2)=\int_0^\infty x^2\lambda e^{-\lambda x}\,dx.
$$

Using integration by parts twice, or the standard gamma integral,

$$
\int_0^\infty x^2e^{-\lambda x}\,dx=\frac{2}{\lambda^3}.
$$

Therefore,

$$
E(X^2)=\lambda\frac{2}{\lambda^3}
=\frac{2}{\lambda^2}.
$$

Since \(E(X)=1/\lambda\),

$$
\begin{aligned}
\operatorname{Var}(X)
&=\frac{2}{\lambda^2}
-\left(\frac{1}{\lambda}\right)^2\\
&=\frac{1}{\lambda^2}.
\end{aligned}
$$

Thus,

$$
\boxed{\operatorname{Var}(X)=\frac{1}{\lambda^2}}.
$$

The standard deviation is

$$
\boxed{\sigma=\frac{1}{\lambda}}.
$$

For the exponential distribution, the mean and standard deviation are equal.

---

## 12. Memoryless Property

One of the most important properties of the exponential distribution is the memoryless property.

It states that the probability of waiting for an additional period of time does not depend on how long one has already waited.

Mathematically, for \(s,t\geq0\),

$$
\boxed{P(X>s+t\mid X>s)=P(X>t)}.
$$

### Proof

By the definition of conditional probability,

$$
P(X>s+t\mid X>s)
=\frac{P(X>s+t\ \cap\ X>s)}{P(X>s)}.
$$

Since \(X>s+t\) implies \(X>s\), the intersection is simply \(X>s+t\). Hence,

$$
\begin{aligned}
P(X>s+t\mid X>s)
&=\frac{P(X>s+t)}{P(X>s)}\\
&=\frac{e^{-\lambda(s+t)}}{e^{-\lambda s}}\\
&=e^{-\lambda t}\\
&=P(X>t).
\end{aligned}
$$

Therefore, the exponential distribution is memoryless.

### Example

Suppose a component lifetime follows an exponential distribution. It has already operated for 100 hours. Under the exponential model, the probability that it operates for at least another 50 hours is the same as the probability that a new component operates for at least 50 hours.

This is a mathematical property of the model, not a universal property of real components. Many real components experience wear, ageing or changing failure rates, so their remaining lifetime may depend on their age.

---

## 13. Shape of the Exponential Distribution

The exponential PDF is

$$
f_X(x)=\lambda e^{-\lambda x},\quad x\geq0.
$$

Its general shape has the following features:

- It begins at \(f_X(0)=\lambda\).
- It decreases as \(x\) increases.
- It approaches zero as \(x\) approaches infinity.
- It is defined only for non-negative values.
- A larger rate parameter produces a more rapidly decreasing density.

The CDF starts at zero and approaches one as \(x\) increases.

### Effect of the rate parameter

- Small \(\lambda\): longer expected waiting time and a more slowly decreasing survival probability.
- Large \(\lambda\): shorter expected waiting time and a more rapidly decreasing survival probability.

The mean is \(1/\lambda\), so the rate and mean waiting time move in opposite directions.

---

## 14. Scientific and Engineering Applications

### 17.1 Electronic component reliability

The exponential distribution can be used as a simplified model for the lifetime of electronic equipment when its assumptions are appropriate.

### 17.2 Radioactive decay

In an idealised model, the waiting time until a radioactive decay event for a particular unstable nucleus is exponentially distributed. The rate parameter is related to the decay constant.

### 17.3 Service and communication systems

Waiting-time models can be used to study calls, messages or service requests when the assumptions of the exponential model are reasonable.

### 17.4 Data science and simulation

The exponential distribution is used in waiting-time simulation, reliability modelling, queueing models, stochastic process modelling, and statistical simulation.

The model should be checked against the scientific process and observed data before it is applied.

---

## 15. Exponential Distribution Using Python

SciPy provides the exponential distribution through `scipy.stats.expon`. Its `scale` parameter is the reciprocal of the rate parameter:

$$
\text{scale}=\frac{1}{\lambda}.
$$

### 18.1 Calculate probabilities

```python
from scipy.stats import expon

# Rate = 0.002 failures per hour
rate = 0.002
scale = 1 / rate

# Probability that lifetime is at most 500 hours
p_at_most_500 = expon.cdf(500, scale=scale)

# Probability that lifetime exceeds 500 hours, using the complement of the CDF
p_more_than_500 = 1 - expon.cdf(500, scale=scale)

# Probability that lifetime is between 500 and 1000 hours
p_between = expon.cdf(1000, scale=scale) - expon.cdf(500, scale=scale)

print("P(T <= 500) =", p_at_most_500)
print("P(T > 500) =", p_more_than_500)
print("P(500 < T <= 1000) =", p_between)
```

### 18.2 Calculate mean and variance

```python
from scipy.stats import expon

rate = 0.002
scale = 1 / rate

mean, variance = expon.stats(scale=scale, moments="mv")
standard_deviation = variance ** 0.5

print("Mean lifetime:", mean)
print("Variance:", variance)
print("Standard deviation:", standard_deviation)
```

Expected theoretical values:

$$
E(T)=\frac{1}{0.002}=500\text{ hours}
$$

$$
\operatorname{Var}(T)=\frac{1}{(0.002)^2}
=250000\text{ hours}^2
$$

$$
\sigma=500\text{ hours}.
$$

### 18.3 Plot the PDF and CDF

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import expon

rate = 0.5
scale = 1 / rate

x = np.linspace(0, 12, 500)

pdf = expon.pdf(x, scale=scale)
cdf = expon.cdf(x, scale=scale)

plt.plot(x, pdf, label="PDF")
plt.xlabel("Waiting time")
plt.ylabel("Probability density")
plt.title("Exponential Probability Density Function")
plt.grid(True)
plt.legend()
plt.show()

plt.plot(x, cdf, label="CDF")
plt.xlabel("Waiting time")
plt.ylabel("Cumulative probability")
plt.title("Exponential Cumulative Distribution Function")
plt.ylim(0, 1.05)
plt.grid(True)
plt.legend()
plt.show()
```

---

## 16. Common Mistakes to Avoid

1. **Confusing rate and mean:** The mean is \(1/\lambda\), not \(\lambda\).
2. **Ignoring units:** If \(\lambda\) is per hour, time must be expressed in hours when using the formula.
3. **Using negative waiting times:** The exponential distribution is defined only for \(x\geq0\).
4. **Confusing PDF and CDF:** The PDF gives density; the CDF gives accumulated probability.
6. **Assuming every lifetime follows an exponential distribution:** The constant-rate assumption must be justified.
6. **Misinterpreting the memoryless property:** It is a property of the exponential model and does not mean that all real components forget their age.
7. **Using the wrong SciPy parameter:** In `scipy.stats.expon`, `scale=1/lambda`, not `scale=lambda`.

---

## 17. Summary

- The exponential distribution is a continuous distribution used to model waiting times and lifetimes.
- Its rate parameter is \(\lambda>0\).
- Its PDF is \(f_X(x)=\lambda e^{-\lambda x}\) for \(x\geq0\).
- Its CDF is \(F_X(x)=1-e^{-\lambda x}\) for \(x\geq0\).
- Its mean is \(1/\lambda\).
- Its variance is \(1/\lambda^2\).
- Its standard deviation is \(1/\lambda\).
- It has the memoryless property.

Key formulas:

$$
\boxed{f_X(x)=\lambda e^{-\lambda x},\quad x\geq0}
$$

$$
\boxed{F_X(x)=1-e^{-\lambda x},\quad x\geq0}
$$

$$
\boxed{E(X)=\frac1\lambda,\quad
\operatorname{Var}(X)=\frac1{\lambda^2},\quad
\sigma=\frac1\lambda}
$$

---

## 18. Review Questions

1. Define the exponential distribution.
2. What does the rate parameter \(\lambda\) represent?
3. Write the PDF and CDF of an exponential random variable.
4. Derive the CDF from the PDF.
6. Derive the mean of the exponential distribution.
7. State the variance and standard deviation of the exponential distribution.
8. Explain the memoryless property.
9. State two applications of the exponential distribution.
10. What assumptions should be considered before using the exponential distribution to model component lifetime?

---

## 19. Practice Problems

### Problem 1: Basic probability

The waiting time for a service request follows an exponential distribution with rate \(\lambda=0.4\) per minute.

Calculate:

(a) \(P(X\leq2)\);

(b) \(P(X>3)\);

(c) \(P(2<X\leq5)\).

### Problem 2: Electronic component lifetime

The lifetime of a component follows an exponential distribution with a failure rate of 0.0015 per hour.

Calculate:

(a) the mean lifetime;

(b) the variance;

(c) the standard deviation;

(d) the probability that the component survives beyond 800 hours.

### Problem 3: Finding the rate parameter

The mean waiting time between events is 4 minutes. Assuming an exponential model, find:

(a) the rate parameter;

(b) the probability that the waiting time is more than 6 minutes;

(c) the probability that the waiting time is at most 2 minutes.

### Problem 4: Interval probability

Suppose \(X\) follows an exponential distribution with rate \(\lambda=0.25\) per hour.

Find

$$
P(1<X\leq5).
$$

### Problem 5: Memoryless property

A component lifetime follows an exponential distribution with rate \(\lambda=0.002\) per hour. Given that it has already operated for 300 hours, calculate the probability that it operates for at least another 200 hours.

Explain why the elapsed 300 hours do not change this conditional probability under the exponential model.

---

## 20. References and Further Reading

1. Sheldon M. Ross, *A First Course in Probability*, Pearson.
2. Walpole, Myers, Myers and Ye, *Probability and Statistics for Engineers and Scientists*, Pearson.
3. Jay L. Devore, *Probability and Statistics for the Engineering and Sciences*, Cengage Learning.
4. SciPy documentation, `scipy.stats.expon`: https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.expon.html
5. NumPy documentation: https://numpy.org/doc/stable/

---

## 21. Syllabus Alignment Checklist

- [x] Definition and applications of the exponential distribution
- [x] PDF and verification
- [x] CDF
- [x] Probability calculations
- [x] Mean and variance derivations
- [x] Standard deviation
- [x] Memoryless property and proof
- [x] Scientific and engineering applications
- [x] Python calculations and visualisation

**End of Lecture 17 — Exponential Distribution**
