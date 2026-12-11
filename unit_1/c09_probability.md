# Lecture 9: Conditional Probability

**Unit I: Data Science, Probability and Probability Distribution**  
**Programme:** B.Sc. Semester IV – Introduction to Data Science, Artificial Intelligence and Machine Learning

---

## 1. Learning Objectives

After studying this lecture, students should be able to:

1. Explain the meaning of conditional probability.
2. Calculate the probability of an event when another event is known to have occurred.
3. State and apply the conditional probability formula.
4. Interpret conditional probability using tables, sets and practical examples.
5. Distinguish between unconditional and conditional probability.
6. Identify situations in which conditional probability is useful in science, engineering and data science.

## 2. Introduction

In many experiments, the probability of an event may change when some additional information becomes available.

For example:

- The probability that a manufactured component is defective may change if it is already known to have failed a particular inspection.
- The probability that a student knows Python may change if it is known that the student studies Data Science.
- The probability that a borrower defaults may change when information about previous missed payments is available.

The probability of an event calculated under the condition that another event has occurred is called **conditional probability**.

Conditional probability is an important foundation for Bayes' theorem, statistical inference, machine learning and risk analysis.

## 3. Meaning of Conditional Probability

Let $A$ and $B$ be two events in a sample space $S$.

The conditional probability of event $A$, given that event $B$ has occurred, is written as

$$
P(A\mid B)
$$

It is read as **“the probability of A given B.”**

If $P(B)>0$, the conditional probability is defined as

$$
\boxed{P(A\mid B)=\frac{P(A\cap B)}{P(B)}}
$$

Here:

- $P(A\mid B)$ is the probability of event $A$ when $B$ is known to have occurred.
- $P(A\cap B)$ is the probability that both $A$ and $B$ occur.
- $P(B)$ is the probability of the given event $B$.

The condition $P(B)>0$ is necessary because division by zero is undefined.

### 3.1 Understanding the formula

Once event $B$ is known to have occurred, the relevant sample space is restricted to the outcomes in $B$.

Within this reduced sample space, we count the outcomes that also belong to $A$. These outcomes form $A\cap B$.

Therefore,

$$
P(A\mid B)
=
\frac{\text{Probability of outcomes in both A and B}}
{\text{Probability of outcomes in B}}
$$

Conditional probability can be understood as recalculating probability after restricting attention to the information supplied by event $B$.

## 4. Numerical Example Using a Die

A fair six-sided die is rolled once.

Let:

- $A$ = the event of obtaining an even number.
- $B$ = the event of obtaining a number greater than 3.

The sample space is

$$
S=\{1,2,3,4,5,6\}
$$

The events are

$$
A=\{2,4,6\}
$$

$$
B=\{4,5,6\}
$$

Their intersection is

$$
A\cap B=\{4,6\}
$$

Therefore,

$$
P(B)=\frac{3}{6}
$$

and

$$
P(A\cap B)=\frac{2}{6}
$$

Using the conditional probability formula,

$$
\begin{aligned}
P(A\mid B)
&=\frac{P(A\cap B)}{P(B)}\\
&=\frac{2/6}{3/6}\\
&=\frac{2}{3}
\end{aligned}
$$

Thus, given that the outcome is greater than 3, the probability that it is even is $\frac{2}{3}$.

**Interpretation:** Once we know that the result is greater than 3, the possible outcomes are only $\{4,5,6\}$. Two of these three outcomes are even.

## 5. Conditional Probability Using a Frequency Table

A survey of 100 students records whether they study Statistics and Python.

| | Studies Python | Does not study Python | Total |
|---|---:|---:|---:|
| Studies Statistics | 30 | 20 | 50 |
| Does not study Statistics | 10 | 40 | 50 |
| Total | 40 | 60 | 100 |

Let:

- $A$ = student studies Statistics.
- $B$ = student studies Python.

The number of students who study both subjects is 30. The total number of students who study Python is 40.

The probability that a student studies Statistics, given that the student studies Python, is

$$
\begin{aligned}
P(A\mid B)
&=\frac{P(A\cap B)}{P(B)}\\
&=\frac{30/100}{40/100}\\
&=\frac{30}{40}\\
&=0.75
\end{aligned}
$$

Therefore, 75% of the students who study Python also study Statistics.

### 5.1 Reverse conditional probability

The probability that a student studies Python, given that the student studies Statistics, is

$$
\begin{aligned}
P(B\mid A)
&=\frac{P(A\cap B)}{P(A)}\\
&=\frac{30/100}{50/100}\\
&=\frac{30}{50}\\
&=0.60
\end{aligned}
$$

Thus,

$$
P(A\mid B)=0.75
$$

whereas

$$
P(B\mid A)=0.60
$$

These probabilities are not generally equal.

**Important:** The order of events in conditional probability matters. In general,

$$
P(A\mid B)\ne P(B\mid A)
$$

## 6. Properties of Conditional Probability

For events $A$ and $B$ with $P(B)>0$, conditional probability satisfies the following properties.

