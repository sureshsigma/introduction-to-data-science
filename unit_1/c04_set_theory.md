# Lecture 4: Set Theory — Fundamentals and Set Operations

**Unit I: Data Science, Probability and Probability Distribution**

## 1. Learning Objectives

After completing this lecture, students will be able to:

- Define a set and identify its elements.
- Represent sets using the roster and set-builder methods.
- Classify sets and explain their important properties.
- Identify subsets, proper subsets and the universal set.
- Determine the number of subsets of a finite set.
- Perform union, intersection, difference and complement operations.
- Interpret set operations using Venn diagrams.
- Apply basic laws of set algebra.
- Use Python to create sets and perform set operations.
- Explain how set theory supports data analysis and probability.

## 2. Introduction to Set Theory

Set theory is a branch of mathematics concerned with collections of distinct objects. Such a collection is called a **set**, and each object in the collection is called an **element** or **member** of the set.

Set theory provides a foundation for several areas of mathematics, statistics, probability and computer science. In data science, it helps describe groups of observations, categories, database records and events.

**Example — Student enrolment:** A university may define one set containing students enrolled in Statistics and another set containing students enrolled in Mathematics. Set operations can identify students enrolled in both subjects, in either subject, or in Statistics but not Mathematics.

In probability, the possible outcomes of a random experiment form a sample space, and events are represented as subsets of that sample space. The set operations introduced in this lecture will therefore be used again when studying probability.

## 3. Meaning and Definition of a Set

A **set** is a well-defined collection of distinct objects.

The objects in a set are called its elements. Sets are generally represented by capital letters such as \(A\), \(B\), \(C\) and \(U\). Elements are enclosed in curly brackets.

For example,

$$
A = \{1,2,3,4,5\}
$$

The set \(A\) contains five elements: 1, 2, 3, 4 and 5.

### 3.1 Membership of an Element

The symbol \(\in\) means “belongs to” or “is an element of”. The symbol \(\notin\) means “does not belong to”.

Consider

$$
A = \{2,4,6,8,10\}
$$

Since 4 belongs to \(A\),

$$
4 \in A
$$

Since 5 does not belong to \(A\),

$$
5 \notin A
$$

These symbols describe whether a particular object is an element of a set.

### 3.2 Important Properties of Sets

1. **Well-defined:** It must be possible to decide whether a particular object belongs to the set.
2. **Distinct elements:** Repeated occurrences of an element do not create additional elements.
3. **Order is not important:** Changing the order of elements does not change the set.

For example,

$$
\{1,2,3\} = \{3,2,1\}
$$

Also,

$$
\{1,2,2,3,3\} = \{1,2,3\}
$$

A set records whether an element is present; it does not record how many times that element was repeated in the original list.

## 4. Representation of Sets

A set can be represented in different ways. Two commonly used methods are the **roster method** and the **set-builder method**.

### 4.1 Roster or Tabular Method

In the roster method, all the elements of a set are listed inside curly brackets.

Examples:

The set of the first five natural numbers is

$$
A = \{1,2,3,4,5\}
$$

The set of vowels in the English alphabet is

$$
V = \{a,e,i,o,u\}
$$

For a finite set, all its elements can be listed. For an infinite set, a pattern and ellipsis may be used. For example,

$$
N = \{1,2,3,4,\ldots\}
$$

### 4.2 Set-Builder Method

In the set-builder method, a set is described by a property or condition satisfied by its elements.

For example, the set of even natural numbers less than 12 can be written as

$$
A = \{x \in \mathbb{N} \mid x \text{ is even and } x < 12\}
$$

where \(\mathbb{N}=\{1,2,3,\ldots\}\) in this example.

The same set in roster form is

$$
A = \{2,4,6,8,10\}
$$

The symbol \(\mid\) is read as “such that”. A colon is also sometimes used in place of this symbol.

### 4.3 Comparison of the Two Methods

| Method | Description | Example |
|---|---|---|
| Roster method | Lists the elements of the set | \(A=\{2,4,6,8,10\}\) |
| Set-builder method | Describes the property satisfied by the elements | \(A=\{x\in\mathbb{N}\mid x\text{ is even and }x<12\}\) |

The roster method is convenient when the elements can be listed easily. The set-builder method is useful when a set is defined by a rule or condition.

