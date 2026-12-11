# Chapter 11: Association Rule Mining

## Learning Objectives
After completing this chapter, students should be able to:

- Explain the purpose of association rule mining.
- Represent event and behavioural data as transactions and itemsets.
- Understand antecedent and consequent in an association rule.
- Calculate and interpret support, confidence and lift.
- Identify frequent itemsets.
- Explain the working of the Apriori algorithm.
- Generate and interpret association rules.
- Apply association rule mining to event-occurrence and behavioural
    datasets using Python.
- Recognise the applications and limitations of association rule
    mining.

## 11.1 Introduction to Association Rule Mining
Association Rule Mining is an unsupervised data mining technique used to
discover relationships among events, activities or items that occur
together in a dataset.

In many real-world situations, observations contain several events or
behaviours. For example:

- A user logs in to a mobile application and checks an account
    balance.
- A student accesses lecture notes and attempts an online quiz.
- A machine generates a temperature warning and a vibration warning.
- A banking customer makes a digital payment and later checks the
    transaction history.

When these events are recorded across many observations, association
rule mining can help identify combinations that occur frequently.

An association rule is generally written as:

$$
X \Rightarrow Y
$$

where:

- X is called the antecedent (the condition or event set on the
    left-hand side).
- Y is called the consequent (the event set on the right-hand side).
- X and Y are itemsets.
- X and Y are considered disjoint in a standard association rule.

For example:

$$
\{\text{Late-night login}\}
\Rightarrow
\{\text{Balance enquiry}\}
$$

This rule indicates that late-night logins and balance enquiries are
associated in the observed data. It does not establish that a late-night
login causes a balance enquiry.

Association rule mining is useful when the objective is to discover
patterns rather than predict a predefined target variable.

### Applications
| Domain | Example of an Association to Investigate |
|---|---|
| Digital platforms | App login events and subsequent feature usage |
| Banking | Transaction activities and account-service usage |
| Education | Accessing learning material and attempting assessments |
| Healthcare | Co-occurrence of recorded symptoms or clinical events |
| Manufacturing | Machine alerts that occur together |
| Cybersecurity | Combinations of system events associated with suspicious activity |

The rules discovered by an algorithm are statistical patterns in the
available data. They require domain knowledge and further investigation
before being used for operational decisions.

## 11.2 Transactions and Itemsets
Association rule mining commonly represents data as a collection of
transactions.

A transaction is a group of events or items observed together within a
defined unit of analysis.

The meaning of a transaction depends on the application. It may
represent:

- One user session.
- One student’s activity during a day.
- One machine’s events during a monitoring interval.
- One customer’s activities during a month.
- One patient’s recorded symptoms during a visit.

The unit of analysis must be defined before mining rules. If events are
grouped into sessions, for example, the session boundary determines
which events are considered to have occurred together.

### Example: User activity transactions
Suppose a digital learning platform records the activities of five users
during separate sessions.

| Transaction | Observed activities |
|---|---|
| T1 | Login, View Notes, Attempt Quiz |
| T2 | Login, View Notes |
| T3 | Login, Download Notes, Attempt Quiz |
| T4 | Login, View Notes, Attempt Quiz, Submit Assignment |
| T5 | Login, Download Notes |

Each row represents one transaction. The activities within a transaction
form an itemset.

An item is an individual event or activity, such as Login or
Attempt Quiz.

An itemset is a collection of one or more items. Examples include:

- {Login}
- {View Notes}
- {Login, View Notes}
- {View Notes, Attempt Quiz}
- {Login, View Notes, Attempt Quiz}

A 1-itemset contains one item, a 2-itemset contains two items, and a
3-itemset contains three items.

The order of items in an itemset is not important. Therefore, {Login,
View Notes} and {View Notes, Login} represent the same itemset.

### Important note about event data
Traditional association rule mining treats a transaction as a set of
items. It does not automatically represent the order or time gap between
events.

For example, the itemset {Login, View Notes} tells us that both
activities occurred in the same transaction. It does not tell us which
activity occurred first.

If the order of events is important, sequence mining or time-based event
analysis may be more appropriate.

## 11.3 Association Rules
An association rule expresses a relationship between two disjoint
itemsets.

$$
X \Rightarrow Y
$$

For example:

$$
\{\text{View Notes}\}
\Rightarrow
\{\text{Attempt Quiz}\}
$$

