# Chapter 6: Cluster Sampling

## 6.1 Why Is Cluster Sampling Useful in Real Life?

Suppose a research team wants to study drinking-water quality in a district containing 200 villages. Visiting every village may require considerable travel, time and expense. Instead, the team can randomly select a smaller number of villages and examine all households or water sources in the selected villages.

Here, villages act as **clusters**. The researcher selects groups rather than selecting individual households directly from the entire district.

Cluster sampling is useful when the population is geographically spread out, a complete list of individual units is difficult or expensive to prepare, or natural groups such as villages, schools, hospitals, factories and production batches are available.

Examples include:
- **Public health:** Selecting villages and examining all households in selected villages.
- **Education:** Selecting schools and collecting information from all students in selected schools.
- **Agriculture:** Selecting farms or geographical blocks and studying all plots in selected units.
- **Environmental science:** Selecting river sections and measuring all specified monitoring points within them.
- **Manufacturing:** Selecting production batches and inspecting all units in selected batches.

The main idea is to select groups of population units. In one-stage cluster sampling, every unit within each selected cluster is studied.

## 6.2 Meaning and Definition of Cluster Sampling

Cluster sampling is a probability sampling method in which the population is divided into non-overlapping groups called **clusters**. A sample of clusters is selected randomly, and information is collected from the population elements belonging to the selected clusters.

A cluster is a group of population elements. Examples include villages, schools, hospitals, households within geographical blocks and production batches.

In **one-stage cluster sampling**, a sample of clusters is selected and every element in each selected cluster is observed.

### 6.2.1 Basic Terminology

- **Population element:** The individual unit about which information is required, such as a student, household, component or patient.
- **Cluster:** A group of population elements, such as a school or village.
- **Cluster sampling unit:** The group selected at the sampling stage.
- **One-stage cluster sampling:** A design in which clusters are selected and all elements in the selected clusters are studied.

### 6.2.2 Population Structure and Notation

Before developing the formulae for cluster sampling, it is important to understand how the population is arranged and what each symbol represents.

Suppose a district contains a number of villages. Each village contains several households, and the researcher wants to estimate the average monthly electricity consumption per household.

In this example:

- The **district** is the target population.
- Each **village** is a cluster.
- Each **household** is a population element.
- Monthly electricity consumption is the study variable.

Assume that the population is divided into $M$ clusters. The clusters are numbered

$$
1,2,3,\ldots,M.
$$

The number of clusters in the population is denoted by $M$. For example, if the district has 40 villages, then

$$
M=40.
$$

A sample of $m$ clusters is selected from these $M$ clusters. If 5 villages are selected from the 40 villages, then

$$
m=5.
$$

The sample of clusters is selected using a specified probability sampling method. In this chapter, we assume simple random sampling without replacement (SRSWOR) of clusters.

#### Meaning of $N_i$: Number of elements in cluster $i$

Let $N_i$ denote the number of population elements belonging to cluster $i$.

For example, if village 1 contains 120 households, then

$$
N_1=120.
$$

If village 2 contains 95 households, then

$$
N_2=95.
$$

Cluster sizes may be equal or unequal. In general, the number of elements can differ from one cluster to another:

$$
N_1,N_2,\ldots,N_M.
$$

#### Meaning of $N$: Total number of population elements

The total population size, measured in terms of individual elements, is obtained by adding the sizes of all clusters:

$$
N=\sum_{i=1}^{M}N_i.
$$

For example, suppose a small population contains three villages with the following numbers of households:

| Cluster (village) | Number of households |
|---|---:|
| Village 1 | $N_1=4$ |
| Village 2 | $N_2=5$ |
| Village 3 | $N_3=3$ |
| Total | $N=12$ |

Then

$$
N=N_1+N_2+N_3=4+5+3=12.
$$

Notice the distinction:

- $M$ counts the **clusters**.
- $N$ counts the **individual population elements across all clusters**.

