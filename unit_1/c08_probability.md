# Lecture 8: Probability Theorems

**Unit I: Data Science, Probability and Probability Distribution**  
**Programme:** B.Sc. Semester IV – Introduction to Data Science, Artificial Intelligence and Machine Learning

---

## 1. Learning Objectives

After studying this lecture, students should be able to:

1. State and explain the important theorems of probability.
2. Apply the addition theorem for two events.
3. Distinguish between mutually exclusive and non-mutually exclusive events.
4. Apply the addition theorem to three mutually exclusive events.
5. Use the complement theorem to calculate probabilities.
6. Solve numerical problems using probability theorems.
7. Interpret probability results in scientific, engineering and data-science contexts.

## 2. Introduction

The axioms of probability provide the basic foundation for assigning probabilities to events. From these axioms, several useful results can be derived. These results are called **probability theorems**.

Probability theorems help us calculate the probability of combined events without listing every possible outcome individually. They are useful in experiments, quality control, reliability analysis, medical testing, banking, machine learning and data science.

In this lecture, we study the complement theorem and addition theorems. Conditional probability and the multiplication rule for dependent events are treated separately in the next lecture on conditional probability.

## 3. Complement Theorem

Let $A$ be an event in a sample space $S$. The complement of $A$, denoted by $A^c$ or $A'$, is the event that $A$ does not occur.

The events $A$ and $A^c$ are mutually exclusive and exhaustive:

- They cannot occur together.
- One of them must occur.

Therefore,

$$
A\cup A^c=S
$$

and

$$
A\cap A^c=\varnothing
$$

By the addition theorem for mutually exclusive events,

$$
P(A\cup A^c)=P(A)+P(A^c)
$$

Since $P(S)=1$,

$$
\boxed{P(A^c)=1-P(A)}
$$

This is called the **complement theorem**.

### 3.1 Example: Quality inspection

Suppose the probability that a manufactured component is defective is $0.04$. Let $D$ denote the event that a component is defective.

Then,

$$
P(D)=0.04
$$

The probability that it is not defective is

$$
P(D^c)=1-P(D)=1-0.04=0.96
$$

Thus, the probability that a randomly selected component is non-defective is $0.96$.

### 3.2 When is the complement theorem useful?

The complement theorem is especially useful when the probability of an event is difficult to calculate directly, but the probability that it does not occur is easier to calculate.

For example, if the probability that a sensor fails during a specified test is $0.02$, then the probability that it does not fail during that test is

$$
1-0.02=0.98
$$

## 4. Addition Theorem of Probability for Two Events

