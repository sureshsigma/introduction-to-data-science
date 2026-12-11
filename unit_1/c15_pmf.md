# Lecture 15 — Binomial Distribution

## 1. Learning Objectives

After completing this lecture, students should be able to:

1. Explain the meaning of a binomial experiment.
2. Identify the assumptions required for a binomial model.
3. Define a binomial random variable.
4. Derive and apply the probability mass function (PMF) of the binomial distribution.
5. Calculate probabilities of exactly, at most, and at least a specified number of successes.
6. Determine the mean, variance and standard deviation of a binomial random variable.
7. Distinguish between Bernoulli and binomial distributions.
8. Apply the binomial distribution to suitable scientific, engineering and data-science problems.

---

## 2. Introduction

In the previous lecture, we studied the Bernoulli distribution. A Bernoulli random variable represents the outcome of a single trial with two possible outcomes, conventionally labelled success and failure.

Many practical experiments involve repeating the same type of trial several times. For example:

- Inspecting a fixed number of semiconductor components and counting how many are defective.
- Tossing a coin several times and counting the number of heads.
- Testing a fixed number of electronic devices and counting how many pass a quality test.
- Recording how many customers out of a fixed group respond to an offer.

When the trials satisfy specific conditions, the number of successes follows a **binomial distribution**.

The important difference is:

- **Bernoulli distribution:** models one trial.
- **Binomial distribution:** models the number of successes in a fixed number of trials.

## 3. Binomial Experiment

A binomial experiment is a sequence of a fixed number of trials in which each trial has two possible outcomes and the trials satisfy the assumptions described below.

The two outcomes are commonly called:

- Success: the outcome being counted.
- Failure: the outcome not being counted.

The terms success and failure are labels used for probability modelling. Success does not necessarily mean a favourable or desirable outcome. For example, if the purpose is to count defective components, identifying a defective component may be labelled a success for the purpose of defining the random variable.

### 3.1 Conditions of a binomial experiment

A situation can be modelled by a binomial distribution when the following conditions hold.

**1. Fixed number of trials**

The experiment consists of a predetermined number of trials, denoted by $n$.

**2. Two possible outcomes per trial**

Each trial is classified into one of two categories: success or failure.

**3. Independence of trials**

The outcome of one trial does not change the probability of an outcome on another trial. This assumption must be reasonable for the application.

**4. Constant probability of success**

The probability of success is the same for every trial and is denoted by $p$.

The probability of failure is therefore:

$$
q=1-p
$$

where $0\leq p\leq 1$.

If the probability changes from trial to trial, or the trials are dependent, the ordinary binomial model may not be appropriate.

### 3.2 Examples of binomial experiments

| Situation | Success being counted | Possible binomial conditions |
|---|---|---|
| Repeated coin tosses | Obtaining heads | Fixed toss count, independent tosses, same coin |
| Component inspection | Finding a defective component | Fixed sample size, approximately constant defect probability, independent component outcomes |
| Signal detection | Correctly detecting a signal | Fixed number of independent test cases, constant detection probability |
| Customer response study | Customer responds | Fixed number of customers, similar response probability and reasonable independence |

The conditions should be checked rather than assumed automatically.

## 4. Binomial Random Variable

Suppose an experiment consists of $n$ trials. Let each trial have probability of success $p$ and probability of failure $q=1-p$.

Define the random variable:

$$
X=\text{number of successes in the }n\text{ trials}
$$

The possible values of $X$ are:

$$
X=0,1,2,\ldots,n
$$

If the experiment satisfies the binomial conditions, then:

$$
X\sim \operatorname{Bin}(n,p)
$$

Here:

- $n$ = number of trials
- $p$ = probability of success in each trial
- $q=1-p$ = probability of failure in each trial
- $X$ = total number of successes

## 5. Building the Binomial Probability Formula

Before writing the binomial PMF, let us understand why the combination term appears in it. We will build the formula by considering repeated experiments and counting the possible arrangements of successes and failures.

### 5.1 A simple experiment with two trials

Suppose a coin is tossed twice. Let:

- H represent a Head, which we will count as a success.
- T represent a Tail, which we will count as a failure.

The possible arrangements are:

| Arrangement | Number of Heads |
|---|---:|
| HH | 2 |
| HT | 1 |
| TH | 1 |
| TT | 0 |

To obtain exactly one Head, we can have either:

- HT
- TH

Therefore, there are two different arrangements containing exactly one Head.

