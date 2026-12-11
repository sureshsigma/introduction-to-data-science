# Lecture 1: Introduction to Data Science

## 1. Learning Objectives

After completing this lecture, students will be able to:

- Define Data Science and explain its importance.
- Understand data-driven decision making.
- Identify the major characteristics of data.
- Explain the evolution of Data Science.
- Describe applications of Data Science in science and industry.
- Identify the major components of Data Science.
- Explain data collection, processing, analysis and visualization.
- Understand the responsibilities of a Data Scientist.

## 2. Introduction to Data Science

We live in an environment where enormous quantities of data are generated through scientific experiments, financial transactions, electronic devices, business operations, healthcare systems and digital platforms.

Consider the following examples:

- A bank generates data whenever a customer deposits money, withdraws cash or applies for a loan.
- A semiconductor laboratory generates data while measuring the electrical characteristics of a device.
- A hospital generates data through patient records, diagnostic reports and medical imaging.
- An online shopping platform generates data through customer searches, purchases and product reviews.

However, collecting data alone does not create useful knowledge. Data must be organized, processed, analysed and interpreted to identify meaningful patterns and support decisions.

This systematic process is commonly associated with **Data Science**.

### 2.1 Meaning and Definition of Data Science

Data Science is an interdisciplinary field that combines statistics, mathematics, computer science, programming and domain knowledge to extract meaningful information, identify patterns and generate insights from data.

It involves the complete process of working with data, beginning with data collection and ending with interpretation, communication and decision-making.

Data Science integrates several disciplines:

| Discipline | Contribution to Data Science |
|---|---|
| Mathematics | Mathematical modelling, optimization and numerical methods |
| Statistics | Data analysis, probability, inference and uncertainty measurement |
| Computer Science | Algorithms, computational methods and data structures |
| Programming | Data manipulation, automation and implementation |
| Domain Knowledge | Understanding practical problems and interpreting results |
| Data Visualization | Communicating patterns and analytical findings |

### 2.2 Data Science as an Interdisciplinary Field

Data Science does not depend on a single subject. It combines multiple disciplines to solve practical problems.

For example, consider a bank interested in identifying customers who may default on their loans.

- Statistics helps analyse historical repayment behaviour.
- Mathematics supports the development of predictive models.
- Programming helps process customer records.
- Machine Learning helps identify patterns associated with loan default.
- Banking knowledge helps interpret the results.
- Data visualization communicates findings to decision-makers.

Thus, Data Science connects theoretical knowledge with practical problem-solving.

## 3. Importance of Data Science

Data Science is important because it helps organizations and researchers convert raw data into useful information.

### 3.1 Better Decision-Making

Data Science supports decisions using observed data and analytical evidence rather than relying entirely on intuition.

**Example:** A bank can analyse historical repayment information to assess the risk associated with a new loan application.

### 3.2 Identification of Hidden Patterns

Large datasets may contain relationships that are difficult to identify through manual observation.

**Example:** A researcher can analyse experimental measurements to identify relationships between electric field and polarization.

### 3.3 Prediction of Future Outcomes

Historical data can be used to develop statistical and machine-learning models for predicting future events.

**Example:** An electronics manufacturer can use previous production measurements to estimate the probability of device failure.

### 3.4 Process Optimization

Data analysis can help identify inefficiencies and improve operational performance.

**Example:** A manufacturing company can analyse production data to reduce material wastage.

### 3.5 Scientific Discovery

Data Science helps researchers analyse large experimental datasets and identify meaningful scientific relationships.

**Example:** Researchers can analyse material properties under different temperature, pressure and electric-field conditions.

### 3.6 Automation and Intelligent Systems

Data Science provides the analytical foundation for many automated systems, including recommendation engines, fraud detection systems and predictive maintenance applications.

## 4. Data-Driven Decision Making

### 4.1 Meaning

Data-driven decision making is the process of making decisions using relevant data, analytical results and evidence rather than relying solely on assumptions, personal opinions or intuition.

The basic idea is to collect appropriate data, analyse it and use the findings to support an informed decision.

### 4.2 Traditional Decision Making versus Data-Driven Decision Making