## 5. Types of Sets

Sets can be classified according to the number and nature of their elements.

### 5.1 Empty Set or Null Set

A set containing no elements is called an **empty set** or **null set**. It is represented by \(\varnothing\) or \(\{\}\).

Example: If the natural numbers are defined as \(\mathbb{N}=\{1,2,3,\ldots\}\), then the set of natural numbers less than 1 is

$$
A = \{x\in\mathbb{N}\mid x<1\} = \varnothing
$$

The empty set contains zero elements.

### 5.2 Singleton Set

A set containing exactly one element is called a **singleton set**.

Example:

$$
A = \{7\}
$$

### 5.3 Finite Set

A set containing a limited number of elements is called a **finite set**.

Example:

$$
A = \{2,4,6,8\}
$$

This set contains four elements.

### 5.4 Infinite Set

A set containing infinitely many elements is called an **infinite set**.

Example:

$$
\mathbb{N} = \{1,2,3,4,\ldots\}
$$

The natural numbers continue without an end.

### 5.5 Equal Sets

Two sets are equal if and only if they contain exactly the same elements. The order in which the elements are written does not matter.

For example,

$$
A = \{1,2,3\}, \qquad B = \{3,2,1\}
$$

Therefore,

$$
A = B
$$

### 5.6 Equivalent Sets

Two finite sets are called **equivalent sets** if they contain the same number of elements, even if their elements are different.

For example,

$$
A = \{a,b,c\}, \qquad B = \{1,2,3\}
$$

Both sets contain three elements. Hence, they are equivalent sets.

### 5.7 Disjoint Sets

Two sets are called **disjoint sets** if they have no common elements. Their intersection is the empty set.

For example,

$$
A = \{1,2,3\}, \qquad B = \{4,5,6\}
$$

Then,

$$
A \cap B = \varnothing
$$

### 5.8 Overlapping Sets

Two sets are called **overlapping sets** if they have at least one common element.

For example,

$$
A = \{1,2,3,4\}, \qquad B = \{3,4,5,6\}
$$

The common elements are 3 and 4. Therefore,

$$
A \cap B = \{3,4\}
$$

## 6. Subsets

A set \(A\) is called a **subset** of set \(B\) if every element of \(A\) is also an element of \(B\).

The notation is

$$
A \subseteq B
$$

Example:

$$
A = \{1,2\}, \qquad B = \{1,2,3,4\}
$$

Every element of \(A\) is present in \(B\). Therefore,

$$
A \subseteq B
$$

### 6.1 Proper Subset

A set \(A\) is a **proper subset** of \(B\) if every element of \(A\) belongs to \(B\), but \(A\) is not equal to \(B\).

The notation used here is

$$
A \subset B
$$

For example,

$$
\{1,2\} \subset \{1,2,3\}
$$

**Notation note:** Some textbooks use \(\subset\) for a subset that may be equal, while others use it for a proper subset. In this lecture, \(\subseteq\) means “subset, possibly equal” and \(\subset\) means “proper subset”.

### 6.2 Every Set Is a Subset of Itself

For every set \(A\),

$$
A \subseteq A
$$

A set is therefore always a subset of itself, but it is not a proper subset of itself.

### 6.3 Empty Set as a Subset

The empty set is a subset of every set:

$$
\varnothing \subseteq A
$$

for every set \(A\).

### 6.4 Number of Subsets of a Finite Set

If a finite set contains \(n\) distinct elements, then the total number of its subsets is

$$
\boxed{2^n}
$$

**Reason:** For each element, there are two independent choices when forming a subset: include the element or do not include it. With \(n\) elements, the total number of possible selections is \(2\times2\times\cdots\times2=2^n\).

**Worked example**

Let

$$
A = \{a,b,c\}
$$

Here, \(n=3\). Therefore, the total number of subsets is

$$
2^3 = 8
$$

The eight subsets are

$$
\begin{aligned}
&\varnothing,\ \{a\},\ \{b\},\ \{c\},\\
&\{a,b\},\ \{a,c\},\ \{b,c\},\ \{a,b,c\}
\end{aligned}
$$

Thus, a set containing three distinct elements has eight subsets. These include the empty set and the set itself.

## 7. Universal Set

A **universal set** is the set containing all the elements under consideration in a particular problem. It is usually represented by \(U\).