They are not generally equal. In the example above, $M=3$, whereas $N=12$.

#### Meaning of $Y_{ij}$: Value of the study variable for element $j$ in cluster $i$

The symbol $Y_{ij}$ represents the value of the characteristic being studied for the $j$-th element in the $i$-th cluster.

The two subscripts identify the element:

- The first subscript $i$ identifies the cluster.
- The second subscript $j$ identifies the element within that cluster.

For example, if the study variable is monthly household electricity consumption (in kWh), then:

- $Y_{11}$ is the electricity consumption of household 1 in village 1.
- $Y_{12}$ is the electricity consumption of household 2 in village 1.
- $Y_{21}$ is the electricity consumption of household 1 in village 2.

The number of possible values of $j$ depends on the size of the cluster. In cluster $i$,

$$
j=1,2,\ldots,N_i.
$$

Therefore, the study-variable values in cluster $i$ are

$$
Y_{i1},Y_{i2},\ldots,Y_{iN_i}.
$$

#### Meaning of $T_i$: Total of the study variable in cluster $i$

The cluster total is obtained by adding the study-variable values of all elements belonging to that cluster:

$$
T_i=\sum_{j=1}^{N_i}Y_{ij}.
$$

For example, suppose village 1 contains four households, and their monthly electricity consumption values are 80, 100, 120 and 100 kWh. Then

$$
T_1=80+100+120+100=400\text{ kWh}.
$$

Thus, $T_1$ is the total monthly electricity consumption of all households in village 1.

#### Meaning of $T$: Total of the study variable in the entire population

The population total is obtained by adding the totals of all $M$ clusters:

$$
T=\sum_{i=1}^{M}T_i.
$$

Equivalently, by substituting the expression for each cluster total,

$$
T=\sum_{i=1}^{M}\sum_{j=1}^{N_i}Y_{ij}.
$$

This is the total value of the study variable across every population element.

#### Meaning of $\bar Y$: Population element mean

The population mean is the total value of the study variable divided by the total number of population elements:

$$
\bar Y=\frac{T}{N}.
$$

For the electricity-consumption example, if the total consumption of all households is 48,000 kWh and the population contains 400 households, then

$$
\bar Y=\frac{48000}{400}=120\text{ kWh}.
$$

This is the average monthly electricity consumption per household.

#### Summary of notation

| Symbol | Meaning | Unit in the household example |
|---|---|---|
| $M$ | Total number of clusters in the population | Villages |
| $m$ | Number of clusters selected in the sample | Selected villages |
| $i$ | Index identifying a cluster | $i=1,\ldots,M$ |
| $N_i$ | Number of elements in cluster $i$ | Households in village $i$ |
| $N$ | Total number of population elements, $N=\sum_{i=1}^{M}N_i$ | Households in all villages |
| $j$ | Index identifying an element within cluster $i$ | $j=1,\ldots,N_i$ |
| $Y_{ij}$ | Study-variable value for element $j$ in cluster $i$ | Electricity consumption of a household |
| $T_i$ | Total study-variable value in cluster $i$ | Total consumption in village $i$ |
| $T$ | Total study-variable value in the population | Total consumption in all villages |
| $\bar Y$ | Population mean per element, $T/N$ | Average consumption per household |

The notation can be visualised as follows:

$$
\underbrace{
\left(Y_{11},Y_{12},\ldots,Y_{1N_1}\right)
}_{\text{Cluster 1}}
,\quad
\underbrace{
\left(Y_{21},Y_{22},\ldots,Y_{2N_2}\right)
}_{\text{Cluster 2}}
,\quad \ldots,\quad
\underbrace{
\left(Y_{M1},Y_{M2},\ldots,Y_{MN_M}\right)
}_{\text{Cluster }M}.
$$

Each group represents one cluster. The values inside a group are the observations for the individual elements belonging to that cluster.

**Keep the two population counts separate:** $M$ is the number of clusters, while $N$ is the total number of elements. This distinction is essential in all subsequent estimation formulae.

