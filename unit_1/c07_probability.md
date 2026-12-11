# Lecture 7: Axiomatic Probability

**Unit I: Data Science, Probability and Probability Distribution**

## 1. Learning Objectives

After completing this lecture, students will be able to:

- Explain the axiomatic approach to probability.
- State the three axioms of probability.
- Interpret probability as a set function defined on events.
- Apply the non-negativity, normalization and additivity axioms.
- Derive important probability properties from the axioms.
- Calculate probabilities of unions of mutually exclusive and non-mutually exclusive events.
- Apply axiomatic probability to scientific, engineering and data-related examples.
- Distinguish the axiomatic approach from the classical approach.

## 2. Introduction

In the previous lecture, we studied the classical approach to probability. It calculates the probability of an event by dividing the number of favourable outcomes by the total number of equally likely outcomes.

However, not every random experiment has equally likely outcomes. For example, the probability that a manufactured component is defective may be different from the probability that it is non-defective. Similarly, the lifetime of an electronic device may be represented by a continuous range of values.

To develop a general mathematical foundation for probability, the Russian mathematician Andrey Kolmogorov introduced an axiomatic framework in 1933. This framework defines probability through a small number of fundamental rules called **axioms**.

The axiomatic approach is more general than the classical approach. It does not require all outcomes to be equally likely.

## 3. Basic Concepts and Notation

Before studying the axioms, recall the following terms:

- **Random experiment:** An activity or process whose outcome is uncertain before it is performed.
- **Sample space:** The set of all possible outcomes, represented by \(S\) or \(\Omega\).
- **Event:** A subset of the sample space.
- **Probability function:** A function that assigns a numerical probability to each event.

If \(A\) is an event, its probability is denoted by

$$
P(A)
$$

The probability function assigns a real number between 0 and 1 to each event in the probability model.

For a finite sample space, events can be represented as subsets of \(S\). For more general sample spaces, probability is defined on a suitable collection of events called a sigma-algebra. A detailed study of sigma-algebras is beyond the scope of this introductory lecture.

## 4. The Three Axioms of Probability

The axiomatic approach is based on three fundamental axioms.

### 4.1 Axiom 1: Non-negativity

The probability of every event is non-negative.

For any event \(A\),

$$
\boxed{P(A)\geq 0}
$$

A probability cannot be negative.

For example, the following values can represent probabilities:

$$
0,\quad 0.25,\quad 0.6,\quad 1
$$

A value such as \(-0.2\) cannot represent a probability.

### 4.2 Axiom 2: Normalization

The probability of the entire sample space is equal to 1.

$$
\boxed{P(S)=1}
$$

This means that some outcome belonging to the sample space must occur whenever the experiment is performed.

For example, when a standard six-sided die is rolled, the result must be one of the numbers 1, 2, 3, 4, 5 or 6. Therefore,

$$
P(S)=P(\{1,2,3,4,5,6\})=1
$$

### 4.3 Axiom 3: Additivity for Mutually Exclusive Events

If \(A_1,A_2,A_3,\ldots\) are mutually exclusive events, then the probability of their union is the sum of their individual probabilities.

For two mutually exclusive events \(A\) and \(B\),

$$
\boxed{P(A\cup B)=P(A)+P(B)}
$$

For a countable collection of pairwise mutually exclusive events,

$$
\boxed{
P\left(\bigcup_{i=1}^{\infty}A_i\right)
=
\sum_{i=1}^{\infty}P(A_i)
}
$$

**Meaning of mutually exclusive:** Two events are mutually exclusive if they cannot occur together. In set notation,

$$
A\cap B=\varnothing
$$

**Example:** In a single roll of a die, let \(A\) be the event of obtaining 1 and \(B\) be the event of obtaining 2. The two events cannot occur in the same roll. Therefore,

$$
P(A\cup B)=P(A)+P(B)
$$

The additivity axiom is applied only to mutually exclusive events. For events that can occur together, the general addition rule must be used.

## 5. Important Properties Derived from the Axioms

The three axioms allow us to derive several important properties of probability.

### 5.1 Probability of the Empty Event

The empty event cannot occur. Its probability is zero.