Let $A$ and $B$ be any two events in a sample space $S`.

The event $A\cup B$ occurs when:

- $A$ occurs, or
- $B$ occurs, or
- both $A$ and $B$ occur.

When we add $P(A)$ and $P(B)$, the probability of the common part $A\cap B$ is counted twice. We therefore subtract it once.

The addition theorem is

$$
\boxed{P(A\cup B)=P(A)+P(B)-P(A\cap B)}
$$

This is the **general addition theorem**.

### 4.1 Understanding the formula using regions

A Venn diagram represents events as regions inside the sample-space rectangle.

- $A-B$ represents the part belonging to $A$ but not to $B$.
- $A\cap B$ represents the common part of $A$ and $B$.
- $B-A$ represents the part belonging to $B$ but not to $A$.
- $A\cup B$ includes all three regions.

The intersection is subtracted once because it is included in both $P(A)$ and $P(B)$.

### 4.2 Numerical example

Suppose, for two events $A$ and $B$,

$$
P(A)=0.60,\qquad P(B)=0.50
$$

and

$$
P(A\cap B)=0.30
$$

Find the probability that at least one of the events occurs.

**Solution**

Using the addition theorem,

$$
\begin{aligned}
P(A\cup B)
&=P(A)+P(B)-P(A\cap B)\\
&=0.60+0.50-0.30\\
&=0.80
\end{aligned}
$$

Therefore, the probability that at least one event occurs is $0.80$.

### 4.3 Example: Students studying two subjects

In a group of students, let:

- $A$ = a student studies Statistics.
- $B$ = a student studies Python.

Suppose

$$
P(A)=0.70,\quad P(B)=0.60,\quad P(A\cap B)=0.45
$$

The probability that a randomly selected student studies Statistics or Python or both is

$$
\begin{aligned}
P(A\cup B)
&=0.70+0.60-0.45\\
&=0.85
\end{aligned}
$$

Thus, the required probability is $0.85$.

## 5. Addition Theorem for Mutually Exclusive Events

Two events are mutually exclusive if they cannot occur simultaneously.

For mutually exclusive events,

$$
A\cap B=\varnothing
$$

Therefore,

$$
P(A\cap B)=0
$$

Substituting this into the general addition theorem,

$$
\begin{aligned}
P(A\cup B)
&=P(A)+P(B)-0\\
&=P(A)+P(B)
\end{aligned}
$$

Hence,

$$
\boxed{P(A\cup B)=P(A)+P(B)}
$$

This is the addition theorem for mutually exclusive events.

### 5.1 Example: A single die

A fair six-sided die is rolled once.

Let:

- $A$ = obtaining 2.
- $B$ = obtaining 5.

The events are mutually exclusive because a single roll cannot produce both 2 and 5.

$$
P(A)=\frac{1}{6},\qquad P(B)=\frac{1}{6}
$$

Therefore,

$$
P(A\cup B)=\frac{1}{6}+\frac{1}{6}=\frac{1}{3}
$$

The probability of obtaining either 2 or 5 is $\frac{1}{3}$.

### 5.2 Important distinction

Mutually exclusive events are not the same as independent events.

- **Mutually exclusive:** The events cannot occur together.
- **Independent:** The occurrence of one event does not change the probability of the other.

If two events have positive probabilities and are mutually exclusive, they cannot be independent. Do not use these terms interchangeably.

## 6. Addition Theorem for Three Events

Let $A$, $B$ and $C$ be three events. The probability that at least one of them occurs is

$$
\boxed{
\begin{aligned}
P(A\cup B\cup C)
={}&P(A)+P(B)+P(C)\\
&-P(A\cap B)-P(B\cap C)\\
&-P(C\cap A)+P(A\cap B\cap C)
\end{aligned}
}
$$

This is the addition theorem for three events.

### 6.1 Why is the triple intersection added?

When $P(A)$, $P(B)$ and $P(C)$ are added, outcomes belonging to pairwise intersections are counted more than once. Subtracting the three pairwise intersections corrects some of this overcounting. However, the common region $A\cap B\cap C$ is then removed too many times. It must be added once to obtain the correct result.

This method is an example of the **inclusion-exclusion principle**.

### 6.2 Numerical example

Suppose

$$
\begin{aligned}
P(A)&=0.50, & P(B)&=0.40, & P(C)&=0.30,\\
P(A\cap B)&=0.20, &
P(B\cap C)&=0.10, &
P(C\cap A)&=0.15,\\
P(A\cap B\cap C)&=0.05.
\end{aligned}
$$

Find $P(A\cup B\cup C)$.

**Solution**

$$
\begin{aligned}
P(A\cup B\cup C)
={}&0.50+0.40+0.30\\
&-0.20-0.10-0.15+0.05\\
={}&0.80
\end{aligned}
$$

Therefore,

$$
\boxed{P(A\cup B\cup C)=0.80}
$$

## 7. Addition Theorem for Pairwise Mutually Exclusive Events

If $A_1,A_2,\ldots,A_n$ are pairwise mutually exclusive events, then no two of them can occur together.

Thus,

$$
P(A_i\cap A_j)=0\quad \text{for }i\ne j
$$

For a finite collection of pairwise mutually exclusive events,

$$
\boxed{
P\left(\bigcup_{i=1}^{n}A_i\right)
=\sum_{i=1}^{n}P(A_i)
}
$$

If the events are also exhaustive, their union is the sample space. In that case,

$$
\boxed{\sum_{i=1}^{n}P(A_i)=1}
$$

### Example

A component produced by a machine is classified into exactly one of three mutually exclusive categories: Grade A, Grade B or Grade C. Suppose the probabilities are $0.70$, $0.20$ and $0.10$, respectively.

Since the categories are mutually exclusive and exhaustive,

$$
P(A\cup B\cup C)=0.70+0.20+0.10=1
$$

The probabilities sum to one because every component belongs to exactly one of the three categories.

## 8. Worked Problems

### Problem 1: Finding an intersection probability

Given

$$
P(A)=0.65,\quad P(B)=0.55,\quad P(A\cup B)=0.85
$$

find $P(A\cap B)$.

**Solution**

From the addition theorem,

$$
P(A\cup B)=P(A)+P(B)-P(A\cap B)
$$

Rearranging,

$$
\begin{aligned}
P(A\cap B)
&=P(A)+P(B)-P(A\cup B)\\
&=0.65+0.55-0.85\\
&=0.35
\end{aligned}
$$

### Problem 2: Probability of neither event

Suppose

$$
P(A\cup B)=0.72
$$

Find the probability that neither $A$ nor $B$ occurs.

**Solution**

The event that neither $A$ nor $B$ occurs is the complement of $A\cup B$.

$$
\begin{aligned}
P((A\cup B)^c)
&=1-P(A\cup B)\\
&=1-0.72\\
&=0.28
\end{aligned}
$$

Using De Morgan's law, $(A\cup B)^c=A^c\cap B^c$.

Therefore, the probability that neither event occurs is $0.28$.

### Problem 3: Checking mutual exclusivity

Suppose

$$
P(A)=0.25,\quad P(B)=0.40,\quad P(A\cap B)=0
$$

Are the events mutually exclusive? Find $P(A\cup B)$.

**Solution**

Since $P(A\cap B)=0$, the events have no overlap in probability and are mutually exclusive (up to events of probability zero).

$$
P(A\cup B)=0.25+0.40=0.65
$$

## 9. Applications of Probability Theorems

### 9.1 Scientific experiments

A sample may satisfy one property, another property, or both. The addition theorem helps calculate the probability that at least one property is observed.

### 9.2 Semiconductor and electronic component testing

Suppose $A$ is the event that a tested component fails a voltage test and $B$ is the event that it fails a current test. The probability that it fails at least one test is

$$
P(A\cup B)=P(A)+P(B)-P(A\cap B)
$$

The intersection is important because a component may fail both tests.

### 9.3 Banking and finance

Let $A$ represent a borrower missing a payment and $B$ represent a borrower exceeding a credit-utilisation threshold. The addition theorem can be used to estimate the probability that at least one of these warning conditions occurs, provided the required event probabilities are available and measured consistently.

### 9.4 Data science

In classification, an observation may be assigned to one category or another. For mutually exclusive and exhaustive classes, the class probabilities sum to one. For overlapping events or conditions, the general addition theorem is needed.

## 10. Common Errors to Avoid

1. **Adding probabilities without checking overlap:** Use $P(A)+P(B)$ only when the events are mutually exclusive.
2. **Forgetting the intersection term:** For general events, subtract $P(A\cap B)$ once.
3. **Subtracting the intersection twice:** The correct formula for two events contains one subtraction.
4. **Confusing “or” and “and”:** $A\cup B$ means at least one occurs; $A\cap B$ means both occur.
5. **Confusing mutually exclusive and independent events:** These concepts have different meanings.
6. **Ignoring the probability range:** Every probability must lie between 0 and 1.

## 11. Summary

- The complement theorem is $P(A^c)=1-P(A)$.
- The general addition theorem is $P(A\cup B)=P(A)+P(B)-P(A\cap B)$.
- For mutually exclusive events, $P(A\cup B)=P(A)+P(B)$.
- For three events, use the inclusion-exclusion formula.
- For pairwise mutually exclusive events, the probability of their union is the sum of their probabilities.
- If mutually exclusive events are also exhaustive, their probabilities sum to one.

## 12. Review Questions

1. State and prove the complement theorem.
2. State the general addition theorem for two events.
3. Explain why the intersection probability is subtracted in the addition theorem.
4. Define mutually exclusive events with an example.
5. State the addition theorem for mutually exclusive events.
6. Write the addition theorem for three events.
7. What is the difference between mutually exclusive and independent events?
8. If $P(A)=0.6$, find $P(A^c)$.
9. If $P(A)=0.5$, $P(B)=0.4$ and $P(A\cap B)=0.2$, find $P(A\cup B)$.
10. If three events are mutually exclusive and exhaustive, what is the sum of their probabilities?

## 13. Practice Problems

1. If $P(A)=0.7$, find $P(A^c)$.
2. If $P(A)=0.45$, $P(B)=0.35$ and $P(A\cap B)=0.15$, calculate $P(A\cup B)$.
3. If $P(A)=0.30$, $P(B)=0.25$ and the events are mutually exclusive, find $P(A\cup B)$.
4. If $P(A\cup B)=0.80$, $P(A)=0.55$ and $P(B)=0.45$, find $P(A\cap B)$.
5. If the probability that a component fails test A is $0.08$, find the probability that it passes test A, assuming pass and fail are complementary outcomes.
6. Given $P(A)=0.4$, $P(B)=0.5$, $P(C)=0.3$, $P(A\cap B)=0.2$, $P(B\cap C)=0.1$, $P(C\cap A)=0.1$ and $P(A\cap B\cap C)=0.05$, calculate $P(A\cup B\cup C)$.

## 14. Practical Activity

**Activity: Simulating the union of two events**

Use Python to simulate two events and compare the empirical probability of their union with the theoretical addition theorem.

In this example, a fair six-sided die is rolled. Let $A$ be the event of obtaining an even number and $B$ be the event of obtaining a number greater than 4.

```python
import numpy as np