Example: If the problem considers only the natural numbers from 1 to 10, the universal set may be defined as

$$
U = \{1,2,3,4,5,6,7,8,9,10\}
$$

If

$$
A = \{2,4,6,8,10\}
$$

then \(A\) contains the even numbers in \(U\).

The universal set depends on the context of the problem. It is not necessarily the set of all objects that exist. The universal set must be specified when determining the complement of a set.

## 8. Set Operations

Set operations combine or compare sets to form new sets. The four basic operations are **union, intersection, difference and complement**.

Unless stated otherwise, consider the following sets for the examples in this section:

$$
A = \{1,2,3,4\}
$$

$$
B = \{3,4,5,6\}
$$

### 8.1 Union of Sets

The **union** of two sets \(A\) and \(B\) is the set containing all elements that belong to \(A\), to \(B\), or to both.

It is represented by the symbol \(\cup\).

In set-builder notation,

$$
A \cup B = \{x \mid x\in A \text{ or } x\in B\}
$$

For the given sets,

$$
A \cup B = \{1,2,3,4,5,6\}
$$

The common elements 3 and 4 are included only once because a set contains distinct elements.

**Real-life example:** Let \(A\) be the set of students enrolled in Statistics and \(B\) be the set of students enrolled in Mathematics. The union represents students enrolled in Statistics or Mathematics or both.

### 8.2 Intersection of Sets

The **intersection** of two sets is the set containing only the elements common to both sets.

It is represented by the symbol \(\cap\).

In set-builder notation,

$$
A \cap B = \{x \mid x\in A \text{ and } x\in B\}
$$

For the given sets,

$$
A \cap B = \{3,4\}
$$

**Real-life example:** The intersection of the set of Statistics students and the set of Mathematics students represents students enrolled in both subjects.

### 8.3 Difference of Sets

The **difference** of set \(A\) and set \(B\), written \(A-B\) or \(A\setminus B\), contains the elements that belong to \(A\) but do not belong to \(B\).

In set-builder notation,

$$
A-B = \{x\mid x\in A \text{ and } x\notin B\}
$$

For the given sets,

$$
A-B = \{1,2\}
$$

Similarly,

$$
B-A = \{5,6\}
$$

**Important:** Set difference is not commutative. In general,

$$
A-B \ne B-A
$$

The order of the sets matters.

### 8.4 Complement of a Set

The **complement** of a set \(A\) contains all elements of the universal set \(U\) that do not belong to \(A\).