| Traditional approach | Data-driven approach |
|---|---|
| Based mainly on experience and intuition | Based on data and analytical evidence |
| May depend on subjective judgement | Uses systematic analytical methods |
| Limited use of historical information | Uses historical and current information |
| Difficult to measure decision performance | Decisions can be evaluated using measurable outcomes |
| Patterns may remain unidentified | Patterns and relationships can be investigated |

Experience and domain knowledge remain important. Data analysis strengthens decision-making rather than automatically replacing human judgement.

### 4.3 Data-Driven Decision-Making Process

The general process can be represented as follows:

```mermaid
flowchart TD
    A[Define the Problem] --> B[Collect Data]
    B --> C[Process and Clean Data]
    C --> D[Analyse Data]
    D --> E[Interpret Results]
    E --> F[Make a Decision]
    F --> G[Evaluate the Outcome]
    G --> H[Improve the Process]
```

**Figure 1.** General workflow of data-driven decision making.

### 4.4 Real-Life Example: Banking

Suppose a bank wants to reduce loan defaults.

The bank can:

1. Define the problem by identifying the increase in loan defaults.
2. Collect historical customer and repayment information.
3. Process the information and correct data-quality issues.
4. Analyse income, loan amount, repayment history and other relevant variables.
5. Identify characteristics associated with default.
6. Use the findings to improve credit assessment procedures.
7. Monitor the results of the revised procedures.

This illustrates how data analysis can support business decisions.

## 5. Characteristics of Data

Data can be described using several characteristics that determine how it is collected, stored, processed and analysed.

### 5.1 Volume

Volume refers to the quantity of data generated or stored.

**Example:** A large bank may maintain millions of customer transaction records.

### 5.2 Variety

Variety refers to the different forms and formats in which data exists.

Examples include numerical measurements, text documents, images, videos and sensor readings.

### 5.3 Velocity

Velocity refers to the speed at which data is generated, transmitted and processed.

**Example:** Financial transactions and industrial sensors may generate data continuously.

### 5.4 Veracity

Veracity refers to the quality, reliability and accuracy of data.

Incorrect, incomplete or inconsistent measurements can affect analytical results.

### 5.5 Value

Value refers to the useful information and benefits that can be obtained from data.

Collecting large quantities of data is not sufficient unless the data contributes to meaningful analysis or decisions.

These five characteristics are commonly known as the **5 Vs of Big Data**. They will be discussed in greater detail in the Big Data lecture.

## 6. Evolution of Data Science

Data Science developed through the combined progress of statistics, computing, database technologies and artificial intelligence.

### 6.1 Early Statistical Analysis

In the early stages, data analysis primarily involved collecting observations, organizing information, calculating statistical measures and interpreting results.

Statistical techniques such as averages, variance, correlation and regression were used in economics, agriculture, scientific research and government administration.

### 6.2 Development of Computers

The development of electronic computers made it possible to process larger datasets and perform complex calculations more efficiently.

Computers gradually became important tools for scientific computing, statistical analysis and business information processing.

### 6.3 Development of Database Systems

Organizations began using database management systems to store, retrieve and manage large quantities of structured information.

This supported systematic data storage and improved access to organizational data.

### 6.4 Growth of the Internet and Big Data

The growth of the internet, digital platforms, mobile devices and connected systems resulted in a substantial increase in data generation.

Traditional data-processing approaches became insufficient for certain large-scale applications.

### 6.5 Emergence of Modern Data Science

Modern Data Science integrates statistics, programming, database technologies, data visualization and machine learning.

It is now widely used in scientific research, healthcare, finance, manufacturing, engineering and business analytics.

### 6.6 Evolution Timeline

```mermaid
flowchart LR
    A[Statistical Analysis] --> B[Electronic Computing]
    B --> C[Database Systems]
    C --> D[Internet and Big Data]
    D --> E[Modern Data Science]
    E --> F[AI and Machine Learning Applications]
```

**Figure 2.** Simplified evolution of Data Science.

## 7. Applications of Data Science in Science and Industry

Data Science has applications across several scientific and industrial domains.

### 7.1 Banking and Finance

Applications include:

- Credit risk assessment
- Loan default prediction
- Fraud detection
- Customer segmentation
- Portfolio analysis
- Financial forecasting

**Example:** A bank analyses historical repayment records to identify patterns associated with loan default.

### 7.2 Healthcare

Applications include:

- Disease prediction
- Medical image analysis
- Patient monitoring
- Hospital resource planning
- Treatment outcome analysis