$$
\boxed{P(\varnothing)=0}
$$

**Derivation**

The sample space \(S\) and the empty event \(\varnothing\) are mutually exclusive, and

$$
S\cup\varnothing=S
$$

Using the additivity axiom,

$$
P(S\cup\varnothing)=P(S)+P(\varnothing)
$$

Since \(S\cup\varnothing=S\),

$$
P(S)=P(S)+P(\varnothing)
$$

Subtracting \(P(S)\) from both sides gives

$$
\boxed{P(\varnothing)=0}
$$

### 5.2 Probability Lies Between 0 and 1

For every event \(A\),

$$
\boxed{0\leq P(A)\leq1}
$$

The lower bound follows from the non-negativity axiom.

To establish the upper bound, note that \(A\) and its complement \(A^c\) are mutually exclusive and

$$
A\cup A^c=S
$$

Therefore,

$$
P(A)+P(A^c)=P(S)=1
$$

Since \(P(A^c)\geq0\),

$$
P(A)\leq1
$$

Combining the bounds gives

$$
0\leq P(A)\leq1
$$

### 5.3 Complement Rule

For any event \(A\),

$$
\boxed{P(A^c)=1-P(A)}
$$

**Derivation**

An event and its complement are mutually exclusive, and together they form the entire sample space:

$$
A\cup A^c=S
$$

Using the additivity axiom,

$$
P(A\cup A^c)=P(A)+P(A^c)
$$

Since \(P(S)=1\),

$$
1=P(A)+P(A^c)
$$

Hence,

$$
\boxed{P(A^c)=1-P(A)}
$$

### 5.4 Addition Rule for Two Events

For any two events \(A\) and \(B\), whether mutually exclusive or not,

$$
\boxed{
P(A\cup B)=P(A)+P(B)-P(A\cap B)
}
$$

The intersection \(A\cap B\) is subtracted because outcomes common to both events are counted twice when \(P(A)\) and \(P(B)\) are added.

**Special case:** If \(A\) and \(B\) are mutually exclusive, then

$$
P(A\cap B)=0
$$

Therefore, the addition rule reduces to

$$
P(A\cup B)=P(A)+P(B)
$$

which is the additivity axiom for two mutually exclusive events.

### 5.5 Monotonicity Property

If event \(A\) is a subset of event \(B\), then

$$
A\subseteq B
$$

and

$$
\boxed{P(A)\leq P(B)}
$$

**Explanation:** Since \(A\subseteq B\), the event \(B\) can be expressed as the union of \(A\) and the part of \(B\) outside \(A\):

$$
B=A\cup(B-A)
$$

These two parts are mutually exclusive. Therefore,

$$
P(B)=P(A)+P(B-A)
$$

By non-negativity, \(P(B-A)\geq0\). Hence,

$$
P(A)\leq P(B)
$$

### 5.6 Probability of the Difference of Two Events

The difference \(A-B\) contains outcomes belonging to \(A\) but not to \(B\).

Since

$$
A=(A-B)\cup(A\cap B)
$$

and the two events on the right are mutually exclusive,

$$
P(A)=P(A-B)+P(A\cap B)
$$

Therefore,

$$
\boxed{P(A-B)=P(A)-P(A\cap B)}
$$

## 6. Axiomatic Probability: Numerical Examples

### Example 1: Probability of the Complement

Suppose the probability that a randomly selected electronic component is defective is 0.04. Find the probability that it is non-defective, assuming the two outcomes are complementary.

**Solution**

Let \(D\) be the event that the component is defective.

Given,

$$
P(D)=0.04
$$

The event that the component is non-defective is \(D^c\).

Using the complement rule,

$$
P(D^c)=1-P(D)
$$

$$
P(D^c)=1-0.04
$$

Therefore,

$$
\boxed{P(D^c)=0.96}
$$

### Example 2: Addition of Mutually Exclusive Events

When a fair die is rolled, find the probability of obtaining either 1 or 6.

**Solution**

Let

$$
A=\{1\},\qquad B=\{6\}
$$

The events are mutually exclusive because a single die roll cannot produce both 1 and 6.

For a fair die,

