# Chapter 5: Systematic Sampling

## 5.1 Why Is Systematic Sampling Useful in Real Life?

Imagine a quality-control engineer at a semiconductor manufacturing plant who needs to inspect 100 components from a production line containing 2,000 components. Selecting every component individually by a separate random draw may be inconvenient. Instead, the engineer can select one random starting position and then inspect every twentieth component.

For example, if the random starting position is 7, the selected positions are:

$$
7,\ 27,\ 47,\ 67,\ 87,\ldots
$$

This procedure spreads the sample across the production sequence and is easy to implement.

Systematic sampling is also used in situations such as:

- Inspecting every fixed number of products on a production line.
- Selecting households from an ordered list of addresses.
- Checking every tenth entry in a register.
- Sampling items from a continuous production process.
- Selecting records from an ordered database after choosing a random starting point.

Systematic sampling is attractive because it is simple, economical and often gives a well-spread sample. However, the order of the population must be considered carefully. A periodic pattern in the population can make a systematic sample unrepresentative.

## 5.2 Meaning and Definition of Systematic Sampling

Systematic sampling is a probability sampling method in which units are selected from an ordered population at a fixed interval, after choosing a random starting position.

Suppose a population contains \(N\) units and a sample of size \(n\) is required. If \(N\) is exactly divisible by \(n\), the sampling interval is

$$
k=\frac{N}{n}.
$$

A random starting position \(r\) is selected from the first \(k\) positions. The sample consists of the units at positions

$$
r,\ r+k,\ r+2k,\ldots,r+(n-1)k.
$$

Here:

- $ N $ = population size
- $ n $ = required sample size
- $ k $ = sampling interval
- $ r $ = random start, where $ r\in\{1,2,\ldots,k\} $

The population units must be arranged in a sequence before applying the method.

### 5.2.1 Main Characteristics

1. The population is arranged in an ordered list or sequence.
2. A sampling interval is calculated.
3. One random starting position is selected.
4. Subsequent units are selected at the fixed interval.
5. The procedure continues until the required sample size is obtained.
6. Each unit can have an equal first-order probability of selection under the standard design, but the joint inclusion probabilities differ from those in simple random sampling.

## 5.3 Procedure for Selecting a Systematic Sample

The standard procedure when \(N=nk\) is as follows.

**Step 1: Identify the population size.**

Determine the total number of units, \(N\).

**Step 2: Decide the required sample size.**

Choose the sample size, \(n\), according to the study objective and available resources.

**Step 3: Calculate the sampling interval.**

$$
k=\frac{N}{n}.
$$

**Step 4: Select a random starting position.**

Choose an integer \(r\) randomly from 1 to \(k\), inclusive.

**Step 5: Select the remaining units.**

Select positions

$$
r,\ r+k,\ r+2k,\ldots,r+(n-1)k.
$$

**Step 6: Record the selected units.**

Identify the population units corresponding to the selected positions and collect the required information.

## 5.4 Numerical Example: Selecting a Systematic Sample

A production unit manufactures 60 electronic components in a particular shift. A quality engineer wants to inspect 10 components using systematic sampling.

Given:

$$
N=60,\qquad n=10.
$$

### Step 1: Calculate the sampling interval

$$
k=\frac{N}{n}=\frac{60}{10}=6.
$$

### Step 2: Select a random start

Suppose a random number from 1 to 6 is selected and the result is

$$
r=4.
$$

### Step 3: Identify the sample positions

The selected positions are

$$
4,\ 4+6,\ 4+12,\ldots,4+9(6).
$$

Therefore, the sample positions are

$$
\boxed{4,\ 10,\ 16,\ 22,\ 28,\ 34,\ 40,\ 46,\ 52,\ 58}.
$$

The engineer inspects the components at these ten positions.

**Interpretation:** Instead of selecting ten positions independently, the engineer selects one random start and then every sixth component.

## 5.5 Inclusion Probability in Systematic Sampling

An inclusion probability is the probability that a particular population unit is included in the sample.

Assume \(N=nk\), and the random start is selected with equal probability from the \(k\) possible positions:

$$
r=1,2,\ldots,k.
$$

A population unit at any fixed position is selected for exactly one of these \(k\) possible random starts. Therefore, its probability of inclusion is

$$
\pi_i=\frac{1}{k}.
$$

Since \(k=N/n\),

$$
\boxed{\pi_i=\frac{n}{N}}.
$$

Thus, every population unit has the same first-order inclusion probability under this standard systematic design.

**Important distinction:** Equal first-order inclusion probabilities do not mean that systematic sampling is equivalent to simple random sampling. In systematic sampling, units are selected together in fixed-interval groups. The probability that two particular units are both selected depends on their positions in the ordered population.

