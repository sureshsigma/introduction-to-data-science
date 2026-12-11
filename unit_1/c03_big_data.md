# Lecture 3: Big Data

1. Learning Objectives

After completing this lecture, students will be able to:

-   Define Big Data and explain why it requires specialized approaches.
-   Explain the five characteristics of Big Data: Volume, Variety,
    Velocity, Veracity and Value.
-   Differentiate between structured, semi-structured and unstructured
    data.
-   Identify examples of Big Data generated in science, industry and
    everyday activities.
-   Explain important applications of Big Data in different sectors.
-   Understand the basic stages involved in working with Big Data.

2. Introduction to Big Data

Data is generated continuously through digital transactions, scientific
experiments, mobile devices, industrial sensors, online platforms and
communication systems.

Some datasets are small enough to be stored and analysed using an
ordinary computer and conventional software. Other datasets are so
large, diverse or rapidly generated that traditional data-management and
analysis approaches become difficult to use efficiently.

The term Big Data refers to datasets whose size, complexity, diversity
or rate of generation create challenges for conventional data-processing
systems. Big Data is not defined only by the number of records. The
nature of the data and the resources needed to store, manage and analyse
it are also important.

2.1 Examples of Big Data

-   Banking: millions of transactions, customer records and payment
    events.
-   Healthcare: electronic health records, diagnostic images and
    continuous patient-monitoring data.
-   Social media: posts, comments, photographs, videos and user
    interactions.
-   Scientific research: satellite observations, high-resolution
    microscopy images and large experimental datasets.
-   Manufacturing: continuous measurements from sensors installed on
    machines and production lines.
-   Transportation: GPS traces, traffic sensors and vehicle telemetry.

These examples show that Big Data can contain numerical measurements,
text, images, videos and time-stamped observations.

3. Meaning and Definition of Big Data

Big Data refers to large, complex and rapidly generated datasets that
may require specialized technologies and methods for data storage,
processing, management and analysis.

The important point is that Big Data is a relative concept. A dataset
that is difficult for one organization to manage may be straightforward
for another organization with greater computing and storage resources.

Big Data commonly involves one or more of the following challenges:

-   Very large quantities of data.
-   Different data formats and sources.
-   Rapid generation and arrival of data.
-   Uncertainty, inconsistency or quality problems.
-   Difficulty extracting useful information efficiently.

3.1 Big Data and Conventional Data

  -----------------------------------------------------------------------
  Conventional data processing        Big Data processing
  ----------------------------------- -----------------------------------
  Often works with relatively         May involve extremely large or
  manageable datasets                 complex datasets

  Commonly uses centralized databases May use distributed storage and
  and systems                         processing

  Data may be mainly structured       May combine structured,
                                      semi-structured and unstructured
                                      data

  Processing may occur periodically   May require batch, streaming or
                                      near-real-time processing

  Can often be handled by a single    May require multiple connected
  system                              computing resources
  -----------------------------------------------------------------------

This is a general comparison. The boundary between conventional data and
Big Data depends on the application, dataset and available technology.

4. Characteristics of Big Data: The 5 Vs

Big Data is commonly described using five characteristics known as the 5
Vs:

1.  Volume
2.  Variety
3.  Velocity
4.  Veracity
5.  Value

4.1 Volume

Volume refers to the quantity of data generated, collected and stored.

Examples:

-   A bank stores large numbers of customer and transaction records.
-   A research laboratory collects measurements from repeated
    experiments.
-   A video-sharing platform stores large quantities of image and video
    data.

As data volume increases, organizations must consider storage capacity,
data transfer, processing time and computational resources.

4.2 Variety

Variety refers to the different types, formats and sources of data.

Examples include:

-   Numerical values from laboratory instruments.
-   Text from reports and customer feedback.
-   Images from microscopy systems.
-   Videos from surveillance or industrial inspection.
-   Sensor readings from electronic devices.
-   Records stored in databases.

The presence of different formats makes data integration and analysis
more challenging.

4.3 Velocity

Velocity refers to the speed at which data is generated, transmitted,
received and processed.

Examples:

-   Banking transactions are generated continuously.
-   GPS devices transmit location information at regular intervals.
-   Industrial sensors may record machine conditions many times per
    second.
-   Online platforms receive user interactions continuously.

Some applications can process data in batches, while others need rapid
or near-real-time processing.

4.4 Veracity

Veracity refers to the reliability, accuracy, consistency and quality of
data.

Big datasets may contain:

-   Missing observations.
-   Duplicate records.
-   Incorrect measurements.
-   Inconsistent formats.
-   Noisy sensor readings.
-   Unverified or misleading information.

For example, a faulty temperature sensor may record unrealistic values.
If these observations are analysed without checking their quality, the
conclusions may be misleading.

