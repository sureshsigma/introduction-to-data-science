# Lecture 10: Independence and Bayes' Theorem

**Unit I: Data Science, Probability and Probability Distribution**  
**Programme:** B.Sc. Semester IV – Introduction to Data Science, Artificial Intelligence and Machine Learning

---

## 1. Learning Objectives

After studying this lecture, students should be able to:

1. Explain the meaning of independent events.
2. Test whether two events are independent using probability values.
3. Distinguish between independent and mutually exclusive events.
4. Extend the concept of independence to more than two events.
5. State and apply the theorem of total probability.
6. State and apply Bayes' theorem.
7. Interpret prior, likelihood, evidence and posterior probability.
8. Apply Bayes' theorem to scientific, engineering, medical and data-science problems.

## 2. Introduction

In probability, the occurrence of one event may or may not affect the probability of another event.

For example:

- The result of one fair coin toss does not affect the result of a later independent toss.
- A component's failure probability may be related to its manufacturing batch or operating conditions.
- A positive medical test result changes the probability that a person has the condition being tested for.
- A borrower's previous repayment behaviour may provide information about the probability of future default.

This lecture introduces two important ideas:

- **Independence of events:** whether knowing that one event occurred changes the probability of another event.
- **Bayes' theorem:** how to update a probability when new evidence becomes available.

## 3. Independent Events

Two events $A$ and $B$ are said to be independent if the occurrence of one event does not change the probability of occurrence of the other event.

If $P(B)>0$, independence means

$$
P(A\mid B)=P(A)
$$

Similarly, if $P(A)>0$,

$$
P(B\mid A)=P(B)
$$

Using the multiplication rule of probability,

$$
P(A\cap B)=P(B)P(A\mid B)
$$

For independent events, $P(A\mid B)=P(A)$. Therefore,

$$
\boxed{P(A\cap B)=P(A)P(B)}
$$

This is the standard test for independence of two events.

### 3.1 Example: Tossing two coins

Two fair coins are tossed.

Let:

- $A$ = the first coin shows Head.
- $B$ = the second coin shows Head.

The sample space is

$$
S=\{HH,HT,TH,TT\}
$$

Therefore,

$$
P(A)=\frac{2}{4}=\frac{1}{2}
$$

$$
P(B)=\frac{2}{4}=\frac{1}{2}
$$

The event that both coins show Head is

$$
A\cap B=\{HH\}
$$

Thus,

$$
P(A\cap B)=\frac{1}{4}
$$

Now,

$$
P(A)P(B)=\frac{1}{2}\times\frac{1}{2}=\frac{1}{4}
$$

Since

$$
P(A\cap B)=P(A)P(B)
$$

the two events are independent.

## 4. Testing Independence

To test whether two events are independent:

1. Calculate $P(A)$.
2. Calculate $P(B)$.
3. Calculate $P(A\cap B)$.
4. Calculate $P(A)P(B)$.
5. Compare the two values.

If

$$
P(A\cap B)=P(A)P(B)
$$

the events are independent.

If the equality does not hold, the events are dependent.

### 4.1 Numerical example

Suppose

$$
P(A)=0.40,\quad P(B)=0.50
$$

and

$$
P(A\cap B)=0.20
$$

Then,

$$
P(A)P(B)=0.40\times0.50=0.20
$$

Since

$$
P(A\cap B)=P(A)P(B)
$$

events $A$ and $B$ are independent.

### 4.2 Example of dependent events

Suppose

$$
P(A)=0.60,\quad P(B)=0.50
$$

and

$$
P(A\cap B)=0.40
$$

But,

$$
P(A)P(B)=0.60\times0.50=0.30
$$

Since $0.40\ne0.30$, the events are dependent.

## 5. Independent Events and Mutually Exclusive Events

These two concepts must be distinguished carefully.

| Independent events | Mutually exclusive events |
|---|---|
| Occurrence of one event does not change the probability of the other | The two events cannot occur together |
| For two events, $P(A\cap B)=P(A)P(B)$ | $P(A\cap B)=0$ |
| Both events can occur together when their probabilities are positive | Both events cannot occur together |
| Example: Heads on two separate fair coin tosses | Example: obtaining 2 and 5 on the same single die roll |

### Important result

If two events are mutually exclusive and both have positive probabilities, they cannot be independent.

For mutually exclusive events,

$$
P(A\cap B)=0
$$

For independent events,

$$
P(A\cap B)=P(A)P(B)
$$

If both events had positive probabilities, then $P(A)P(B)>0$, which contradicts $P(A\cap B)=0$.

Therefore, mutually exclusive events with positive probabilities are dependent.

## 6. Complement of Independent Events

If $A$ and $B$ are independent, their complements are also independent.

The following relationships hold:

$$
P(A\cap B)=P(A)P(B)
$$