We are choosing one of the two trial positions for the Head:

$$
{}^2C_1=2
$$

### 5.2 Increase the experiment to three trials

Now toss the coin three times. The possible arrangements containing exactly two Heads are:

| Arrangement | Positions occupied by Heads |
|---|---|
| HHT | 1st and 2nd |
| HTH | 1st and 3rd |
| THH | 2nd and 3rd |

There are three arrangements.

We are choosing two positions from three available positions:

$$
{}^3C_2=3
$$

### 5.3 Increase the experiment to four trials

Now toss the coin four times. The arrangements containing exactly two Heads are:

| Arrangement | Positions occupied by Heads |
|---|---|
| HHTT | 1st and 2nd |
| HTHT | 1st and 3rd |
| HTTH | 1st and 4th |
| THHT | 2nd and 3rd |
| THTH | 2nd and 4th |
| TTHH | 3rd and 4th |

There are six arrangements.

We are choosing two positions from four available positions:

$$
{}^4C_2=6
$$

### 5.4 What does the combination term mean?

Compare the results:

| Number of trials ($n$) | Required successes ($x$) | Number of arrangements |
|---:|---:|---:|
| 2 | 1 | ${}^2C_1=2$ |
| 3 | 2 | ${}^3C_2=3$ |
| 4 | 2 | ${}^4C_2=6$ |

The general question is:

**If there are $n$ trial positions and we want exactly $x$ successes, in how many different ways can we choose the $x$ positions that contain successes?**

The answer is the number of combinations:

$$
\boxed{{}^nC_x=\frac{n!}{x!(n-x)!}}
$$

Here, $n$ is the total number of positions and $x$ is the number of positions selected for successes.

For example:

$$
{}^4C_2=\frac{4!}{2!(4-2)!}
=\frac{4!}{2!2!}
=6
$$

The combination counts the different positions that can contain successes. It does not itself represent a probability.

### 5.5 From counting arrangements to calculating probability

Suppose a coin has:

$$
P(H)=0.6,\qquad P(T)=0.4
$$

It is tossed four times. Find the probability of exactly two Heads.

The six arrangements are HHTT, HTHT, HTTH, THHT, THTH and TTHH.

Because the tosses are independent and the probability of Head and Tail is constant, each of these arrangements has the same probability.

For any one arrangement containing two Heads and two Tails:

$$
P(\text{one arrangement})=0.6^2\times0.4^2
$$

There are six such arrangements. Therefore:

$$
\begin{aligned}
P(X=2)
&=6\times0.6^2\times0.4^2\\
&=6\times0.36\times0.16\\
&=\boxed{0.3456}
\end{aligned}
$$

Notice the roles of the three parts:

- $0.6^2$ is the probability contribution from two Heads.
- $0.4^2$ is the probability contribution from two Tails.
- ${}^4C_2=6$ counts the different arrangements of two Heads among four positions.

This is the reason the combination term is required.

### 5.6 Deriving the general binomial PMF

Suppose an experiment is repeated $n$ times. Each trial has:

- Probability of success $p$.
- Probability of failure $q=1-p$.

Let $X$ be the number of successes in the $n$ trials. We want the probability of exactly $x$ successes.

**Step 1: Find the probability of one particular arrangement.**

An arrangement containing exactly $x$ successes must also contain $n-x$ failures.

Assuming independent trials, the probability of one specified arrangement is:

$$
p^xq^{n-x}
$$

**Step 2: Count the possible arrangements.**

The $x$ successes can occupy any $x$ of the $n$ trial positions. The number of possible arrangements is:

$$
{}^nC_x=\frac{n!}{x!(n-x)!}
$$

**Step 3: Combine the two results.**

Every arrangement with exactly $x$ successes has the same probability. Adding the probabilities of all such arrangements gives:

$$
\begin{aligned}
P(X=x)
&=\text{Number of arrangements}\\
&\quad\times\text{Probability of one arrangement}\\
&={}^nC_xp^xq^{n-x}
\end{aligned}
$$

Since $q=1-p$, the binomial probability mass function is:

$$
\boxed{
P(X=x)={}^nC_xp^x(1-p)^{n-x}
}
$$

where:

$$
x=0,1,2,\ldots,n
$$

This formula is constructed from two ideas: counting the arrangements of successes and failures, and calculating the probability of each arrangement.

## 6. Verification of the PMF

A valid PMF must satisfy two conditions:

1. $P(X=x)\geq 0$ for every possible value of $x$.
2. The sum of probabilities over all possible values must equal 1.

The binomial probabilities are non-negative because the combination term and probability powers are non-negative.

Using the binomial theorem:

$$
\begin{aligned}
\sum_{x=0}^{n}P(X=x)
&=\sum_{x=0}^{n}\binom{n}{x}p^xq^{n-x}\\
&=(p+q)^n\\
&=1^n\\
&=1
\end{aligned}
$$

because $p+q=1$.

Therefore, the binomial PMF is a valid probability distribution.

## 7. Worked Examples

### Example 1: Tossing a fair coin

A fair coin is tossed four times. Find the probability of obtaining exactly two heads.

**Step 1: Define the random variable**

Let $X$ be the number of heads in four tosses.

**Step 2: Identify the parameters**

$$
n=4,\qquad p=0.5,\qquad q=0.5
$$

**Step 3: Apply the binomial PMF**

$$
\begin{aligned}
P(X=2)
&=\binom{4}{2}(0.5)^2(0.5)^2\\
&=6(0.25)(0.25)\\
&=0.375
\end{aligned}
$$

Therefore, the probability of exactly two heads is:

$$
\boxed{P(X=2)=0.375}
$$

### Example 2: Defective semiconductor components

A production process has a constant probability of 0.10 that a component is defective. A random sample of five components is selected. Assume that the defect outcomes are independent. Find the probability that exactly one component is defective.

**Step 1: Define the random variable**

Let $X$ be the number of defective components among the five selected components.

**Step 2: Identify the parameters**

$$
n=5,\qquad p=0.10,\qquad q=0.90
$$

Here, a defective component is defined as a success because it is the outcome being counted.

**Step 3: Calculate**

$$
\begin{aligned}
P(X=1)
&=\binom{5}{1}(0.10)^1(0.90)^4\\
&=5(0.10)(0.6561)\\
&=0.32805
\end{aligned}
$$

Thus:

$$
\boxed{P(X=1)=0.32805}
$$

The probability is approximately 32.805%.

**Interpretation:** Under the stated model assumptions, there is approximately a 32.8% probability that exactly one of the five components is defective.

### Example 3: At most two defective components

Using the same component-inspection model, find the probability that at most two components are defective.

“At most two” means zero, one or two defective components:

$$
P(X\leq 2)=P(X=0)+P(X=1)+P(X=2)
$$

Using $n=5$, $p=0.10$ and $q=0.90$:

$$
\begin{aligned}
P(X=0)&=\binom{5}{0}(0.1)^0(0.9)^5\\
&=0.59049
\end{aligned}
$$

$$
\begin{aligned}
P(X=1)&=\binom{5}{1}(0.1)^1(0.9)^4\\
&=0.32805
\end{aligned}
$$

$$
\begin{aligned}
P(X=2)&=\binom{5}{2}(0.1)^2(0.9)^3\\
&=0.07290
\end{aligned}
$$

Therefore:

$$
\begin{aligned}
P(X\leq2)
&=0.59049+0.32805+0.07290\\
&=\boxed{0.99144}
\end{aligned}
$$

### Example 4: At least one defective component

For the same sample, find the probability of at least one defective component.

“At least one” means one or more. It is easier to use the complement:

$$
P(X\geq1)=1-P(X=0)
$$

Therefore:

$$
\begin{aligned}
P(X\geq1)
&=1-\binom{5}{0}(0.1)^0(0.9)^5\\
&=1-0.59049\\
&=\boxed{0.40951}
\end{aligned}
$$

### Example 5: Exactly three successful detections

A detection system correctly identifies a target in an individual test with probability 0.8. The system is evaluated on four independent test cases, with the same detection probability for each case. Find the probability of exactly three correct detections.

Let $X$ be the number of correct detections.

$$
n=4,\qquad p=0.8,\qquad q=0.2
$$

$$
\begin{aligned}
P(X=3)
&=\binom{4}{3}(0.8)^3(0.2)^1\\
&=4(0.512)(0.2)\\
&=\boxed{0.4096}
\end{aligned}
$$

This calculation is valid only under the stated assumptions of independent test cases and a constant probability of correct detection.

## 8. Common Probability Statements

Carefully translate the wording of a question into probability notation.