$$
P(A)=\frac{1}{6},\qquad P(B)=\frac{1}{6}
$$

By additivity,

$$
P(A\cup B)=P(A)+P(B)
$$

$$
=\frac{1}{6}+\frac{1}{6}
$$

Therefore,

$$
\boxed{P(A\cup B)=\frac{1}{3}}
$$

### Example 3: Addition Rule for Non-mutually Exclusive Events

A fair six-sided die is rolled once. Find the probability of obtaining an even number or a number greater than 3.

**Solution**

Let

$$
A=\{2,4,6\}
$$

be the event of obtaining an even number, and

$$
B=\{4,5,6\}
$$

be the event of obtaining a number greater than 3.

Then,

$$
P(A)=\frac{3}{6},\qquad P(B)=\frac{3}{6}
$$

The common outcomes are

$$
A\cap B=\{4,6\}
$$

Therefore,

$$
P(A\cap B)=\frac{2}{6}
$$

Using the general addition rule,

$$
P(A\cup B)=P(A)+P(B)-P(A\cap B)
$$

$$
=\frac{3}{6}+\frac{3}{6}-\frac{2}{6}
$$

Hence,

$$
\boxed{P(A\cup B)=\frac{4}{6}=\frac{2}{3}}
$$

### Example 4: Applying Monotonicity

Suppose \(A\) and \(B\) are events such that \(A\subseteq B\). If

$$
P(A)=0.25
$$

explain why \(P(B)\) cannot be 0.20.

**Solution**

Since \(A\subseteq B\), every outcome belonging to \(A\) also belongs to \(B\).

By the monotonicity property,

$$
P(A)\leq P(B)
$$

Therefore,

$$
0.25\leq P(B)
$$

A value of 0.20 would violate this property. Hence, \(P(B)=0.20\) is not possible.

## 7. Applications in Science, Engineering and Data Science

### 7.1 Semiconductor Manufacturing

Suppose a manufacturing process has a probability of 0.03 of producing a defective device. If every device is classified as either defective or non-defective, then

$$
P(\text{Defective})=0.03
$$

and

$$
P(\text{Non-defective})=1-0.03=0.97
$$

This illustrates the complement rule. The probability value should come from process data or a justified model, not from an assumption that the two outcomes are equally likely.

### 7.2 Quality Control

Suppose a component can fail due to either a surface defect or an electrical defect. If these categories can overlap, the probability of a component having at least one of the two defects is calculated using

$$
P(A\cup B)=P(A)+P(B)-P(A\cap B)
$$

The intersection term is important because a component may have both types of defects.

### 7.3 Data Science

In data analysis, events can represent conditions satisfied by records. For example:

- \(A\): a customer has a savings account.
- \(B\): a customer has a fixed deposit.
- \(A\cup B\): a customer has at least one of the two products.
- \(A\cap B\): a customer has both products.
- \(A^c\): a customer does not have a savings account, relative to the defined customer population.

The probability rules help quantify the proportions of records satisfying these conditions when the underlying probabilities or data counts are available.

## 8. Difference Between Classical and Axiomatic Probability

| Classical approach | Axiomatic approach |
|---|---|
| Based on counting favourable and total outcomes | Based on fundamental probability axioms |
| Requires a finite sample space with equally likely elementary outcomes | Does not require equally likely outcomes |
| Uses \(P(A)=n(A)/n(S)\) under its assumptions | Uses non-negativity, normalization and additivity |
| Useful for fair coins, fair dice and uniform selection | Provides a general mathematical foundation for probability |
| Not directly suitable for many unequal-likelihood or continuous models | Can be used to formulate discrete and continuous probability models |

The classical approach is a special case that is consistent with the axiomatic framework when its assumptions are satisfied.

## 9. Common Errors to Avoid

1. **Assuming all outcomes are equally likely:** Equal likelihood must be justified. It is not guaranteed merely because outcomes are listed in a sample space.
2. **Adding probabilities of overlapping events directly:** For non-mutually exclusive events, subtract the intersection.
3. **Confusing an event with its complement:** The complement includes all outcomes in the sample space that are not in the event.
4. **Allowing probabilities outside the interval from 0 to 1:** A valid probability must satisfy \(0\leq P(A)\leq1\).
5. **Using the mutually exclusive addition rule incorrectly:** The expression \(P(A\cup B)=P(A)+P(B)\) applies only when \(A\cap B=\varnothing\).