$$
P(A\cap B^c)=P(A)P(B^c)
$$

$$
P(A^c\cap B)=P(A^c)P(B)
$$

$$
P(A^c\cap B^c)=P(A^c)P(B^c)
$$

For example, if two independent components have probabilities of functioning equal to $0.95$ and $0.90$, their probabilities of failure are $0.05$ and $0.10$. Under the independence assumption, the probability that both fail is

$$
0.05\times0.10=0.005
$$

## 7. Independence of More Than Two Events

For three events $A$, $B$ and $C$, mutual independence requires all of the following conditions:

$$
P(A\cap B)=P(A)P(B)
$$

$$
P(B\cap C)=P(B)P(C)
$$

$$
P(C\cap A)=P(C)P(A)
$$

and

$$
P(A\cap B\cap C)=P(A)P(B)P(C)
$$

Checking only the three pairwise conditions establishes pairwise independence, but it does not always establish mutual independence.

For $n$ events to be mutually independent, the product rule must hold for every finite selection of two or more distinct events from the collection.

## 8. Theorem of Total Probability

The theorem of total probability is used when a sample space is divided into mutually exclusive and exhaustive events.

Suppose $B_1,B_2,\ldots,B_n$ are mutually exclusive and exhaustive events, with

$$
P(B_i)>0
$$

for each event. Then, for any event $A$,

$$
\boxed{
P(A)=\sum_{i=1}^{n}P(A\mid B_i)P(B_i)
}
$$

For three events,

$$
\begin{aligned}
P(A)={}&P(A\mid B_1)P(B_1)\\
&+P(A\mid B_2)P(B_2)\\
&+P(A\mid B_3)P(B_3)
\end{aligned}
$$

The theorem calculates the overall probability of $A$ by considering all possible cases $B_i$ that can lead to $A$.

### 8.1 Example: Components from two production lines

A factory has two production lines:

- Line 1 produces 60% of the components.
- Line 2 produces 40% of the components.

Suppose:

- 2% of components from Line 1 are defective.
- 5% of components from Line 2 are defective.

Let:

- $L_1$ = component produced by Line 1.
- $L_2$ = component produced by Line 2.
- $D$ = component is defective.

Given:

$$
P(L_1)=0.60,\qquad P(L_2)=0.40
$$

$$
P(D\mid L_1)=0.02,\qquad P(D\mid L_2)=0.05
$$

The two production lines form mutually exclusive and exhaustive cases. By the theorem of total probability,

$$
\begin{aligned}
P(D)
&=P(D\mid L_1)P(L_1)\\
&\quad+P(D\mid L_2)P(L_2)\\
&=(0.02)(0.60)+(0.05)(0.40)\\
&=0.012+0.020\\
&=0.032
\end{aligned}
$$

Therefore, the overall probability that a randomly selected component is defective is $0.032$, or 3.2%.

## 9. Bayes' Theorem

Bayes' theorem is used to calculate the probability of a possible cause or condition after observing some evidence.

Let $A$ and $B$ be two events, with $P(B)>0$ and $P(A)>0$.

From the conditional probability formula,

$$
P(A\mid B)=\frac{P(A\cap B)}{P(B)}
$$

Using the multiplication rule,

$$
P(A\cap B)=P(B\mid A)P(A)
$$

Substituting,

$$
\boxed{
P(A\mid B)=\frac{P(B\mid A)P(A)}{P(B)}
}
$$

This is Bayes' theorem for two events.

Here:

- $P(A)$ is the **prior probability** of event $A$.
- $P(B\mid A)$ is the **likelihood** of observing evidence $B$ when $A$ is true.
- $P(B)$ is the **evidence** or marginal probability of observing $B$.
- $P(A\mid B)$ is the **posterior probability** of $A$ after observing $B$.

Bayes' theorem updates an initial probability using new evidence.

## 10. Bayes' Theorem Using the Theorem of Total Probability

Suppose $B_1,B_2,\ldots,B_n$ are mutually exclusive and exhaustive events. For an event $A$ with $P(A)>0$, Bayes' theorem gives

$$
\boxed{
P(B_i\mid A)=
\frac{P(A\mid B_i)P(B_i)}
{\sum_{j=1}^{n}P(A\mid B_j)P(B_j)}
}
$$

The denominator is obtained from the theorem of total probability.

For two possible causes, $B_1$ and $B_2$,

$$
P(B_1\mid A)=
\frac{P(A\mid B_1)P(B_1)}
{P(A\mid B_1)P(B_1)+P(A\mid B_2)P(B_2)}
$$

## 11. Worked Example: Identifying the Production Line

Continue with the factory example.

- Line 1 produces 60% of components.
- Line 2 produces 40% of components.
- Defect rate of Line 1 is 2%.
- Defect rate of Line 2 is 5%.