**Example:** Healthcare researchers analyse patient records to investigate factors associated with a particular disease.

### 7.3 Electronics and Semiconductor Engineering

Applications include:

- Semiconductor device characterization
- Failure prediction
- Manufacturing quality control
- Sensor data analysis
- Electrical parameter optimization

**Example:** Researchers analyse current-voltage measurements to understand the electrical behaviour of a semiconductor device.

### 7.4 Nanoscience and Materials Research

Applications include:

- Analysis of experimental measurements
- Material property prediction
- Polarization and strain analysis
- Identification of material behaviour
- Analysis of microscopic and spectroscopic images

**Example:** A researcher analyses polarization measurements under different electric-field conditions to understand the behaviour of a ferroelectric material.

### 7.5 Manufacturing and Industry

Applications include:

- Predictive maintenance
- Production optimization
- Quality control
- Demand forecasting
- Process monitoring

**Example:** A manufacturing company analyses machine sensor readings to identify possible equipment failures.

### 7.6 Agriculture

Applications include:

- Crop yield prediction
- Soil analysis
- Weather-based planning
- Irrigation optimization
- Plant disease identification

### 7.7 Transportation

Applications include:

- Traffic prediction
- Route optimization
- Vehicle maintenance
- Transport demand forecasting
- Accident analysis

## 8. Components of Data Science

Data Science consists of several interconnected components that work together to solve data-related problems.

### 8.1 Problem Definition

The first step is to understand the problem that needs to be solved.

A clearly defined problem determines what data should be collected and which analytical methods may be appropriate.

### 8.2 Data Collection

Data collection involves obtaining relevant information from appropriate sources.

Common sources include databases, sensors, experiments, surveys, websites and transaction systems.

### 8.3 Data Processing

Collected data may contain missing values, duplicate records, inconsistent formats and incorrect observations.

Data processing involves organizing, cleaning and transforming data into a suitable form for analysis.

### 8.4 Data Analysis

Data analysis involves examining data to identify patterns, relationships, trends and useful information.

Statistical methods and computational techniques are commonly used.

### 8.5 Data Visualization

Data visualization presents information through graphs, charts and other visual representations.

It helps users understand distributions, trends, comparisons and relationships.

### 8.6 Communication and Decision-Making

The analytical findings must be communicated clearly to researchers, managers or other decision-makers.

The results should be interpreted in the context of the original problem.

### 8.7 Data Science Workflow

```mermaid
flowchart TD
    A[Problem Definition] --> B[Data Collection]
    B --> C[Data Processing]
    C --> D[Data Analysis]
    D --> E[Data Visualization]
    E --> F[Interpretation]
    F --> G[Communication and Decision-Making]
```

**Figure 3.** Major components of a Data Science workflow.

## 9. Data Collection

### 9.1 Meaning

Data collection is the systematic process of obtaining relevant information for a particular research question, analytical problem or business objective.

The quality of the collected data directly influences the reliability of subsequent analysis.

### 9.2 Sources of Data

Data sources can broadly be classified into primary and secondary sources.

| Primary Data | Secondary Data |
|---|---|
| Collected directly for a specific purpose | Previously collected by another person or organization |
| Laboratory experiments | Published research datasets |
| Surveys | Government reports |
| Direct measurements | Historical organizational records |
| Interviews | Public databases |

### 9.3 Data Collection in Scientific Research

Consider an experiment designed to investigate the relationship between electric field and polarization in a ferroelectric material.

The researcher may collect:

- Applied electric field
- Measured polarization
- Temperature
- Strain
- Measurement conditions

These observations form a dataset that can be used for statistical analysis and scientific interpretation.

### 9.4 Data Collection in Banking

A bank may collect information such as:

- Customer identification details
- Income information
- Loan amount
- Repayment history
- Outstanding balance
- Days past due

Such information can be used for credit risk analysis, subject to applicable privacy and data-governance requirements.

## 10. Data Processing

### 10.1 Meaning

Data processing refers to the operations performed on collected data to convert it into a structured and usable form.

Raw data may contain errors, inconsistencies, missing observations and duplicate records.

Data processing improves the suitability of data for analysis.

### 10.2 Major Data Processing Activities

