# Chapter 1: Introduction to Sampling

## 1.1 Why Is Sampling Important in Real Life?

Sampling is important because many real-life questions involve populations that are too large, costly, time-consuming, or difficult to study completely. In such situations, carefully studying a selected part of the population can provide useful information about the whole population.

Consider the following situations:

**1. Quality testing in semiconductor manufacturing**

A factory may manufacture thousands of semiconductor devices in a production batch. Measuring every device may require considerable time and resources. Some tests, such as destructive failure analysis, may damage the device. Engineers therefore select a suitable number of devices, test them, and use the results to assess the quality of the production batch.

**2. Public opinion surveys**

A researcher may want to know whether people in a large city support a particular public policy. Interviewing every resident would be impractical. A properly selected sample of residents can provide an estimate of public opinion.

**3. Medical and scientific research**

Researchers may investigate the effect of a treatment or study a biological characteristic. It may not be possible or appropriate to examine every person or specimen in the population. A selected group is studied under a suitable research design.

**4. Agricultural experiments**

An agricultural scientist may want to compare the yield of different varieties of a crop across a large field or region. Instead of measuring every plant, the scientist may select plots or plants according to a planned sampling procedure.

**5. Banking and customer research**

A bank may want to estimate customer satisfaction or study the characteristics of its loan portfolio. Analysing every customer or account may be expensive and time-consuming. A suitable sample can help the bank understand the population and support decision-making.

**6. Environmental monitoring**

To assess water or soil quality across a large region, scientists may collect samples from selected locations. The measurements help describe environmental conditions, provided the locations and sampling procedure are appropriate.

These examples show that sampling is not merely a mathematical technique. It is a practical approach used in science, engineering, industry, public policy, and business.

### Why not study every unit?

A complete investigation, called a **census**, may not always be possible or necessary because:

- The population may be very large.
- Collecting information from every unit may be expensive.
- Data collection may take too much time.
- Some tests may destroy or damage the unit being tested.
- Units may be geographically dispersed or difficult to access.
- A carefully managed sample may allow closer supervision of measurement and data collection.

However, sampling must be planned carefully. A sample that is selected in a biased way may produce misleading conclusions, even if it is large.

**Central idea:** Sampling allows us to study a manageable subset of a population and use the information to understand the population, while recognising the uncertainty and possible errors involved.

## 1.2 Introduction to Sampling

- In statistical investigations, information is collected about individuals, objects, events, or measurements of interest.
- The complete collection of units about which information is required is called the **population**.
- Studying every unit in a population is not always practical. It may require considerable time, money, staff, and other resources.
- Instead of examining the entire population, a smaller group of units may be selected for investigation. This group is called a **sample**.
- The statistical process of selecting a sample from a population is called **sampling**.
- Information obtained from a sample is analysed to describe the sample and, where the sampling design permits, to draw conclusions about the population.

**Example**

Suppose a researcher wants to estimate the average thickness of a thin-film coating produced in a manufacturing facility.

- The population may consist of all coated components produced during a specified production period.
- Measuring every component may be expensive or destructive.
- The researcher may select a sample of components and measure their coating thickness.
- The sample measurements are used to estimate the average thickness of the full production population.

**Important point:** A sample is useful only when its selection and measurement procedures are appropriate for the question being investigated.

## 2.2 Population

- A **population** is the complete set of individuals, objects, events, or measurements about which a statistical investigation seeks information.
- The population is defined by the objective and scope of the investigation.
- A population may contain people, manufactured products, laboratory observations, transactions, experimental readings, or other units.
- The population must be described clearly so that it is possible to determine which units are included and which are excluded.

### 2.2.1 Types of population

**1. Finite population**

- A population containing a fixed and countable number of units is called a finite population.
- Its size is denoted by $N$.
- Examples:
  - All 500 semiconductor wafers produced in a specified batch.
  - All 250 students registered for a particular course.
  - All components manufactured during a defined production shift.

