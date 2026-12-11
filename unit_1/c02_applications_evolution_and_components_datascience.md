# Lecture 2: Applications, Evolution and Components of Data Science

1. Learning Objectives

After completing this lecture, students will be able to: - Explain the
evolution of Data Science and its major developments. - Identify
applications across scientific and industrial domains. - Understand the
major components of a Data Science system. - Explain data collection,
processing, analysis and visualization. - Understand how these
components work together to solve real-world problems.

2. Introduction

Data Science involves a systematic process of converting raw data into
meaningful information that can support scientific investigation,
business operations and decision-making.

A Data Science project generally begins with a practical problem.
Relevant data is collected, processed and analysed. Findings are
communicated using tables, graphs, reports and analytical models.

For example, a semiconductor researcher investigating how the electrical
behaviour of a material changes with applied voltage must collect
experimental measurements, organize observations, check data quality,
perform statistical analysis and visualize the relationship between
voltage and current.

3. Evolution of Data Science

Data Science developed through the integration of statistics,
mathematics, computing, database technologies and analytical methods.

3.1 Statistical Foundations

Statistics provided the foundation for systematic data analysis. Early
applications included collection of observations, classification and
tabulation, calculation of averages and measures of dispersion,
probability and statistical inference, and analysis of relationships
between variables.

3.2 Development of Computing

Electronic computers made it possible to perform large numbers of
calculations efficiently. Statistical calculations, numerical methods
and mathematical modelling could be implemented computationally.

3.3 Development of Database Technologies

Database management systems provided methods for storing structured
information, retrieving records, updating information, managing large
collections of data and supporting organizational operations.

3.4 Growth of the Internet

The expansion of the internet introduced new sources of data. Websites,
search engines, social media platforms and online transactions began
generating enormous quantities of information.

3.5 Emergence of Big Data

Traditional data-processing systems became insufficient for some
applications involving very large and rapidly generated datasets. This
encouraged distributed storage systems, parallel computing and Big Data
technologies.

3.6 Modern Data Science

Modern Data Science combines statistical methods, programming, database
systems, visualization and Machine Learning. It is applied in financial
risk modelling, medical diagnosis, scientific research, industrial
automation, semiconductor characterization, predictive maintenance and
customer analytics.

3.7 Evolution Timeline

    flowchart TD
        A[Statistical Methods] --> B[Scientific Computing]
        B --> C[Database Management Systems]
        C --> D[Internet and Digital Data]
        D --> E[Big Data Technologies]
        E --> F[Modern Data Science]
        F --> G[AI and Machine Learning Applications]

Figure 1. Simplified evolution of Data Science.

4. Applications of Data Science

4.1 Banking and Financial Services

Applications include credit risk assessment, loan default prediction,
fraud detection, customer segmentation, financial forecasting and
portfolio analysis.

Example: Loan Default Analysis. A bank can analyse customer income, loan
amount, repayment history and outstanding balance to identify
characteristics associated with loan default.

4.2 Healthcare

Applications include disease prediction, medical image analysis, patient
monitoring, treatment outcome analysis and hospital resource planning.

Example: Patient records can be analysed to investigate relationships
between age, blood pressure and other clinical measurements.

4.3 Agriculture

Applications include crop yield prediction, soil analysis, irrigation
planning, plant disease identification and weather-based agricultural
planning.

Example: Historical rainfall, temperature and soil measurements can be
analysed to estimate crop yield.

4.4 Manufacturing and Industrial Engineering

Applications include predictive maintenance, defect detection,
production optimization, quality control and equipment performance
analysis.

Example: Machine temperature and vibration measurements can be analysed
to identify unusual operating conditions.

4.5 Electronics and Semiconductor Technology

Applications include current-voltage characterization, device
performance analysis, failure prediction, semiconductor manufacturing
quality control, sensor data analysis and electrical parameter
optimization.

Example: A researcher measures the current through a semiconductor diode
at different applied voltages. Data analysis helps understand its
electrical characteristics.

4.6 Nanoscience and Materials Research

Applications include material property analysis, polarization and strain
analysis, experimental data interpretation, material classification,
property prediction and analysis of microscopy and spectroscopy data.

Example: Researchers can investigate the relationship between electric
field, polarization and strain in ferroelectric materials.

4.7 Transportation and Logistics

Applications include traffic prediction, route optimization, transport
demand forecasting, vehicle maintenance and accident analysis.

Example: Traffic sensor measurements can be analysed to identify
congestion patterns.

5. Major Components of Data Science

5.1 Problem Definition

The first step is to clearly understand the problem. The analytical
objective should identify what problem needs to be solved, why the
analysis is required, what data is needed and what result is expected.

Example: A semiconductor researcher wants to study the relationship
between electric field and polarization.

5.2 Data Collection

Data collection involves obtaining information from relevant sources,
including scientific experiments, surveys, databases, sensors and
instruments, websites, financial records and public research
repositories.

5.3 Data Processing

Raw data may contain errors, missing observations, duplicate records and
inconsistent formats. Data processing converts raw information into a
structured form suitable for analysis.

Major activities include data cleaning, handling missing values,
removing duplicates, data integration, data transformation and data
validation.

5.4 Data Analysis

Data analysis examines data to identify useful patterns, trends,
relationships and differences. Common methods include descriptive
statistics, exploratory analysis, correlation analysis, statistical
modelling and predictive analysis.

5.5 Data Visualization

Data visualization communicates analytical findings through graphical
representations such as bar charts, histograms, line plots, scatter
plots, box plots and heatmaps.

5.6 Interpretation and Communication