The rule can be interpreted as: transactions containing View Notes are
examined to determine how frequently they also contain Attempt Quiz.

The left-hand side is the antecedent, and the right-hand side is the
consequent.

A rule does not necessarily represent a causal relationship. It
describes a pattern of co-occurrence in the transactions.

### Example
Consider the following five transactions:

| Transaction | Activities |
|---|---|
| T1 | Login, View Notes, Attempt Quiz |
| T2 | Login, View Notes |
| T3 | Login, Download Notes, Attempt Quiz |
| T4 | Login, View Notes, Attempt Quiz, Submit Assignment |
| T5 | Login, Download Notes |

Consider the rule:

$$
\{\text{View Notes}\}
\Rightarrow
\{\text{Attempt Quiz}\}
$$

The antecedent occurs in T1, T2 and T4. The antecedent and consequent
occur together in T1 and T4.

The rule will be evaluated using support, confidence and lift.

## 11.4 Support
Support measures how frequently an itemset occurs in the complete
transaction dataset.

For an itemset X, support is:

$$
\text{Support}(X)
=
\frac{\text{Number of transactions containing }X}
{\text{Total number of transactions}}
$$

For a rule $X \Rightarrow Y$, support is the proportion of transactions
containing both X and Y:

$$
\text{Support}(X \Rightarrow Y)
=
\text{Support}(X \cup Y)
$$

### Worked example
Consider the five user activity transactions.

The itemset {View Notes} occurs in T1, T2 and T4. Therefore:

$$
\text{Support}(\{\text{View Notes}\})
=
\frac{3}{5}
=
0.60
$$

The itemset {View Notes, Attempt Quiz} occurs in T1 and T4. Therefore:

$$
\text{Support}(\{\text{View Notes, Attempt Quiz}\})
=
\frac{2}{5}
=
0.40
$$

Thus, 40% of all transactions contain both activities.

Support is useful for identifying itemsets that occur frequently in the
dataset.

### Minimum support
A minimum support threshold is used to determine which itemsets are
considered frequent.

For example, if the minimum support is 0.40, an itemset must occur in at
least 40% of the transactions to qualify as frequent.

An itemset is called a frequent itemset when its support is greater than
or equal to the selected minimum support threshold.

The threshold depends on the dataset and the purpose of the analysis. A
very high threshold may exclude useful patterns, while a very low
threshold may produce a large number of less useful patterns.

## 11.5 Confidence
Confidence measures how frequently the consequent occurs in transactions
that contain the antecedent.

For the rule $X \Rightarrow Y$:

$$
\text{Confidence}(X \Rightarrow Y)
=
\frac{\text{Support}(X \cup Y)}
{\text{Support}(X)}
$$

Equivalently:

$$
\text{Confidence}(X \Rightarrow Y)
=
P(Y\mid X)
$$

Confidence can be interpreted as the conditional probability of
observing Y in a transaction, given that the transaction contains X.

### Worked example
Consider the rule:

$$
\{\text{View Notes}\}
\Rightarrow
\{\text{Attempt Quiz}\}
$$

From the five transactions:

- View Notes occurs in T1, T2 and T4: 3 transactions.
- Both View Notes and Attempt Quiz occur in T1 and T4: 2 transactions.

Therefore:

$$
\text{Confidence}
=
\frac{2}{3}
=
0.667
$$

The confidence is approximately 66.7%.

Interpretation: Among the transactions containing View Notes,
approximately 66.7% also contain Attempt Quiz.

A high confidence value indicates that the consequent occurs frequently
when the antecedent is present. However, confidence alone does not
establish that the antecedent and consequent have a meaningful
association. The consequent may already be very common in the entire
dataset. Lift helps examine this issue.

### Direction of a rule
Association rules are directional in their interpretation. In general:

$$
\text{Confidence}(X \Rightarrow Y)
\neq
\text{Confidence}(Y \Rightarrow X)
$$

For example, the confidence of View Notes implying Attempt Quiz need not
equal the confidence of Attempt Quiz implying View Notes.

The support of the combined itemset is the same in both directions, but
the antecedent support may differ.

## 11.6 Lift
Lift compares the confidence of a rule with the overall support of its
consequent.

For the rule $X \Rightarrow Y$:

