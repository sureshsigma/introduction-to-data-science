# Lecture 5: Random Experiments, Outcomes, Sample Space and Events

**Unit I: Data Science, Probability and Probability Distribution**

## 1. Learning Objectives

After completing this lecture, students will be able to:

- Explain the meaning of a random experiment.
- Distinguish between deterministic and random experiments.
- Define an outcome and a sample space.
- Represent sample spaces for simple random experiments.
- Define an event and identify its elements.
- Classify events as simple, compound, sure, impossible, complementary, mutually exclusive and exhaustive.
- Represent events using set notation.
- Perform basic event operations using union, intersection and complement.
- Apply these concepts to scientific, engineering and everyday situations.

## 2. Introduction

Probability is the mathematical study of uncertainty. In many real-life situations, the exact result of an activity cannot be predicted with certainty before it takes place. Examples include tossing a coin, rolling a die, measuring the lifetime of an electronic component selected at random, or observing whether a manufactured device passes a quality test.

To study such situations mathematically, we begin by defining a **random experiment**, identifying its possible **outcomes**, collecting all possible outcomes into a **sample space**, and specifying an **event** of interest.

These concepts form the foundation for the probability topics covered in the following lectures.

## 3. Experiment and Random Experiment

### 3.1 Meaning of an Experiment

An **experiment** is an activity or process carried out to observe a result.

Examples include:

- Tossing a coin.
- Rolling a six-sided die.
- Measuring the resistance of an electronic component.
- Testing whether a semiconductor device functions correctly.
- Selecting one student at random from a class.

### 3.2 Deterministic Experiment

An experiment is called **deterministic** when its outcome is completely determined under the same specified conditions.

For example, pure water freezes at approximately 0 °C under standard atmospheric pressure (1 atm), making this a predictable outcome when the conditions are fixed.

A deterministic process does not involve uncertainty about its result when all relevant conditions are known.

### 3.3 Random Experiment

A **random experiment** is an experiment whose exact outcome cannot be predicted with certainty before it is performed, even though the possible outcomes can be described.

Examples:

1. Tossing a coin and observing whether the result is Head or Tail.
2. Rolling a die and observing the number on its upper face.
3. Selecting one electronic component from a production batch and testing whether it is defective.
4. Measuring the lifetime of a randomly selected LED.
5. Selecting one student at random and recording the student's department.

A random experiment must have a clearly defined set of possible outcomes. The result of one performance is called an outcome.

### 3.4 Characteristics of a Random Experiment

A mathematical random experiment generally has the following characteristics:

- It can be performed or observed under specified conditions.
- Its possible outcomes can be identified in advance.
- The exact outcome of a particular performance is uncertain.
- The experiment can, at least conceptually, be repeated under comparable conditions.
- Each performance produces an outcome from the defined set of possible outcomes.

**Important:** Random does not mean that the result has no pattern or that all outcomes are equally likely. The probabilities of different outcomes may be unequal.

## 4. Outcomes

An **outcome** is a possible result of a random experiment.

### 4.1 Examples of Outcomes

| Random experiment | Possible outcomes |
|---|---|
| Tossing one coin | Head, Tail |
| Rolling one six-sided die | 1, 2, 3, 4, 5, 6 |
| Testing one component | Defective, Non-defective |
| Switching on an LED circuit | Emits light, Does not emit light |
| Selecting one student | The identity or category of the selected student |

For a coin toss, observing Head is one outcome and observing Tail is another outcome.

### 4.2 Elementary or Simple Outcome

An **elementary outcome** is a single individual outcome of a random experiment.

For example, when a die is rolled, the outcome 4 is an elementary outcome. The outcome 4 is different from the event “an even number occurs”, which contains more than one elementary outcome.

### 4.3 Distinguishing an Experiment from an Outcome

- Experiment: Rolling a die.
- Outcome: 5 appears on the upper face.
- Possible outcomes: 1, 2, 3, 4, 5 and 6.

The experiment is the activity; the outcome is the result observed from that activity.

## 5. Sample Space

The **sample space** is the set of all possible outcomes of a random experiment. It is usually represented by the symbol \(S\) or $ \Omega $.