### Property 1: Non-negativity

$$
P(A\mid B)\geq 0
$$

### Property 2: Upper bound

$$
P(A\mid B)\leq 1
$$

Therefore,

$$
0\leq P(A\mid B)\leq 1
$$

### Property 3: Certain event

$$
P(S\mid B)=1
$$

### Property 4: Impossible event

$$
P(\varnothing\mid B)=0
$$

### Property 5: Complement

$$
\boxed{P(A^c\mid B)=1-P(A\mid B)}
$$

This follows because, within the restricted sample space $B$, either $A$ occurs or $A^c$ occurs.

## 7. Multiplication Rule of Probability

The conditional probability formula is

$$
P(A\mid B)=\frac{P(A\cap B)}{P(B)}
$$

Multiplying both sides by $P(B)$ gives

$$
\boxed{P(A\cap B)=P(B)P(A\mid B)}
$$

This is the multiplication rule of probability.

Similarly, if $P(A)>0$,

$$
\boxed{P(A\cap B)=P(A)P(B\mid A)}
$$

Therefore,

$$
P(B)P(A\mid B)=P(A)P(B\mid A)
$$

The multiplication rule is useful for finding the probability that two events occur together.

### 7.1 Example: Two-stage quality inspection

Suppose:

- The probability that a component passes the first inspection is $0.90$.
- Given that it passes the first inspection, the probability that it passes the second inspection is $0.95$.

Let:

- $A$ = component passes the first inspection.
- $B$ = component passes the second inspection.

Given:

$$
P(A)=0.90,\qquad P(B\mid A)=0.95
$$

The probability that the component passes both inspections is

$$
\begin{aligned}
P(A\cap B)
&=P(A)P(B\mid A)\\
&=0.90\times0.95\\
&=0.855
\end{aligned}
$$

Thus, the probability that the component passes both inspections is $0.855$.

## 8. Conditional Probability and Independence

Two events $A$ and $B$ are independent if the occurrence of one event does not change the probability of the other event.

For events with positive probabilities, independence means

$$
P(A\mid B)=P(A)
$$

Equivalently,

$$
P(B\mid A)=P(B)
$$

Using the multiplication rule, the condition for independence can also be written as

$$
\boxed{P(A\cap B)=P(A)P(B)}
$$

This relationship will be studied further in the next lecture on independence and Bayes' theorem.

### 8.1 Example

Suppose

$$
P(A)=0.40,\qquad P(B)=0.50
$$

and

$$
P(A\cap B)=0.20
$$

Since

$$
P(A)P(B)=0.40\times0.50=0.20
$$

we have

$$
P(A\cap B)=P(A)P(B)
$$

Therefore, the events are independent.

Also,

$$
P(A\mid B)=\frac{0.20}{0.50}=0.40=P(A)
$$

The occurrence of $B$ does not change the probability of $A$.

## 9. Difference Between Unconditional and Conditional Probability

| Unconditional probability | Conditional probability |
|---|---|
| Probability of an event without additional event information | Probability of an event given that another event has occurred |
| Written as $P(A)$ | Written as $P(A\mid B)$ |
| Uses the original sample space | Restricts attention to the event $B$ |
| Example: probability that a component is defective | Example: probability that a component is defective given that it failed a screening test |

## 10. Applications of Conditional Probability

### 10.1 Semiconductor and electronics testing

Let $A$ be the event that a device has a manufacturing defect and $B$ be the event that it fails an electrical screening test.

The quantity

$$
P(A\mid B)
$$

represents the probability that a device is defective, given that it failed the screening test.

This is useful when evaluating inspection procedures. It is not automatically equal to the probability that a defective device fails the test.

### 10.2 Medical testing

Let $D$ represent the event that a person has a particular condition and $T$ represent the event that a test result is positive.

The probability

$$
P(D\mid T)
$$

is the probability that the person has the condition given a positive test result.

This is different from $P(T\mid D)$, the probability of a positive result among people who have the condition. The distinction is important when interpreting diagnostic tests.

### 10.3 Banking and credit risk

Let:

- $D$ = borrower defaults.
- $M$ = borrower has a history of missed payments.

Then

$$
P(D\mid M)
$$

represents the probability of default among borrowers with a history of missed payments.

This conditional probability can help analysts understand how borrower characteristics and observed behaviour are associated with credit risk. Estimating it reliably requires suitable data and a clearly defined observation period.

### 10.4 Data science

Conditional probability appears in classification, probabilistic prediction and statistical learning.

For example, a classifier may estimate the probability of a class given observed features. In a simplified notation,

$$
P(Y=c\mid X=x)
$$

represents the probability that the target variable $Y$ belongs to class $c$, given the observed feature value or feature vector $X=x$.

## 11. Common Errors to Avoid

1. **Reversing the condition:** $P(A\mid B)$ and $P(B\mid A)$ are generally different.
2. **Using the wrong denominator:** For $P(A\mid B)$, the denominator is $P(B)$.
3. **Ignoring the intersection:** The numerator is $P(A\cap B)$.
4. **Forgetting the condition:** The formula requires $P(B)>0$.
5. **Assuming independence without evidence:** Independence must be established or reasonably justified.
6. **Confusing test sensitivity with the probability of disease after a positive result:** These are different conditional probabilities.

