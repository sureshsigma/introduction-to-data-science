# Lecture 6: Classical Probability

**Unit I: Data Science, Probability and Probability Distribution**

## 1. Learning Objectives

After completing this lecture, students will be able to:

- Explain the meaning of probability.
- Describe the classical approach to probability.
- Identify favourable outcomes and total possible outcomes.
- Calculate probabilities for experiments with a finite number of equally likely outcomes.
- Apply the classical probability formula to coin-tossing, dice and card examples.
- Use sample spaces and events to solve elementary probability problems.
- Recognise the assumptions and limitations of classical probability.

## 2. Introduction to Probability

Probability is a mathematical measure of the likelihood that an event will occur. It is used to describe uncertainty in situations where the outcome is not known in advance.

Probability is applied in everyday decisions, scientific investigations, engineering, quality control, finance, medicine and data science.

Examples include:

- The probability of obtaining a Head when a fair coin is tossed.
- The probability of obtaining an even number when a fair die is rolled.
- The probability that a randomly selected component from a production batch is defective.
- The probability that a measured device parameter falls within a specified range.

In the previous lecture, we studied random experiments, outcomes, sample spaces and events. In this lecture, we use these concepts to calculate probabilities.

## 3. Meaning of Probability

The probability of an event is a numerical value that represents how likely the event is to occur.

For an event $A$, its probability is denoted by

$$
P(A)
$$

Probability values lie between 0 and 1, inclusive:

$$
0 \leq P(A) \leq 1
$$

The interpretation is:

- If $P(A)=0$, the event is impossible.
- If $P(A)=1$, the event is certain.
- If $P(A)$ is close to 0, the event is less likely.
- If $P(A)$ is close to 1, the event is more likely.

For example, if the probability of an event is 0.8, the event has a high likelihood under the probability model. This does not mean that it must occur in every five trials or that it will occur exactly 80 times in 100 trials.

### 3.1 Probability as a Number

Probability can be expressed as a fraction, decimal or percentage.

For example,

$$
P(A)=\frac{1}{2}=0.5=50\%
$$

These are three equivalent ways of expressing the same probability.

## 4. Classical Approach to Probability

The **classical approach to probability** is used when a random experiment has a finite number of outcomes and all elementary outcomes are equally likely.

Under these conditions, the probability of an event is the ratio of the number of favourable outcomes to the total number of possible outcomes.

The classical probability formula is

$$
\boxed{
P(A)=\frac{\text{Number of favourable outcomes}}
{\text{Total number of equally likely outcomes}}
}
$$

In set notation,

$$
\boxed{
P(A)=\frac{n(A)}{n(S)}
}
$$

where:

- \(A\) is the event of interest.
- \(S\) is the sample space.
- \(n(A)\) is the number of outcomes belonging to event \(A\).
- \(n(S)\) is the total number of outcomes in the sample space.

**Important condition:** The formula can be used only when the sample space is finite and its elementary outcomes are equally likely. It should not be applied automatically to every random experiment.

## 5. Conditions for Applying Classical Probability

The classical probability formula requires the following conditions:

1. **A well-defined experiment:** The random experiment must be clearly specified.
2. **A finite sample space:** The experiment must have a finite number of possible elementary outcomes.
3. **Equally likely outcomes:** Every elementary outcome in the sample space must have the same probability.
4. **Clearly defined event:** The favourable outcomes must be identifiable.

### Example: Fair Coin

For one toss of a fair coin,

$$
S=\{H,T\}
$$

The two outcomes are equally likely:

$$
P(H)=P(T)=\frac{1}{2}
$$

Therefore, the classical approach is appropriate.

### Example: Biased Coin

If a coin is biased, Head and Tail may not be equally likely. In that case, the classical formula based only on counting the two outcomes cannot be used to conclude that each has probability \(1/2\).

The probabilities must be determined from the available information or an appropriate model.

## 6. Basic Examples of Classical Probability

### 6.1 Probability of Getting a Head