4.5 Value

Value refers to the useful information, knowledge or benefit that can be
extracted from data.

Collecting a large quantity of data does not automatically make it
useful. Data becomes valuable when it helps answer a question, improve a
process, support a decision or generate scientific understanding.

Examples:

-   Analysing transaction data to identify suspicious activity.
-   Analysing equipment measurements to anticipate maintenance
    requirements.
-   Analysing experimental measurements to understand material
    behaviour.

4.6 Summary of the 5 Vs

  -----------------------------------------------------------------------
  Characteristic          Meaning                 Example
  ----------------------- ----------------------- -----------------------
  Volume                  Quantity of data        Millions of financial
                                                  transactions

  Variety                 Different data formats  Tables, text, images
                                                  and videos

  Velocity                Speed of data           Continuous sensor
                          generation and          readings
                          processing              

  Veracity                Reliability and quality Missing or inaccurate
                          of data                 measurements

  Value                   Useful insight obtained Improved decisions
                          from data               based on analysis
  -----------------------------------------------------------------------

4.7 Visual Representation of the 5 Vs

    flowchart TD
        A[Big Data] --> B[Volume]
        A --> C[Variety]
        A --> D[Velocity]
        A --> E[Veracity]
        A --> F[Value]
        B --> G[Quantity]
        C --> H[Different Formats]
        D --> I[Speed]
        E --> J[Data Quality]
        F --> K[Useful Insights]

Figure 1. The five characteristics of Big Data.

5. Types of Data Based on Structure

Data can be classified according to how it is organized and whether it
follows a predefined format.

The three broad categories are:

1.  Structured data
2.  Semi-structured data
3.  Unstructured data

5.1 Structured Data

Structured data is data organized according to a predefined model or
format, commonly in rows and columns.

Each row represents a record, and each column represents a variable or
attribute.

Examples include:

-   Student databases.
-   Bank transaction tables.
-   Employee records.
-   Laboratory measurement tables.
-   Inventory databases.

Example:

  Sample ID     Temperature (°C)   Voltage (V)   Current (mA)
  ----------- ------------------ ------------- --------------
  S01                         25           0.2           0.05
  S02                         25           0.4           0.35
  S03                         30           0.2           0.06
  S04                         30           0.4           0.39

This table is structured because every observation follows the same
column format.

Characteristics of structured data:

-   Organized in rows and columns.
-   Has a clearly defined schema.
-   Can be stored in relational databases.
-   Can be queried using SQL.
-   Is generally straightforward to summarize and analyse using tabular
    tools.

5.2 Semi-Structured Data

Semi-structured data does not follow a rigid tabular structure, but it
contains labels, tags, keys or other organizational elements that
provide information about its structure.

Examples include:

-   JSON files.
-   XML documents.
-   HTML documents.
-   Many application and server log files.

Example of JSON data:

    {
      "sample_id": "S01",
      "temperature": 25,
      "measurement": {
        "voltage": 0.2,
        "current": 0.05
      },
      "instrument": "Digital Measurement System"
    }

The data is organized using keys and values. The measurement information
is grouped within a nested object.

Characteristics of semi-structured data:

-   Does not require every record to have exactly the same fields.
-   Uses tags, keys or labels to describe information.
-   May contain nested structures.
-   Can be processed using suitable parsing tools.
-   Is commonly used in web applications and data exchange.

5.3 Unstructured Data

Unstructured data does not follow a predefined tabular schema.

Examples include:

-   Photographs.
-   Medical and microscopy images.
-   Audio recordings.
-   Videos.
-   Free-text documents.
-   Scanned reports.

For example, a microscopy image may contain useful information about the
surface structure of a material, but its pixels are not naturally
arranged as a conventional table of named variables.

Characteristics of unstructured data:

-   Does not follow a fixed row-and-column structure.
-   May require specialized processing methods.
-   Can contain rich information.
-   Often requires feature extraction or other preparation before
    quantitative analysis.

5.4 Comparison of Data Types

  -----------------------------------------------------------------------
  Feature           Structured Data   Semi-Structured   Unstructured Data
                                      Data              
  ----------------- ----------------- ----------------- -----------------
  Organization      Fixed tabular     Flexible          No predefined
                    structure         structure with    tabular structure
                                      labels or tags    

  Schema            Usually           Flexible or       Usually not
                    predefined        partially defined predefined

  Examples          CSV tables,       JSON, XML, HTML   Images, audio,
                    relational                          video, free text
                    databases                           

  Common tools      SQL, pandas       JSON/XML parsers, Image, text and
                                      Python            audio processing
                                                        tools

  Analysis          Often directly    Requires parsing  Often requires
                    tabular           or transformation specialized
                                                        processing
  -----------------------------------------------------------------------

5.5 Examples from Scientific Research

