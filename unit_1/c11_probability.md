# Lecture 11: Random Variables

**Unit I: Data Science, Probability and Probability Distribution**  
**Programme:** B.Sc. Semester IV – Introduction to Data Science, Artificial Intelligence and Machine Learning

---

## 1. Learning Objectives

After studying this lecture, students should be able to:

1. Define a random variable and explain its role in probability.
2. Distinguish between a random variable and the outcome of a random experiment.
3. Identify discrete and continuous random variables.
4. Define the range or support of a random variable.
5. Express random variables using mathematical notation.
6. Construct simple examples of random variables from scientific and engineering experiments.
7. Understand how random variables provide the foundation for probability distributions.

## 2. Introduction

Probability theory describes uncertain outcomes. However, in many practical problems, we are not interested only in the names of the possible outcomes. We want to represent outcomes numerically so that we can calculate probabilities, averages, variability and other statistical quantities.

For example:

- When a coin is tossed, we may be interested in the number of Heads obtained.
- When a die is rolled, we may be interested in the numerical score.
- In a semiconductor experiment, we may record the number of defective devices in a batch.
- In a banking application, we may study the number of missed payments made by a borrower during a specified period.

A **random variable** provides a numerical representation of the outcome of a random experiment.

Random variables are fundamental to probability distributions, expectation, variance, statistical modelling and machine learning.

## 3. Definition of a Random Variable

A random variable is a function that assigns a real number to each outcome of a random experiment.

If $S$ is the sample space of a random experiment, a random variable $X$ is a function

$$
X:S\rightarrow\mathbb{R}
$$

where $\mathbb{R}$ denotes the set of real numbers.

For every outcome $\omega$ in the sample space, the random variable assigns a numerical value $X(\omega)$.

The value of a random variable is not known with certainty before the experiment is performed. Its value depends on the outcome observed.

### 3.1 Important points

- A random variable is a function defined on the sample space.
- It assigns a numerical value to each possible outcome.
- Different outcomes may be assigned the same numerical value.
- The numerical values and their probabilities describe the behaviour of the random variable.
- A random variable is usually denoted by an uppercase letter such as $X$, $Y$ or $Z$.
- A particular observed value is commonly represented by a lowercase letter such as $x$.

## 4. Example: Tossing a Coin

Consider an experiment in which a coin is tossed once.

The sample space is

$$
S=\{H,T\}
$$

Define the random variable $X$ as the number of Heads obtained.

Then,

$$
X(H)=1
$$

and

$$
X(T)=0
$$

The possible values of $X$ are

$$
X\in\{0,1\}
$$

If the coin is fair, then

$$
P(X=0)=\frac{1}{2}
$$

and

$$
P(X=1)=\frac{1}{2}
$$

The outcomes are Heads and Tails, while the random variable assigns the numerical values 1 and 0 to those outcomes.

## 5. Example: Tossing Two Coins

Suppose two coins are tossed simultaneously.

The sample space is

$$
S=\{HH,HT,TH,TT\}
$$

Let $X$ denote the number of Heads obtained.

The random variable is defined as follows:

| Outcome | Number of Heads, $X$ |
|---|---:|
| HH | 2 |
| HT | 1 |
| TH | 1 |
| TT | 0 |

The possible values of $X$ are

$$
X\in\{0,1,2\}
$$

If the two coins are fair and the four outcomes are equally likely,

$$
P(X=0)=\frac{1}{4}
$$

$$
P(X=1)=\frac{2}{4}=\frac{1}{2}
$$

$$
P(X=2)=\frac{1}{4}
$$

Notice that two different outcomes, HT and TH, are assigned the same value of the random variable, namely 1.

## 6. Range or Support of a Random Variable

The set of all possible values that a random variable can take is called its **range**. In probability, the term **support** is also commonly used, although its precise definition can depend on the type of distribution.

For the two-coin experiment,

$$
X\in\{0,1,2\}
$$

Therefore, the range of $X$ is