A fair coin is tossed once. Find the probability of obtaining a Head.

**Solution**

The sample space is

$$
S=\{H,T\}
$$

Therefore,

$$
n(S)=2
$$

Let \(A\) be the event of obtaining a Head:

$$
A=\{H\}
$$

Thus,

$$
n(A)=1
$$

Using the classical probability formula,

$$
P(A)=\frac{n(A)}{n(S)}
=\frac{1}{2}
$$

Therefore, the probability of obtaining a Head is

$$
\boxed{P(H)=\frac{1}{2}=0.5}
$$

### 6.2 Probability of Getting an Even Number on a Die

A fair six-sided die is rolled once. Find the probability of obtaining an even number.

**Solution**

The sample space is

$$
S=\{1,2,3,4,5,6\}
$$

Therefore,

$$
n(S)=6
$$

Let \(A\) be the event of obtaining an even number:

$$
A=\{2,4,6\}
$$

Therefore,

$$
n(A)=3
$$

Hence,

$$
P(A)=\frac{3}{6}=\frac{1}{2}
$$

The probability of obtaining an even number is

$$
\boxed{P(A)=\frac{1}{2}}
$$

### 6.3 Probability of Getting a Number Greater Than 4

A fair six-sided die is rolled once. Find the probability of obtaining a number greater than 4.

**Solution**

The sample space is

$$
S=\{1,2,3,4,5,6\}
$$

The favourable outcomes are 5 and 6:

$$
A=\{5,6\}
$$

Therefore,

$$
n(A)=2,\qquad n(S)=6
$$

Thus,

$$
P(A)=\frac{2}{6}=\frac{1}{3}
$$

### 6.4 Probability of Getting Exactly One Head in Two Coin Tosses

A fair coin is tossed twice. Find the probability of obtaining exactly one Head.

**Solution**

The sample space is

$$
S=\{HH,HT,TH,TT\}
$$

Therefore,

$$
n(S)=4
$$

The event of obtaining exactly one Head is

$$
A=\{HT,TH\}
$$

Therefore,

$$
n(A)=2
$$

Hence,

$$
P(A)=\frac{2}{4}=\frac{1}{2}
$$

### 6.5 Probability of Obtaining a Sum of 7 When Two Dice Are Rolled

Two fair six-sided dice are rolled. The ordered pair of results is recorded. Find the probability that the sum of the two numbers is 7.

**Solution**

Each die has six possible outcomes. Therefore, the total number of ordered outcomes is

$$
n(S)=6\times6=36
$$

The favourable ordered pairs are

$$
A=\{(1,6),(2,5),(3,4),(4,3),(5,2),(6,1)\}
$$

Thus,

$$
n(A)=6
$$

Using the classical probability formula,

$$
P(A)=\frac{6}{36}=\frac{1}{6}
$$

Therefore, the probability that the sum is 7 is

$$
\boxed{\frac{1}{6}}
$$

## 7. Probability of an Event and Its Complement

For an event \(A\), the complement \(A^c\) consists of all outcomes in the sample space that do not belong to \(A\).

The event \(A\) and its complement \(A^c\) are mutually exclusive and exhaustive. Therefore,

$$
P(A)+P(A^c)=1
$$

Rearranging,

$$
\boxed{P(A^c)=1-P(A)}
$$

### Example

A fair die is rolled. Find the probability of not obtaining a 6.

Let \(A\) be the event of obtaining a 6.

$$
P(A)=\frac{1}{6}
$$

The probability of not obtaining a 6 is

$$
P(A^c)=1-\frac{1}{6}
$$

Therefore,

$$
\boxed{P(A^c)=\frac{5}{6}}
$$

This method is useful when calculating the probability of an event directly is difficult, but its complement is easier to identify.

## 8. Important Properties of Classical Probability

### 8.1 Probability of an Impossible Event

The probability of an impossible event is zero.

$$
P(\varnothing)=0
$$

For example, obtaining 8 when rolling a standard six-sided die is impossible.