A nanoscience laboratory may generate all three types of data:

-   Structured: a CSV file containing temperature, electric field and
    polarization measurements.
-   Semi-structured: a JSON file containing instrument settings and
    measurement metadata.
-   Unstructured: microscopy images showing the surface or internal
    structure of a material.

A complete research project may need to combine these different forms of
data.

6. Applications of Big Data

Big Data is useful when large quantities of information must be stored,
processed or analysed to solve practical problems.

6.1 Banking and Finance

Banks and financial institutions generate large quantities of data
through transactions, loan applications, payment systems and customer
interactions.

Applications include:

-   Fraud detection.
-   Transaction monitoring.
-   Credit risk analysis.
-   Customer behaviour analysis.
-   Financial forecasting.
-   Risk management.

Example: A bank can analyse transaction patterns to identify unusual
activity that may require further investigation.

6.2 Healthcare

Healthcare systems generate data through patient records, diagnostic
images, laboratory reports, wearable devices and hospital information
systems.

Applications include:

-   Medical image analysis.
-   Patient monitoring.
-   Disease surveillance.
-   Healthcare resource planning.
-   Analysis of treatment outcomes.

Example: Data from patient-monitoring devices can be analysed to
identify changes in vital measurements that require clinical attention.

6.3 Scientific Research

Modern scientific research may generate large datasets through
experiments, simulations, satellites, microscopes and high-throughput
instruments.

Applications include:

-   Analysis of satellite observations.
-   Genomic data analysis.
-   Climate and environmental studies.
-   Large-scale scientific simulations.
-   Microscopy and spectroscopy analysis.

Example: A research facility may generate thousands of microscopy
images. Image-processing methods can help identify and compare
structures across the image collection.

6.4 Electronics and Semiconductor Industry

Electronic devices and manufacturing systems generate data through
testing equipment, production processes and monitoring sensors.

Applications include:

-   Semiconductor manufacturing quality control.
-   Device performance analysis.
-   Fault detection.
-   Equipment monitoring.
-   Process optimization.

Example: A semiconductor manufacturing facility can analyse measurements
collected at different production stages to identify process conditions
associated with device defects.

6.5 Nanoscience and Materials Research

Materials research may generate large quantities of experimental and
computational data.

Applications include:

-   Analysis of material properties.
-   Comparison of experimental conditions.
-   Processing of microscopy images.
-   Analysis of spectroscopy measurements.
-   Identification of patterns in simulation results.

Example: Researchers studying ferroelectric materials may combine
polarization measurements, strain measurements and experimental metadata
to investigate material behaviour under different conditions.

6.6 Transportation

Transportation systems generate data through GPS devices, traffic
cameras, road sensors and vehicle monitoring systems.

Applications include traffic analysis, route planning, congestion
monitoring, vehicle performance analysis and transport demand
forecasting.

6.7 Social Media and E-Commerce

Digital platforms generate data through searches, purchases, reviews,
comments, images and user interactions.

Applications include customer behaviour analysis, recommendation
systems, product demand analysis and service improvement.

7. Basic Big Data Processing Workflow

A Big Data application generally involves several stages.

    flowchart TD
        A[Data Sources] --> B[Data Collection]
        B --> C[Data Storage]
        C --> D[Data Processing]
        D --> E[Data Analysis]
        E --> F[Visualization and Reporting]
        F --> G[Decision Making]

Figure 2. Simplified Big Data processing workflow.

7.1 Data Sources

Data may come from databases, sensors, websites, applications,
scientific instruments and transaction systems.

7.2 Data Collection

Data is gathered from different sources. Depending on the application,
collection may occur periodically or continuously.

7.3 Data Storage

Collected data must be stored in a suitable form. The storage approach
depends on data volume, format, access requirements and processing
needs.

7.4 Data Processing

Data may need cleaning, integration, filtering, transformation and
preparation before analysis.

7.5 Data Analysis

Analytical methods are applied to identify patterns, trends,
relationships and useful information.

7.6 Visualization and Reporting

Results are communicated through charts, dashboards, tables and reports.

8. Small Python Demonstration: Working with Structured Data

Big Data systems may involve very large datasets, but the basic ideas of
data handling can be demonstrated using a small dataset.

The following example creates a structured table containing experimental
measurements.

    import pandas as pd

    # Create a small experimental dataset
    data = {
        "Sample_ID": ["S01", "S02", "S03", "S04"],
        "Temperature": [25, 25, 30, 30],
        "Voltage": [0.2, 0.4, 0.2, 0.4],
        "Current": [0.05, 0.35, 0.06, 0.39]
    }

    df = pd.DataFrame(data)

    # Display the dataset
    print("Experimental Dataset:")
    print(df)

    # Display the dimensions
    print("\\nDataset dimensions:")
    print(df.shape)

    # Display column data types
    print("\\nData types:")
    print(df.dtypes)

    # Calculate average current
    average_current = df["Current"].mean()

    print("\\nAverage current:", average_current)