## 6.3 Formation of Clusters

Clusters are usually based on naturally existing groups or practical geographical and administrative units.

| Study objective | Possible clusters |
|---|---|
| Study student performance | Schools or colleges |
| Study rural household conditions | Villages |
| Study hospital services | Hospitals |
| Study crop production | Farms or geographical blocks |
| Study water quality | River sections or sampling sites |
| Study manufacturing quality | Production batches or shifts |

### 6.3.1 Principles for Forming Clusters

**1. Mutual exclusiveness**

Each population element should belong to only one cluster. Clusters should not overlap.

**2. Exhaustiveness**

Every element in the target population should belong to one of the defined clusters.

**3. Clear identification**

Each cluster should have a clear boundary or membership definition. For example, the geographical boundary of a village or the list of students belonging to a school should be identifiable.

**4. Practical feasibility**

Clusters should be convenient to identify, select and visit. Geographical proximity can reduce travel and fieldwork costs.

**5. Suitability for the study objective**

Clusters should correspond to meaningful units for the study. Schools may be appropriate clusters for a study of school facilities, while villages may be appropriate for a rural household survey.

### 6.3.2 How Should Units Within Clusters Be Related?

Unlike stratified sampling, cluster sampling does not require every cluster to be internally homogeneous. In many applications, it is useful for each cluster to contain a mixture of the types of elements found in the wider population.

For example, a village may contain households with different income levels, occupations and family sizes. If each selected village includes a reasonable mixture of household types, studying several villages may provide information about the wider population.

This is a design objective, not a guarantee. In practice, clusters may differ substantially from one another, and elements within a cluster may be similar. Such within-cluster similarity affects the precision of estimates.

## 6.4 One-Stage Cluster Sampling

One-stage cluster sampling is a design in which a sample of clusters is selected and all elements within each selected cluster are included in the sample.

The procedure is as follows.

**Step 1: Define the target population.** Identify the population elements about which information is required.

**Step 2: Divide the population into clusters.** Create a list of non-overlapping and collectively exhaustive clusters.

**Step 3: Prepare a list of clusters.** Assign an identification number to every cluster.

**Step 4: Decide the number of clusters.** Choose the required number, $m$.

**Step 5: Select clusters randomly.** For example, use SRSWOR to select $m$ clusters from the $M$ available clusters.

**Step 6: Observe every element in selected clusters.** Collect information from all population elements belonging to the selected clusters.

### 6.4.1 Example

A district has 40 villages. A research team randomly selects 5 villages and surveys every household in each selected village.

- Total clusters: $M=40$ villages.
- Selected clusters: $m=5$ villages.
- Population elements: households.
- Selection within selected clusters: all households are surveyed.

This is one-stage cluster sampling because only the villages are sampled, and every household in each selected village is included.

## 6.5 Estimation in One-Stage Cluster Sampling

The following results apply when $m$ clusters are selected by SRSWOR from $M$ clusters and all elements in each selected cluster are observed.

### 6.5.1 Estimator of the Population Total

Let $s$ denote the set of selected clusters. The sample mean of the cluster totals is

$$
\bar t_s=\frac{1}{m}\sum_{i\in s}T_i.
$$

An estimator of the population total is

$$
\boxed{\hat T=M\bar t_s
=\frac{M}{m}\sum_{i\in s}T_i}.
$$

This is the expansion estimator for equal-probability cluster selection.

### 6.5.2 Estimator of the Population Mean

Since the population mean is $T/N$, its estimator is

$$
\boxed{
\hat{\bar Y}_{cl}
=\frac{\hat T}{N}
=\frac{M}{mN}\sum_{i\in s}T_i
}.
$$

If cluster sizes are equal, with $N_i=b$ for every cluster, then $N=Mb$. In that special case,

$$
\hat{\bar Y}_{cl}
=\frac{1}{mb}\sum_{i\in s}T_i.
$$