$$
\{0,1,2\}
$$

For a fair six-sided die, if $X$ denotes the number appearing on the upper face, then

$$
X\in\{1,2,3,4,5,6\}
$$

A random variable may have a finite, countably infinite or uncountable set of possible values.

## 7. Types of Random Variables

Random variables are broadly classified into two main types:

1. Discrete random variables
2. Continuous random variables

### 7.1 Discrete Random Variable

A random variable is called discrete if its possible values form a finite or countably infinite set.

Examples:

- Number of Heads in three coin tosses.
- Number of defective components in a production batch.
- Number of customers arriving at a service counter in one hour.
- Number of missed loan payments during a specified period.
- Number of particles detected by a counting instrument during a fixed interval.

A discrete random variable takes distinct, countable values. These values need not be consecutive integers, but they can be listed or counted.

#### Example: Number of defective components

Suppose three components are inspected. Let $X$ be the number of defective components.

The possible values are

$$
X\in\{0,1,2,3\}
$$

The random variable is discrete because the number of defective components can be counted.

### 7.2 Continuous Random Variable

A random variable is called continuous when it can take any value within one or more intervals of the real number line.

Examples:

- Length of a nanomaterial particle.
- Diameter of a semiconductor wafer.
- Voltage measured across an electronic component.
- Temperature of a laboratory sample.
- Time required for a device to complete a process.
- Lifetime of an electronic component.

A continuous random variable can take values with arbitrary precision within its allowed range.

#### Example: Measuring particle diameter

Let $X$ denote the diameter of a nanoparticle, measured in nanometres.

If the measured diameter can lie between 10 nm and 100 nm, then the variable may take any real value in the interval

$$
10\leq X\leq100
$$

The variable is continuous.

### 7.3 Comparison of Discrete and Continuous Random Variables

| Discrete random variable | Continuous random variable |
|---|---|
| Takes a finite or countably infinite set of values | Takes values over intervals of the real number line |
| Values can be counted | Values are measured |
| Example: number of defective devices | Example: diameter of a device |
| Probability can be assigned to individual values | Probability at an exact single value is zero in a continuous model |
| Described using a probability mass function (PMF) | Described using a probability density function (PDF) |

The PMF and PDF are studied in the following lectures.

## 8. Identifying the Type of Random Variable

To identify whether a random variable is discrete or continuous, ask:

1. Is the quantity obtained by counting separate items or occurrences?
2. Can the possible values be listed as a finite or countable set?
3. Is the quantity obtained by measurement and able to take any value within an interval?

Examples:

| Quantity | Type | Reason |
|---|---|---|
| Number of defective chips in a batch | Discrete | Count |
| Voltage measured across a diode | Continuous | Measurement |
| Number of customers in a queue | Discrete | Count |
| Lifetime of a sensor | Continuous | Measurement |
| Number of failed tests | Discrete | Count |
| Temperature of a sample | Continuous | Measurement |
| Number of loan defaults in a portfolio | Discrete | Count |
| Particle diameter | Continuous | Measurement |

**Note:** In practice, measurements are recorded to a finite number of decimal places. Nevertheless, quantities such as voltage, temperature and diameter are generally modelled as continuous random variables.

## 9. Random Variable as a Function: A Detailed Example

Consider the experiment of rolling two fair dice.

The sample space contains 36 ordered outcomes:

$$
S=\{(i,j):i,j\in\{1,2,3,4,5,6\}\}
$$

Let $X$ be the sum of the numbers appearing on the two dice.

Then,

$$
X(i,j)=i+j
$$

The minimum possible value is

$$
X_{\min}=1+1=2
$$

The maximum possible value is

$$
X_{\max}=6+6=12
$$

Therefore,

$$
X\in\{2,3,4,5,6,7,8,9,10,11,12\}
$$

For example,

$$
X(2,5)=2+5=7
$$

and

$$
X(4,3)=4+3=7
$$

Different sample-space outcomes can produce the same value of a random variable.