It is represented by \(A^c\). Some textbooks also use \(A'\).

In set-builder notation,

$$
A^c = \{x\in U\mid x\notin A\}
$$

**Example**

Let the universal set be

$$
U = \{1,2,3,4,5,6,7,8\}
$$

and let

$$
A = \{2,4,6,8\}
$$

The elements of \(U\) that do not belong to \(A\) are 1, 3, 5 and 7. Therefore,

$$
\boxed{A^c = \{1,3,5,7\}}
$$

**Important:** The complement can be determined only after the universal set has been specified. In this example, the complement is calculated relative to \(U=\{1,2,3,4,5,6,7,8\}\). If the universal set changes, the complement may also change.

## 9. Venn Diagrams

A **Venn diagram** is a graphical representation of sets using closed curves, usually circles, inside a rectangle representing the universal set.

For two sets, the rectangle represents \(U\), while the two circles represent \(A\) and \(B\). The overlapping region represents elements common to both sets.

Venn diagrams help us understand set relationships and operations visually.

### 9.1 Union in a Venn Diagram

The union \(A\cup B\) includes the entire region of circle \(A\) and the entire region of circle \(B\), including their overlap.

### 9.2 Intersection in a Venn Diagram

The intersection \(A\cap B\) includes only the overlapping region shared by circles \(A\) and \(B\).

### 9.3 Difference in a Venn Diagram

The difference \(A-B\) includes the part of circle \(A\) that lies outside circle \(B\). Similarly, \(B-A\) includes the part of circle \(B\) outside circle \(A\).

### 9.4 Complement in a Venn Diagram

The complement of set $A$, represented by $A^c$, includes all the region inside the rectangle representing the universal set $U$ but outside circle $A$.

**How to read a Venn diagram:** First, identify the rectangle as the universal set $U$. Then, identify each circle as a set. Finally, shade or select only the region described by the required set operation. For example:

- For the intersection $A\cap B$, select only the overlapping region common to both circles.
- For the complement $A^c$, select the entire region inside the rectangle $U$ but outside circle $A$.


## 10. Laws of Set Algebra

Set operations follow several important algebraic laws. These laws help simplify set expressions and are also useful in probability.

Let \(A\), \(B\) and \(C\) be subsets of a universal set \(U\).

### 10.1 Commutative Laws

The order of sets does not affect union or intersection.

**Union:**

$$
A\cup B = B\cup A
$$

**Intersection:**

$$
A\cap B = B\cap A
$$

### 10.2 Associative Laws

The grouping of sets does not affect union or intersection.

**Union:**

$$
(A\cup B)\cup C = A\cup(B\cup C)
$$

**Intersection:**

$$
(A\cap B)\cap C = A\cap(B\cap C)
$$

### 10.3 Distributive Laws

Intersection distributes over union:

$$
A\cap(B\cup C) = (A\cap B)\cup(A\cap C)
$$

Union distributes over intersection:

$$
A\cup(B\cap C) = (A\cup B)\cap(A\cup C)
$$

### 10.4 Identity Laws

The empty set is the identity element for union, and the universal set is the identity element for intersection.

$$
A\cup\varnothing = A
$$

$$
A\cap U = A
$$

### 10.5 Domination Laws

The universal set dominates union, while the empty set dominates intersection.

$$
A\cup U = U
$$

$$
A\cap\varnothing = \varnothing
$$

### 10.6 Idempotent Laws

Combining a set with itself does not change the set.

$$
A\cup A = A
$$

$$
A\cap A = A
$$

### 10.7 Complement Laws

The union of a set and its complement is the universal set.

$$
A\cup A^c = U
$$

The intersection of a set and its complement is empty.

$$
A\cap A^c = \varnothing
$$

### 10.8 Double Complement Law

Taking the complement twice returns the original set.

$$
(A^c)^c = A
$$

### 10.9 De Morgan’s Laws

De Morgan’s laws describe how complements interact with union and intersection.

**First law:** The complement of a union is the intersection of the complements.

$$
\boxed{(A\cup B)^c = A^c\cap B^c}
$$

**Second law:** The complement of an intersection is the union of the complements.

$$
\boxed{(A\cap B)^c = A^c\cup B^c}
$$

The superscript \(c\) denotes complement. The symbols \(\cup\) and \(\cap\) denote union and intersection, respectively.

## 11. Applications of Set Theory

Set theory is useful in mathematics, statistics, computer science and practical data analysis.

### 11.1 Student Enrolment Analysis

A university may maintain separate sets of students enrolled in Statistics, Mathematics and Computer Science.

- Union identifies students enrolled in at least one of the selected subjects.
- Intersection identifies students enrolled in more than one selected subject.
- Difference identifies students enrolled in one subject but not another.
- Complement identifies students in the defined student population who are not in a particular subject group.

### 11.2 Database Operations

Database queries often select records that satisfy one or more conditions. For example, a query may identify customers who have both a savings account and a fixed deposit. This is conceptually related to set intersection.

A query that identifies customers who have either product, or both, is conceptually related to union.

### 11.3 Data Science

Set operations can be used to:

- Compare groups of observations.
- Identify common records across two datasets.
- Find records present in one dataset but absent from another.
- Remove duplicate categories when forming a collection of unique values.
- Select observations satisfying combinations of conditions.

For example, let \(A\) contain customer IDs from one data source and \(B\) contain customer IDs from another. The intersection identifies IDs present in both sources, while \(A-B\) identifies IDs found only in the first source.

### 11.4 Probability

In probability theory, events are represented as sets of outcomes in a sample space.

- \(A\cup B\) represents the event that \(A\) occurs or \(B\) occurs or both occur.
- \(A\cap B\) represents the event that both \(A\) and \(B\) occur.
- \(A^c\) represents the event that \(A\) does not occur.

These relationships will be used in the upcoming lectures on probability and probability theorems.

## 12. Python Demonstration: Set Operations

Python provides a built-in `set` data type for storing distinct elements and performing set operations. A Python set is unordered and does not store duplicate elements.

### 12.1 Creating Sets

```python
# Create two sets
A = {1, 2, 3, 4}
B = {3, 4, 5, 6}

print("Set A:", A)
print("Set B:", B)
```

The order in which elements are displayed may vary because Python sets are unordered.

### 12.2 Union

The `union()` method or the `|` operator returns all distinct elements present in either set.

```python
print("Union:", A.union(B))
print("Union:", A | B)
```

Expected result:

```text
Union: {1, 2, 3, 4, 5, 6}
```

### 12.3 Intersection

The `intersection()` method or the `&` operator returns the elements common to both sets.

```python
print("Intersection:", A.intersection(B))
print("Intersection:", A & B)
```

Expected result:

```text
Intersection: {3, 4}
```

### 12.4 Difference

The `difference()` method or the `-` operator returns the elements present in the first set but absent from the second set.

```python
print("A - B:", A.difference(B))
print("B - A:", B.difference(A))
```

Expected results:

```text
A - B: {1, 2}
B - A: {5, 6}
```

### 12.5 Complement

Python does not calculate a set complement unless the universal set is specified. The complement of \(A\), relative to \(U\), can be calculated as \(U-A\).

```python
U = {1, 2, 3, 4, 5, 6, 7, 8}
A = {2, 4, 6, 8}

complement_A = U - A

print("Complement of A:", complement_A)
```

Expected result:

```text
Complement of A: {1, 3, 5, 7}
```

### 12.6 Complete Demonstration

```python
# Define two sets
A = {1, 2, 3, 4}
B = {3, 4, 5, 6}

# Define the universal set for the complement example
U = {1, 2, 3, 4, 5, 6, 7, 8}

print("A:", A)
print("B:", B)

print("Union:", A | B)
print("Intersection:", A & B)
print("A - B:", A - B)
print("B - A:", B - A)
print("Complement of A:", U - A)
```

Expected results (the display order of elements may vary):

```text
A: {1, 2, 3, 4}
B: {3, 4, 5, 6}
Union: {1, 2, 3, 4, 5, 6}
Intersection: {3, 4}
A - B: {1, 2}
B - A: {5, 6}
Complement of A: {1, 3, 5, 7}
```

**Observation:** The complement in this program is calculated relative to the explicitly defined universal set \(U\). Without \(U\), the complement is not determined.

## 13. Worked Examples

### Example 1: Union and Intersection

Let

$$
A = \{2,4,6,8\}
$$

$$
B = \{4,6,8,10\}
$$

Find \(A\cup B\) and \(A\cap B\).

**Solution**

The union contains all distinct elements from both sets:

$$
A\cup B = \{2,4,6,8,10\}
$$

The intersection contains only the common elements:

$$
A\cap B = \{4,6,8\}
$$

### Example 2: Set Difference

Let

$$
A = \{a,b,c,d\}, \qquad B = \{c,d,e,f\}
$$

Find \(A-B\) and \(B-A\).

**Solution**

The elements of \(A\) that are not in \(B\) are \(a\) and \(b\):

$$
A-B = \{a,b\}
$$

The elements of \(B\) that are not in \(A\) are \(e\) and \(f\):

$$
B-A = \{e,f\}
$$

### Example 3: Complement

Let

$$
U = \{1,2,3,4,5,6,7,8,9,10\}
$$

and

$$
A = \{1,3,5,7,9\}
$$

Find \(A^c\).

**Solution**

The complement contains the elements of \(U\) that are not in \(A\). Therefore,

$$
A^c = \{2,4,6,8,10\}
$$

### Example 4: Student Enrolment

In a class of 40 students, 25 study Statistics and 18 study Mathematics. If 10 students study both subjects, find:

1. The number of students who study at least one of the two subjects.
2. The number of students who study neither subject.

**Solution**

Let \(S\) represent the set of students studying Statistics and \(M\) represent the set of students studying Mathematics.

Given:

$$
n(S)=25,\qquad n(M)=18
$$

$$
n(S\cap M)=10,\qquad n(U)=40
$$

The number of students studying at least one subject is the number of elements in \(S\cup M\).

Using the addition rule for two finite sets,

$$
n(S\cup M)=n(S)+n(M)-n(S\cap M)
$$

Substituting the values,

$$
n(S\cup M)=25+18-10=33
$$

Therefore, **33 students study at least one of the two subjects**.

The number who study neither subject is the total number of students minus the number who study at least one subject:

$$
40-33=7
$$

Therefore, **7 students study neither Statistics nor Mathematics**.

This counting relationship will be useful when studying probability theorems.

## 14. Summary

- A set is a well-defined collection of distinct objects.
- The elements of a set are written inside curly brackets.
- Sets can be represented using the roster method or the set-builder method.
- Sets may be empty, singleton, finite, infinite, equal, equivalent, disjoint or overlapping.
- A subset contains only elements that also belong to another set.
- A proper subset is a subset that is not equal to the original set.
- A finite set with \(n\) distinct elements has \(2^n\) subsets.
- The universal set contains all elements under consideration in a problem.
- Union combines elements belonging to either or both sets.
- Intersection identifies elements common to the sets.
- Difference identifies elements belonging to one set but not the other.
- Complement identifies elements in the universal set that are outside a given set.
- Venn diagrams provide a visual representation of set relationships and operations.
- Set algebra includes commutative, associative, distributive, identity, domination, idempotent and complement laws.
- De Morgan’s laws describe the relationship between complements, unions and intersections.
- Python supports set operations through its built-in `set` data type.

## 15. Review Questions

### 15.1 Short-Answer Questions

1. Define a set with an example.
2. What is meant by an element of a set?
3. Explain the roster method of representing a set.
4. What is the set-builder method?
5. Define an empty set.
6. What is a singleton set?
7. Differentiate between finite and infinite sets.
8. Define equal sets and equivalent sets.
9. Define a subset and a proper subset.
10. What is a universal set?
11. Define union and intersection.
12. What is the difference between \(A-B\) and \(B-A\)?
13. What is the complement of a set?
14. What are disjoint sets?
15. State De Morgan’s laws.

### 15.2 Descriptive Questions

1. Explain the roster and set-builder methods of representing sets with examples.
2. Discuss the different types of sets with suitable examples.
3. Explain subsets, proper subsets and the number of subsets of a finite set.
4. Explain union, intersection, difference and complement with suitable examples.
5. Explain the major laws of set algebra.
6. Describe how Venn diagrams represent set operations.
7. Discuss applications of set theory in data science and probability.

### 15.3 Numerical Problems

1. If \(A=\{1,2,3,4\}\) and \(B=\{3,4,5,6\}\), find:
   - \(A\cup B\)
   - \(A\cap B\)
   - \(A-B\)
   - \(B-A\)

2. If \(U=\{1,2,3,4,5,6,7,8,9\}\) and \(A=\{2,4,6,8\}\), find \(A^c\).

3. If a set contains 5 distinct elements, determine the total number of its subsets.

4. Let \(A=\{a,b,c\}\). List all the subsets of \(A\).

5. In a class of 50 students, 30 study Statistics, 25 study Mathematics and 15 study both. Find the number who study at least one subject and the number who study neither.

6. Verify the first De Morgan’s law for \(A=\{1,2,3\}\), \(B=\{3,4,5\}\) and \(U=\{1,2,3,4,5,6\}\) by finding both sides of the identity.

### 15.4 Programming Exercises

1. Create two Python sets and calculate their union.
2. Write a Python program to calculate the intersection of two sets.
3. Find the difference between two sets using Python.
4. Define a universal set and calculate the complement of a given subset.
5. Create two sets representing students enrolled in different subjects and identify students enrolled in both subjects.
6. Create a set containing repeated values in a list. Convert the list to a set and observe how duplicate values are handled.

## 16. References and Further Reading

1. Rosen, K. H. *Discrete Mathematics and Its Applications*. McGraw-Hill.
2. Grimaldi, R. P. *Discrete and Combinatorial Mathematics: An Applied Introduction*. Pearson.
3. Python Software Foundation. *Built-in Types — Set Types*. Python Documentation: https://docs.python.org/3/library/stdtypes.html#set-types-set-frozenset

## 17. Syllabus Coverage Checklist

- [x] Definition of a set
- [x] Representation of sets
- [x] Types of sets
- [x] Subsets
- [x] Universal set
- [x] Empty set
- [x] Union
- [x] Intersection
- [x] Difference
- [x] Complement
- [x] Venn diagrams
