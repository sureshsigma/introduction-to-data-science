# Chapter 4: Stratified Sampling

## 4.1 Why Is Stratified Sampling Useful in Real Life?

Consider a semiconductor manufacturing plant that produces three types of components: diodes, transistors and integrated circuits. The quality characteristics and defect rates may differ substantially across these product categories. If a quality engineer selects one simple random sample from the entire production population, some product categories may be represented inadequately.

A better approach is to divide the production population into meaningful groups and select a sample from every group. For example, the engineer may form three strata:

- Stratum 1: Diodes
- Stratum 2: Transistors
- Stratum 3: Integrated circuits

A sample is then selected independently from each stratum. This approach ensures that every important category is represented.

The same idea is useful in many other situations:

- **Agriculture:** Divide farms by soil type or farm size before sampling crop yield.
- **Education:** Divide students by programme or year of study before surveying academic performance.
- **Banking:** Divide loan accounts by product type, such as home loans, vehicle loans and personal loans, before estimating default behaviour.
- **Public health:** Divide a population by age group before estimating the prevalence of a health condition.
- **Environmental science:** Divide a study region into zones based on altitude, land use or vegetation type before measuring pollution or biodiversity.

These examples illustrate the main purpose of stratification: to ensure that important subgroups are represented in the sample and, when the strata are well formed, to improve the precision of estimates.

## 4.2 Meaning and Definition of Stratified Sampling

Stratified sampling is a probability sampling method in which the population is divided into non-overlapping and collectively exhaustive groups called **strata**. A separate sample is selected from each stratum using a probability sampling method, commonly simple random sampling.

The groups are called strata (singular: stratum).

Suppose a population contains $N$ units. It is divided into $L$ strata, with the following sizes:

$$
N_1,N_2,\ldots,N_L.
$$

The total population size is

$$
N=\sum_{h=1}^{L}N_h.
$$

A sample of size $n_h$ is selected from stratum $h$. The total sample size is

$$
n=\sum_{h=1}^{L}n_h.
$$

Here:

- $L$ = number of strata
- $N_h$ = population size of stratum $h$
- $n_h$ = sample size selected from stratum $h$
- $N$ = total population size
- $n$ = total sample size

In this chapter, simple random sampling without replacement (SRSWOR) is assumed within each stratum unless stated otherwise.

### 4.2.1 Main Characteristics

1. The population is divided into strata before sample selection.
2. Every population unit belongs to exactly one stratum.
3. The strata do not overlap.
4. Every stratum is represented in the final sample.
5. Sampling is carried out separately within each stratum.
6. The sample sizes allocated to different strata need not be equal.
7. The results from the strata are combined using appropriate weights to estimate a population characteristic.

### 4.2.2 Stratified Sampling and Simple Random Sampling

In simple random sampling, units are selected directly from the entire population. In stratified sampling, the population is first divided into strata and sampling is conducted separately within each stratum.

| Simple random sampling | Stratified sampling |
|---|---|
| The population is treated as one group. | The population is divided into strata. |
| A sample is selected from the entire population. | A sample is selected from every stratum. |
| Some subgroups may be under-represented by chance. | All defined strata are represented. |
| Precision depends on variation in the whole population. | Precision can improve when units are similar within strata and strata differ from one another. |

## 4.3 Formation of Strata

The formation of strata is one of the most important steps in stratified sampling. The quality of the final estimates depends substantially on how the population is divided.

A good stratification variable should help create groups that are internally similar with respect to the characteristic being studied.

### 4.3.1 Principles for Forming Strata

**1. Mutual exclusiveness**

Each population unit must belong to only one stratum. A unit must not be counted in two different strata.

**2. Exhaustiveness**

Every population unit must be assigned to some stratum. No unit should be left outside the classification.

**3. Relevance to the study variable**

The variable used to form strata should be related to the characteristic being estimated.

**4. Availability of information**

The information required to classify population units into strata should be available before sample selection.

**5. Practical feasibility**

The number and definition of strata should be manageable. Too many very small strata may make the survey difficult to administer.

### 4.3.2 Examples of Stratification Variables