This is the average of all observed element values in the selected clusters because each selected cluster contains the same number of elements.

**Important:** If cluster sizes are unequal, simply taking the unweighted average of the selected cluster means is not generally an unbiased estimator of the population element mean. The estimator above uses cluster totals and the known total population size $N$.

### 6.5.3 Unbiasedness of the Estimated Population Total

Under SRSWOR of $m$ clusters from $M$ clusters, each cluster has inclusion probability $m/M$.

The estimator of the total is

$$
\hat T=\frac{M}{m}\sum_{i\in s}T_i.
$$

Taking expectation,

$$
E(\hat T)
=\frac{M}{m}E\left(\sum_{i\in s}T_i\right).
$$

Each cluster total is included with probability $m/M$. Therefore,

$$
E\left(\sum_{i\in s}T_i\right)
=\frac{m}{M}\sum_{i=1}^{M}T_i.
$$

Since $\sum_{i=1}^{M}T_i=T$,

$$
E(\hat T)
=\frac{M}{m}\left(\frac{m}{M}T\right).
$$

Hence,

$$
\boxed{E(\hat T)=T}.
$$

Therefore, the estimated population total is unbiased. Since $N$ is fixed,

$$
\boxed{E(\hat{\bar Y}_{cl})=\bar Y}.
$$

Thus, the estimated population mean is also unbiased under the stated design.

## 6.6 Variance of the Estimated Population Mean

Define the population mean and variance of the cluster totals as

$$
\bar T=\frac{1}{M}\sum_{i=1}^{M}T_i
$$

and

$$
S_T^2=\frac{1}{M-1}\sum_{i=1}^{M}(T_i-\bar T)^2.
$$

Under SRSWOR of $m$ clusters from $M$ clusters, the variance of the sample mean of cluster totals is

$$
V(\bar t_s)
=\left(1-\frac{m}{M}\right)\frac{S_T^2}{m}.
$$

Since

$$
\hat{\bar Y}_{cl}=\frac{M}{N}\bar t_s,
$$

the variance is

$$
V(\hat{\bar Y}_{cl})
=\left(\frac{M}{N}\right)^2V(\bar t_s).
$$

Therefore,

$$
\boxed{
V(\hat{\bar Y}_{cl})
=\left(\frac{M}{N}\right)^2
\left(1-\frac{m}{M}\right)
\frac{S_T^2}{m}
}.
$$

This variance depends on the variation among the cluster totals. It is not the same as the variance formula for a simple random sample of individual elements.

In practice, the population variance of cluster totals is usually unknown. It can be estimated from the selected cluster totals using

$$
s_T^2=\frac{1}{m-1}\sum_{i\in s}(T_i-\bar t_s)^2,
$$

provided $m>1$. An estimated variance is then

$$
\widehat V(\hat{\bar Y}_{cl})
=\left(\frac{M}{N}\right)^2
\left(1-\frac{m}{M}\right)
\frac{s_T^2}{m}.
$$

## 6.7 Numerical Example: One-Stage Cluster Sampling

A study population consists of 5 schools. Each school has 4 students in a small illustrative dataset. The marks of the students are shown below.

| School (cluster) | Student marks | Cluster total |
|---|---|---:|
| A | 40, 50, 60, 70 | 220 |
| B | 45, 55, 65, 75 | 240 |
| C | 50, 60, 70, 80 | 260 |
| D | 55, 65, 75, 85 | 280 |
| E | 60, 70, 80, 90 | 300 |

The population contains

$$
M=5,\qquad N=5(4)=20.
$$

Suppose 2 schools are selected by SRSWOR. The selected schools are B and D.

### Step 1: Calculate the observed cluster totals

For School B,

$$
T_B=45+55+65+75=240.
$$

For School D,

$$
T_D=55+65+75+85=280.
$$

### Step 2: Estimate the population total

Here $m=2$ and $M=5$.