### 8.2 Probability of a Sure Event

The probability of the sample space is one.

$$
P(S)=1
$$

For example, when rolling a standard six-sided die, obtaining a number from 1 to 6 is certain.

### 8.3 Probability Is Non-negative

The probability of any event cannot be negative.

$$
P(A)\geq0
$$

### 8.4 Probability Cannot Exceed One

For every event \(A\),

$$
P(A)\leq1
$$

Combining the two properties gives

$$
0\leq P(A)\leq1
$$

### 8.5 Equally Likely Elementary Outcomes

If a finite sample space has \(n\) equally likely elementary outcomes, the probability of each elementary outcome is

$$
\frac{1}{n}
$$

For example, for a fair six-sided die, the probability of each face is \(1/6\).

## 9. Applications in Science and Engineering

### 9.1 Semiconductor Device Testing

Suppose a simplified testing model classifies a device as either Pass or Fail. If the testing outcomes are assumed to be equally likely for a particular theoretical example, the classical approach can be used to calculate event probabilities.

However, actual pass and fail rates in a manufacturing process are generally not equally likely. The classical formula should not be used by assuming equal likelihood without evidence.

### 9.2 Quality Control

A production batch may contain components classified as conforming or non-conforming. If one component is selected at random from a batch containing a known number of each type, the probability of selecting a particular type can be calculated by counting the corresponding components, provided the selection gives each component an equal chance.

For example, if a batch contains 90 conforming components and 10 non-conforming components, and one component is selected uniformly at random, then

$$
P(\text{Non-conforming})=\frac{10}{100}=0.10
$$

This is a counting-based calculation because every individual component has an equal chance of selection.

### 9.3 Data Science

Classical probability can be used in finite, equally likely selection problems, such as:

- Selecting one record uniformly at random from a finite collection.
- Selecting one item from a set of equally likely alternatives.
- Counting possible outcomes in simple combinatorial experiments.

In real datasets, observations may have different probabilities or may not be equally likely. In such situations, other probability models or empirical methods may be required.

## 10. Limitations of the Classical Approach

The classical approach is useful, but it has limitations:

1. **Equal likelihood is required:** The elementary outcomes must be equally likely.
2. **Finite sample space:** The basic counting formula is designed for a finite sample space.
3. **Not suitable for every real-life situation:** Many practical outcomes do not have equal probabilities.
4. **Requires complete outcome identification:** All possible outcomes must be identified correctly.
5. **May be difficult for complex experiments:** The number of possible outcomes can become very large, making direct counting difficult.

For example, the lifetime of an electronic component is usually modelled using a continuous range of possible values. The simple finite counting formula is not directly applicable to such a continuous sample space.

## 11. Worked Examples

### Example 1: Selecting a Number

One number is selected at random from the integers 1 to 10. Find the probability that the selected number is a multiple of 3.

**Solution**

The sample space is

$$
S=\{1,2,3,4,5,6,7,8,9,10\}
$$

The favourable outcomes are

$$
A=\{3,6,9\}
$$

Therefore,

$$
P(A)=\frac{3}{10}
$$

### Example 2: Selecting a Card

One card is selected at random from a standard deck of 52 playing cards. Find the probability of selecting an Ace.

**Solution**

A standard deck contains 52 cards, of which 4 are Aces.

Therefore,

$$
P(\text{Ace})=\frac{4}{52}=\frac{1}{13}
$$

### Example 3: Selecting a Student

A class contains 12 students from Statistics, 8 from Mathematics and 10 from Physics. One student is selected at random. Find the probability that the selected student is from Mathematics.

**Solution**

The total number of students is

$$
12+8+10=30
$$

The number of favourable outcomes is 8.

Therefore,

$$
P(\text{Mathematics})=\frac{8}{30}=\frac{4}{15}
$$

This assumes every student has an equal chance of being selected.

### Example 4: Complement of an Event

A box contains 5 red balls, 3 blue balls and 2 green balls. One ball is selected at random. Find the probability that the selected ball is not blue.