Every outcome of the experiment must belong to the sample space.

### 5.1 Sample Space of a Coin Toss

When one coin is tossed, the possible outcomes are Head (H) and Tail (T).

Therefore, the sample space is

$$
S = \{H,T\}
$$

### 5.2 Sample Space of a Die Roll

When one fair six-sided die is rolled, the possible outcomes are

$$
S = \{1,2,3,4,5,6\}
$$

The sample space contains six elementary outcomes.

### 5.3 Sample Space of Two Coin Tosses

Suppose a coin is tossed twice. Each toss can result in Head (H) or Tail (T).

The possible ordered outcomes are

$$
S = \{HH,HT,TH,TT\}
$$

Here:

- \(HH\): Head on the first toss and Head on the second toss.
- \(HT\): Head on the first toss and Tail on the second toss.
- \(TH\): Tail on the first toss and Head on the second toss.
- \(TT\): Tail on the first toss and Tail on the second toss.

The order matters because \(HT\) and \(TH\) describe different sequences of results.

### 5.4 Sample Space of Two Die Rolls

Suppose a six-sided die is rolled twice and the results are recorded in order.

An outcome can be represented as an ordered pair \((i,j)\), where \(i\) is the result of the first roll and \(j\) is the result of the second roll.

The sample space is

$$
S = \{(i,j)\mid i,j\in\{1,2,3,4,5,6\}\}
$$

The total number of ordered outcomes is

$$
n(S)=6\times6=36
$$

For example, \((2,5)\) means that the first roll gives 2 and the second roll gives 5. The outcomes \((2,5)\) and \((5,2)\) are different because their order is different.

### 5.5 Sample Space for a Component Test

Suppose one component is selected from a production line and tested. If the test records only whether the component is defective, the sample space is

$$
S = \{\text{Defective},\text{Non-defective}\}
$$

The sample space depends on what is recorded. If the test also records the measured resistance, the possible outcomes need a different, more detailed description.

### 5.6 Finite and Infinite Sample Spaces

A sample space is **finite** if it contains a limited number of outcomes.

Example:

$$
S = \{1,2,3,4,5,6\}
$$

A sample space is **infinite** if it contains infinitely many possible outcomes.

For example, if the exact time \(T\) until an LED fails is recorded, a simplified mathematical model may use

$$
S = \{t\in\mathbb{R}\mid t\geq 0\}
$$

This is an infinite sample space because time can take any non-negative real value in the model.

A sample space may be countably infinite or uncountably infinite. The distinction will become useful when studying discrete and continuous random variables.

## 6. Events

An **event** is any collection of outcomes of a random experiment. In set theory, an event is represented as a subset of the sample space.

If \(S\) is the sample space, an event \(A\) satisfies

$$
A\subseteq S
$$

An event occurs when the observed outcome belongs to that event.

### 6.1 Example: Event in a Die Roll

Consider the experiment of rolling one six-sided die.

The sample space is

$$
S = \{1,2,3,4,5,6\}
$$

Let \(A\) be the event of obtaining an even number.

Then,

$$
A = \{2,4,6\}
$$

If the observed result is 4, event \(A\) occurs because \(4\in A\). If the observed result is 5, event \(A\) does not occur because \(5\notin A\).

### 6.2 Example: Event in Two Coin Tosses

For two coin tosses,

$$
S = \{HH,HT,TH,TT\}
$$

Let \(A\) be the event of obtaining exactly one Head.

Then,

$$
A = \{HT,TH\}
$$

The event contains two elementary outcomes.

## 7. Types of Events

Events can be classified according to the number and relationship of their outcomes.

### 7.1 Simple or Elementary Event

An event containing exactly one elementary outcome is called a **simple event**.

For a die roll, the event of obtaining 3 is

$$
A = \{3\}
$$

### 7.2 Compound Event

An event containing more than one elementary outcome is called a **compound event**.

For a die roll, the event of obtaining an odd number is

$$
B = \{1,3,5\}
$$

### 7.3 Sure or Certain Event

An event that always occurs is called a **sure event** or **certain event**. It is equal to the sample space.

$$
A=S
$$

For a six-sided die, the event “obtain a number from 1 to 6” is a sure event.