$$
\text{Lift}(X \Rightarrow Y)
=
\frac{\text{Confidence}(X \Rightarrow Y)}
{\text{Support}(Y)}
$$

An equivalent expression is:

$$
\text{Lift}(X \Rightarrow Y)
=
\frac{\text{Support}(X \cup Y)}
{\text{Support}(X)\times\text{Support}(Y)}
$$

Lift helps determine whether the antecedent and consequent occur
together more or less often than would be expected if they were
independent.

### Interpretation of lift
| Lift value | Interpretation |
|---|---|
| Lift greater than 1 | Positive association: the consequent occurs more often with the antecedent than expected under independence. |
| Lift equal to 1 | The antecedent and consequent are independent according to this measure. |
| Lift less than 1 | Negative association: the consequent occurs less often with the antecedent than expected under independence. |

### Worked example
Consider again:

$$
\{\text{View Notes}\}
\Rightarrow
\{\text{Attempt Quiz}\}
$$

The relevant values are:

- Support of {View Notes, Attempt Quiz} = 2/5 = 0.40.
- Support of {View Notes} = 3/5 = 0.60.
- Support of {Attempt Quiz} = 3/5 = 0.60.

Confidence:

$$
\text{Confidence}
=
\frac{0.40}{0.60}
=
0.667
$$

Lift:

$$
\text{Lift}
=
\frac{0.667}{0.60}
\approx 1.11
$$

Interpretation: The two activities occur together slightly more often
than would be expected if their occurrence were independent.

The lift is greater than 1, indicating a positive association. However,
the value is only slightly greater than 1, so the association is not
particularly strong in this example.

### Why are all three measures useful?
| Measure | Main question answered |
|---|---|
| Support | How frequently do the events occur together in all transactions? |
| Confidence | Among transactions containing the antecedent, how frequently does the consequent also occur? |
| Lift | Is the co-occurrence stronger or weaker than expected under independence? |

These measures should be considered together. A rule with high
confidence may have low lift if the consequent is common throughout the
dataset.

## 11.7 Frequent Itemsets
A frequent itemset is an itemset whose support is at least equal to a
specified minimum support threshold.

Suppose the minimum support is 0.40. An itemset must occur in at least
40% of transactions to be classified as frequent.

Using the five user activity transactions:

| Itemset | Number of transactions | Support |
|---|---:|---:|
| {Login} | 5 | 1.00 |
| {View Notes} | 3 | 0.60 |
| {Attempt Quiz} | 3 | 0.60 |
| {Download Notes} | 2 | 0.40 |
| {View Notes, Attempt Quiz} | 2 | 0.40 |
| {Login, View Notes} | 3 | 0.60 |
| {Login, Attempt Quiz} | 3 | 0.60 |

With a minimum support of 0.40, all listed itemsets are frequent.

Frequent itemsets are the foundation for generating association rules.
Rules are then evaluated using confidence and other measures.

### The Apriori principle
The Apriori principle states:

If an itemset is frequent, all of its non-empty subsets must also be
frequent.

Equivalently, if an itemset is infrequent, all of its supersets must
also be infrequent.

For example, if {A, B} is frequent, then {A} and {B} must also be
frequent.

If {A, B} is infrequent, then {A, B, C} cannot be frequent.

This principle helps reduce the number of candidate itemsets that need
to be examined.

## 11.8 Apriori Algorithm
The Apriori algorithm is a classical algorithm for finding frequent
itemsets in transaction data.

It uses the Apriori principle to reduce the search space.

### Main steps
1. Identify all individual items in the transaction dataset.
2. Calculate the support of each individual item.
3. Remove items whose support is below the minimum support threshold.
4. Combine the remaining frequent itemsets to generate larger candidate
    itemsets.
5. Calculate the support of each candidate itemset.
6. Remove candidates that do not satisfy minimum support.
7. Repeat the process until no larger frequent itemsets can be
    generated.

### Simple illustration
Suppose the individual items are A, B, C and D.

First, the algorithm evaluates 1-itemsets:

$$
\{A\},\{B\},\{C\},\{D\}
$$

After applying minimum support, suppose A, B and C remain frequent.

The algorithm then evaluates candidate 2-itemsets:

$$
\{A,B\},\{A,C\},\{B,C\}
$$

Suppose {A,B} and {A,C} are frequent, but {B,C} is not.