Analytical results must be interpreted in the context of the original
problem. Findings may be communicated through technical reports,
scientific papers, graphs and tables, presentations and interactive
dashboards.

6. Data Science Process: Integrated Workflow

    flowchart TD
        A[Problem Definition] --> B[Data Collection]
        B --> C[Data Processing]
        C --> D[Data Analysis]
        D --> E[Data Visualization]
        E --> F[Interpretation]
        F --> G[Communication]
        G --> H[Decision Making]
        H --> I[Evaluation and Improvement]
        I --> A

Figure 2. Integrated Data Science workflow.

The workflow is not always strictly linear. During analysis, researchers
may identify data-quality problems that require returning to the
processing stage. New findings may also require additional data
collection.

7. Practical Example: Data Science in a Semiconductor Laboratory

Consider a laboratory investigating the electrical characteristics of a
semiconductor diode. The researcher wants to understand how current
changes with applied voltage.

7.1 Data Collection

    Observation   Voltage (V)   Current (mA)
  ------------- ------------- --------------
              1           0.1           0.02
              2           0.2           0.05
              3           0.3           0.12
              4           0.4           0.35
              5           0.5           0.90
              6           0.6           2.10

Note: These are illustrative teaching values, not measurements from a
published experiment.

7.2 Data Processing and Analysis Using Python

    import pandas as pd
    import matplotlib.pyplot as plt

    # Create an illustrative experimental dataset
    data = {
        "Voltage": [0.1, 0.2, 0.3, 0.4, 0.5, 0.6],
        "Current": [0.02, 0.05, 0.12, 0.35, 0.90, 2.10]
    }

    df = pd.DataFrame(data)

    # Display the dataset
    print("Experimental Data:")
    print(df)

    # Calculate descriptive statistics
    print("\\nDescriptive Statistics:")
    print(df.describe())

    # Visualize voltage-current relationship
    plt.plot(df["Voltage"], df["Current"], marker="o")
    plt.xlabel("Voltage (V)")
    plt.ylabel("Current (mA)")
    plt.title("Diode Current-Voltage Characteristics")
    plt.grid(True)
    plt.show()

7.3 Interpretation

The illustrative data indicates that current increases as applied
voltage increases. The line plot helps visualize the relationship
between voltage and current.

8. Role of Programming in Data Science

Programming provides computational tools to perform data-related tasks
efficiently. Python is widely used because of its accessible syntax and
scientific computing ecosystem.

  Library        Application
  -------------- ---------------------------------------
  NumPy          Numerical computation
  pandas         Data manipulation and analysis
  Matplotlib     Data visualization
  SciPy          Scientific and mathematical computing
  scikit-learn   Machine Learning
  Seaborn        Statistical visualization

Programming allows researchers to automate repetitive calculations,
process large datasets and develop reproducible analytical workflows.

9. Summary

-   Data Science evolved through the integration of statistics,
    mathematics, computing and database technologies.
-   Modern Data Science is applied in banking, healthcare, agriculture,
    manufacturing, electronics and scientific research.
-   A Data Science project begins with a clearly defined problem.
-   Data collection obtains relevant information from appropriate
    sources.
-   Data processing improves the structure and quality of raw data.
-   Data analysis identifies patterns, trends and relationships.
-   Data visualization communicates analytical findings.
-   Interpretation and communication connect analytical results with
    practical decisions.
-   Programming supports the implementation and automation of Data
    Science activities.

10. Review Questions

Short-Answer Questions

1.  Explain the evolution of Data Science.
2.  What was the contribution of statistics to Data Science?
3.  What is the role of database management systems?
4.  List four applications of Data Science in industry.
5.  Define data processing.
6.  What is the purpose of data visualization?
7.  Name four Python libraries used in Data Science.

Descriptive Questions

1.  Explain the major developments in the evolution of Data Science.
2.  Discuss the applications of Data Science in banking, healthcare and
    manufacturing.
3.  Explain the major components of Data Science with a suitable
    flowchart.
4.  Describe how Data Science can be applied in semiconductor research.
5.  Explain the integrated Data Science workflow with a practical
    example.

Application-Based Questions

1.  A bank wants to identify customers with a high risk of loan default.
    Explain how the different components of Data Science can help.
2.  A semiconductor laboratory records current and voltage measurements.
    Explain how the collected data can be processed, analysed and
    visualized.
3.  A manufacturing company records machine temperature and vibration.
    Explain how these measurements can be used for predictive
    maintenance.

11. Practice Exercises

1.  Select any one industry and identify three applications of Data
    Science.
2.  Draw a flowchart showing the components of a Data Science project.
3.  Create a small experimental dataset using Python and pandas.
4.  Plot two numerical variables using Matplotlib and interpret the
    graph.
5.  Identify possible sources of data for a scientific research project.

12. References and Further Reading

1.  Cleveland, W. S. (2001). Data Science: An Action Plan for Expanding
    the Technical Areas of the Field of Statistics. International
    Statistical Review, 69(1), 21–26.
    https://doi.org/10.1111/j.1751-5823.2001.tb00477.x
2.  Donoho, D. (2017). 50 Years of Data Science. Journal of
    Computational and Graphical Statistics, 26(4), 745–766.
    https://doi.org/10.1080/10618600.2017.1384734
3.  Provost, F., and Fawcett, T. (2013). Data Science for Business.
    O’Reilly Media.
4.  McKinney, W. (2022). Python for Data Analysis, 3rd Edition. O’Reilly
    Media.

13. Syllabus Coverage Checklist

-   Evolution of Data Science
-   Applications in science and industry
-   Components of Data Science
-   Data collection
-   Data processing
-   Data analysis
-   Data visualization