### 7.4 Impossible Event

An event that cannot occur is called an **impossible event**. It is represented by the empty set.

$$
A=\varnothing
$$

For a standard six-sided die, the event of obtaining 8 is impossible.

### 7.5 Complementary Event

If \(A\) is an event, its complement \(A^c\) consists of all outcomes in the sample space that do not belong to \(A\).

$$
A^c=S-A
$$

For a die roll, let

$$
A=\{2,4,6\}
$$

be the event of obtaining an even number. Its complement is

$$
A^c=\{1,3,5\}
$$

Thus, \(A^c\) is the event of obtaining an odd number.

### 7.6 Mutually Exclusive Events

Two events are **mutually exclusive** if they cannot occur together in the same performance of an experiment. Their intersection is empty.

$$
A\cap B=\varnothing
$$

For a single die roll, let

$$
A=\{1,3,5\}
$$

represent an odd number, and

$$
B=\{2,4,6\}
$$

represent an even number.

No outcome can be both odd and even. Therefore,

$$
A\cap B=\varnothing
$$

### 7.7 Exhaustive Events

A collection of events is **exhaustive** if their union covers the entire sample space. At least one of the events must occur whenever the experiment is performed.

For two events \(A\) and \(B\), they are exhaustive if

$$
A\cup B=S
$$

For a die roll, the event of obtaining an odd number and the event of obtaining an even number are exhaustive because every possible result is either odd or even.

### 7.8 Equally Likely Outcomes

Outcomes are **equally likely** when each outcome has the same probability of occurring.

For an ideal fair coin,

$$
P(H)=P(T)=\frac{1}{2}
$$

For an ideal fair six-sided die,

$$
P(1)=P(2)=\cdots=P(6)=\frac{1}{6}
$$

Equally likely outcomes are an assumption in some probability models. Not all random experiments have equally likely outcomes. For example, the probability that a manufactured component is defective may be much smaller than the probability that it is non-defective.

## 8. Operations on Events

Since events are subsets of a sample space, the set operations studied in the previous lecture can be applied to events.

Consider one roll of a six-sided die:

$$
S=\{1,2,3,4,5,6\}
$$

Let

$$
A=\{2,4,6\}
$$

be the event of obtaining an even number, and

$$
B=\{4,5,6\}
$$

be the event of obtaining a number greater than 3.

### 8.1 Union of Events

The union \(A\cup B\) occurs if event \(A\) occurs, event \(B\) occurs, or both occur.

$$
A\cup B=\{2,4,5,6\}
$$

### 8.2 Intersection of Events

The intersection \(A\cap B\) occurs when both events occur.

$$
A\cap B=\{4,6\}
$$

### 8.3 Difference of Events

The difference \(A-B\) contains outcomes that belong to \(A\) but not to \(B\).

$$
A-B=\{2\}
$$

Similarly,

$$
B-A=\{5\}
$$

### 8.4 Complement of an Event

The complement \(A^c\) contains all outcomes in \(S\) that are not in \(A\).

$$
A^c=S-A=\{1,3,5\}
$$

## 9. Representing Sample Spaces

A sample space can be represented using a list, a table, a tree diagram or set notation. The appropriate representation depends on the experiment.

### 9.1 Listing Outcomes

For a single coin toss:

$$
S=\{H,T\}
$$

For two coin tosses:

$$
S=\{HH,HT,TH,TT\}
$$

Listing is convenient when the number of outcomes is small.

### 9.2 Tree Diagram for Two Coin Tosses

A tree diagram shows the possible sequences of outcomes. Each branch represents a possible result at one stage of the experiment.

```{mermaid}
flowchart TD
    Start([Start]) --> H1[First toss: H]
    Start --> T1[First toss: T]
    H1 --> HH[Second toss: H<br/>Outcome HH]
    H1 --> HT[Second toss: T<br/>Outcome HT]
    T1 --> TH[Second toss: H<br/>Outcome TH]
    T1 --> TT[Second toss: T<br/>Outcome TT]
```

The four terminal branches give the sample space:

$$
S=\{HH,HT,TH,TT\}
$$

### 9.3 Table for Two Dice