rng = np.random.default_rng(42)

# Simulate 100,000 rolls of a fair six-sided die
rolls = rng.integers(1, 7, size=100_000)

A = (rolls % 2 == 0)       # 2, 4, 6
B = (rolls > 4)            # 5, 6

p_A = np.mean(A)
p_B = np.mean(B)
p_intersection = np.mean(A & B)
p_union_simulated = np.mean(A | B)

# Theoretical probabilities
p_A_theoretical = 3 / 6
p_B_theoretical = 2 / 6
p_intersection_theoretical = 1 / 6

p_union_theoretical = (
    p_A_theoretical
    + p_B_theoretical
    - p_intersection_theoretical
)

print("Simulated P(A):", p_A)
print("Simulated P(B):", p_B)
print("Simulated P(A intersection B):", p_intersection)
print("Simulated P(A union B):", p_union_simulated)
print("Theoretical P(A union B):", p_union_theoretical)
```

**Tasks**

1. Run the program and record the simulated probabilities.
2. Verify the theoretical values by listing the six possible die outcomes.
3. Identify the outcomes that belong to $A$, $B$ and $A\cap B$.
4. Explain why the simulated result may differ slightly from the theoretical probability.
5. Increase the number of rolls to 500,000 and compare the result.

**Expected theoretical result**

$$
P(A)=\frac{3}{6},\quad
P(B)=\frac{2}{6},\quad
P(A\cap B)=\frac{1}{6}
$$

Therefore,

$$
P(A\cup B)=\frac{3}{6}+\frac{2}{6}-\frac{1}{6}
=\frac{4}{6}=\frac{2}{3}
$$

## 15. References

1. Sheldon Ross, *A First Course in Probability*, Pearson.
2. William Feller, *An Introduction to Probability Theory and Its Applications*, Wiley.
3. Jay L. Devore, *Probability and Statistics for Engineering and the Sciences*, Cengage.
4. Morris H. DeGroot and Mark J. Schervish, *Probability and Statistics*, Pearson.

## 16. Syllabus Coverage Checklist

- [x] Complement of an event and complement theorem
- [x] Addition theorem for two events
- [x] Mutually exclusive events
- [x] Addition theorem for mutually exclusive events
- [x] Addition theorem for three events
- [x] Addition theorem for pairwise mutually exclusive events
- [x] Numerical applications of probability theorems