**Solution**

The total number of balls is

$$
5+3+2=10
$$

The probability of selecting a blue ball is

$$
P(\text{Blue})=\frac{3}{10}
$$

Therefore, using the complement rule,

$$
P(\text{Not Blue})=1-\frac{3}{10}
$$

$$
\boxed{P(\text{Not Blue})=\frac{7}{10}}
$$

## 12. Summary

- Probability measures the likelihood of an event occurring.
- The probability of an event lies between 0 and 1.
- The classical approach applies to finite sample spaces with equally likely elementary outcomes.
- The classical probability formula is \(P(A)=n(A)/n(S)\).
- Favourable outcomes are the outcomes that belong to the event of interest.
- The total number of possible outcomes is the number of elements in the sample space.
- The probability of an impossible event is 0.
- The probability of a sure event is 1.
- The probability of the complement of an event is \(1-P(A)\).
- The classical approach is useful for coin tosses, fair dice and uniform selection from finite collections.
- Equal likelihood must be justified; it should not be assumed for every real-world process.

## 13. Review Questions

### 13.1 Short-Answer Questions

1. Define probability.
2. What is the classical approach to probability?
3. State the classical probability formula.
4. What is meant by a favourable outcome?
5. State the conditions required for applying classical probability.
6. What is the probability of an impossible event?
7. What is the probability of a sure event?
8. State the range of probability values.
9. Write the relationship between the probability of an event and its complement.
10. Why is the classical approach not suitable for every random experiment?

### 13.2 Descriptive Questions

1. Explain the classical approach to probability with suitable examples.
2. Discuss the conditions required for applying the classical probability formula.
3. Explain how probability is calculated for a fair coin and a fair die.
4. Derive the complement rule using the relationship between an event and its complement.
5. Discuss the applications and limitations of classical probability in science and engineering.

### 13.3 Numerical Problems

1. A fair coin is tossed once. Find the probability of obtaining a Tail.
2. A fair die is rolled once. Find the probability of obtaining:
   - An odd number.
   - A number less than 5.
   - A number greater than or equal to 4.
3. Two fair coins are tossed. Find the probability of obtaining:
   - Two Heads.
   - Exactly one Head.
   - At least one Tail.
4. Two fair dice are rolled. Find the probability that their sum is 8.
5. One number is selected at random from 1 to 20. Find the probability that it is a multiple of 4.
6. One card is selected at random from a standard deck of 52 cards. Find the probability of selecting a King.
7. A box contains 6 red, 4 blue and 5 green balls. One ball is selected at random. Find the probability that it is:
   - Red.
   - Blue.
   - Not green.
8. A batch contains 80 working and 20 defective components. One component is selected uniformly at random. Find the probability that it is defective and the probability that it is working.

### 13.4 Practical Activity

**Activity: Experimental Coin Tossing**

1. Toss a fair coin 30 times.
2. Record the number of Heads and Tails.
3. Calculate the theoretical probability of Head using the classical approach.
4. Calculate the experimental relative frequency of Head using the observed data.
5. Compare the theoretical probability with the experimental relative frequency.

The experimental relative frequency is

$$
\text{Relative frequency of Head}
=
\frac{\text{Number of Heads observed}}
{\text{Total number of tosses}}
$$

The observed relative frequency may differ from the theoretical probability, especially when the number of tosses is small. This activity provides an introduction to the distinction between a theoretical probability model and observed data.

## 14. References and Further Reading

1. Ross, S. M. *A First Course in Probability*. Pearson.
2. Walpole, R. E., Myers, R. H., Myers, S. L. and Ye, K. *Probability and Statistics for Engineers and Scientists*. Pearson.
3. OpenStax. *Introductory Statistics*: https://openstax.org/details/books/introductory-statistics

## 15. Syllabus Coverage Checklist

- [x] Classical probability
- [x] Favourable outcomes
- [x] Total possible outcomes
- [x] Classical probability formula
- [x] Applications and limitations of the classical approach