A randomly selected component is found to be defective. Find the probability that it came from Line 2.

We need to calculate

$$
P(L_2\mid D)
$$

By Bayes' theorem,

$$
P(L_2\mid D)=
\frac{P(D\mid L_2)P(L_2)}{P(D)}
$$

From the previous example,

$$
P(D)=0.032
$$

Therefore,

$$
\begin{aligned}
P(L_2\mid D)
&=\frac{0.05\times0.40}{0.032}\\
&=\frac{0.020}{0.032}\\
&=0.625
\end{aligned}
$$

Thus, given that the selected component is defective, the probability that it came from Line 2 is 0.625, or 62.5%.

**Interpretation:** Line 2 produces only 40% of all components, but it has a higher defect rate. Consequently, it accounts for 62.5% of defective components in this example.

## 12. Worked Example: Medical Testing

Suppose a condition affects 1% of a population. A screening test has:

- Sensitivity: 95%, meaning $P(T^+\mid D)=0.95$.
- Specificity: 90%, meaning $P(T^-\mid D^c)=0.90$.

Find the probability that a person has the condition given a positive test result.

Let:

- $D$ = person has the condition.
- $D^c$ = person does not have the condition.
- $T^+$ = test result is positive.

Given:

$$
P(D)=0.01,\qquad P(D^c)=0.99
$$

$$
P(T^+\mid D)=0.95
$$

Specificity is 90%, so the false-positive probability is

$$
P(T^+\mid D^c)=1-0.90=0.10
$$

First calculate the overall probability of a positive test using the theorem of total probability:

$$
\begin{aligned}
P(T^+)
={}&P(T^+\mid D)P(D)\\
&+P(T^+\mid D^c)P(D^c)\\
={}&(0.95)(0.01)+(0.10)(0.99)\\
={}&0.0095+0.099\\
={}&0.1085
\end{aligned}
$$

Now apply Bayes' theorem:

$$
\begin{aligned}
P(D\mid T^+)
&=\frac{P(T^+\mid D)P(D)}{P(T^+)}\\
&=\frac{0.95\times0.01}{0.1085}\\
&\approx0.0876
\end{aligned}
$$

Therefore, the probability that the person has the condition given a positive test result is approximately 0.0876, or 8.76%.

**Interpretation:** A positive test does not necessarily mean that the person has the condition. The result must be interpreted along with the prevalence of the condition and the test's accuracy. This example is illustrative and is not medical advice.

## 13. Applications of Independence and Bayes' Theorem

### 13.1 Semiconductor manufacturing

Independence may be used as an assumption when modelling failures of separate components. Whether the assumption is reasonable depends on common causes such as shared temperature, voltage, material batches or manufacturing conditions.

Bayes' theorem can help update the probability that a component came from a particular production line after its test result is observed.

### 13.2 Medical diagnosis

Bayes' theorem combines prior prevalence with test characteristics to estimate the probability of a condition after a test result.

### 13.3 Banking and credit risk

Let:

- $D$ = borrower defaults.
- $E$ = borrower has a specified observed characteristic.

Bayes' theorem can be used to update the probability of default when evidence is observed:

$$
P(D\mid E)=\frac{P(E\mid D)P(D)}{P(E)}
$$

In practical credit-risk modelling, the quality of the result depends on representative data, appropriate definitions, reliable estimates and the population to which the model is applied.

### 13.4 Machine learning

Bayesian methods use probability distributions to represent uncertainty and update beliefs when data is observed.

In classification, a model may estimate

$$
P(C_k\mid X)
$$

where $C_k$ is a class and $X$ represents the observed features.

Naive Bayes classifiers use Bayes' theorem together with a conditional-independence assumption about features given the class. The assumption simplifies calculation; it does not mean that features are necessarily independent in real datasets.

## 14. Common Errors to Avoid

1. **Confusing independence with mutual exclusivity:** They are different concepts.
2. **Assuming events are independent without checking:** Use the product rule or conditional probability.
3. **Using the wrong conditional probability in Bayes' theorem:** Distinguish $P(A\mid B)$ from $P(B\mid A)$.
4. **Forgetting the prior probability:** Bayes' theorem includes both likelihood and prior.
5. **Ignoring other possible causes:** The denominator must account for all mutually exclusive and exhaustive cases.
6. **Confusing sensitivity with the probability of disease after a positive test:** They are different conditional probabilities.
7. **Assuming pairwise independence implies mutual independence:** This is not generally true.

## 15. Summary

- Two events are independent if the occurrence of one does not change the probability of the other.
- For two independent events,

$$
P(A\cap B)=P(A)P(B)
$$

- Mutually exclusive events with positive probabilities cannot be independent.
- Mutual independence of three or more events requires more than pairwise independence.
- The theorem of total probability calculates an overall probability across mutually exclusive and exhaustive cases.
- Bayes' theorem updates a prior probability using observed evidence:

$$
P(A\mid B)=\frac{P(B\mid A)P(A)}{P(B)}
$$

- Bayes' theorem is widely used in diagnosis, quality control, banking analytics and machine learning.

## 16. Review Questions

1. Define independent events.
2. State the condition for two events to be independent.
3. How can independence be tested using probability values?
4. Distinguish between independent and mutually exclusive events.
5. Can two mutually exclusive events with positive probabilities be independent? Explain.
6. What is the difference between pairwise independence and mutual independence?
7. State the theorem of total probability.
8. State Bayes' theorem and explain its terms.
9. Explain prior probability, likelihood, evidence and posterior probability.
10. Why can a positive medical test result correspond to a relatively low posterior probability?
11. Give one application of Bayes' theorem in semiconductor manufacturing.
12. Explain the conditional-independence assumption used in a Naive Bayes classifier.

## 17. Practice Problems

1. If $P(A)=0.40$, $P(B)=0.30$ and $P(A\cap B)=0.12$, determine whether $A$ and $B$ are independent.
2. If two independent events have probabilities 0.6 and 0.5, find the probability that both occur.
3. Explain why two mutually exclusive events with non-zero probabilities cannot be independent.
4. A factory has two lines. Line 1 produces 70% of the output and has a defect rate of 1%. Line 2 produces 30% of the output and has a defect rate of 4%. Find the overall probability of a defective component.
5. Using the information in Problem 4, find the probability that a defective component came from Line 2.
6. A condition affects 2% of a population. A test has 90% sensitivity and 95% specificity. Calculate the probability of the condition given a positive result.
7. Three events have probabilities $P(A)=0.5$, $P(B)=0.4$ and $P(C)=0.3$. State all the conditions that must be checked to establish their mutual independence.

## 18. Practical Activity: Simulating Independent Events with Python

Simulate two independent fair coin tosses and estimate the probability that both tosses show Head.

```python
import numpy as np

rng = np.random.default_rng(42)

# Simulate two independent coin tosses in each trial
n_trials = 100_000

first_toss = rng.integers(0, 2, size=n_trials)
second_toss = rng.integers(0, 2, size=n_trials)

# Represent Head by 1 and Tail by 0
A = (first_toss == 1)
B = (second_toss == 1)

p_A = np.mean(A)
p_B = np.mean(B)
p_both = np.mean(A & B)

print("Estimated P(A):", p_A)
print("Estimated P(B):", p_B)
print("Estimated P(A intersection B):", p_both)
print("Product P(A) * P(B):", p_A * p_B)
print("Theoretical probability of both Heads:", 0.25)
```

### Tasks

1. Run the program and record the estimated probabilities.
2. Compare the estimated probability of both Heads with 0.25.
3. Compare the estimated value of $P(A\cap B)$ with $P(A)P(B)$.
4. Increase the number of trials to 500,000.
5. Explain why the simulated values may not be exactly equal to the theoretical values.

## 19. Practical Activity: Bayes' Theorem Using Python

Use the production-line example to calculate the probability that a defective component came from Line 2.

```python
# Prior probabilities of production lines
p_line1 = 0.60
p_line2 = 0.40

# Defect probabilities conditional on production line
p_defect_given_line1 = 0.02
p_defect_given_line2 = 0.05

# Total probability of a defective component
p_defect = (
    p_defect_given_line1 * p_line1
    + p_defect_given_line2 * p_line2
)

# Posterior probability using Bayes' theorem
p_line2_given_defect = (
    p_defect_given_line2 * p_line2
    / p_defect
)

print("Overall probability of defect:", p_defect)
print("Probability component came from Line 2 given defect:",
      p_line2_given_defect)
```

**Tasks**

1. Run the program.
2. Verify the total probability of a defect.
3. Verify the posterior probability for Line 2.
4. Change the defect rate of Line 2 to 3% and observe how the posterior probability changes.
5. Explain the role of prior production share and defect rate in the result.

## 20. References

1. Sheldon Ross, *A First Course in Probability*, Pearson.
2. William Feller, *An Introduction to Probability Theory and Its Applications*, Wiley.
3. Jay L. Devore, *Probability and Statistics for Engineering and the Sciences*, Cengage.
4. Morris H. DeGroot and Mark J. Schervish, *Probability and Statistics*, Pearson.

## 21. Syllabus Coverage Checklist

- [x] Independent events and their properties
- [x] Testing independence using probability values
- [x] Independence versus mutual exclusivity
- [x] Pairwise and mutual independence
- [x] Complementary events and independence
- [x] Theorem of total probability
- [x] Bayes' theorem for two events
- [x] General Bayes' theorem for a partition
- [x] Prior, likelihood, evidence and posterior probability
- [x] Numerical applications and Python practical activities