## 5.6 Estimation of the Population Mean

Let the population values be

$$
Y_1,Y_2,\ldots,Y_N.
$$

The population mean is

$$
\bar Y=\frac{1}{N}\sum_{i=1}^{N}Y_i.
$$

For a selected systematic sample with random start \(r\), the sample mean is

$$
\bar y_{sys}
=\frac{1}{n}\sum_{j=0}^{n-1}Y_{r+jk}.
$$

When \(N=nk\) and the random start is selected uniformly from \(1,\ldots,k\), the expected value of the systematic sample mean is

$$
E(\bar y_{sys})
=\frac{1}{k}\sum_{r=1}^{k}
\left(\frac{1}{n}\sum_{j=0}^{n-1}Y_{r+jk}\right).
$$

Rearranging,

$$
E(\bar y_{sys})
=\frac{1}{nk}
\sum_{r=1}^{k}\sum_{j=0}^{n-1}Y_{r+jk}.
$$

The selected positions across all possible random starts cover every population position exactly once. Therefore,

$$
\sum_{r=1}^{k}\sum_{j=0}^{n-1}Y_{r+jk}
=\sum_{i=1}^{N}Y_i.
$$

Since \(nk=N\),

$$
E(\bar y_{sys})
=\frac{1}{N}\sum_{i=1}^{N}Y_i.
$$

Hence,

$$
\boxed{E(\bar y_{sys})=\bar Y}.
$$

Therefore, under this standard design, the systematic sample mean is an unbiased estimator of the population mean.

## 5.7 Variance of the Systematic Sample Mean

The variance of the systematic sample mean is determined by the variation among the possible systematic samples generated by the different random starts.

For \(N=nk\), there are \(k\) possible systematic samples, one for each possible random start. Let the mean of the sample corresponding to random start \(r\) be

$$
\bar y_r=\frac{1}{n}\sum_{j=0}^{n-1}Y_{r+jk}.
$$

The design variance is

$$
V(\bar y_{sys})
=\frac{1}{k}\sum_{r=1}^{k}(\bar y_r-\bar Y)^2.
$$

This expression is the exact design variance when the random start is selected uniformly from the \(k\) possible starts.

**Important:** Unlike simple random sampling, a single systematic sample generally does not provide a direct unbiased estimate of this design variance. The reason is that the selected sample contains only one of the possible systematic groups. Estimating the variance requires additional assumptions about the population order or additional information, such as replicate systematic samples.

### 5.7.1 Why Population Order Matters

Consider a population arranged in a sequence. If values close to one another in the sequence are similar, a systematic sample may cover the population well. However, if the sequence has a periodic pattern that matches the sampling interval, the selected units may repeatedly fall in the same part of the pattern.

Consequently, systematic sampling can have:
- good precision when the ordering spreads the sample across relevant population variation;
- poor precision when periodicity aligns with the sampling interval.

For this reason, the order of the population should always be examined before systematic sampling is used.

## 5.8 Linear and Circular Systematic Sampling

Two common ways of implementing systematic sampling are linear and circular systematic sampling.

### 5.8.1 Linear Systematic Sampling

In linear systematic sampling, the random start is selected from the first \(k\) positions and units are selected by repeatedly adding \(k\).

When \(N=nk\), the positions are

$$
r,\ r+k,\ r+2k,\ldots,r+(n-1)k.
$$

The procedure ends when \(n\) units have been selected.

### 5.8.2 Circular Systematic Sampling

In circular systematic sampling, the population is treated as if the last unit is followed by the first unit. After selecting a random start, the interval is repeatedly added, and the position is wrapped around to the beginning whenever it exceeds \(N\).

For a population of size \(N\), positions can be represented by

$$
r,\ r+k,\ r+2k,\ldots
$$

with positions reduced cyclically to the range $ 1,\ldots,N $.

Circular systematic sampling is useful when the interval is not an integer or when the design requires a fixed number of selections while moving around a circular list. The exact design and inclusion probabilities depend on the chosen implementation; they should not be assumed to be identical to those of the standard linear design.

## 5.9 Advantages of Systematic Sampling

1. **Simple procedure:** Only one random start is required.
2. **Easy implementation:** Once the interval is calculated, selection is straightforward.
3. **Good population coverage:** The selected units are spread across the ordered list.
4. **Time efficiency:** It can be convenient for production lines, registers and large lists.
5. **Operational convenience:** Field staff can follow a fixed selection rule.
6. **Equal first-order inclusion probabilities:** Under the standard design with \(N=nk\), each unit has inclusion probability \(n/N\).

## 5.10 Limitations of Systematic Sampling