| Study objective | Possible stratification variable | Possible strata |
|---|---|---|
| Estimate student performance | Academic programme | Statistics, Mathematics, Physics, Chemistry |
| Estimate crop yield | Soil type | Black soil, red soil, laterite soil |
| Estimate component defect rate | Product category | Diodes, transistors, ICs |
| Estimate household expenditure | Monthly income | Low, middle, high income groups |
| Estimate loan default rate | Loan product | Home, vehicle, personal loans |

The choice of stratification variable must be guided by the objective of the study. For example, if the objective is to estimate the average defect rate of different semiconductor product categories, product category may be a useful stratification variable.

## 4.4 Within-Stratum Homogeneity and Between-Stratum Differences

A good stratification scheme aims for:

- **High similarity within each stratum**, and
- **Meaningful differences between strata**.

These two ideas are central to understanding why stratified sampling can improve precision.

### 4.4.1 Within-Stratum Homogeneity

Within-stratum homogeneity means that the units within a particular stratum are similar with respect to the study variable.

For example, suppose a semiconductor manufacturer measures the forward voltage of a particular type of diode. If the diodes in one production batch are manufactured under similar conditions, their forward voltages may show relatively low variation. That batch may form a reasonably homogeneous stratum.

The population variance within stratum $h$ is denoted by $S_h^2$:

$$
S_h^2=\frac{1}{N_h-1}
\sum_{i=1}^{N_h}(Y_{hi}-\bar Y_h)^2,
$$

where

$$
\bar Y_h=\frac{1}{N_h}\sum_{i=1}^{N_h}Y_{hi}.
$$

A smaller value of $S_h^2$ indicates less variation among units within that stratum.

### 4.4.2 Between-Stratum Differences

Between-stratum differences mean that the average values of the study variable differ across strata.

For example, the average forward voltage may differ between two diode product categories. If the categories have different average values, separating them into strata can help explain the variation in the overall population.

The mean of stratum $h$ is $\bar Y_h$. Differences among

$$
\bar Y_1,\bar Y_2,\ldots,\bar Y_L
$$

represent differences between stratum means.

### 4.4.3 Illustration

Suppose a population consists of students from three academic programmes. Marks in each programme are relatively similar, but the average marks differ across programmes. Dividing students by programme may produce:

- relatively low variation within each programme;
- different average marks between programmes.

This is a useful stratification structure.

**Important:** Stratification is not automatically more precise in every situation. Its advantage depends on the relationship between the stratification variable and the study variable, the allocation of the sample, and the sampling design.

## 4.5 Notation Used in Stratified Sampling

The following notation will be used throughout the chapter.

| Symbol | Meaning |
|---|---|
| $L$ | Number of strata |
| $N$ | Total population size |
| $N_h$ | Population size of stratum $h$ |
| $n$ | Total sample size |
| $n_h$ | Sample size from stratum $h$ |
| $W_h$ | Population weight of stratum $h$ |
| $\bar Y_h$ | Population mean of stratum $h$ |
| $\bar y_h$ | Sample mean of stratum $h$ |
| $S_h^2$ | Population variance within stratum $h$, with denominator $N_h-1$ |
| $f_h$ | Sampling fraction in stratum $h$, $n_h/N_h$ |

The population weight of stratum $h$ is

$$
W_h=\frac{N_h}{N}.
$$

Since the stratum sizes add up to the population size,

$$
\sum_{h=1}^{L}W_h=1.
$$

The total sample size is

$$
n=\sum_{h=1}^{L}n_h.
$$

## 4.6 Estimation of the Population Mean

The population mean is the weighted average of the stratum population means.

Since the population is divided into $L$ strata,

$$
\bar Y=\frac{1}{N}\sum_{h=1}^{L}\sum_{i=1}^{N_h}Y_{hi}.
$$

Within stratum $h$,

$$
\sum_{i=1}^{N_h}Y_{hi}=N_h\bar Y_h.
$$

Therefore,

$$
\bar Y=\frac{1}{N}\sum_{h=1}^{L}N_h\bar Y_h.
$$

Using $W_h=N_h/N$,

$$
\boxed{\bar Y=\sum_{h=1}^{L}W_h\bar Y_h}.
$$

The corresponding estimator based on the sample is

$$
\boxed{\bar y_{st}=\sum_{h=1}^{L}W_h\bar y_h}.
$$