| Activity | Description |
|---|---|
| Data cleaning | Identifying and correcting data-quality problems |
| Data integration | Combining information from multiple sources |
| Data transformation | Converting data into suitable formats |
| Data filtering | Selecting relevant observations |
| Data organization | Arranging information into structured tables |
| Data validation | Checking whether data satisfies expected rules |

### 10.3 Example Using Python

Consider a small dataset containing experimental measurements.

```python
import pandas as pd

# Create a sample dataset
data = {
    "Electric_Field": [1, 2, 3, 4, 5],
    "Polarization": [10, 20, None, 40, 50]
}

df = pd.DataFrame(data)

# Display the original dataset
print("Original Dataset:")
print(df)

# Identify missing values
print("\nMissing Values:")
print(df.isnull().sum())

# Fill missing polarization with the mean
df["Polarization"] = df["Polarization"].fillna(
    df["Polarization"].mean()
)

print("\nProcessed Dataset:")
print(df)
```

**Expected output:**

```text
Original Dataset:
   Electric_Field  Polarization
0                1          10.0
1                2          20.0
2                3           NaN
3                4          40.0
4                5          50.0

Missing Values:
Electric_Field    0
Polarization      1

Processed Dataset:
   Electric_Field  Polarization
0                1          10.0
1                2          20.0
2                3          30.0
3                4          40.0
4                5          50.0
```

**Interpretation:** The missing polarization value was replaced with the mean of the available observations.

This is a simple demonstration of data processing. In actual scientific research, the choice of missing-value treatment must be justified based on the measurement process and missing-data mechanism.

## 11. Data Analysis

### 11.1 Meaning

Data analysis is the systematic examination of data to identify meaningful patterns, relationships, differences and trends.

It helps answer questions about the data and provides evidence for decision-making.

### 11.2 Major Types of Data Analysis

| Type | Purpose | Example |
|---|---|---|
| Descriptive Analysis | Understand what happened | Average monthly sales |
| Diagnostic Analysis | Investigate why something happened | Reasons for increased loan defaults |
| Predictive Analysis | Estimate what may happen | Forecasting device failure |
| Prescriptive Analysis | Identify possible actions | Optimizing production schedules |

These categories describe common analytical objectives and may overlap in practical applications.

### 11.3 Example: Analysis of Experimental Data

Suppose a researcher records polarization values at different electric-field levels.

The researcher may investigate:

- Average polarization
- Variation in polarization
- Relationship between electric field and polarization
- Trends in experimental observations
- Unusual measurements

Statistical methods and graphical techniques help interpret these observations.

Detailed Exploratory Data Analysis techniques will be covered in Unit II.

## 12. Data Visualization

### 12.1 Meaning

Data visualization is the graphical representation of data using charts, plots, graphs and other visual techniques.

It helps communicate information in a form that is easier to understand than large tables of numerical observations.

### 12.2 Common Data Visualization Techniques

| Visualization | Purpose |
|---|---|
| Bar Chart | Compare categories |
| Histogram | Understand the distribution of numerical data |
| Line Plot | Examine trends and changes |
| Scatter Plot | Investigate relationships between two numerical variables |
| Box Plot | Understand spread and identify potential outliers |
| Pie Chart | Display proportions of a whole |

### 12.3 Python Example: Line Plot

Consider experimental measurements of polarization at different electric-field levels.

```python
import matplotlib.pyplot as plt

# Experimental example
electric_field = [1, 2, 3, 4, 5]
polarization = [10, 20, 30, 40, 50]

# Create a line plot
plt.plot(
    electric_field,
    polarization,
    marker="o",
    linestyle="-"
)

# Add labels and title
plt.xlabel("Electric Field")
plt.ylabel("Polarization")
plt.title("Polarization versus Electric Field")

# Display grid
plt.grid(True)

# Display the plot
plt.show()
```

**Interpretation:** The illustrative dataset shows an increasing polarization value as the electric field increases.

The values above are hypothetical teaching data, not measurements from an original research dataset.

## 13. Role of a Data Scientist

A Data Scientist is a professional who uses statistical methods, programming, computational techniques and domain knowledge to extract useful insights from data.

The role involves more than developing machine-learning models. It includes understanding the problem, working with data, performing analysis and communicating results.

### 13.1 Major Responsibilities