For two ordered die rolls, a table can show all possible pairs. The row represents the first die and the column represents the second die.

| First die \ Second die | 1 | 2 | 3 | 4 | 5 | 6 |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | (1,1) | (1,2) | (1,3) | (1,4) | (1,5) | (1,6) |
| 2 | (2,1) | (2,2) | (2,3) | (2,4) | (2,5) | (2,6) |
| 3 | (3,1) | (3,2) | (3,3) | (3,4) | (3,5) | (3,6) |
| 4 | (4,1) | (4,2) | (4,3) | (4,4) | (4,5) | (4,6) |
| 5 | (5,1) | (5,2) | (5,3) | (5,4) | (5,5) | (5,6) |
| 6 | (6,1) | (6,2) | (6,3) | (6,4) | (6,5) | (6,6) |

There are six possible outcomes for the first die and six for the second die. Therefore,

$$
n(S)=6\times6=36
$$

## 10. Applications in Science, Engineering and Data Science

### 10.1 Semiconductor Device Testing

Suppose one semiconductor device is selected at random and tested for functionality. If only pass or fail is recorded, the sample space is

$$
S=\{\text{Pass},\text{Fail}\}
$$

The event “device passes the test” is

$$
A=\{\text{Pass}\}
$$

The event “device fails the test” is the complement

$$
A^c=\{\text{Fail}\}
$$

This simplified model is useful for studying the reliability of devices. More detailed testing may record several characteristics, such as leakage current, threshold voltage or resistance, producing a larger or continuous outcome space.

### 10.2 Quality Control in Manufacturing

A component selected from a production batch may be classified as conforming or non-conforming to a specified quality standard.

$$
S=\{\text{Conforming},\text{Non-conforming}\}
$$

An event can represent the selection of a non-conforming component. Repeated sampling can then be used to study the quality of a production process.

### 10.3 Scientific Measurement

Suppose the lifetime of a randomly selected LED is recorded in hours. A possible outcome is a measured lifetime such as 1,250 hours. If the model allows any non-negative real-valued lifetime, the sample space can be represented as

$$
S=\{t\in\mathbb{R}\mid t\geq0\}
$$

An event such as “the LED lasts at least 1,000 hours” is

$$
A=\{t\in S\mid t\geq1000\}
$$

### 10.4 Data Science and Classification

In a classification problem, a model may predict whether a sample belongs to one of several categories. For a binary classification task, the outcome categories may be

$$
S=\{\text{Positive},\text{Negative}\}
$$

An event can describe the cases predicted as Positive. A more detailed evaluation distinguishes the predicted category from the actual category, which will be studied in the machine learning unit.

## 11. Worked Examples

### Example 1: One Coin Toss

A coin is tossed once. Write the sample space and identify the event of obtaining a Head.

**Solution**

The possible outcomes are Head and Tail.

$$
S=\{H,T\}
$$

The event of obtaining a Head is

$$
A=\{H\}
$$

### Example 2: Two Coin Tosses

A coin is tossed twice. Find the sample space and the event of obtaining exactly one Tail.

**Solution**

The sample space is

$$
S=\{HH,HT,TH,TT\}
$$

Exactly one Tail occurs in the outcomes \(HT\) and \(TH\). Therefore,

$$
A=\{HT,TH\}
$$

### Example 3: One Die Roll

A six-sided die is rolled once. Let \(A\) be the event of obtaining a number greater than 4. Find \(A\) and \(A^c\).

**Solution**

The sample space is

$$
S=\{1,2,3,4,5,6\}
$$

The numbers greater than 4 are 5 and 6. Therefore,

$$
A=\{5,6\}
$$

The complement contains all outcomes in \(S\) that are not in \(A\):

$$
A^c=\{1,2,3,4\}
$$

### Example 4: Two Events in a Die Roll

A die is rolled once. Let

$$
A=\{2,4,6\}
$$

and

$$
B=\{4,5,6\}
$$

Find \(A\cup B\), \(A\cap B\), \(A-B\) and \(A^c\), where the sample space is \(S=\{1,2,3,4,5,6\}\).

**Solution**

Union:

$$
A\cup B=\{2,4,5,6\}
$$