## 10. Random Variables in Scientific and Engineering Applications

### 10.1 Nanoscience

Suppose a researcher measures the diameter of nanoparticles from a sample. Let $X$ represent the diameter of a randomly selected particle.

Since diameter is a measurement, $X$ is generally modelled as a continuous random variable.

### 10.2 Semiconductor technology

Suppose a batch contains a fixed number of semiconductor devices. Let $X$ represent the number of devices that fail a specified quality test.

Since $X$ is a count, it is a discrete random variable.

### 10.3 Electronics

Let $X$ represent the output voltage of a circuit under specified operating conditions. Voltage is measured on a continuous scale, so $X$ is generally modelled as a continuous random variable.

### 10.4 Banking and finance

Let $X$ represent the number of missed instalments made by a borrower during a year. This is a discrete random variable.

If $Y$ represents the total outstanding loan amount, it is a measured monetary quantity and is often modelled as a continuous variable for statistical analysis, even though currency is recorded in discrete units.

### 10.5 Data science

In a dataset, a random variable may represent a feature, target or response whose value varies across observations.

Examples include:

- Number of transactions in a day.
- Temperature recorded by a sensor.
- Defect count in a production batch.
- Energy consumption of a device.
- Time taken to complete a process.

## 11. Difference Between an Outcome, an Event and a Random Variable

These terms are related but have different meanings.

| Term | Meaning | Example: rolling a die |
|---|---|---|
| Outcome | A single possible result of an experiment | Obtaining 4 |
| Event | A set of outcomes | Obtaining an even number: $\{2,4,6\}$ |
| Random variable | A function assigning a numerical value to each outcome | $X$ = number appearing on the die |

A random variable can be used to describe events such as

$$
\{X\leq3\}
$$

For a single fair die, this event corresponds to

$$
\{1,2,3\}
$$

and its probability is

$$
P(X\leq3)=\frac{3}{6}=\frac{1}{2}
$$

## 12. Events Defined Through Random Variables

If $X$ is a random variable, statements involving $X$ define events.

Examples include:

- $X=2$
- $X<5$
- $X\geq3$
- $2<X\leq6$

For a fair six-sided die, let $X$ denote the number obtained.

Then:

$$
P(X=4)=\frac{1}{6}
$$

$$
P(X>4)=\frac{2}{6}=\frac{1}{3}
$$

$$
P(X\leq3)=\frac{3}{6}=\frac{1}{2}
$$

The notation $P(X=x)$ means the probability that the random variable takes the value $x$.

## 13. Why Random Variables Are Important

Random variables convert uncertain outcomes into numerical quantities that can be analysed mathematically.

They allow us to:

1. Assign probabilities to numerical values.
2. Construct probability distributions.
3. Calculate expected values and measures of dispersion.
4. Compare different uncertain processes.
5. Build statistical models.
6. Analyse experimental and observational data.
7. Develop machine-learning models that represent uncertainty.

The next lectures develop probability mass functions and probability density functions, which describe how probabilities are distributed across the values of random variables.

## 14. Common Errors to Avoid

1. **Treating an outcome as a random variable:** An outcome is a result; a random variable is a function that assigns a number to each outcome.
2. **Assuming every random variable is discrete:** Random variables can be discrete or continuous.
3. **Confusing count and measurement:** Counts are generally discrete; measurements are generally modelled as continuous.
4. **Assuming different outcomes must have different random-variable values:** Several outcomes can be assigned the same value.
5. **Confusing the value of a random variable with its probability:** $X=2$ describes a value, while $P(X=2)$ describes its probability.
6. **Assuming a continuous random variable has positive probability at every exact value:** For a continuous distribution, the probability at a single exact point is zero.

## 15. Summary

- A random variable is a function from the sample space to the real numbers.
- It assigns a numerical value to each outcome of a random experiment.
- The set of possible values is called its range.
- A discrete random variable takes a finite or countably infinite set of values.
- A continuous random variable takes values over intervals of the real number line.
- Counts are generally represented by discrete random variables, while measurements are generally represented by continuous random variables.
- Random variables form the basis of probability distributions, expectation and statistical modelling.