| Wording | Mathematical expression | Meaning |
|---|---|---|
| Exactly $x$ | $P(X=x)$ | Exactly $x$ successes |
| At most $x$ | $P(X\leq x)$ | Zero through $x$ successes |
| Fewer than $x$ | $P(X<x)$ | Zero through $x-1$ successes |
| At least $x$ | $P(X\geq x)$ | $x$ through $n$ successes |
| More than $x$ | $P(X>x)$ | $x+1$ through $n$ successes |
| Between $a$ and $b$, inclusive | $P(a\leq X\leq b)$ | Includes both endpoints |

Useful complement relationships include:

$$
P(X\geq1)=1-P(X=0)
$$

$$
P(X>x)=1-P(X\leq x)
$$

For a discrete random variable:

$$
P(X\leq x)=\sum_{k=0}^{x}P(X=k)
$$

where the sum includes only valid integer values.

## 9. Derivation of the Mean of the Binomial Distribution

Let $X$ follow a binomial distribution with parameters $n$ and $p$.

$$
P(X=x)={n\choose x}p^xq^{n-x}
$$

where $q=1-p$ and $x=0,1,2,\ldots,n$.

The expected value of a discrete random variable is:

$$
E(X)=\sum_{x=0}^{n}xP(X=x)
$$

Substituting the binomial PMF:

$$
E(X)=\sum_{x=0}^{n}x{n\choose x}p^xq^{n-x}
$$

The term corresponding to $x=0$ is zero. Therefore:

$$
E(X)=\sum_{x=1}^{n}x{n\choose x}p^xq^{n-x}
$$

### 9.1 Use a combination identity

From the factorial definition of combinations:

$$
{n\choose x}=\frac{n!}{x!(n-x)!}
$$

Multiplying both sides by $x$:

$$
\begin{aligned}
x{n\choose x}
&=\frac{xn!}{x!(n-x)!}\\
&=\frac{n!}{(x-1)!(n-x)!}\\
&=n\frac{(n-1)!}{(x-1)![(n-1)-(x-1)]!}
\end{aligned}
$$

Hence:

$$
\boxed{x{n\choose x}=n{n-1\choose x-1}}
$$

Using this identity:

$$
E(X)=np\sum_{x=1}^{n}{n-1\choose x-1}p^{x-1}q^{n-x}
$$

Put $r=x-1$. Then:

$$
E(X)=np\sum_{r=0}^{n-1}{n-1\choose r}p^rq^{(n-1)-r}
$$

### 9.2 Apply the binomial theorem

Recall the binomial theorem:

$$
(a+b)^m=\sum_{r=0}^{m}{m\choose r}a^rb^{m-r}
$$

Therefore:

$$
\sum_{r=0}^{n-1}{n-1\choose r}p^rq^{(n-1)-r}
=(p+q)^{n-1}
$$

Since $p+q=1$:

$$
\begin{aligned}
E(X)
&=np(p+q)^{n-1}\\
&=np(1)^{n-1}
\end{aligned}
$$

Thus, the mean of the binomial distribution is:

$$
\boxed{E(X)=np}
$$

### 9.3 Numerical example

A component has a probability of 0.10 of being defective. Five independent components are inspected. Let $X$ be the number of defective components.

Here:

$$
n=5,\qquad p=0.10
$$

The expected number of defective components is:

$$
E(X)=np=5(0.10)=0.5
$$

The expected value is 0.5 components. This is a long-run average across repeated samples; it does not mean that half a component will be defective in one sample.

---

## 10. Derivation of the Variance of the Binomial Distribution

We use the variance identity:

$$
\boxed{\operatorname{Var}(X)=E(X^2)-[E(X)]^2}
$$

The mean has already been derived:

$$
E(X)=np
$$

Therefore, we need to calculate $E(X^2)$.

### 10.1 Rewrite the square term

Use the algebraic identity:

$$
X^2=X(X-1)+X
$$

Taking expectations on both sides:

$$
E(X^2)=E[X(X-1)]+E(X)
$$

From the definition of expectation:

$$
E[X(X-1)]
=\sum_{x=0}^{n}x(x-1)P(X=x)
$$

Substitute the binomial PMF:

$$
E[X(X-1)]
=\sum_{x=0}^{n}x(x-1){n\choose x}p^xq^{n-x}
$$

The terms corresponding to $x=0$ and $x=1$ are zero. Hence:

$$
E[X(X-1)]
=\sum_{x=2}^{n}x(x-1){n\choose x}p^xq^{n-x}
$$

### 10.2 Use a second combination identity

Starting from the factorial definition:

$$
\begin{aligned}
x(x-1){n\choose x}
&=\frac{x(x-1)n!}{x!(n-x)!}\\
&=\frac{n!}{(x-2)!(n-x)!}\\
&=n(n-1){n-2\choose x-2}
\end{aligned}
$$

Therefore:

$$
\boxed{x(x-1){n\choose x}
=n(n-1){n-2\choose x-2}}
$$

Substituting this identity:

$$
\begin{aligned}
E[X(X-1)]
={}&n(n-1)p^2\\
&\times\sum_{x=2}^{n}{n-2\choose x-2}
p^{x-2}q^{n-x}
\end{aligned}
$$

Put $r=x-2$. Then:

$$
\begin{aligned}
E[X(X-1)]
={}&n(n-1)p^2\\
&\times\sum_{r=0}^{n-2}{n-2\choose r}
p^rq^{(n-2)-r}
\end{aligned}
$$

### 10.3 Apply the binomial theorem

Using the binomial theorem:

$$
\sum_{r=0}^{n-2}{n-2\choose r}p^rq^{(n-2)-r}
=(p+q)^{n-2}
$$

Since $p+q=1$:

$$
\begin{aligned}
E[X(X-1)]
&=n(n-1)p^2(p+q)^{n-2}\\
&=n(n-1)p^2
\end{aligned}
$$

Thus:

$$
\boxed{E[X(X-1)]=n(n-1)p^2}
$$

### 10.4 Calculate the second moment

Recall:

$$
E(X^2)=E[X(X-1)]+E(X)
$$

Substituting the results:

$$
\begin{aligned}
E(X^2)
&=n(n-1)p^2+np
\end{aligned}
$$

### 10.5 Calculate the variance

Using:

$$
\operatorname{Var}(X)=E(X^2)-[E(X)]^2
$$

we obtain:

$$
\begin{aligned}
\operatorname{Var}(X)
&=n(n-1)p^2+np-(np)^2\\
&=n^2p^2-np^2+np-n^2p^2\\
&=np-np^2\\
&=np(1-p)
\end{aligned}
$$

Since $q=1-p$:

$$
\boxed{\operatorname{Var}(X)=npq=np(1-p)}
$$

### 10.6 Derivation of standard deviation

Standard deviation is the positive square root of variance:

$$
\begin{aligned}
\sigma
&=\sqrt{\operatorname{Var}(X)}\\
&=\sqrt{npq}
\end{aligned}
$$

Therefore:

$$
\boxed{\sigma=\sqrt{npq}=\sqrt{np(1-p)}}
$$

### 10.7 Numerical example

For the component-inspection example:

$$
n=5,\qquad p=0.10,\qquad q=0.90
$$

**Mean:**

$$
E(X)=np=5(0.10)=0.5
$$

**Variance:**

$$
\begin{aligned}
\operatorname{Var}(X)
&=npq\\
&=5(0.10)(0.90)\\
&=\boxed{0.45}
\end{aligned}
$$

**Standard deviation:**

$$
\begin{aligned}
\sigma
&=\sqrt{0.45}\\
&\approx\boxed{0.6708}
\end{aligned}
$$

Thus:

- Mean = 0.5 defective components
- Variance = 0.45 components squared
- Standard deviation ≈ 0.6708 components

### 10.8 Summary of the derivation

For a binomial random variable $X\sim\operatorname{Bin}(n,p)$:

| Measure | Result |
|---|---|
| Mean | $E(X)=np$ |
| Second factorial moment | $E[X(X-1)]=n(n-1)p^2$ |
| Second moment | $E(X^2)=n(n-1)p^2+np$ |
| Variance | $\operatorname{Var}(X)=np(1-p)=npq$ |
| Standard deviation | $\sigma=\sqrt{np(1-p)}=\sqrt{npq}$ |

The derivations use the definition of expectation, combination identities and the binomial theorem. No indicator random variables are required.

## 11. Relationship Between Bernoulli and Binomial Distributions

The Bernoulli distribution is a special case of the binomial distribution when the number of trials is one.

If:

$$
X\sim\operatorname{Bin}(1,p)
$$

then:

$$
P(X=0)=1-p,\qquad P(X=1)=p
$$

These are exactly the probabilities of a Bernoulli random variable.

| Feature | Bernoulli distribution | Binomial distribution |
|---|---|---|
| Number of trials | One | Fixed number $n$ |
| Outcomes per trial | Two | Two |
| Random variable | Outcome of one trial | Number of successes |
| Possible values | 0 and 1 | 0, 1, ..., $n$ |
| Mean | $p$ | $np$ |
| Variance | $p(1-p)$ | $np(1-p)$ |