The algorithm does not need to generate {A,B,C}, because one of its
subsets, {B,C}, is already known to be infrequent.

This reduces unnecessary calculations.

### Pseudocode

```text
Input:
    Transaction dataset D
    Minimum support threshold minsup

Output:
    Frequent itemsets

1. Find support of all individual items.
2. Retain itemsets satisfying minsup.
3. Set k = 2.
4. Repeat:
       Generate candidate k-itemsets from frequent
       (k-1)-itemsets.
       Remove candidates having an infrequent subset.
       Calculate support of remaining candidates.
       Retain candidates satisfying minsup.
       Set k = k + 1.
   Until no new frequent itemsets are found.
5. Return all frequent itemsets.

## 
```

11.9 Generating Association Rules
After frequent itemsets have been identified, association rules can be
generated from them.

Suppose {A, B, C} is a frequent itemset. Possible rules include:

$$
\{A,B\}\Rightarrow\{C\}
$$

$$
\{A,C\}\Rightarrow\{B\}
$$

$$
\{B,C\}\Rightarrow\{A\}
$$

$$
\{A\}\Rightarrow\{B,C\}
$$

$$
\{B\}\Rightarrow\{A,C\}
$$

$$
\{C\}\Rightarrow\{A,B\}
$$

For each rule, confidence is calculated. Rules that satisfy the minimum
confidence threshold are retained.

Lift can then be used to understand the strength and direction of
association relative to independence.

### Rule generation process
1. Select a frequent itemset containing at least two items.
2. Divide it into an antecedent and a consequent.
3. Calculate confidence for the resulting rule.
4. Retain rules satisfying minimum confidence.
5. Calculate lift and interpret the association.
6. Review the rules for practical relevance.

A rule should not be selected only because it satisfies numerical
thresholds. Its meaning, reliability, sample size and usefulness should
also be considered.

## 11.10 Python Implementation
The following practical uses a small event-occurrence dataset. Each
transaction represents one session on a digital learning platform.
Activities recorded in the same session are treated as a single itemset.

The analysis will:

- Create a transaction dataset.
- Convert transactions into a one-hot encoded table.
- Find frequent itemsets using Apriori.
- Generate association rules.
- Interpret support, confidence and lift.

### Step 1: Install and import libraries
Install the required package if it is not already available:

```bash
pip install pandas mlxtend
```

Import the libraries:

```python
import pandas as pd

from mlxtend.preprocessing import TransactionEncoder
from mlxtend.frequent_patterns import apriori, association_rules
```

### Step 2: Create the event dataset

```python
transactions = [
    ["Login", "View Notes", "Attempt Quiz"],
    ["Login", "View Notes"],
    ["Login", "Download Notes", "Attempt Quiz"],
    ["Login", "View Notes", "Attempt Quiz", "Submit Assignment"],
    ["Login", "Download Notes"],
    ["Login", "View Notes", "Submit Assignment"],
    ["Login", "View Notes", "Attempt Quiz"],
    ["Login", "Download Notes", "Attempt Quiz"],
    ["Login", "View Notes"],
    ["Login", "View Notes", "Attempt Quiz", "Submit Assignment"]
]

for i, transaction in enumerate(transactions, start=1):
    print(f"T{i}: {transaction}")
```

Each list represents one transaction. The activities in a transaction
are treated as having occurred together.

### Step 3: Convert transactions into a one-hot encoded table

```python
Association rule mining algorithms generally require a binary
representation of transactions.

A value of 1 indicates that an event occurred in a transaction, while 0
indicates that it did not occur.

encoder = TransactionEncoder()

encoded_data = encoder.fit(transactions).transform(transactions)

df = pd.DataFrame(
    encoded_data,
    columns=encoder.columns_
)

print(df.astype(int))
```

The resulting table has one row per transaction and one column per
activity.

### Step 4: Find frequent itemsets
Set the minimum support threshold to 0.30.

```python
frequent_itemsets = apriori(
    df,
    min_support=0.30,
    use_colnames=True
)

frequent_itemsets = frequent_itemsets.sort_values(
    by="support",
    ascending=False
)

print(frequent_itemsets)
```

The output contains the itemsets that satisfy the minimum support
threshold.

The support column gives the proportion of transactions containing each
itemset.