Interpretation:

-   The dataset is structured because it is organized into rows and
    columns.
-   Each row represents one experimental observation.
-   Each column represents a variable.
-   The shape attribute reports the number of rows and columns.
-   The mean current is calculated from the recorded observations.

This is a small illustrative dataset, not a Big Data dataset. It
demonstrates the basic tabular data operations that also form part of
larger data workflows.

9. Challenges Associated with Big Data

Working with Big Data creates practical and technical challenges.

9.1 Storage Requirements

Large datasets require suitable storage capacity and reliable
data-management systems.

9.2 Processing Complexity

Large quantities of data may require distributed or parallel processing
to reduce computation time.

9.3 Data Integration

Combining information from different sources can be difficult because
formats, units and definitions may differ.

9.4 Data Quality

Missing values, duplicate records, inconsistent measurements and noisy
observations can affect analytical results.

9.5 Privacy and Security

Personal, financial and medical information must be handled responsibly.
Access controls, data protection and appropriate governance are
essential.

9.6 Interpretation

Large datasets do not automatically produce meaningful conclusions.
Appropriate analytical methods and domain knowledge are needed to
interpret results.

10. Summary

-   Big Data refers to datasets whose volume, complexity, diversity or
    speed of generation create challenges for conventional
    data-processing approaches.
-   The five characteristics of Big Data are Volume, Variety, Velocity,
    Veracity and Value.
-   Structured data is organized in a predefined tabular format.
-   Semi-structured data uses labels, keys or tags but does not require
    a rigid table structure.
-   Unstructured data includes formats such as images, audio, video and
    free text.
-   Big Data is used in banking, healthcare, scientific research,
    electronics, manufacturing, transportation and e-commerce.
-   A typical Big Data workflow includes data collection, storage,
    processing, analysis and communication.
-   Data quality, storage, processing, privacy and interpretation are
    important challenges.

11. Review Questions

Short-Answer Questions

1.  Define Big Data.
2.  Why is Big Data not defined only by the number of records?
3.  List the five characteristics of Big Data.
4.  Define Volume and Variety.
5.  What is meant by Velocity?
6.  Explain Veracity with an example.
7.  What is the meaning of Value in Big Data?
8.  Define structured data.
9.  What is semi-structured data?
10. Give four examples of unstructured data.

Descriptive Questions

1.  Explain the meaning and characteristics of Big Data.
2.  Discuss the 5 Vs of Big Data with suitable examples.
3.  Differentiate between structured, semi-structured and unstructured
    data.
4.  Explain the applications of Big Data in banking and healthcare.
5.  Discuss the applications of Big Data in scientific research and
    semiconductor technology.
6.  Explain the basic Big Data processing workflow.

Application-Based Questions

1.  A bank processes millions of transactions. Identify how Volume,
    Variety, Velocity, Veracity and Value may apply to this system.
2.  A nanoscience laboratory stores experimental tables, instrument
    configuration files and microscopy images. Classify each type of
    data as structured, semi-structured or unstructured.
3.  A manufacturing plant receives continuous temperature and vibration
    readings from machines. Explain why Velocity and Veracity are
    important.
4.  A hospital stores patient records, medical images and monitoring
    data. Identify possible Big Data applications and data-management
    challenges.

12. Practice Exercises

1.  Identify five examples of Big Data generated in everyday life.
2.  Prepare a comparison table for structured, semi-structured and
    unstructured data.
3.  Create a small CSV file containing experimental measurements and
    load it using pandas.
4.  Identify the 5 Vs in a real-world application of your choice.
5.  Draw a flowchart representing a Big Data processing workflow.

13. References and Further Reading

1.  Mayer-Schönberger, V., and Cukier, K. (2013). Big Data: A Revolution
    That Will Transform How We Live, Work, and Think. Houghton Mifflin
    Harcourt.
2.  Kitchin, R. (2014). The Data Revolution: Big Data, Open Data, Data
    Infrastructures and Their Consequences. SAGE Publications.
3.  National Institute of Standards and Technology (NIST). NIST Big Data
    Interoperability Framework. https://www.nist.gov/itl/big-data
4.  Apache Hadoop Documentation. https://hadoop.apache.org/
5.  pandas Documentation. https://pandas.pydata.org/docs/

14. Syllabus Coverage Checklist

-   ☒ Meaning and definition of Big Data
-   ☒ Characteristics of Big Data (5 Vs)
-   ☒ Structured data
-   ☒ Semi-structured data
-   ☒ Unstructured data
-   ☒ Applications of Big Data