## 16. Review Questions

1. Define a random variable.
2. Explain the notation $X:S\rightarrow\mathbb{R}$.
3. What is the range of a random variable?
4. Distinguish between a discrete and a continuous random variable.
5. Give four examples of discrete random variables.
6. Give four examples of continuous random variables.
7. Explain the difference between an outcome, an event and a random variable.
8. A coin is tossed twice. Define a random variable representing the number of Heads and list its possible values.
9. Two dice are rolled. Define a random variable representing the sum of the two numbers and state its minimum and maximum values.
10. Why is the diameter of a nanoparticle generally modelled as a continuous random variable?
11. Why is the number of defective devices in a batch a discrete random variable?
12. Explain why different outcomes can have the same value of a random variable.

## 17. Practice Problems

1. A fair coin is tossed three times. Define $X$ as the number of Heads. List the sample space and find the possible values of $X$.
2. A fair die is rolled once. Define $X$ as the number appearing on the upper face. State the range of $X$.
3. Two fair dice are rolled. Define $X$ as the sum of the two numbers. Find the minimum and maximum values of $X$.
4. Classify the following as discrete or continuous random variables:
   - Number of defective semiconductor chips.
   - Temperature of a laboratory sample.
   - Diameter of a nanoparticle.
   - Number of customers visiting a bank.
   - Lifetime of an electronic sensor.
   - Number of loan instalments missed by a borrower.
5. A batch contains five devices. Let $X$ be the number of devices that fail testing. State the possible values of $X$.
6. A sensor records temperature between 20 °C and 80 °C. Explain why the temperature is modelled as a continuous random variable.

## 18. Practical Activity: Constructing Random Variables Using Python

Use Python to simulate repeated coin tosses and construct a random variable representing the number of Heads in each experiment.

```python
import numpy as np

rng = np.random.default_rng(42)

# Number of experiments
n_experiments = 10_000

# Each row represents three independent coin tosses.
# 1 represents Head and 0 represents Tail.
tosses = rng.integers(0, 2, size=(n_experiments, 3))

# Random variable: number of Heads in each experiment
X = np.sum(tosses, axis=1)

print("First 10 experiments:")
print(tosses[:10])

print("\nNumber of Heads in the first 10 experiments:")
print(X[:10])

print("\nPossible values of X:")
print(np.unique(X))

print("\nObserved frequency of each value:")
values, counts = np.unique(X, return_counts=True)

for value, count in zip(values, counts):
    print(f"X = {value}: frequency = {count}")
```

### Tasks

1. Run the program and observe the first ten experiments.
2. Identify the possible values of the random variable $X$.
3. Explain why $X$ cannot take a value greater than 3.
4. Calculate the relative frequency of each possible value.
5. Repeat the simulation with 100,000 experiments and compare the relative frequencies.

### Expected theoretical range

For three coin tosses, the number of Heads can be

$$
X\in\{0,1,2,3\}
$$

The experiment illustrates how a random variable converts each sequence of coin-toss outcomes into a numerical value.

## 19. References

1. Sheldon Ross, *A First Course in Probability*, Pearson.
2. William Feller, *An Introduction to Probability Theory and Its Applications*, Wiley.
3. Jay L. Devore, *Probability and Statistics for Engineering and the Sciences*, Cengage.
4. Morris H. DeGroot and Mark J. Schervish, *Probability and Statistics*, Pearson.

## 20. Syllabus Coverage Checklist

- [x] Meaning and definition of a random variable
- [x] Random variable as a function from sample space to real numbers
- [x] Range or possible values of a random variable
- [x] Discrete random variables
- [x] Continuous random variables
- [x] Examples from probability experiments
- [x] Scientific, engineering and data-science applications
- [x] Events expressed in terms of random variables