## 10. Summary

- Axiomatic probability provides a general mathematical foundation for probability.
- The three axioms are non-negativity, normalization and additivity for mutually exclusive events.
- The probability of every event is non-negative.
- The probability of the sample space is 1.
- The probability of the empty event is 0.
- The probability of any event lies between 0 and 1.
- The complement rule is \(P(A^c)=1-P(A)\).
- For two mutually exclusive events, probabilities can be added directly.
- For any two events, the addition rule is \(P(A\cup B)=P(A)+P(B)-P(A\cap B)\).
- If \(A\subseteq B\), then \(P(A)\leq P(B)\).
- The axiomatic approach does not require equally likely outcomes.
- The classical approach is a special case of the general axiomatic framework.

## 11. Review Questions

### 11.1 Short-Answer Questions

1. What is meant by the axiomatic approach to probability?
2. State the three axioms of probability.
3. Explain the non-negativity axiom.
4. What is the normalization axiom?
5. State the additivity axiom for mutually exclusive events.
6. What is the probability of the empty event?
7. State the complement rule.
8. State the general addition rule for two events.
9. What is the monotonicity property?
10. Does the axiomatic approach require equally likely outcomes? Explain.

### 11.2 Descriptive Questions

1. Explain the three axioms of probability with suitable examples.
2. Derive the result \(P(\varnothing)=0\) using the axioms.
3. Show that the probability of every event lies between 0 and 1.
4. Derive the complement rule.
5. Explain the addition rule for mutually exclusive and non-mutually exclusive events.
6. Derive the monotonicity property.
7. Compare classical and axiomatic approaches to probability.
8. Discuss applications of axiomatic probability in quality control and data science.

### 11.3 Numerical Problems

1. If \(P(A)=0.35\), find \(P(A^c)\).
2. If \(A\) and \(B\) are mutually exclusive events with \(P(A)=0.2\) and \(P(B)=0.5\), find \(P(A\cup B)\).
3. If \(P(A)=0.6\), \(P(B)=0.4\) and \(P(A\cap B)=0.2\), find \(P(A\cup B)\).
4. If \(P(A)=0.45\), \(P(B)=0.35\) and \(P(A\cup B)=0.65\), find \(P(A\cap B)\).
5. If \(A\subseteq B\) and \(P(A)=0.3\), can \(P(B)=0.25\)? Give a reason.
6. A component has a probability of 0.02 of being defective. Find the probability that it is non-defective.
7. In a group of customers, the probability of having a savings account is 0.55, the probability of having a fixed deposit is 0.30, and the probability of having both is 0.15. Find the probability of having at least one of the two products.

### 11.4 Practical Activity

**Activity: Applying Probability Rules to a Small Dataset**

Consider a hypothetical dataset of 100 electronic components:

- 12 components have a surface defect.
- 8 components have an electrical defect.
- 3 components have both defects.

Let \(A\) be the event that a selected component has a surface defect and \(B\) the event that it has an electrical defect. Assume each component is equally likely to be selected.

Calculate:

1. \(P(A)\)
2. \(P(B)\)
3. \(P(A\cap B)\)
4. \(P(A\cup B)\)
5. The probability that a component has neither defect.

**Note:** These figures are illustrative and are provided only for the classroom activity.

## 12. References and Further Reading

1. Ross, S. M. *A First Course in Probability*. Pearson.
2. Walpole, R. E., Myers, R. H., Myers, S. L. and Ye, K. *Probability and Statistics for Engineers and Scientists*. Pearson.
3. Grimmett, G. and Stirzaker, D. *Probability and Random Processes*. Oxford University Press.

## 13. Syllabus Coverage Checklist

- [x] Axiomatic approach to probability
- [x] Non-negativity axiom
- [x] Normalization axiom
- [x] Additivity axiom
- [x] Properties derived from the axioms
- [x] Applications and numerical problems