## 12. Additive Property of the Binomial Distribution

An important property of the binomial distribution is that the sum of independent binomial random variables with the **same probability of success** is also binomial.

### 12.1 Statement of the additive property

Suppose:

$$
X_1\sim\operatorname{Bin}(n_1,p)
$$

and

$$
X_2\sim\operatorname{Bin}(n_2,p)
$$

If $X_1$ and $X_2$ are independent, then:

$$
\boxed{X_1+X_2\sim\operatorname{Bin}(n_1+n_2,p)}
$$

In words, the sum of two independent binomial random variables with the same success probability follows a binomial distribution. The numbers of trials are added, while the common probability of success remains unchanged.

### 12.2 Proof using probability mass functions

Let:

$$
X=X_1+X_2
$$

Since $X_1$ and $X_2$ are independent, the probability that their sum equals $x$ is obtained by convolution:

$$
P(X=x)=\sum_{k}P(X_1=k)P(X_2=x-k)
$$

The valid values of $k$ are those for which both $0\leq k\leq n_1$ and $0\leq x-k\leq n_2$. Substituting the two binomial PMFs:

$$
\begin{aligned}
P(X=x)
={}&\sum_k
{n_1\choose k}p^kq^{n_1-k}\\
&\qquad\times
{n_2\choose x-k}p^{x-k}q^{n_2-(x-k)}
\end{aligned}
$$

Collect the powers of $p$ and $q$:

$$
P(X=x)=p^xq^{n_1+n_2-x}
\sum_k {n_1\choose k}{n_2\choose x-k}
$$

Now use **Vandermonde's identity**:

$$
\boxed{
\sum_k {n_1\choose k}{n_2\choose x-k}
={n_1+n_2\choose x}
}
$$

Therefore:

$$
\begin{aligned}
P(X=x)
&={n_1+n_2\choose x}p^xq^{n_1+n_2-x}
\end{aligned}
$$

This is the PMF of a binomial distribution with parameters $n_1+n_2$ and $p$. Hence:

$$
\boxed{X_1+X_2\sim\operatorname{Bin}(n_1+n_2,p)}
$$

This proves the additive property.

### 12.3 Simple example

Suppose a quality-control team inspects two separate batches of components.

- Batch 1 contains 4 components. The probability that any component is defective is 0.10.
- Batch 2 contains 6 components. The probability that any component is defective is also 0.10.
- Assume all component outcomes are independent.

Let:

$$
X_1\sim\operatorname{Bin}(4,0.10)
$$

$$
X_2\sim\operatorname{Bin}(6,0.10)
$$

The total number of defective components in both batches is:

$$
X=X_1+X_2
$$

By the additive property:

$$
\begin{aligned}
X&\sim\operatorname{Bin}(4+6,0.10)\\
&\boxed{X\sim\operatorname{Bin}(10,0.10)}
\end{aligned}
$$

### 12.4 Sum of independent Bernoulli random variables

A Bernoulli random variable is a special case of a binomial random variable with one trial:

$$
I_i\sim\operatorname{Bernoulli}(p)
\quad\Longleftrightarrow\quad
I_i\sim\operatorname{Bin}(1,p)
$$

Suppose $I_1,I_2,\ldots,I_n$ are independent Bernoulli random variables, each with the same probability of success $p$.

Define:

$$
X=I_1+I_2+\cdots+I_n
$$

Applying the additive property repeatedly:

$$
\begin{aligned}
I_1+I_2&\sim\operatorname{Bin}(2,p)\\
I_1+I_2+I_3&\sim\operatorname{Bin}(3,p)\\
&\ \vdots\\
I_1+\cdots+I_n&\sim\operatorname{Bin}(n,p)
\end{aligned}
$$

Therefore:

$$
\boxed{
\sum_{i=1}^{n}I_i\sim\operatorname{Bin}(n,p)
}
$$

This proves that the sum of $n$ independent Bernoulli random variables with a common success probability $p$ follows a binomial distribution.

### 12.5 Direct proof using the PMF

The same result can be demonstrated directly.

For each Bernoulli random variable:

$$
P(I_i=1)=p,\qquad P(I_i=0)=q
$$