This is called the **stratified sample mean**.

The estimator uses the population weights, not the sample proportions, unless the allocation is proportional. This weighting is important when different sample sizes are selected from different strata.

### 4.6.1 Estimation of the Population Total

The population total is

$$
Y=\sum_{h=1}^{L}N_h\bar Y_h.
$$

An estimator of the population total is

$$
\boxed{\hat Y_{st}=\sum_{h=1}^{L}N_h\bar y_h}.
$$

The estimated population total is obtained by estimating the total within each stratum and adding those estimates.

## 4.7 Expected Value of the Stratified Sample Mean

We now show that the stratified sample mean is an unbiased estimator of the population mean when SRSWOR is used independently within each stratum.

The estimator is

$$
\bar y_{st}=\sum_{h=1}^{L}W_h\bar y_h.
$$

Taking expectation on both sides,

$$
E(\bar y_{st})
=E\left(\sum_{h=1}^{L}W_h\bar y_h\right).
$$

Since the weights $W_h$ are fixed population quantities,

$$
E(\bar y_{st})
=\sum_{h=1}^{L}W_hE(\bar y_h).
$$

Under SRSWOR within stratum $h$, the sample mean is unbiased for the stratum population mean:

$$
E(\bar y_h)=\bar Y_h.
$$

Therefore,

$$
E(\bar y_{st})
=\sum_{h=1}^{L}W_h\bar Y_h.
$$

But

$$
\bar Y=\sum_{h=1}^{L}W_h\bar Y_h.
$$

Hence,

$$
\boxed{E(\bar y_{st})=\bar Y}.
$$

Thus, the stratified sample mean is an unbiased estimator of the population mean.

## 4.8 Variance of the Stratified Sample Mean

Assume that independent SRSWOR samples are selected from the different strata.

The stratified sample mean is

$$
\bar y_{st}=\sum_{h=1}^{L}W_h\bar y_h.
$$

The samples drawn from different strata are independent. Therefore, the variance of the weighted sum is the sum of the weighted variances:

$$
V(\bar y_{st})
=\sum_{h=1}^{L}W_h^2V(\bar y_h).
$$

For SRSWOR within stratum $h$, the variance of the sample mean is

$$
V(\bar y_h)
=\left(1-\frac{n_h}{N_h}\right)\frac{S_h^2}{n_h}.
$$

Substituting this expression,

$$
\boxed{
V(\bar y_{st})
=\sum_{h=1}^{L}W_h^2
\left(1-\frac{n_h}{N_h}\right)
\frac{S_h^2}{n_h}
}.
$$

This is the variance of the stratified sample mean under independent SRSWOR within each stratum.

The factor

$$
1-\frac{n_h}{N_h}
$$

is the finite population correction for stratum $h$. It reflects the reduction in sampling variance when sampling without replacement from a finite stratum.

An estimator of this variance can be obtained by replacing the unknown population variance $S_h^2$ with the sample variance $s_h^2$:

$$
\widehat{V}(\bar y_{st})
=\sum_{h=1}^{L}W_h^2
\left(1-\frac{n_h}{N_h}\right)
\frac{s_h^2}{n_h},
$$

where

$$
s_h^2=\frac{1}{n_h-1}
\sum_{i=1}^{n_h}(y_{hi}-\bar y_h)^2.
$$

The estimated standard error is

$$
SE(\bar y_{st})=
\sqrt{\widehat{V}(\bar y_{st})}.
$$

## 4.9 Allocation of Sample Size Among Strata

After deciding the total sample size $n$, the researcher must decide how many units to select from each stratum.

This is called **sample allocation**.

The allocation must satisfy

$$
\sum_{h=1}^{L}n_h=n.
$$

Different allocation methods may produce different levels of precision and cost.

### 4.9.1 Equal Allocation

In equal allocation, the same number of sample units is selected from every stratum:

$$
n_h=\frac{n}{L}.
$$

This allocation is straightforward, but it may not be efficient when stratum sizes or within-stratum variances differ substantially.

If $n/L$ is not an integer, the sample sizes can be rounded while ensuring that their sum remains $n$.

### 4.9.2 Proportional Allocation

In proportional allocation, the sample size assigned to each stratum is proportional to its population size.