$$
\hat T=\frac{M}{m}(T_B+T_D).
$$

$$
\hat T=\frac{5}{2}(240+280).
$$

$$
\boxed{\hat T=1300}.
$$

### Step 3: Estimate the population mean

The population contains $N=20$ students.

$$
\hat{\bar Y}_{cl}=\frac{\hat T}{N}
=\frac{1300}{20}.
$$

Therefore,

$$
\boxed{\hat{\bar Y}_{cl}=65}.
$$

The estimated average mark for the population is 65.

**Check:** The true total in this small illustrative population is

$$
220+240+260+280+300=1300.
$$

The true population mean is

$$
\bar Y=\frac{1300}{20}=65.
$$

The selected clusters happen to produce the exact population mean in this example. This is a feature of the chosen numbers, not a guarantee that every cluster sample will equal the population value.

## 6.8 Cluster Sampling versus Stratified Sampling

Cluster sampling and stratified sampling both divide a population into groups. However, they differ in the purpose of grouping and in how groups are selected.

| Feature | Stratified sampling | Cluster sampling |
|---|---|---|
| Groups | Strata | Clusters |
| Main purpose of grouping | Improve representation and often precision | Make sampling and data collection more practical and economical |
| Desired structure within groups | Units are preferably similar within each stratum for the study variable | Clusters often aim to resemble small versions of the population, although this is not essential |
| Differences between groups | Stratum means may differ meaningfully | Between-cluster variation affects precision |
| Selection | A sample is selected from every stratum | A sample of clusters is selected |
| Units observed | Selected units from each stratum | In one-stage sampling, all elements in selected clusters |
| Example | Sample students separately from Statistics, Mathematics and Physics programmes | Select a few colleges and survey all students in those colleges |

### 6.8.1 Illustration of the Difference

Suppose a university has 3,000 students across 30 colleges.

**Stratified sampling by programme:**
- Divide students into strata such as Statistics, Mathematics and Physics.
- Select a sample of students from every programme.
- Every programme is represented by design.

**Cluster sampling by college:**
- Treat each college as a cluster.
- Randomly select some colleges.
- Survey all students in the selected colleges under one-stage cluster sampling.

The two designs answer different operational needs. Stratified sampling guarantees representation from each defined stratum, while cluster sampling can reduce the cost of reaching geographically or institutionally grouped units.

## 6.9 Advantages of Cluster Sampling

1. **Lower fieldwork cost:** Researchers can study groups of nearby units rather than travel to many scattered individual units.
2. **Operational convenience:** Schools, villages, hospitals and factories may already exist as identifiable groups.
3. **Reduced listing requirements:** A complete list of all individual elements across the entire population may not be required at the initial stage if a suitable list of clusters is available.
4. **Useful for geographically spread populations:** It can make large-scale surveys more manageable.
5. **Practical organisation:** Data collection can be organised cluster by cluster.
6. **Suitable for group-based populations:** It is useful when natural groups are convenient units for selection and fieldwork.

## 6.10 Limitations of Cluster Sampling

1. **Potential loss of precision:** If elements within a cluster are very similar, selecting a few clusters may provide less information than selecting the same number of elements spread across the population.
2. **Between-cluster variation:** Large differences among clusters can increase the variance of estimates.
3. **Dependence among observations:** Elements within the same cluster may be related. Treating all observations as independent can lead to incorrect standard errors.
4. **Unequal cluster sizes:** Estimation and weighting can become more complicated when cluster sizes differ.
5. **Risk of poor cluster coverage:** A small number of selected clusters may not adequately represent important population characteristics.
6. **Cluster-frame errors:** Missing or incorrectly defined clusters can affect the validity of the sample.

## 6.11 Applications of Cluster Sampling

### 6.11.1 Education

A researcher wants to study the use of digital learning tools among university students. Colleges are treated as clusters. A random sample of colleges is selected, and all students in those selected colleges are surveyed.