Let $X=I_1+\cdots+I_n$. For $X$ to equal $x$, exactly $x$ of the $n$ Bernoulli variables must equal 1, and the remaining $n-x$ must equal 0.

The number of ways to choose the $x$ variables that equal 1 is:

$$
{n\choose x}
$$

By independence, the probability of any one such arrangement is:

$$
p^xq^{n-x}
$$

Thus:

$$
\boxed{
P(X=x)={n\choose x}p^xq^{n-x}
}
$$

This is the binomial PMF. Hence:

$$
\boxed{X\sim\operatorname{Bin}(n,p)}
$$

### 12.6 Important condition: the success probabilities must be equal

Independence alone is not sufficient for the sum to have an ordinary binomial distribution. The Bernoulli variables must also have the same success probability.

For example, if:

$$
I_1\sim\operatorname{Bernoulli}(0.2)
$$

and

$$
I_2\sim\operatorname{Bernoulli}(0.7)
$$

are independent, their sum does not generally follow a binomial distribution. It follows a Poisson-binomial distribution.

Remember the two essential conditions for the usual additive property:

1. The random variables are independent.
2. They have the same probability of success.

## 13. Applications

### 12.1 Semiconductor and materials science

- Counting defective chips in a fixed sample.
- Counting devices that fail a specified electrical test.
- Counting samples that exhibit a defined property under a consistent test protocol.

A binomial model is suitable only if the success probability is reasonably constant and trial outcomes can be treated as independent.

### 12.2 Electronics and signal processing

- Counting successful signal detections across a fixed number of independent test cases.
- Counting communication packets that pass a defined test, when the model assumptions are reasonable.
- Counting components that meet a specified performance criterion.

### 12.3 Banking and finance

- Counting customers who respond to a campaign in a fixed group.
- Counting loan applications that meet a defined event criterion in a fixed set of comparable, independent cases.
- Modelling the number of occurrences of a specified binary outcome in a fixed portfolio sample.

In real banking data, customer outcomes may be heterogeneous or dependent. A simple binomial model should not be used without checking these assumptions.

### 12.4 Data science and machine learning

- Counting correct predictions in a fixed set of independent test cases when a common success probability is a reasonable approximation.
- Modelling the number of positive outcomes in repeated binary trials.
- Understanding binary-outcome probability models.

For model evaluation, test observations may share common sources or dependencies. The binomial model is an idealisation, not an automatic description of every classification dataset.

## 14. Python Implementation

### 13.1 Calculating binomial probabilities using SciPy

The `scipy.stats.binom` module provides functions for binomial probabilities.

```python
from scipy.stats import binom

# Parameters
n = 5
p = 0.10

# Probability of exactly 1 success
prob_exactly_1 = binom.pmf(1, n, p)

# Probability of at most 2 successes
prob_at_most_2 = binom.cdf(2, n, p)

# Probability of at least 1 success
prob_at_least_1 = 1 - binom.pmf(0, n, p)

# Mean, variance and standard deviation
mean = binom.mean(n, p)
variance = binom.var(n, p)
standard_deviation = binom.std(n, p)

print("P(X = 1):", prob_exactly_1)
print("P(X <= 2):", prob_at_most_2)
print("P(X >= 1):", prob_at_least_1)
print("Mean:", mean)
print("Variance:", variance)
print("Standard deviation:", standard_deviation)
```

Expected approximate output:

```text
P(X = 1): 0.32805
P(X <= 2): 0.99144
P(X >= 1): 0.40951
Mean: 0.5
Variance: 0.45
Standard deviation: 0.67082
```

### 13.2 Generating the binomial PMF

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import binom

n = 10
p = 0.30

x = np.arange(0, n + 1)
probabilities = binom.pmf(x, n, p)

plt.bar(x, probabilities)
plt.xlabel("Number of successes (x)")
plt.ylabel("Probability P(X = x)")
plt.title("Binomial Distribution: n = 10, p = 0.30")
plt.xticks(x)
plt.grid(axis="y", alpha=0.3)
plt.show()
```

The bar chart displays the probability associated with each possible number of successes from 0 to 10.

### 13.3 Simulation of a binomial experiment

The following program simulates repeated samples, each containing five independent trials with success probability 0.10.

```python
import numpy as np
import matplotlib.pyplot as plt

rng = np.random.default_rng(42)

n = 5
p = 0.10
number_of_experiments = 10000

# Each simulated value is the number of successes
# in one experiment containing n trials.
results = rng.binomial(
    n=n,
    p=p,
    size=number_of_experiments
)