### Step 5: Generate association rules
Generate rules using a minimum confidence threshold of 0.50.

```python
rules = association_rules(
    frequent_itemsets,
    metric="confidence",
    min_threshold=0.50
)

rules = rules.sort_values(
    by="lift",
    ascending=False
)

print(
    rules[
        ["antecedents", "consequents",
         "support", "confidence", "lift"]
    ]
)
```

The output includes:

- antecedents: events on the left-hand side of a rule.
- consequents: events on the right-hand side.
- support: proportion of all transactions containing both sides.
- confidence: proportion of antecedent transactions that also contain
    the consequent.
- lift: strength of association relative to independent occurrence.

### Step 6: Examine selected rules
    for _, row in rules.iterrows():
        antecedent = ", ".join(sorted(row["antecedents"]))
        consequent = ", ".join(sorted(row["consequents"]))

        print(f"{antecedent} -> {consequent}")
        print(f"Support: {row['support']:.3f}")
        print(f"Confidence: {row['confidence']:.3f}")
        print(f"Lift: {row['lift']:.3f}")
        print("-" * 40)

The rules can be examined to identify activities that frequently occur
together.

For example, a rule may indicate that sessions containing View Notes
also frequently contain Attempt Quiz.

The exact values should be interpreted from the output generated by the
dataset and selected thresholds.

### Step 7: Filter rules using lift
The following code selects rules with lift greater than 1:

```python
positive_rules = rules[rules["lift"] > 1]

print(
    positive_rules[
        ["antecedents", "consequents",
         "support", "confidence", "lift"]
    ]
)
```

A lift greater than 1 indicates positive association according to the
lift measure. It does not establish causality.

## 11.11 Applications of Association Rule Mining
1. Digital user behaviour

Association rule mining can identify activities that frequently occur in
the same user session.

Examples:

- Login and profile viewing.
- Viewing learning material and attempting quizzes.
- Searching for a product and viewing its details.
- Watching a tutorial and downloading supporting material.

Such patterns can help organisations understand how users interact with
digital platforms.

2. Banking and financial services

Banks can analyse combinations of customer activities and service usage.

Examples:

- Mobile banking login and balance enquiry.
- Fund transfer and transaction-history viewing.
- ATM usage and branch-service usage.
- Certain combinations of account events and service requests.

These associations can support service design and customer-behaviour
analysis. They should not be treated as proof of fraud, default or any
other outcome without appropriate validation.

3. Education

Educational platforms can examine combinations of student activities.

Examples:

- Accessing lecture notes and attempting practice tests.
- Watching recorded lectures and submitting assignments.
- Repeatedly accessing a topic and attempting related assessments.

The discovered patterns may help educators understand learning-platform
usage. They do not by themselves establish that one activity improves
academic performance.

4. Manufacturing and industrial monitoring

Industrial systems record events such as temperature warnings, vibration
alerts and pressure changes.

Association rule mining can identify alerts that frequently occur in the
same monitoring interval.

For example:

$$
\{\text{High Temperature}\}
\Rightarrow
\{\text{Vibration Warning}\}
$$

This rule indicates co-occurrence within the defined observation
intervals. Engineering investigation is required to determine whether
the events share an underlying cause.

5. Healthcare

Healthcare datasets may contain combinations of symptoms, diagnoses,
test observations or recorded clinical events.

Association rules can help identify patterns for further investigation.
Clinical interpretation and appropriate privacy safeguards are
essential. An association rule is not a diagnosis or proof of a medical
relationship.

## 11.12 Limitations and Good Practices
Association rule mining is useful for discovering co-occurrence
patterns, but it has limitations.

### Limitations
1. Association does not imply causation: A rule does not prove that one
    event causes another.
2. Large number of rules: A dataset with many distinct items can
    generate a very large number of candidate rules.
3. Threshold sensitivity: The selected minimum support and confidence
    thresholds affect the rules discovered.
4. Rare but important events: A high minimum support threshold may
    exclude rare events that are operationally important.
5. Common consequents: A rule may have high confidence simply because
    its consequent is common in the dataset.
6. Loss of event order: Basic association rule mining does not
    represent the sequence or timing of events.
7. Data quality: Incorrect event recording, duplicates and inconsistent
    transaction boundaries can produce misleading patterns.
8. Interpretability: A statistically strong rule may not have a useful
    practical interpretation.