The allocation is

$$
\boxed{n_h=n\frac{N_h}{N}=nW_h}.
$$

Thus, each stratum contributes the same proportion of its population to the sample:

$$
\frac{n_h}{N_h}=\frac{n}{N}.
$$

**Example:** Suppose a college has 1,000 students distributed across three programmes:

| Programme | Population size |
|---|---:|
| Statistics | 400 |
| Mathematics | 350 |
| Physics | 250 |
| Total | 1,000 |

A sample of 100 students is required.

For Statistics,

$$
n_1=100\left(\frac{400}{1000}\right)=40.
$$

For Mathematics,

$$
n_2=100\left(\frac{350}{1000}\right)=35.
$$

For Physics,

$$
n_3=100\left(\frac{250}{1000}\right)=25.
$$

Therefore, the proportional allocation is:

| Programme | $N_h$ | $W_h$ | $n_h$ |
|---|---:|---:|---:|
| Statistics | 400 | 0.40 | 40 |
| Mathematics | 350 | 0.35 | 35 |
| Physics | 250 | 0.25 | 25 |
| Total | 1,000 | 1.00 | 100 |

Every programme is represented in the sample in the same proportion as in the population.

### 4.9.3 Variance Under Proportional Allocation

Under proportional allocation,

$$
n_h=nW_h=n\frac{N_h}{N}.
$$

Therefore,

$$
\frac{n_h}{N_h}=\frac{n}{N}
$$

and

$$
1-\frac{n_h}{N_h}=1-\frac{n}{N}.
$$

Starting with the variance formula,

$$
V(\bar y_{st})
=\sum_{h=1}^{L}W_h^2
\left(1-\frac{n_h}{N_h}\right)\frac{S_h^2}{n_h}.
$$

Substitute $n_h=nW_h$:

$$
V(\bar y_{st})
=\sum_{h=1}^{L}W_h^2
\left(1-\frac{n}{N}\right)\frac{S_h^2}{nW_h}.
$$

Taking the common factor outside the summation,

$$
\boxed{
V(\bar y_{st})
=\frac{1-n/N}{n}
\sum_{h=1}^{L}W_hS_h^2
}.
$$

This formula gives the variance under proportional allocation and independent SRSWOR within strata.

### 4.9.4 Neyman Allocation (Optimum Allocation for Equal Unit Costs)

When the costs per sampled unit are equal across strata and the total sample size is fixed, an allocation that reduces the variance is to assign sample sizes in proportion to both stratum size and within-stratum standard deviation.

The allocation is

$$
\boxed{
n_h=n\frac{N_hS_h}{\sum_{j=1}^{L}N_jS_j}
},
$$

where $S_h=\sqrt{S_h^2}$ is the within-stratum standard deviation.

This is commonly called Neyman allocation.

A larger sample is assigned to a stratum when:
- the stratum contains more population units; or
- the study variable has greater variation within that stratum.

Neyman allocation is an optimum allocation under the stated equal-cost conditions. If the cost per sampled unit differs across strata, a cost-adjusted allocation is needed.

### 4.9.5 Practical Notes on Allocation

1. The allocated sample sizes must add up to the required total sample size.
2. Rounding may be necessary because sample sizes must be whole numbers.
3. Every stratum should receive a feasible sample size.
4. If a stratum is very small, its allocation may need to be adjusted.
5. Proportional allocation is simple and preserves population proportions.
6. Neyman allocation uses both stratum size and within-stratum variability.
7. The appropriate method depends on the survey objective, available information and cost constraints.

## 4.10 Worked Numerical Example: Proportional Allocation

A university has 600 students distributed across three academic programmes. A sample of 60 students is to be selected using stratified sampling with proportional allocation.

| Programme | Population size $N_h$ |
|---|---:|
| Statistics | 300 |
| Mathematics | 180 |
| Physics | 120 |
| Total | 600 |

### Step 1: Calculate the stratum weights

For Statistics,

$$
W_1=\frac{300}{600}=0.50.
$$

For Mathematics,

$$
W_2=\frac{180}{600}=0.30.
$$

For Physics,

$$
W_3=\frac{120}{600}=0.20.
$$

### Step 2: Calculate sample sizes