values, counts = np.unique(results, return_counts=True)
relative_frequencies = counts / number_of_experiments

plt.bar(values, relative_frequencies)
plt.xlabel("Number of successes")
plt.ylabel("Simulated relative frequency")
plt.title("Simulation of a Binomial Experiment")
plt.xticks(range(n + 1))
plt.show()

print("Simulated mean:", results.mean())
print("Theoretical mean:", n * p)
```

As the number of simulated experiments increases, the simulated relative frequencies should generally become closer to the theoretical binomial probabilities. Small differences are expected because simulation results vary randomly.

## 15. Common Errors and Important Points

1. Do not use the binomial distribution merely because an experiment has two outcomes. The fixed-trial, independence and constant-probability assumptions must also be considered.
2. Do not confuse the number of trials $n$ with the number of successes $x$.
3. Use $q=1-p$ for the probability of failure.
4. The random variable counts successes; it does not describe the sequence of outcomes.
5. “At most” includes the stated value; “less than” does not.
6. “At least” includes the stated value; “more than” does not.
7. For “at least one”, the complement $1-P(X=0)$ is often the simplest method.
8. A fractional expected value is a long-run average, not a possible count in one experiment.
9. Do not assume independence or identical probabilities in real datasets without justification.

## 16. Lecture Summary

- A binomial experiment has a fixed number of trials.
- Each trial has two possible outcomes.
- Trials are independent and have a constant probability of success.
- The binomial random variable counts the number of successes.
- Its PMF is:

$$
P(X=x)=\binom{n}{x}p^x(1-p)^{n-x}
$$

- Its mean, variance and standard deviation are:

$$
E(X)=np
$$

$$
\operatorname{Var}(X)=np(1-p)
$$

$$
\sigma=\sqrt{np(1-p)}
$$

- The Bernoulli distribution is the special case of the binomial distribution with $n=1$.

## 17. Review Questions

1. Define a binomial experiment.
2. State the four conditions of a binomial experiment.
3. Define a binomial random variable and list its possible values.
4. Write the PMF of the binomial distribution.
5. Explain the meaning of the combination term $\binom{n}{x}$.
6. Show that the sum of the binomial probabilities is one.
7. Derive or state the mean and variance of a binomial distribution.
8. Explain the relationship between Bernoulli and binomial distributions.
9. Distinguish between “at most three” and “fewer than three”.
10. Why should independence and constant success probability be checked before applying a binomial model?

## 18. Practice Problems

**Problem 1.** A fair coin is tossed six times. Find the probability of exactly four heads.

**Problem 2.** A component has a probability of 0.05 of being defective. Five independent components are selected. Find the probability that none is defective.

**Problem 3.** In the same inspection process, find the probability that at least one of the five components is defective.

**Problem 4.** A test has a probability of 0.7 of producing a positive result for a specified type of test case. Assume eight independent test cases with the same probability. Find the probability of exactly six positive results.

**Problem 5.** For $X\sim\operatorname{Bin}(12,0.25)$, calculate:
- $P(X=3)$
- $P(X\leq3)$
- $P(X\geq1)$
- The mean
- The variance
- The standard deviation

**Problem 6.** A student claims that the number of defective items in a sample always follows a binomial distribution. Explain why this statement is not necessarily correct.

### Practical programming activity

Write a Python program that:

1. Accepts values of $n$ and $p$ from the user.
2. Calculates the probability of exactly $x$ successes.
3. Calculates the probability of at most $x$ successes.
4. Calculates the probability of at least one success.
5. Calculates the mean, variance and standard deviation.
6. Plots the binomial PMF.

Use at least two different parameter combinations and compare how the probability distribution changes.

## 19. References

1. Sheldon M. Ross, *A First Course in Probability*, Pearson.
2. William Feller, *An Introduction to Probability Theory and Its Applications, Volume 1*, Wiley.
3. NIST/SEMATECH, *e-Handbook of Statistical Methods*, sections on probability distributions.
4. SciPy documentation, `scipy.stats.binom`: https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.binom.html

---

## Syllabus Coverage Checklist

- [x] Binomial experiment and its assumptions
- [x] Binomial random variable
- [x] Probability mass function
- [x] Calculation of binomial probabilities
- [x] Mean, variance and standard deviation
- [x] Additive property of independent binomial variables with common success probability
- [x] Sum of independent Bernoulli variables with common success probability is binomial
- [x] Applications and computational demonstration