**2. Infinite population**

- A population that has infinitely many possible units or observations is called an infinite population.
- In practice, the term may also be used for a process that can generate observations indefinitely.
- Examples:
  - Repeated measurements that could be generated by a continuing physical process.
  - Outcomes from an indefinitely repeated experiment.
  - A conceptual population of all possible readings under specified experimental conditions.

### 2.2.2 Target population and study population

- The **target population** is the complete group to which the researcher intends to apply the findings.
- The **study population** is the group that is actually accessible and from which the sample is selected.
- These populations should be as closely aligned as possible.
- If the study population does not adequately represent the target population, conclusions may not apply to the entire target population.

**Example**

A study may aim to understand the electrical properties of all semiconductor devices of a particular design manufactured in India.

- Target population: all devices of that design manufactured in India during the defined period.
- Study population: devices available in the selected manufacturing facilities and eligible for sampling.
- If only one facility is included, the study population may not represent the full target population.

### 2.2.3 Population size

- Population size is the total number of units in the defined population.
- It is commonly represented by $N$.
- For a finite population, $N$ is a positive integer.

For example, if a production batch contains 2,000 eligible components, then:

$$
N = 2000
$$

## 2.3 Sample

- A **sample** is a subset of units selected from a population for the purpose of statistical investigation.
- The number of units included in a sample is called the **sample size**, denoted by $n$.
- A sample is studied to obtain information about the population.
- The quality of conclusions drawn from a sample depends on the sampling method, sample size, measurement quality, and possible sources of bias.

### 2.3.1 Sample size

- Sample size is the total number of units selected for the study.
- It is represented by $n$.
- For a sample selected from a finite population without replacement, $n$ cannot exceed $N$.

For example, if 80 components are selected from a batch of 2,000 components:

$$
N = 2000, \qquad n = 80
$$

The sample fraction is:

$$
\frac{n}{N} = \frac{80}{2000} = 0.04
$$

Thus, the sample contains 4% of the population.

### 2.3.2 Characteristics of a useful sample

A useful sample should have the following characteristics:

- **Relevance:** The selected units should belong to the population defined for the study.
- **Appropriate selection:** The sampling procedure should match the research objective.
- **Adequate size:** The sample should be sufficiently large for the required level of precision, subject to available resources and study design.
- **Representative coverage:** Important characteristics of the population should be appropriately reflected in the sample.
- **Reliable measurement:** Data should be collected using consistent and suitable measurement procedures.
- **Minimum avoidable bias:** The selection and measurement processes should avoid systematic errors as far as possible.

**Important distinction:** A large sample does not automatically produce reliable results. A large but systematically biased sample may give misleading conclusions.

## 2.4 Sampling Unit

- A **sampling unit** is the basic unit considered for selection at a particular stage of a sampling procedure.
- It is the unit that can be selected from the sampling frame.
- A sampling unit may be an individual, household, institution, geographical area, manufactured item, wafer, or experimental specimen.
- The sampling unit must be defined clearly before sample selection begins.

**Examples**

| Investigation | Possible sampling unit |
|---|---|
| Survey of university students | Individual student |
| Study of household electricity consumption | Household |
| Quality assessment of semiconductor production | Individual device or wafer |
| Study of soil properties across a region | Sampling location or soil specimen |
| Study of college-level teaching facilities | College |

### 2.4.1 Sampling unit and observation unit

- The **sampling unit** is the unit selected during sampling.
- The **observation unit** is the unit on which the required information or measurement is obtained.
- In some studies, both units are the same.
- In other studies, they may be different.

**Example**

A researcher selects colleges and collects information about every student in each selected college.

- Sampling unit: college.
- Observation unit: individual student.

This distinction is important in cluster and multistage sampling.

## 2.5 Sampling Frame

- A **sampling frame** is a list, register, database, map, or other operational representation of the units from which a sample is selected.
- It provides the practical basis for identifying and selecting sampling units.
- A sampling frame should correspond as closely as possible to the defined study population.