Intersection:

$$
A\cap B=\{4,6\}
$$

Difference:

$$
A-B=\{2\}
$$

Complement:

$$
A^c=\{1,3,5\}
$$

### Example 5: Device Quality Test

A device is selected at random from a production line. The test records whether it passes or fails.

1. Write the sample space.
2. Define the event that the device passes.
3. Write the complement of this event.

**Solution**

The sample space is

$$
S=\{\text{Pass},\text{Fail}\}
$$

Let \(A\) be the event that the device passes:

$$
A=\{\text{Pass}\}
$$

Its complement is

$$
A^c=\{\text{Fail}\}
$$

## 12. Summary

- A random experiment is an activity whose exact outcome is uncertain before it is performed.
- An outcome is one possible result of an experiment.
- The sample space is the set of all possible outcomes and is represented by \(S\) or \(\Omega\).
- A sample space may be finite or infinite.
- An event is a subset of the sample space.
- A simple event contains one outcome; a compound event contains more than one outcome.
- A sure event is the entire sample space, while an impossible event is the empty set.
- The complement of an event contains all outcomes in the sample space that are not in that event.
- Mutually exclusive events cannot occur together.
- Exhaustive events collectively cover the sample space.
- Union, intersection, difference and complement operations can be applied to events.
- Lists, tables and tree diagrams can be used to represent sample spaces.
- These concepts are used in scientific experiments, device testing, quality control and data science.

## 13. Review Questions

### 13.1 Short-Answer Questions

1. Define an experiment.
2. What is a random experiment?
3. Differentiate between a deterministic experiment and a random experiment.
4. Define an outcome with an example.
5. What is a sample space?
6. What is an event?
7. Differentiate between a simple event and a compound event.
8. Define a sure event and an impossible event.
9. What is the complement of an event?
10. Define mutually exclusive events.
11. What are exhaustive events?
12. Are all outcomes of a random experiment equally likely? Explain briefly.

### 13.2 Descriptive Questions

1. Explain the characteristics of a random experiment with suitable examples.
2. Explain outcomes and sample spaces using coin-tossing and die-rolling experiments.
3. Describe finite and infinite sample spaces with examples.
4. Explain the different types of events.
5. Explain union, intersection, difference and complement of events.
6. Describe how a tree diagram can be used to represent the sample space of two coin tosses.
7. Discuss applications of random experiments and events in semiconductor testing and quality control.

### 13.3 Numerical and Set-Based Problems

1. A coin is tossed once. Write the sample space.
2. A coin is tossed twice. Write the sample space and identify the event of obtaining two Heads.
3. A die is rolled once. Write the event of obtaining:
   - An odd number.
   - A number greater than 4.
   - A number less than or equal to 3.
4. For a die roll, let \(A=\{2,4,6\}\) and \(B=\{4,5,6\}\). Find:
   - $ A\cup B$
   - $ A\cap B$
   - $ A-B$
   - $ B-A$
   - $ A^c$ relative to S=\{1,2,3,4,5,6\} 
5. Two dice are rolled and the ordered pair is recorded. How many outcomes are in the sample space?
6. A component is tested and classified as Pass or Fail. Write the sample space and the complementary events.
7. Give one example each of mutually exclusive events and exhaustive events.

### 13.4 Practical Activities

1. Toss a coin 20 times. Record the sequence of outcomes and identify the number of Heads and Tails.
2. Roll a die 30 times. Record the outcomes and classify them as odd or even.
3. Select 10 sample components (or use a prepared classroom dataset) and classify each as Pass or Fail. Define the sample space and relevant events.
4. Draw a tree diagram for three successive coin tosses and list all possible outcomes.

## 14. References and Further Reading

1. Ross, S. M. *A First Course in Probability*. Pearson.
2. Walpole, R. E., Myers, R. H., Myers, S. L. and Ye, K. *Probability and Statistics for Engineers and Scientists*. Pearson.
3. OpenStax. *Introductory Statistics*, sections on probability and events: https://openstax.org/details/books/introductory-statistics

## 15. Syllabus Coverage Checklist

- [x] Random experiments
- [x] Outcomes
- [x] Sample space
- [x] Events