## 12. Summary

- Conditional probability measures the probability of an event when another event is known to have occurred.
- The formula is

$$
P(A\mid B)=\frac{P(A\cap B)}{P(B)},\qquad P(B)>0
$$

- Conditional probability is generally not symmetric: $P(A\mid B)$ need not equal $P(B\mid A)$.
- The multiplication rule is

$$
P(A\cap B)=P(B)P(A\mid B)
$$

- For independent events, $P(A\mid B)=P(A)$ when $P(B)>0$.
- Conditional probability is used in science, engineering, medical testing, banking and machine learning.

## 13. Review Questions

1. Define conditional probability.
2. State the formula for $P(A\mid B)$ and explain each term.
3. Why is the condition $P(B)>0$ required?
4. Explain conditional probability using a sample-space example.
5. State the multiplication rule of probability.
6. Distinguish between $P(A\mid B)$ and $P(B\mid A)$.
7. What is the relationship between conditional probability and independence?
8. Give one example of conditional probability from semiconductor testing.
9. Explain the difference between $P(D\mid T)$ and $P(T\mid D)$ in medical testing.
10. How can conditional probability be used in credit risk analysis?

## 14. Practice Problems

1. Given $P(A\cap B)=0.18$ and $P(B)=0.30$, calculate $P(A\mid B)$.
2. Given $P(A)=0.60$, $P(B)=0.50$ and $P(A\cap B)=0.25$, calculate $P(A\mid B)$ and $P(B\mid A)$.
3. A fair die is rolled once. Let $A$ be the event of obtaining an even number and $B$ the event of obtaining a number greater than 3. Find $P(A\mid B)$.
4. In a class of 120 students, 72 study Mathematics and 48 study Python. Of these, 36 study both. Find the probability that a student studies Mathematics given that the student studies Python.
5. If $P(A)=0.70$ and $P(B\mid A)=0.80$, find $P(A\cap B)$.
6. If $P(A\cap B)=0.24$ and $P(A)=0.40$, find $P(B\mid A)$.
7. If $P(A)=0.35$, $P(B)=0.60$ and $P(A\cap B)=0.21$, check whether $A$ and $B$ are independent.
8. A component passes inspection 1 with probability $0.92$. Given that it passes inspection 1, it passes inspection 2 with probability $0.96$. Find the probability that it passes both inspections.

## 15. Practical Activity: Conditional Probability Using Python

Use a simulated die experiment to estimate conditional probability.

A fair six-sided die is rolled many times.

Let:

- $A$ = obtaining an even number.
- $B$ = obtaining a number greater than 3.

Estimate $P(A\mid B)$ using the simulated observations.

```python
import numpy as np

rng = np.random.default_rng(42)

# Simulate 100,000 rolls of a fair six-sided die
rolls = rng.integers(1, 7, size=100_000)

A = (rolls % 2 == 0)   # Even outcomes: 2, 4, 6
B = (rolls > 3)        # Outcomes: 4, 5, 6

# Count observations in B and in A intersection B
count_B = np.sum(B)
count_A_and_B = np.sum(A & B)

# Estimate conditional probability
p_A_given_B = count_A_and_B / count_B

print("Number of observations in B:", count_B)
print("Number of observations in A and B:", count_A_and_B)
print("Estimated P(A | B):", p_A_given_B)

# Theoretical conditional probability
p_A_given_B_theoretical = (2 / 6) / (3 / 6)

print("Theoretical P(A | B):", p_A_given_B_theoretical)
```

### Tasks

1. Run the program and record the estimated conditional probability.
2. Verify the theoretical result using the possible outcomes in $B$.
3. Increase the number of simulated rolls to 500,000.
4. Compare the estimates for different simulation sizes.
5. Explain why the simulated estimate may not be exactly equal to the theoretical probability.

**Expected theoretical result**

The outcomes in $B$ are $\{4,5,6\}$. The outcomes in both $A$ and $B$ are $\{4,6\}$.

Therefore,

$$
P(A\mid B)=\frac{2/6}{3/6}=\frac{2}{3}
$$

## 16. References

1. Sheldon Ross, *A First Course in Probability*, Pearson.
2. William Feller, *An Introduction to Probability Theory and Its Applications*, Wiley.
3. Jay L. Devore, *Probability and Statistics for Engineering and the Sciences*, Cengage.
4. Morris H. DeGroot and Mark J. Schervish, *Probability and Statistics*, Pearson.

## 17. Syllabus Coverage Checklist

- [x] Meaning and definition of conditional probability
- [x] Conditional probability formula
- [x] Interpretation using sample spaces and frequency tables
- [x] Properties of conditional probability
- [x] Multiplication rule of probability
- [x] Relationship between conditional probability and independence
- [x] Numerical problems and practical applications