The proportional allocation formula is

$$
n_h=n\frac{N_h}{N}.
$$

Statistics:

$$
n_1=60\left(\frac{300}{600}\right)=30.
$$

Mathematics:

$$
n_2=60\left(\frac{180}{600}\right)=18.
$$

Physics:

$$
n_3=60\left(\frac{120}{600}\right)=12.
$$

The final allocation is:

| Programme | $N_h$ | $W_h$ | $n_h$ |
|---|---:|---:|---:|
| Statistics | 300 | 0.50 | 30 |
| Mathematics | 180 | 0.30 | 18 |
| Physics | 120 | 0.20 | 12 |
| Total | 600 | 1.00 | 60 |

### Step 3: Interpret the result

The sample contains 30 Statistics students, 18 Mathematics students and 12 Physics students. These sample counts preserve the population proportions of 50%, 30% and 20%, respectively.

## 4.11 Worked Numerical Example: Estimating the Population Mean

A semiconductor testing laboratory has three categories of components. The laboratory wants to estimate the average measured characteristic of all components. A sample is selected independently from each category.

The following information is available:

| Stratum | $N_h$ | $n_h$ | Sample mean $\bar y_h$ |
|---|---:|---:|---:|
| Diodes | 100 | 10 | 0.70 |
| Transistors | 200 | 20 | 0.80 |
| Integrated circuits | 300 | 30 | 0.90 |
| Total | 600 | 60 | — |

### Step 1: Calculate the weights

$$
W_1=\frac{100}{600}=\frac16,
\quad
W_2=\frac{200}{600}=\frac13,
\quad
W_3=\frac{300}{600}=\frac12.
$$

### Step 2: Apply the stratified mean estimator

$$
\bar y_{st}=\sum_{h=1}^{3}W_h\bar y_h.
$$

Therefore,

$$
\bar y_{st}
=\frac16(0.70)+\frac13(0.80)+\frac12(0.90).
$$

$$
=0.1167+0.2667+0.4500.
$$

Hence,

$$
\boxed{\bar y_{st}=0.8334\text{ (approximately)}}.
$$

The estimated population mean is approximately 0.8333. The small difference in the displayed intermediate sum is due to rounding.

## 4.12 Worked Numerical Example: Variance of the Stratified Mean

Consider the same three-stratum population. Suppose the within-stratum population variances are:

| Stratum | $N_h$ | $n_h$ | $S_h^2$ |
|---|---:|---:|---:|
| Diodes | 100 | 10 | 0.04 |
| Transistors | 200 | 20 | 0.09 |
| Integrated circuits | 300 | 30 | 0.16 |

The weights are

$$
W_1=\frac16,\quad W_2=\frac13,\quad W_3=\frac12.
$$

The variance estimator using the known population variances is

$$
V(\bar y_{st})
=\sum_{h=1}^{3}W_h^2
\left(1-\frac{n_h}{N_h}\right)\frac{S_h^2}{n_h}.
$$

For Diodes:

$$
V_1=
\left(\frac16\right)^2
\left(1-\frac{10}{100}\right)
\frac{0.04}{10}.
$$

$$
V_1=\frac{1}{36}(0.90)(0.004)=0.0001.
$$

For Transistors:

$$
V_2=
\left(\frac13\right)^2
\left(1-\frac{20}{200}\right)
\frac{0.09}{20}.
$$

$$
V_2=\frac19(0.90)(0.0045)=0.00045.
$$

For Integrated circuits:

$$
V_3=
\left(\frac12\right)^2
\left(1-\frac{30}{300}\right)
\frac{0.16}{30}.
$$

$$
V_3=\frac14(0.90)(0.0053333)=0.0012.
$$

Adding the three components,

$$
V(\bar y_{st})=0.0001+0.00045+0.0012.
$$

Therefore,

$$
\boxed{V(\bar y_{st})=0.00175}.
$$

The standard error is

$$
SE(\bar y_{st})=\sqrt{0.00175}
$$

$$
\boxed{SE(\bar y_{st})\approx0.04183}.
$$

## 4.13 Advantages and Limitations of Stratified Sampling

### Advantages