**Examples**

- A current university enrolment register may serve as a sampling frame for a survey of registered students.
- A production database may serve as a sampling frame for selecting manufactured components.
- A list of registered households may serve as a sampling frame for a household survey.
- A map containing eligible sampling locations may serve as a sampling frame for an environmental study.

### 2.5.1 Characteristics of a good sampling frame

A good sampling frame should ideally have the following characteristics:

- **Completeness:** It should include all eligible units in the study population.
- **Accuracy:** The information identifying each unit should be correct.
- **Up-to-date information:** Newly eligible units should be included and ineligible units should be removed.
- **No duplication:** Each eligible unit should be represented only once, unless multiple entries are intentional and properly handled.
- **Clear identification:** Units should be identifiable without ambiguity.
- **Appropriate coverage:** The frame should not systematically exclude important parts of the study population.

### 2.5.2 Sampling-frame errors

Common problems include:

- **Undercoverage:** Some eligible population units are missing from the frame.
- **Overcoverage:** The frame includes units that do not belong to the defined population.
- **Duplication:** The same unit appears more than once.
- **Outdated records:** The frame contains old or incorrect information.
- **Incorrect classification:** Units are assigned to the wrong category or group.

**Example**

Suppose a researcher wants to survey all students currently enrolled in a university department but uses an enrolment list from the previous academic year.

- Students who have graduated may still appear.
- Newly admitted students may be missing.
- The list may therefore contain overcoverage and undercoverage.

**Important point:** Even a carefully selected random sample may not represent the intended population if the sampling frame is incomplete or inaccurate.

## 2.6 Population Parameter

- A **population parameter** is a numerical characteristic that describes a population.
- It is generally a fixed value for a clearly defined population, although its value may be unknown.
- Parameters are commonly represented using Greek letters.
- Statistical sampling is often used to estimate unknown population parameters.

### 2.6.1 Common population parameters

**1. Population mean**

If the population contains $N$ values $X_1, X_2, \ldots, X_N$, the population mean is:

$$
\mu = \frac{1}{N}\sum_{i=1}^{N}X_i
$$

where:

- $\mu$ = population mean
- $N$ = population size
- $X_i$ = value of the variable for the $i$th population unit

**2. Population variance**

The population variance, using the finite-population descriptive convention with denominator $N$, is:

$$
\sigma^2 = \frac{1}{N}\sum_{i=1}^{N}(X_i-\mu)^2
$$

It measures the average squared deviation of population values from the population mean.

**3. Population standard deviation**

$$
\sigma = \sqrt{\sigma^2}
$$

It measures the spread of population values in the original units of measurement.

**4. Population proportion**

If $A$ of the $N$ population units possess a specified characteristic, the population proportion is:

$$
P = \frac{A}{N}
$$

For example, if 180 out of 600 devices satisfy a specified quality criterion:

$$
P = \frac{180}{600} = 0.30
$$

The population proportion is 0.30, or 30%.

**5. Population total**

If the variable values for all population units are $X_1, X_2, \ldots, X_N$, the population total is:

$$
T = \sum_{i=1}^{N}X_i
$$

### 2.6.2 Other notation used for finite-population variance

In sampling theory, another common definition of finite-population variance uses denominator $N-1$:

$$
S^2 = \frac{1}{N-1}\sum_{i=1}^{N}(X_i-\mu)^2
$$

Under these two conventions:

$$
S^2 = \frac{N}{N-1}\sigma^2
$$

The denominator must be stated whenever a finite-population variance formula is used. Different conventions lead to different-looking, but equivalent, sampling-variance formulas when applied consistently.

## 2.7 Sample Statistic

- A **sample statistic** is a numerical quantity calculated from sample observations.
- A statistic describes a characteristic of the sample.
- A statistic may be used to estimate an unknown population parameter.
- Unlike a population parameter, a statistic can vary from one selected sample to another.