1. **Periodicity:** A repeating pattern in the population may coincide with the sampling interval and produce an unrepresentative sample.
2. **Dependence on ordering:** The quality of the sample can depend strongly on how the population is arranged.
3. **Variance estimation:** The design variance is not generally estimated without bias from one systematic sample alone.
4. **Less flexible selection:** After the random start, the remaining selections are fixed by the interval.
5. **Incomplete or unsuitable lists:** A poor sampling frame or an inappropriate ordering can affect the sample.

## 5.11 Systematic Sampling versus Simple Random Sampling

| Simple random sampling | Systematic sampling |
|---|---|
| Units are selected by a random mechanism across the population. | One random start determines a fixed-interval sample. |
| Every possible sample of a given size has an equal chance under SRSWOR. | Only a restricted set of systematic samples is possible under the standard design. |
| Does not require a meaningful ordering of the population. | Requires an ordered list or sequence. |
| Variance has a standard estimator based on the sample variance under SRSWOR. | A single systematic sample generally does not provide a design-unbiased variance estimator. |
| Selection can be less convenient for operational inspection. | Often convenient for production and ordered lists. |

## 5.12 Practical Applications

### 5.12.1 Semiconductor Quality Control

Suppose 1,200 semiconductor components are produced in a shift and 60 components must be inspected.

$$
k=\frac{1200}{60}=20.
$$

If the random start is 13, the inspector selects components at positions

$$
13,\ 33,\ 53,\ldots
$$

until 60 components are selected.

The engineer should check whether the production sequence contains a repeating cycle of 20 or a related period. If it does, the systematic sample may repeatedly select the same stage of the cycle.

### 5.12.2 Household Survey

Suppose a list contains 2,000 households and a sample of 100 is required.

$$
k=\frac{2000}{100}=20.
$$

A random start is selected from 1 to 20. If the random start is 8, the selected households are at positions 8, 28, 48, and so on.

The list should be checked for ordering patterns that may be related to household income, locality or other survey variables.

## 5.13 Summary of Important Formulae

| Quantity | Formula |
|---|---|
| Sampling interval, when \(N\) is divisible by \(n\) | \(k=N/n\) |
| Random start | \(r\in\{1,2,\ldots,k\}\) |
| Selected positions | \(r,r+k,\ldots,r+(n-1)k\) |
| First-order inclusion probability | \(\pi_i=1/k=n/N\) |
| Systematic sample mean | \(\bar y_{sys}=(1/n)\sum_{j=0}^{n-1}Y_{r+jk}\) |
| Expected value | \(E(\bar y_{sys})=\bar Y\) |
| Design variance for \(N=nk\) | \(V(\bar y_{sys})=(1/k)\sum_{r=1}^{k}(\bar y_r-\bar Y)^2\) |

## 5.14 Review Questions

1. Define systematic sampling.
2. What is the sampling interval?
3. Explain the steps involved in selecting a systematic sample.
4. What is a random start? How is it selected?
5. Derive the first-order inclusion probability under the standard systematic design.
6. Show that the systematic sample mean is an unbiased estimator of the population mean when \(N=nk\).
7. Explain why the population ordering is important.
8. What is periodicity? How can it affect a systematic sample?
9. Distinguish between linear and circular systematic sampling.
10. Why is variance estimation from a single systematic sample difficult?
11. State the advantages and limitations of systematic sampling.
12. Give two applications of systematic sampling in science or industry.

## 5.15 Practice Problems

**Problem 1: Sample selection**

A factory produces 500 components. A sample of 50 components is required using systematic sampling.

1. Calculate the sampling interval.
2. If the random start is 6, list the first ten selected positions.
3. State the first-order inclusion probability of each unit under the standard design.

**Problem 2: Household survey**

A village has 900 households listed in an ordered register. A sample of 30 households is to be selected.

1. Calculate the sampling interval.
2. If the random start is 17, write the selected positions.
3. Explain why the ordering of the household register should be examined.

**Problem 3: Unbiasedness**

For a population of size \(N=nk\), explain why the \(k\) possible systematic samples collectively cover every population unit exactly once. Use this result to show that the expected systematic sample mean equals the population mean.

**Problem 4: Periodicity**

A production line has a repeating cycle of 12 components, and an inspector plans to select every 12th component.

1. Explain why this may be problematic.
2. Suggest how the sampling design could be modified to reduce the risk.

**Problem 5: Comparison**

Compare simple random sampling and systematic sampling with respect to selection procedure, population ordering, sample coverage and variance estimation.

## 5.16 References

1. Cochran, W. G. (1977). *Sampling Techniques* (3rd ed.). John Wiley & Sons.
2. Lohr, S. L. (2021). *Sampling: Design and Analysis* (3rd ed.). Chapman & Hall/CRC.
3. Thompson, S. K. (2012). *Sampling* (3rd ed.). John Wiley & Sons.