1. Ensures representation of all important strata.
2. Can improve precision when strata are internally homogeneous and differ from one another.
3. Allows separate estimates for individual strata.
4. Supports comparisons between groups.
5. Allows different sampling fractions for different strata.
6. Can improve fieldwork organisation when strata correspond to identifiable groups.

### Limitations

1. Information is required to classify the population into strata before sampling.
2. Poorly chosen strata may provide little improvement in precision.
3. Planning and administration can be more complex than simple random sampling.
4. Separate sampling frames may be required for different strata.
5. Very small strata may create allocation and estimation difficulties.
6. Incorrect population weights can lead to incorrect combined estimates.

## 4.14 Summary of Important Formulae

| Quantity | Formula |
|---|---|
| Total population size | $N=\sum_{h=1}^{L}N_h$ |
| Total sample size | $n=\sum_{h=1}^{L}n_h$ |
| Stratum weight | $W_h=N_h/N$ |
| Population mean | $\bar Y=\sum_{h=1}^{L}W_h\bar Y_h$ |
| Stratified sample mean | $\bar y_{st}=\sum_{h=1}^{L}W_h\bar y_h$ |
| Estimated population total | $\hat Y_{st}=\sum_{h=1}^{L}N_h\bar y_h$ |
| Expected value | $E(\bar y_{st})=\bar Y$ |
| Variance | $V(\bar y_{st})=\sum_{h=1}^{L}W_h^2(1-n_h/N_h)S_h^2/n_h$ |
| Equal allocation | $n_h=n/L$ |
| Proportional allocation | $n_h=nN_h/N=nW_h$ |
| Neyman allocation | $n_h=nN_hS_h/\sum_{j=1}^{L}N_jS_j$ |

## 4.15 Review Questions

1. Define stratified sampling.
2. What is a stratum? State the requirements for forming strata.
3. Explain within-stratum homogeneity and between-stratum differences.
4. Why should strata be mutually exclusive and collectively exhaustive?
5. Distinguish between simple random sampling and stratified sampling.
6. Define the population weight of a stratum.
7. Derive the estimator of the population mean under stratified sampling.
8. Show that the stratified sample mean is an unbiased estimator of the population mean.
9. Derive the variance of the stratified sample mean under independent SRSWOR within each stratum.
10. Explain equal allocation and proportional allocation.
11. What is Neyman allocation? State the conditions under which it is optimal.
12. Give two scientific or industrial applications of stratified sampling.

## 4.16 Practice Problems

**Problem 1: Proportional allocation**

A university has 800 students: 400 from Statistics, 240 from Mathematics and 160 from Physics. A sample of 80 students is to be selected using proportional allocation.

Find the sample size to be selected from each programme.

**Problem 2: Stratified sample mean**

A population is divided into three strata as follows:

| Stratum | $N_h$ | $\bar y_h$ |
|---|---:|---:|
| A | 100 | 20 |
| B | 200 | 25 |
| C | 300 | 30 |

Calculate the estimated population mean using the stratified mean estimator.

**Problem 3: Variance**

A population has two strata with the following information:

| Stratum | $N_h$ | $n_h$ | $S_h^2$ |
|---|---:|---:|---:|
| 1 | 100 | 10 | 16 |
| 2 | 200 | 20 | 25 |

Calculate the variance and standard error of the stratified sample mean.

**Problem 4: Compare allocation methods**

A population of 500 units is divided into two strata:

| Stratum | $N_h$ | $S_h$ |
|---|---:|---:|
| 1 | 300 | 2 |
| 2 | 200 | 5 |

The total sample size is 50. Calculate the allocation under:
1. Proportional allocation.
2. Neyman allocation, assuming equal unit costs.

**Problem 5: Formation of strata**

A researcher wants to estimate the average power consumption of electronic devices used in households. Suggest a suitable stratification variable, explain how strata could be formed, and discuss why the proposed groups may improve the representation of the population.

## 4.17 References

1. Cochran, W. G. (1977). *Sampling Techniques* (3rd ed.). John Wiley & Sons.
2. Lohr, S. L. (2021). *Sampling: Design and Analysis* (3rd ed.). Chapman & Hall/CRC.
3. Sharma, S. (2000). *Applied Multivariate Techniques*. John Wiley & Sons. (For general statistical background; not a primary source for the sampling formulae.)