### 2.7.1 Common sample statistics

Suppose a sample contains $n$ observations:

$$
x_1,x_2,\ldots,x_n
$$

**1. Sample mean**

$$
\bar{x} = \frac{1}{n}\sum_{i=1}^{n}x_i
$$

The sample mean is commonly used to estimate the population mean $\mu$.

**2. Sample variance**

The usual unbiased sample variance estimator for a population variance under independent, identically distributed sampling is:

$$
s^2 = \frac{1}{n-1}\sum_{i=1}^{n}(x_i-\bar{x})^2
$$

The denominator is $n-1$ because the deviations from the sample mean satisfy:

$$
\sum_{i=1}^{n}(x_i-\bar{x})=0
$$

One degree of freedom is therefore used in estimating the sample mean.

**3. Sample standard deviation**

$$
s = \sqrt{s^2}
$$

**4. Sample proportion**

If $a$ out of $n$ sampled units possess a specified characteristic, the sample proportion is:

$$
\hat{p} = \frac{a}{n}
$$

The symbol $\hat{p}$ is commonly used for an estimated population proportion.

**5. Sample total**

$$
t = \sum_{i=1}^{n}x_i
$$

### 2.7.2 Numerical illustration

A sample of five electronic components has the following measured thickness values, in micrometres:

$$
10.1,\ 10.3,\ 10.2,\ 10.4,\ 10.0
$$

The sample mean is:

$$
\bar{x} = \frac{10.1+10.3+10.2+10.4+10.0}{5}
$$

$$
\bar{x} = \frac{51.0}{5}=10.2\ \mu m
$$

The sample mean is a statistic. It may be used to estimate the unknown population mean thickness, provided the sampling design and measurement process support that inference.

## 2.8 Difference Between Population Parameter and Sample Statistic

| Basis | Population parameter | Sample statistic |
|---|---|---|
| Meaning | Numerical characteristic of a population | Numerical characteristic calculated from a sample |
| Data used | All units in the defined population | Selected sample observations |
| Common symbols | $\mu,\ \sigma^2,\ P,\ T$ | $\bar{x},\ s^2,\ \hat{p},\ t$ |
| Value | Fixed for a defined population | May vary from sample to sample |
| Knowledge | Often unknown | Calculated from observed sample data |
| Purpose | Describes the population | Describes the sample and may estimate a parameter |

**Example**

- The true average thickness of every component in a production batch is a population parameter.
- The average thickness calculated from 80 selected components is a sample statistic.
- The sample statistic can be used to estimate the population parameter.

## 2.9 Census versus Sample Survey

Statistical investigations may collect information either from every unit in the population or from a selected subset.

### 2.9.1 Census

- A **census** is an investigation in which information is collected from every unit of the defined population.
- It attempts to provide complete coverage of the population.
- No sampling is required when every population unit is investigated.
- A census may still be affected by non-sampling errors, such as measurement errors, non-response, recording errors, and processing errors.

**Examples**

- Measuring the thickness of every wafer in a small experimental batch.
- Recording the examination marks of every student in a specified class.
- Inspecting every component when the production batch is small and complete inspection is feasible.

### 2.9.2 Sample survey

- A **sample survey** is an investigation in which information is collected from a selected subset of the population.
- The sample results are used to describe the sample and, under a suitable sampling design, to estimate population characteristics.
- Sampling can reduce the time and cost required for data collection.
- Sample surveys require careful sample selection and appropriate estimation procedures.

**Examples**

- Selecting 100 students from a university to study study-related habits.
- Testing selected semiconductor devices from a large production batch.
- Selecting soil samples from specified locations to assess regional soil characteristics.

### 2.9.3 Comparison between census and sample survey