### Good practices
- Define the transaction unit carefully.
- Clean and validate event records before analysis.
- Select support and confidence thresholds based on the application.
- Examine support, confidence and lift together.
- Consider the number of transactions supporting a rule.
- Avoid causal interpretations.
- Use domain knowledge to assess whether a rule is meaningful.
- Protect personal and sensitive information when analysing
    behavioural data.
- Use sequence mining when the order of events is important.

## 11.13 Summary
Association Rule Mining is an unsupervised technique used to identify
relationships among items, events or behaviours that occur together in
transactions.

A transaction represents a group of events observed within a defined
unit of analysis. An itemset is a collection of one or more items.

An association rule is expressed as:

$$
X \Rightarrow Y
$$

The three important measures are:

Support

$$
\text{Support}(X \Rightarrow Y)
=
\frac{\text{Number of transactions containing }X\cup Y}
{\text{Total number of transactions}}
$$

Confidence

$$
\text{Confidence}(X \Rightarrow Y)
=
\frac{\text{Support}(X\cup Y)}
{\text{Support}(X)}
$$

Lift

$$
\text{Lift}(X \Rightarrow Y)
=
\frac{\text{Confidence}(X\Rightarrow Y)}
{\text{Support}(Y)}
$$

Frequent itemsets are identified using a minimum support threshold. The
Apriori algorithm uses the Apriori principle to reduce the search space.
Association rules are generated from frequent itemsets and evaluated
using confidence and lift.

Association rule mining is applied in digital platforms, banking,
education, healthcare and manufacturing. The discovered rules describe
patterns of co-occurrence and should not be interpreted as evidence of
causation.

## 11.14 Review Questions
### Short-answer questions
1. What is Association Rule Mining?
2. What is a transaction in association rule mining?
3. Define an item and an itemset.
4. What are the antecedent and consequent of an association rule?
5. Define support.
6. Define confidence.
7. What is lift?
8. What is a frequent itemset?
9. State the Apriori principle.
10. Why does association not imply causation?

### Descriptive questions
1. Explain the role of association rule mining in discovering event and
    behavioural patterns.
2. Explain support, confidence and lift with a suitable numerical
    example.
3. Describe the Apriori algorithm and explain how it reduces candidate
    itemsets.
4. Explain the process of generating association rules from frequent
    itemsets.
5. Discuss the applications and limitations of association rule mining.

### Numerical problems
Problem 1

A dataset contains 100 transactions. Event A occurs in 40 transactions,
Event B occurs in 50 transactions, and both A and B occur together in 30
transactions.

Calculate:

- Support of A.
- Support of B.
- Support of the rule A implies B.
- Confidence of A implies B.
- Lift of A implies B.

Problem 2

In a dataset of 200 user sessions:

- 80 sessions contain Event P.
- 100 sessions contain Event Q.
- 60 sessions contain both P and Q.

Calculate support, confidence and lift for the rule:

$$
P\Rightarrow Q
$$

Interpret the results.

Problem 3

An association rule has confidence 0.80 and the support of its
consequent is 0.50.

Calculate its lift and interpret the result.

### Programming exercises
1. Create a dataset containing at least 10 transactions of student
    learning activities. Apply Apriori to identify frequent itemsets.
2. Create an event dataset containing activities recorded by users of a
    digital platform. Generate association rules and interpret support,
    confidence and lift.
3. Change the minimum support threshold and observe how the number of
    frequent itemsets changes.
4. Change the minimum confidence threshold and observe how the number
    of generated rules changes.
5. Identify rules with lift greater than 1 and explain their meaning.
6. Write a short report describing three interesting rules from your
    dataset. Explain why the rules may be useful and why they should not
    be interpreted as causal relationships.

### Practical Assignment
Title: Discovering Associations in Event and Behavioural Data

Create a transaction dataset representing at least 20 sessions, users or
observation intervals. Each transaction must contain a combination of
events or behaviours.

Your report should include:

1. Description of the dataset and the meaning of one transaction.
2. One-hot encoded transaction table.
3. Frequent itemsets obtained using Apriori.
4. At least five generated association rules, if supported by the data
    and selected thresholds.
5. Support, confidence and lift for the selected rules.
6. Interpretation of the discovered patterns.
7. A discussion of limitations, including why the rules do not
    establish causation.