### 6.11.2 Public Health

A health survey aims to estimate the prevalence of a health condition across a district. Villages are selected as clusters, and all eligible residents in the selected villages are examined in a one-stage design.

### 6.11.3 Agriculture

A researcher wants to estimate average crop yield in a region. Farms or geographical blocks are treated as clusters. Selected clusters are studied in full, with measurements collected from all relevant plots within them.

### 6.11.4 Environmental Science

A river basin is divided into identifiable sampling sections. Some sections are selected randomly, and all specified monitoring points within the selected sections are measured.

### 6.11.5 Manufacturing and Semiconductor Industry

A manufacturer may treat production batches as clusters. Selected batches are inspected in full when the objective is to study batch-level quality. If only a subset of components is inspected within each selected batch, the design is no longer one-stage cluster sampling; it involves another sampling stage.

## 6.12 Summary of Important Formulae

| Quantity | Formula |
|---|---|
| Total population elements | $N=\sum_{i=1}^{M}N_i$ |
| Cluster total | $T_i=\sum_{j=1}^{N_i}Y_{ij}$ |
| Population total | $T=\sum_{i=1}^{M}T_i$ |
| Population mean | $\bar Y=T/N$ |
| Sample mean of cluster totals | $\bar t_s=(1/m)\sum_{i\in s}T_i$ |
| Estimated population total | $\hat T=(M/m)\sum_{i\in s}T_i$ |
| Estimated population mean | $\hat{\bar Y}_{cl}=\hat T/N$ |
| Variance of estimated mean | $V(\hat{\bar Y}_{cl})=(M/N)^2(1-m/M)S_T^2/m$ |

## 6.13 Review Questions

1. Define cluster sampling.
2. What is a cluster? Give four examples.
3. Explain the principles used in forming clusters.
4. Define one-stage cluster sampling.
5. Describe the steps involved in selecting a one-stage cluster sample.
6. Distinguish between a population element and a cluster.
7. Derive the estimator of the population total under one-stage cluster sampling.
8. Show that the estimator of the population total is unbiased under SRSWOR of clusters.
9. Explain why unequal cluster sizes require care when estimating the population mean.
10. Distinguish between cluster sampling and stratified sampling.
11. State the advantages and limitations of cluster sampling.
12. Give three applications of cluster sampling in science, education or industry.

## 6.14 Practice Problems

**Problem 1: Identifying clusters**

A district contains 60 villages. A researcher randomly selects 8 villages and surveys every household in each selected village.

1. Identify the clusters.
2. Identify the population elements.
3. State whether the design is one-stage cluster sampling.
4. Explain why this design may be less expensive than selecting households directly from the entire district.

**Problem 2: Estimating a population total and mean**

A population contains 10 clusters. The total population size is 500. Four clusters are selected by SRSWOR. Their observed cluster totals are 180, 220, 200 and 240.

Calculate:
1. The estimated population total.
2. The estimated population mean.

**Problem 3: Cluster versus stratified sampling**

A university has students from four academic programmes and operates across 20 colleges.

1. Explain how academic programme could be used to form strata.
2. Explain how colleges could be used as clusters.
3. State the difference in the selection procedure for the two designs.

**Problem 4: Formation of clusters**

A research team wants to estimate household electricity consumption in a large city. Suggest a suitable way to form clusters. Explain the practical advantages and possible limitations of the proposed design.

**Problem 5: Unequal cluster sizes**

Explain why the unweighted average of selected cluster means may not estimate the overall population element mean correctly when cluster sizes differ. State the appropriate total-based estimator used in this chapter.

## 6.15 References

1. Cochran, W. G. (1977). *Sampling Techniques* (3rd ed.). John Wiley & Sons.
2. Lohr, S. L. (2021). *Sampling: Design and Analysis* (3rd ed.). Chapman & Hall/CRC.
3. Thompson, S. K. (2012). *Sampling* (3rd ed.). John Wiley & Sons.