| Basis | Census | Sample survey |
|---|---|---|
| Coverage | Every unit in the population | Selected units from the population |
| Data collection | Complete enumeration | Partial enumeration |
| Time | Usually more time-consuming | Usually faster |
| Cost | Usually more expensive | Usually less expensive |
| Organisation | May require extensive coordination | Often easier to organise |
| Sampling error | No sampling error because no sample is selected | Sampling error may occur |
| Non-sampling error | May occur | May occur |
| Suitability | Small populations or situations requiring information on every unit | Large populations or situations where complete enumeration is impractical |
| Destructive testing | Usually unsuitable when testing destroys the unit | Often suitable when only selected units can be tested |

### 2.9.4 Sampling error and non-sampling error

**Sampling error**

- Sampling error is the difference between a sample-based estimate and the corresponding population value that arises because only a sample, rather than the entire population, is observed.
- It is associated with sample selection and sample-to-sample variation.
- Its magnitude depends on the sampling design, sample size, population variability, and estimator.
- Under a suitable probability sampling design, sampling error can be studied using sampling distributions and measures such as standard errors.

**Non-sampling error**

- Non-sampling error arises from sources other than the selection of a sample.
- It can occur in both censuses and sample surveys.
- Examples include:
  - Incorrect measurements.
  - Missing responses.
  - Incorrect data entry.
  - Faulty instruments.
  - Incomplete sampling frames.
  - Ambiguous questions.
  - Incorrect data processing.

**Important point:** A census eliminates sampling error, but it does not eliminate non-sampling error. A well-designed sample survey can sometimes produce more reliable measurements than a poorly managed census.

## 2.10 Need and Importance of Sampling

Sampling is widely used because complete investigation of a population may be difficult, costly, time-consuming, or impossible.

### 2.10.1 Reduction in cost

- Collecting information from every unit may require substantial expenditure.
- Sampling reduces the number of units that must be observed.
- It can reduce costs related to staff, equipment, travel, laboratory testing, and data processing.

**Example:** Testing the electrical properties of a selected set of devices may be more economical than testing every device in a large production batch.

### 2.10.2 Saving time

- A census may require a long period for data collection and processing.
- Sampling can provide information within a shorter time.
- Faster results are useful when decisions must be made quickly.

**Example:** A quality-control team may need an early estimate of the defect level in a production run rather than waiting until every item has been inspected.

### 2.10.3 Destructive testing

- Some tests damage or destroy the unit being tested.
- Testing every unit would therefore be impractical or would eliminate the entire production output.
- Sampling allows selected units to be tested while the remaining units are preserved.

**Example:** A semiconductor device may be subjected to destructive failure analysis to investigate its internal structure or failure mechanism. Only selected devices can be used for such tests.

### 2.10.4 Large populations

- Some populations contain a very large number of units.
- Complete enumeration may be operationally difficult.
- Sampling provides a practical way to obtain information from such populations.

**Example:** A study of customer satisfaction across a large banking customer base may use a properly selected sample rather than contacting every customer.

### 2.10.5 Better supervision and measurement control

- A smaller data-collection operation may be easier to supervise.
- Investigators may be able to devote more attention to measurement procedures, instrument calibration, and data validation.
- This can improve data quality when the survey is carefully managed.

**Important qualification:** A sample does not automatically guarantee better quality. The benefit depends on the competence of the investigators and the quality-control procedures.

### 2.10.6 Greater operational feasibility

- Some populations are geographically dispersed or difficult to access.
- Sampling can make investigations manageable within available resources.
- It can reduce the logistical burden of data collection.

**Example:** Environmental scientists may select monitoring locations across a large geographical region to study soil or water characteristics.

### 2.10.7 Repeated monitoring

- Sampling can be used to monitor a process at regular intervals.
- Repeated samples can help identify changes in process performance.
- This is useful in manufacturing, laboratory research, environmental monitoring, and service operations.

**Example:** A manufacturing facility may measure a sample of components from each production shift to monitor whether the process remains within specified quality limits.

### 2.10.8 Estimation of population characteristics