1. Problem understanding: Identify the analytical objective.
2. Data collection: Obtain relevant information from appropriate sources.
3. Data preparation: Clean and organize collected data.
4. Data exploration: Understand data characteristics and relationships.
5. Statistical analysis: Apply appropriate statistical methods.
6. Model development: Develop predictive or analytical models where required.
7. Model evaluation: Assess model performance.
8. Visualization: Communicate analytical findings.
9. Interpretation: Explain the practical meaning of results.
10. Communication: Present findings to relevant stakeholders.

### 13.2 Essential Skills of a Data Scientist

| Skill Area | Examples |
|---|---|
| Mathematics | Linear algebra, calculus, optimization |
| Statistics | Probability, descriptive statistics, statistical inference |
| Programming | Python, R, SQL |
| Data Handling | NumPy, pandas, databases |
| Visualization | Matplotlib, statistical graphics |
| Machine Learning | Classification, regression, clustering |
| Domain Knowledge | Finance, healthcare, engineering or scientific research |
| Communication | Technical reporting and presentation |

### 13.3 Data Scientist in Scientific Research

Consider a researcher studying the properties of a new semiconductor material.

The Data Scientist may:

- Organize experimental measurements.
- Identify missing and inconsistent observations.
- Calculate descriptive statistical measures.
- Visualize relationships between experimental variables.
- Develop mathematical or predictive models.
- Interpret findings in collaboration with domain experts.

This demonstrates how Data Science supports scientific investigation.

## 14. Summary

Data Science is an interdisciplinary field that combines mathematics, statistics, computer science, programming and domain knowledge to extract useful information from data.

The major points covered in this lecture are:

- Data Science converts raw data into meaningful information and insights.
- It supports evidence-based and data-driven decision-making.
- Data has important characteristics such as volume, variety, velocity, veracity and value.
- Data Science has evolved through developments in statistics, computing, databases, the internet and artificial intelligence.
- It is widely applied in banking, healthcare, electronics, semiconductor engineering, nanoscience and manufacturing.
- Its major components include problem definition, data collection, processing, analysis, visualization and communication.
- A Data Scientist combines technical knowledge and domain understanding to solve practical problems.

## 15. Review Questions

### Short-Answer Questions

1. Define Data Science.
2. Why is Data Science considered an interdisciplinary field?
3. Explain the importance of Data Science.
4. What is data-driven decision making?
5. List the five characteristics of Big Data.
6. Differentiate between primary and secondary data.
7. What is data processing?
8. Define data visualization.
9. Mention four applications of Data Science in industry.
10. What are the major responsibilities of a Data Scientist?

### Descriptive Questions

1. Explain the meaning, importance and major applications of Data Science.
2. Discuss the evolution of Data Science.
3. Explain the components of Data Science with a suitable diagram.
4. Describe the process of data-driven decision making with a banking example.
5. Explain the role and essential skills of a Data Scientist.
6. Discuss the applications of Data Science in nanoscience and semiconductor research.

## 16. Practice Exercises

1. Identify five real-life situations where data is generated and explain how Data Science can be useful in each situation.
2. Consider a bank that wants to reduce loan defaults. Explain how data collection, processing, analysis and visualization can support its objective.
3. Identify the types of data generated in a semiconductor laboratory.
4. Prepare a flowchart representing the major components of Data Science.
5. Write a Python program to create a small dataset using pandas and display its first five observations.
6. Create a line plot using two numerical variables and explain the relationship shown by the graph.

## 17. References and Further Reading

1. Provost, F. and Fawcett, T. (2013). *Data Science for Business: What You Need to Know about Data Mining and Data-Analytic Thinking*. O'Reilly Media.
2. Wickham, H. and Grolemund, G. (2017). *R for Data Science*. O'Reilly Media.
3. McKinney, W. (2022). *Python for Data Analysis*, 3rd Edition. O'Reilly Media.
4. Python Documentation: https://docs.python.org/3/
5. pandas Documentation: https://pandas.pydata.org/docs/
6. Matplotlib Documentation: https://matplotlib.org/stable/

---

## Syllabus Coverage Checklist

- [x] Meaning and definition of Data Science
- [x] Importance of Data Science
- [x] Data-driven decision making
- [x] Characteristics of data
- [x] Role of a Data Scientist
- [x] Evolution of Data Science
- [x] Applications in science and industry
- [x] Components of Data Science
- [x] Data collection
- [x] Data processing
- [x] Data analysis
- [x] Data visualization