- Sample observations can be used to estimate population means, totals, proportions, and other characteristics.
- The reliability of these estimates depends on the sampling design and estimator.
- Probability sampling provides a framework for quantifying sampling uncertainty.

### 2.10.9 Scientific and engineering applications

Sampling is important in many scientific and engineering settings:

- **Semiconductor manufacturing:** Selecting wafers or devices for thickness, resistance, defect, or reliability measurements.
- **Materials science:** Selecting specimens to assess hardness, strength, conductivity, or other material properties.
- **Environmental science:** Selecting soil, water, or air-monitoring locations.
- **Electronics:** Selecting circuit boards or components for performance and reliability testing.
- **Banking and finance:** Selecting customer accounts or transactions for surveys, audits, or analytical studies.
- **Education:** Selecting students to investigate learning outcomes or study patterns.

## 2.11 Summary

- A population is the complete set of units about which information is required.
- A sample is a subset selected from the population.
- Population size is commonly denoted by $N$, while sample size is denoted by $n$.
- A sampling unit is the unit selected at a stage of sampling.
- A sampling frame is the operational list or representation from which units are selected.
- A population parameter describes a population.
- A sample statistic is calculated from sample observations and may be used to estimate a population parameter.
- A census investigates every unit in the population.
- A sample survey investigates selected units from the population.
- Sampling is important because it can reduce cost and time, support destructive testing, and make large investigations feasible.
- Sampling does not automatically eliminate bias or measurement error. A suitable design and reliable data collection are essential.

## 2.12 Review Questions

1. Define population and sample with suitable examples.
2. Distinguish between a finite population and an infinite population.
3. Explain the difference between a target population and a study population.
4. What is a sampling unit? Give two examples from scientific investigations.
5. Define a sampling frame. Explain any four characteristics of a good sampling frame.
6. What are undercoverage, overcoverage, and duplication in a sampling frame?
7. Define a population parameter and give examples.
8. Define a sample statistic and give examples.
9. Distinguish between a population parameter and a sample statistic.
10. Differentiate between a census and a sample survey.
11. Explain sampling error and non-sampling error.
12. Why is sampling important in destructive testing?
13. Explain the importance of sampling in semiconductor manufacturing.
14. Does a larger sample always guarantee more reliable results? Explain.
15. Explain any five reasons for using sampling in statistical investigations.

## 2.13 Practice Problems

**Problem 1**

A university has 2,400 registered students. A researcher selects 120 students to study the use of scientific computing software.

Identify:

- The target population.
- The population size.
- The sample.
- The sample size.
- A possible sampling unit.
- A possible sampling frame.

**Problem 2**

A semiconductor production batch contains 1,500 devices. A quality engineer selects 75 devices and measures their electrical resistance.

Calculate the sample fraction. Identify whether the true average resistance of all 1,500 devices is a parameter or a statistic, and whether the average resistance of the 75 selected devices is a parameter or a statistic.

**Problem 3**

A researcher wants to estimate the proportion of students who have completed a Python programming course. In a sample of 200 students, 150 report that they have completed the course.

Calculate the sample proportion:

$$
\hat{p} = \frac{150}{200}
$$

Interpret the result. Explain why this sample proportion is not automatically equal to the population proportion.

**Problem 4**

A laboratory has 40 specimens available for a study. Each specimen must undergo a destructive test.

Discuss whether a census or a sample-based investigation is appropriate if the objective is to preserve some specimens for future tests. Justify your answer.

**Problem 5**

A department uses an outdated student register to select participants for a survey. Some newly admitted students are missing, while students who have graduated are still listed.

Identify the possible sampling-frame problems and explain how they may affect the survey.

## 2.14 Suggested References

- Cochran, W. G. (1977). *Sampling Techniques* (3rd ed.). John Wiley & Sons.
- Lohr, S. L. (2021). *Sampling: Design and Analysis* (3rd ed.). Chapman & Hall/CRC.
- Thompson, S. K. (2012). *Sampling* (3rd ed.). John Wiley & Sons.
