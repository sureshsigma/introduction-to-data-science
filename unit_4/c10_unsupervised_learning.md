# Chapter 10: Unsupervised Learning and Clustering Algorithms

## Learning Objectives

After completing this chapter, students will be able to:

1. Explain the meaning and purpose of unsupervised learning.
2. Distinguish supervised learning from unsupervised learning.
3. Explain clustering and the role of similarity and distance measures.
4. Describe the K-Means clustering algorithm and its objective function.
5. Explain hierarchical clustering, dendrograms and linkage methods.
6. Describe K-Prototypes clustering for mixed numerical and categorical data.
7. Explain DBSCAN and its density-based approach.
8. Compare the four clustering algorithms and identify suitable applications.
9. Implement basic clustering techniques using Python.
10. Discuss the applications and limitations of clustering.

---

## 10.1 Introduction to Unsupervised Learning

Machine learning methods can broadly be divided into supervised learning and unsupervised learning.

In supervised learning, a model is trained using labelled data. Each observation has input features and a known target value. The model learns a relationship between the input variables and the target variable. Classification and regression are common supervised learning tasks.

In unsupervised learning, the dataset does not contain a target label that the model is expected to predict. The algorithm examines the input data and attempts to discover structures, patterns, similarities or groups.

For example, a bank may have information about customers such as age, income, outstanding loan amount, number of active loans and repayment behaviour. The bank may not have predefined customer group labels. An unsupervised learning algorithm can examine these variables and identify groups of customers with similar characteristics.

### 10.1.1 Labelled and Unlabelled Data

A labelled dataset contains both input variables and a known output or target variable.

Example of labelled data:

| Customer | Monthly Income | Loan Default |
|---|---:|---|
| C001 | 35,000 | No |
| C002 | 22,000 | Yes |
| C003 | 48,000 | No |

Here, Loan Default is the target variable. A classification algorithm can learn to predict whether a new customer may default.

An unlabelled dataset contains input variables but no target variable.

Example of unlabelled data:

| Customer | Monthly Income | Monthly Spending |
|---|---:|---:|
| C001 | 35,000 | 18,000 |
| C002 | 22,000 | 12,000 |
| C003 | 48,000 | 30,000 |
| C004 | 75,000 | 42,000 |

An unsupervised learning algorithm may group customers according to similarities in income and spending.

### 10.1.2 Main Tasks in Unsupervised Learning

The major tasks in unsupervised learning include:

1. **Clustering:** Dividing observations into groups so that observations in the same group are more similar to one another than to observations in other groups.
2. **Dimensionality reduction:** Representing data using fewer variables while retaining as much useful information as possible.
3. **Association and pattern discovery:** Identifying relationships or frequently occurring combinations of items or events.

This chapter focuses mainly on clustering. Dimensionality reduction is introduced conceptually.

### 10.1.3 Applications of Unsupervised Learning

Unsupervised learning is used in several areas:

- Customer segmentation in banking, insurance and retail.
- Grouping products according to purchasing patterns.
- Identifying unusual transactions or observations.
- Grouping documents, news articles or research papers by topic.
- Segmenting images into regions.
- Grouping patients or experimental observations according to measured characteristics.
- Exploring patterns in manufacturing and semiconductor process data.

### 10.1.4 Limitations of Unsupervised Learning

Unsupervised learning can reveal patterns, but interpreting those patterns is not always straightforward.

Important limitations include:

- There may be no known correct answer against which to compare the clusters.
- Results can depend on the selected variables and distance measure.
- Some algorithms require the number of clusters to be specified in advance.
- Variables measured on different scales can dominate distance calculations.
- Different algorithms may produce different groupings.
- A mathematically distinct cluster may not have practical or business meaning.
- Results require interpretation and validation by subject-matter experts.

---

## 10.2 Fundamentals of Clustering

### 10.2.1 What is Clustering?

Clustering is an unsupervised learning technique used to divide observations into groups called clusters.

The basic idea is:

- Observations within the same cluster should be relatively similar.
- Observations belonging to different clusters should be relatively dissimilar.

Consider a retailer with customer data containing annual income and annual spending. Customers with similar income and spending patterns may be grouped together. The resulting groups can help the retailer understand different customer segments.

A clustering algorithm does not normally know the meaning of a cluster in advance. The analyst studies the characteristics of each cluster and assigns an interpretation where appropriate.

### 10.2.2 Similarity and Distance

Clustering algorithms need a way to measure how similar or different two observations are. Distance measures are commonly used for numerical data.

A smaller distance indicates that two observations are closer according to the selected measure. A larger distance indicates that they are farther apart.

#### Euclidean Distance


### 10.2.2 Distance Measures

Clustering algorithms use distance measures to calculate how close or far apart two observations are. A smaller distance indicates greater similarity, while a larger distance indicates greater dissimilarity.

#### Euclidean Distance

Euclidean distance is the straight-line distance between two points.

Consider two observations:

$$
X=(x_1,x_2,\ldots,x_p)
$$

$$
Y=(y_1,y_2,\ldots,y_p)
$$

The Euclidean distance between these observations is:

$$
d(X,Y)=\sqrt{\sum_{j=1}^{p}(x_j-y_j)^2}
$$

For two variables, the formula becomes:

$$
d(X,Y)=\sqrt{(x_1-y_1)^2+(x_2-y_2)^2}
$$

**Example:**

Consider two points, $A=(2,3)$ and $B=(5,7)$.

The Euclidean distance is:

$$
\begin{aligned}
d(A,B) &= \sqrt{(5-2)^2+(7-3)^2}\\
&= \sqrt{3^2+4^2}\\
&= \sqrt{9+16}\\
&= \sqrt{25}\\
&=5
\end{aligned}
$$

$$
d=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2}
$$

#### Manhattan Distance

Manhattan distance is the sum of the absolute differences between corresponding coordinates. It is also called city-block distance.

For two observations with $p$ variables, Manhattan distance is:

$$
d(X,Y)=\sum_{j=1}^{p}|x_j-y_j|
$$

For two variables:

$$
d(X,Y)=|x_1-y_1|+|x_2-y_2|
$$

**Example:**

Consider the same two points, $A=(2,3)$ and $B=(5,7)$.

The Manhattan distance is:

$$
\begin{aligned}
d(A,B) &= |5-2|+|7-3|\\
&=3+4\\
&=7
\end{aligned}
$$

#### Difference Between Euclidean and Manhattan Distance

| Feature | Euclidean Distance | Manhattan Distance |
|---|---|---|
| Meaning | Straight-line distance | Sum of absolute coordinate differences |
| Calculation | Square root of squared differences | Sum of absolute differences |
| Also known as | L2 distance | L1 distance or city-block distance |
| Movement concept | Direct straight-line movement | Movement along coordinate directions |

Both measures are useful for comparing observations. The choice depends on the nature of the data and the clustering algorithm.

### 10.2.3 Why Feature Scaling is Important

Consider a dataset containing the following variables:

- Age, measured in years, generally between 18 and 80.
- Annual income, measured in rupees, possibly between 100,000 and 2,000,000.

When raw values are used in distance calculations, annual income may dominate the distance because its numerical values are much larger than those of age.

As a result, the clustering algorithm may give more importance to income simply because of its measurement scale.

**Feature scaling** is the process of transforming numerical variables to comparable scales so that variables with larger numerical values do not automatically dominate distance calculations.

Two commonly used feature scaling methods are Min-Max Scaling and Standardization.

#### A. Min-Max Scaling

Min-Max Scaling transforms the values of a variable to a specified range, commonly between 0 and 1.

The formula is:

$$
x_{\text{scaled}}=\frac{x-x_{\min}}{x_{\max}-x_{\min}}
$$

where:

- $x$ is the original value.
- $x_{\min}$ is the minimum value of the variable.
- $x_{\max}$ is the maximum value of the variable.

**Example:**

Suppose the annual incomes of customers range from ₹100,000 to ₹500,000. Consider a customer with an annual income of ₹300,000.

The scaled value is:

$$
\begin{aligned}
x_{\text{scaled}}&=\frac{300000-100000}{500000-100000}\\
&=\frac{200000}{400000}\\
&=0.5
\end{aligned}
$$

The original income value of ₹300,000 is transformed into 0.5.

#### B. Standardization

Standardization transforms a variable so that it has a mean of approximately 0 and a standard deviation of approximately 1.

The formula is:

$$
z=\frac{x-\mu}{\sigma}
$$

where:

- $x$ is the original value.
- $\mu$ is the mean of the variable.
- $\sigma$ is the standard deviation of the variable.
- $z$ is the standardized value.

**Example:**

Suppose the mean annual income is ₹300,000 and the standard deviation is ₹100,000. Consider a customer with an annual income of ₹400,000.

The standardized value is:

$$
\begin{aligned}
z&=\frac{400000-300000}{100000}\\
&=\frac{100000}{100000}\\
&=1
\end{aligned}
$$

The standardized value of 1 indicates that the customer's income is one standard deviation above the mean.

#### Comparison of Scaling Methods

| Feature | Min-Max Scaling | Standardization |
|---|---|---|
| Transformation | Uses minimum and maximum values | Uses mean and standard deviation |
| Common result | Values between 0 and 1 | Mean 0 and standard deviation 1 |
| Sensitivity to outliers | Sensitive | Also sensitive |
| Common application | When a bounded range is useful | When standardizing variables for distance-based analysis |

Feature scaling is particularly important for distance-based algorithms such as K-Means, hierarchical clustering and DBSCAN.

The choice of scaling method should depend on the dataset and the objective of the analysis.


### 10.2.4 Numerical and Categorical Variables

Numerical variables represent measurable quantities, such as age, income, balance and transaction amount.

Categorical variables represent groups or labels, such as occupation, product type, employment category and region.

A distance measure designed for numerical data cannot automatically be applied meaningfully to arbitrary category labels. For example, assigning numbers 1, 2 and 3 to three occupations does not mean that occupation 1 is numerically closer to occupation 2 than to occupation 3.

The treatment of categorical variables is therefore important when selecting a clustering algorithm.

---

## 10.3 K-Means Clustering

### 10.3.1 Introduction

K-Means is a popular clustering algorithm used to divide numerical observations into a predefined number of clusters, denoted by $K$.

Each cluster is represented by its centroid. A centroid is the mean position of all observations assigned to that cluster.

The algorithm attempts to form clusters in which observations are close to their respective centroids.

For example, a retailer may use K-Means to divide customers into four groups based on annual income and annual spending. The value $K=4$ means that the algorithm will form four clusters.

### 10.3.2 Meaning of K

The value of $K$ represents the number of clusters to be formed.

Selecting $K$ is an important part of K-Means clustering. There is no single value of $K$ that is automatically correct for every dataset.

The value may be selected using a data-driven method or based on predefined practical requirements.

#### A. Data-Driven Selection: Elbow Method

The Elbow method examines how the within-cluster sum of squares changes as the number of clusters increases.

The within-cluster sum of squares (WCSS) is:

$$
WCSS=\sum_{k=1}^{K}\sum_{x_i\in C_k}\|x_i-\mu_k\|^2
$$

where:

- $K$ is the number of clusters.
- $C_k$ is the set of observations assigned to cluster $k$.
- $x_i$ is an observation in cluster $k$.
- $\mu_k$ is the centroid of cluster $k$.
- $\|x_i-\mu_k\|^2$ is the squared Euclidean distance between the observation and its centroid.

As $K$ increases, WCSS generally decreases because more clusters allow observations to be closer to their respective centroids.

However, increasing $K$ indefinitely is not useful. The objective is to identify a reasonable number of clusters that provides a useful balance between compactness and simplicity.

In the Elbow method:

1. Fit K-Means for several values of $K$.
2. Calculate WCSS for each value.
3. Plot $K$ on the horizontal axis and WCSS on the vertical axis.
4. Look for a point where the reduction in WCSS begins to slow noticeably.
5. Consider that point as a possible choice of $K$.

The point is called the elbow because the curve may resemble an arm with a bend.

The Elbow method is a guide, not a guarantee. Sometimes the curve does not show a clear elbow. The final choice should also consider interpretability and the purpose of the analysis.

#### B. Business-Driven Selection: Predefined K

In some applications, the number of groups is determined by business requirements, operational policies or predefined categories.

For example:

| Application | Predefined categories | K |
|---|---|---:|
| Clothing sizes | XS, S, M, L, XL | 5 |
| Retail membership | Basic, Silver, Gold, Platinum, Diamond | 5 |
| Credit risk segmentation | Low, Moderate, High, Very High | 4 |
| Inventory movement | Fast-moving, Regular-moving, Slow-moving, Non-moving | 4 |

In these cases, the number of groups may be decided before applying a clustering algorithm.

However, there is an important distinction: K-Means produces clusters based on distances between observations. It does not automatically know that one cluster should be called XS or that another should be called XL. The analyst must examine the resulting clusters, understand their characteristics and assign suitable labels if the results support those interpretations.

For example, if K-Means is used to create five clothing-size groups based on body measurements, the resulting clusters must be examined to determine whether they correspond meaningfully to XS, S, M, L and XL.

Similarly, credit risk clusters must not automatically be interpreted as low-risk or high-risk categories. Their actual default behaviour and other relevant risk characteristics must be examined and validated before assigning risk labels.

### 10.3.3 K-Means Objective Function

K-Means attempts to minimize the total squared distance between each observation and the centroid of the cluster to which it is assigned.

The objective function is:

$$
\min_{C_1,\ldots,C_K}\sum_{k=1}^{K}\sum_{x_i\in C_k}\|x_i-\mu_k\|^2
$$

The algorithm searches for cluster assignments and centroids that reduce this quantity.

### 10.3.4 Steps in the K-Means Algorithm

The basic procedure is:

1. Select the number of clusters $K$.
2. Initialize $K$ centroids, often by selecting observations or using the K-Means++ initialization method.
3. Calculate the distance between each observation and each centroid.
4. Assign every observation to its nearest centroid.
5. Recalculate each centroid as the mean of the observations assigned to that cluster.
6. Repeat the assignment and centroid-update steps.
7. Stop when cluster assignments or centroids no longer change substantially, or when a specified stopping condition is reached.

### 10.3.5 Worked Example

Consider the following four observations with two numerical features:

| Observation | Feature 1 | Feature 2 |
|---|---:|---:|
| A | 1 | 1 |
| B | 2 | 1 |
| C | 8 | 8 |
| D | 9 | 8 |

Suppose $K=2$, and the initial centroids are selected as:

$$
\mu_1=(1,1)
$$

$$
\mu_2=(8,8)
$$

Using Euclidean distance, observations A and B are closer to the first centroid, while observations C and D are closer to the second centroid.

The resulting clusters are:

$$
C_1=\{A,B\}
$$

$$
C_2=\{C,D\}
$$

The updated centroids are calculated using the mean of the observations in each cluster.

For the first cluster:

$$
\mu_1=\left(\frac{1+2}{2},\frac{1+1}{2}\right)
=(1.5,1)
$$

For the second cluster:

$$
\mu_2=\left(\frac{8+9}{2},\frac{8+8}{2}\right)
=(8.5,8)
$$

The assignment and centroid-update steps are repeated until the algorithm converges.

### 10.3.6 Advantages of K-Means

- Simple to understand and implement.
- Computationally efficient for many numerical datasets.
- Works well when clusters are reasonably compact and separated.
- Can be applied to large datasets with suitable implementation.
- Cluster centroids provide a simple summary of each cluster.

### 10.3.7 Limitations of K-Means

- The number of clusters $K$ must be specified.
- Results can depend on the initial centroid positions.
- Different initializations may produce different results.
- It is sensitive to outliers because centroids are means.
- It is sensitive to feature scaling.
- It may perform poorly when clusters have irregular shapes or very different densities.
- Standard K-Means is designed for numerical data, not raw categorical variables.

---

## 10.4 Hierarchical Clustering

### 10.4.1 Introduction

Hierarchical clustering is an unsupervised learning method that creates a hierarchy of clusters.

Unlike K-Means, hierarchical clustering does not always require the number of clusters to be specified before the algorithm starts. The hierarchy can be examined and a suitable number of clusters can be selected later.

The result is commonly represented using a tree-like diagram called a dendrogram.

There are two main approaches:

1. Agglomerative hierarchical clustering.
2. Divisive hierarchical clustering.

### 10.4.2 Agglomerative Hierarchical Clustering

Agglomerative clustering follows a bottom-up approach.

Initially, each observation is treated as an individual cluster. The algorithm repeatedly combines the two closest clusters.

The general steps are:

1. Start with each observation as a separate cluster.
2. Calculate distances between clusters.
3. Identify the two closest clusters.
4. Merge them into a single cluster.
5. Recalculate distances between the new cluster and the remaining clusters.
6. Continue until all observations are combined into one cluster or the desired stopping condition is reached.

### 10.4.3 Divisive Hierarchical Clustering

Divisive clustering follows a top-down approach.

Initially, all observations belong to one cluster. The algorithm repeatedly divides clusters into smaller groups.

The general steps are:

1. Start with all observations in a single cluster.
2. Select a cluster for division.
3. Divide it into smaller clusters using a chosen splitting procedure.
4. Repeat the process until the required level of division is reached.

Agglomerative methods are more commonly used in introductory practical applications.

### 10.4.4 Dendrogram

A dendrogram is a tree-like diagram that represents the sequence of cluster combinations or divisions.

In agglomerative clustering:

- Each observation begins as a separate cluster.
- Branches join observations or groups that are merged.
- The height at which branches join represents the distance or dissimilarity at which the merge occurs, according to the selected linkage method.

A horizontal cut across the dendrogram can be used to obtain a chosen number of clusters.

The number of clusters depends on where the dendrogram is cut. A cut at a lower height generally produces more clusters, while a cut at a higher height generally produces fewer clusters.

### 10.4.5 Linkage Methods

When two clusters are being compared, a linkage method defines how the distance between those clusters is calculated.

Common linkage methods include:

**Single Linkage**

The distance between two clusters is the minimum distance between any pair of observations, one from each cluster.

$$
D(A,B)=\min_{x\in A,\ y\in B}d(x,y)
$$

Single linkage can join clusters through chains of nearby observations. This may produce elongated clusters.

**Complete Linkage**

The distance between two clusters is the maximum distance between any pair of observations, one from each cluster.

$$
D(A,B)=\max_{x\in A,\ y\in B}d(x,y)
$$

Complete linkage tends to produce relatively compact clusters.

**Average Linkage**

The distance between two clusters is the average of all pairwise distances between observations in the two clusters.

$$
D(A,B)=\frac{1}{|A||B|}\sum_{x\in A}\sum_{y\in B}d(x,y)
$$

**Ward's Method**

Ward's method merges clusters in a way that aims to minimize the increase in within-cluster variance or sum of squares at each step. It is commonly used with Euclidean distance.

### 10.4.6 Advantages of Hierarchical Clustering

- A dendrogram provides a visual representation of cluster relationships.
- The number of clusters does not always need to be specified at the beginning.
- Different linkage methods allow different definitions of cluster distance.
- It can reveal nested or hierarchical group structures.

### 10.4.7 Limitations of Hierarchical Clustering

- It can be computationally expensive for large datasets.
- Early merging or splitting decisions are generally not reversed.
- Results can change when the distance measure or linkage method changes.
- Outliers can affect the resulting hierarchy.
- Interpreting a dendrogram can become difficult when there are many observations.

---

## 10.5 K-Prototypes Clustering

### 10.5.1 Introduction

K-Means is designed for numerical data. However, practical datasets often contain both numerical and categorical variables.

For example, a customer dataset may contain:

- Age.
- Annual income.
- Outstanding balance.
- Occupation.
- Employment type.
- Region.

Age, income and outstanding balance are numerical variables. Occupation, employment type and region are categorical variables.

K-Prototypes is a clustering algorithm designed for datasets containing a mixture of numerical and categorical variables.

It combines ideas from K-Means and K-Modes:

- Numerical variables are handled using squared Euclidean distance.
- Categorical variables are handled using a matching-based dissimilarity measure.

### 10.5.2 Numerical Dissimilarity

For numerical variables, the squared Euclidean dissimilarity between observation \(X_i\) and prototype $Q_k$ is:

$$
d_{\text{num}}(X_i,Q_k)
=\sum_{j\in N}(x_{ij}-q_{kj})^2
$$

where $N$ is the set of numerical variables.

### 10.5.3 Categorical Dissimilarity

For categorical variables, a simple matching dissimilarity counts the number of categorical attributes that do not match.

$$
d_{\text{cat}}(X_i,Q_k)
=\sum_{j\in C}\delta(x_{ij},q_{kj})
$$

where:

$$
\delta(a,b)=
\begin{cases}
0, & a=b\\
1, & a\ne b
\end{cases}
$$

Here, $C$ is the set of categorical variables.

### 10.5.4 Combined Dissimilarity

K-Prototypes combines numerical and categorical dissimilarity:

$$
d(X_i,Q_k)=d_{\text{num}}(X_i,Q_k)+\gamma d_{\text{cat}}(X_i,Q_k)
$$

where $\gamma$ is a weighting parameter that controls the relative contribution of categorical dissimilarity.

The appropriate value of $\gamma$ is important. If the categorical contribution is too large or too small, it may dominate or have very little influence on the clustering result.

### 10.5.5 Prototype of a Cluster

A K-Prototypes cluster is represented by a prototype.

- For numerical variables, the prototype uses the mean of the observations in the cluster.
- For categorical variables, the prototype uses the most frequent category, also called the mode.

For example, a customer cluster may have the following prototype:

| Variable | Prototype value |
|---|---|
| Age | 35 |
| Annual income | 600,000 |
| Occupation | Salaried |
| Region | Urban |

The numerical values are cluster means, while the categorical values are the most frequent categories in that cluster.

### 10.5.6 General Steps in K-Prototypes

1. Select the number of clusters $K$.
2. Initialize $K$ prototypes.
3. Calculate the combined numerical and categorical dissimilarity between each observation and each prototype.
4. Assign each observation to the closest prototype.
5. Update numerical prototype values using means.
6. Update categorical prototype values using modes.
7. Repeat assignment and update steps until the algorithm converges or reaches a stopping condition.

### 10.5.7 Advantages of K-Prototypes

- Designed for mixed numerical and categorical data.
- Combines numerical and categorical information in one clustering process.
- Produces interpretable prototypes.
- Can be useful for customer and product segmentation.

### 10.5.8 Limitations of K-Prototypes

- The number of clusters $K$ must be specified.
- Results depend on initialization.
- The weighting parameter $\gamma$ affects the result.
- Categorical variables are treated using matching dissimilarity, which may not represent all real-world relationships.
- Data preparation and interpretation remain important.

---

## 10.6 DBSCAN: Density-Based Spatial Clustering of Applications with Noise

### 10.6.1 Introduction

DBSCAN stands for Density-Based Spatial Clustering of Applications with Noise.

It is a density-based clustering algorithm. It identifies clusters as areas in which observations are densely located and separates them from areas with fewer observations.

Unlike K-Means, DBSCAN does not require the number of clusters to be specified in advance. It can also identify observations that do not belong to any cluster. Such observations are labelled as noise or outliers by the algorithm.

DBSCAN can identify clusters with irregular shapes, provided the density structure is suitable for the algorithm.

### 10.6.2 Main Parameters

DBSCAN uses two important parameters:

**Epsilon $\varepsilon$**

Epsilon defines the radius of the neighbourhood around an observation.

Two observations are neighbours if their distance is less than or equal to $\varepsilon$.

**MinPts**

MinPts is the minimum number of observations required within the $\varepsilon$-neighbourhood for an observation to be considered a core point. The observation itself is included in its neighbourhood count in the usual DBSCAN definition.

### 10.6.3 Types of Points

DBSCAN classifies observations into three types.

**Core Point**

A core point has at least MinPts observations, including itself, within its $\varepsilon$ -neighbourhood.

**Border Point**

A border point has fewer than MinPts observations in its own $\varepsilon$ -neighbourhood but lies within the neighbourhood of a core point.

**Noise Point**

A noise point is neither a core point nor a border point. It is not density-reachable from a core point under the DBSCAN procedure.

### 10.6.4 General Working of DBSCAN

1. Select an observation that has not yet been visited.
2. Find all observations within its $\varepsilon$ -neighbourhood.
3. If the neighbourhood contains fewer than MinPts observations, mark the observation as a potential noise point.
4. If the neighbourhood contains at least MinPts observations, start a new cluster.
5. Expand the cluster by examining the neighbours of core points.
6. Continue until the cluster cannot be expanded further.
7. Repeat the process for the remaining unvisited observations.

An observation initially marked as noise may later become a border point if it is found to be within the neighbourhood of a core point.

### 10.6.5 Choosing Epsilon and MinPts

The quality of DBSCAN results depends strongly on the choice of $\varepsilon$  and MinPts.

- If $\varepsilon$  is too small, many observations may be classified as noise.
- If $\varepsilon$  is too large, separate groups may be combined into one cluster.
- If MinPts is too small, sparse regions may be identified as clusters.
- If MinPts is too large, smaller or less dense clusters may be missed.

A k-distance plot can help identify a possible value of $\varepsilon$ . It is created by calculating the distance to the $k$-th nearest neighbour for each observation and sorting those distances. A noticeable change in the curve may provide a useful candidate value. It is a diagnostic guide, not a guarantee of the best parameter.

Feature scaling is important when distance calculations involve variables measured on different scales.

### 10.6.6 Advantages of DBSCAN

- The number of clusters does not need to be specified in advance.
- It can identify noise and outliers.
- It can discover clusters with irregular shapes.
- It does not rely on cluster centroids.

### 10.6.7 Limitations of DBSCAN

- Selecting suitable values of $\varepsilon$  and MinPts can be difficult.
- It may struggle when clusters have very different densities.
- Results are sensitive to feature scaling and distance choice.
- In high-dimensional data, distance measures may become less informative.
- It may classify many observations as noise when parameters are unsuitable.

---

## 10.7 Comparison of Clustering Algorithms

The four algorithms discussed in this chapter use different approaches to form clusters.

| Feature | K-Means | Hierarchical | K-Prototypes | DBSCAN |
|---|---|---|---|---|
| Main approach | Centroid-based | Hierarchy-based | Prototype-based | Density-based |
| Data type | Numerical | Depends on distance measure | Mixed numerical and categorical | Usually numerical or suitable distance-based data |
| Number of clusters specified in advance | Yes | Not necessarily | Yes | No |
| Main representation | Centroid | Dendrogram | Prototype | Dense regions |
| Handles noise explicitly | No | No dedicated noise label | No dedicated noise label | Yes |
| Cluster shape | Best for compact, roughly spherical groups | Depends on distance and linkage | Best suited to groups represented by prototypes | Can identify irregular shapes |
| Important choices | K, initialization, scaling | Distance, linkage, cut level | K, initialization, gamma | Epsilon, MinPts, distance |

### 10.7.1 Selecting an Appropriate Algorithm

The choice of clustering algorithm depends on the structure of the dataset and the purpose of the analysis.

- Use **K-Means** when the data is numerical and the objective is to form a specified number of reasonably compact groups.
- Use **Hierarchical clustering** when the relationships among observations and the hierarchy of groups are important.
- Use **K-Prototypes** when the dataset contains both numerical and categorical variables.
- Use **DBSCAN** when the objective is to identify dense regions, potentially irregular clusters and noise observations.

No single algorithm is best for every dataset. It is often useful to compare more than one method and examine whether the resulting groups are stable and meaningful.

---

## 10.8 Introduction to Dimensionality Reduction

### 10.8.1 Meaning

Dimensionality reduction is the process of representing a dataset using fewer variables or dimensions while retaining as much relevant information as possible.

For example, a dataset may contain 20 numerical variables describing customers. It may be possible to represent much of the variation in these variables using a smaller number of derived dimensions.

Dimensionality reduction can make data easier to visualize, reduce computational requirements and help address redundancy among variables.

### 10.8.2 Why Dimensionality Reduction is Useful

- It can simplify datasets with many variables.
- It can support visualization in two or three dimensions.
- It can reduce redundancy caused by highly correlated variables.
- It may improve the efficiency of some machine learning workflows.
- It can help explore complex datasets.

### 10.8.3 Principal Component Analysis

Principal Component Analysis (PCA) is a commonly used dimensionality reduction technique.

PCA transforms the original variables into a new set of variables called principal components.

The first principal component captures the largest possible amount of variance in the data among all unit-length linear combinations of the original variables. The second principal component captures the largest possible amount of the remaining variance subject to being orthogonal to the first, and the process continues.

PCA is often used to reduce high-dimensional numerical data to two or three dimensions for visualization.

PCA is not itself a clustering algorithm. It can be used before clustering or to visualize data after clustering. Scaling is often important before applying PCA when variables are measured on different scales.

---

## 10.9 Python Practical: Clustering Customer Data

This section demonstrates basic clustering using a small synthetic customer dataset. The dataset contains annual income and annual spending score. The values are illustrative and do not represent real customers.

### 10.9.1 Import Libraries

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

from sklearn.preprocessing import StandardScaler
from sklearn.cluster import KMeans, AgglomerativeClustering, DBSCAN
from sklearn.metrics import silhouette_score
```

### 10.9.2 Create a Sample Dataset

```python
data = {
    "Annual_Income": [
        20, 22, 25, 28, 30,
        45, 48, 50, 52, 55,
        70, 72, 75, 78, 80,
        90, 92, 95, 98, 100
    ],
    "Spending_Score": [
        20, 25, 22, 28, 30,
        45, 50, 48, 52, 55,
        70, 75, 72, 78, 80,
        35, 30, 38, 32, 40
    ]
}

df = pd.DataFrame(data)

print(df.head())
```

### 10.9.3 Visualize the Original Data

```python
plt.figure(figsize=(8, 5))

plt.scatter(
    df["Annual_Income"],
    df["Spending_Score"]
)

plt.xlabel("Annual Income (illustrative units)")
plt.ylabel("Spending Score")
plt.title("Customer Data Before Clustering")
plt.grid(True)
plt.show()
```

### 10.9.4 Standardize the Features

```python
scaler = StandardScaler()

X_scaled = scaler.fit_transform(df)

print(X_scaled[:5])
```

Standardization is applied because the clustering algorithms use distances and the input variables may have different ranges.

### 10.9.5 Apply K-Means

```python
kmeans = KMeans(
    n_clusters=4,
    random_state=42,
    n_init=10
)

df["KMeans_Cluster"] = kmeans.fit_predict(X_scaled)

print(df)
```

The value of `n_clusters=4` specifies that four clusters should be formed.

### 10.9.6 Visualize K-Means Clusters

```python
plt.figure(figsize=(8, 5))

plt.scatter(
    df["Annual_Income"],
    df["Spending_Score"],
    c=df["KMeans_Cluster"],
    s=60
)

plt.xlabel("Annual Income (illustrative units)")
plt.ylabel("Spending Score")
plt.title("K-Means Customer Clusters")
plt.grid(True)
plt.show()
```

### 10.9.7 Elbow Method

```python
wcss = []

for k in range(1, 11):
    model = KMeans(
        n_clusters=k,
        random_state=42,
        n_init=10
    )

    model.fit(X_scaled)
    wcss.append(model.inertia_)

plt.figure(figsize=(8, 5))

plt.plot(
    range(1, 11),
    wcss,
    marker="o"
)

plt.xlabel("Number of Clusters (K)")
plt.ylabel("WCSS")
plt.title("Elbow Method")
plt.grid(True)
plt.show()
```

The plot can be examined for a possible elbow point. The choice should not be based only on the graph; cluster interpretation and the purpose of the analysis should also be considered.

### 10.9.8 Silhouette Score

The silhouette score is one measure used to evaluate clustering quality when the data has at least two clusters and not every observation is assigned to its own cluster.

For an observation \(i\):

- \(a(i)\) is the average distance from \(i\) to other observations in the same cluster.
- \(b(i)\) is the smallest average distance from \(i\) to observations in another cluster, calculated over the other clusters.

The silhouette value is:

\[
s(i)=\frac{b(i)-a(i)}{\max(a(i),b(i))}
\]

The score generally lies between -1 and 1.

- A value close to 1 indicates that the observation is well matched to its own cluster and separated from other clusters.
- A value close to 0 indicates that the observation is near a cluster boundary.
- A negative value may indicate that the observation is closer, on average, to another cluster.

Example:

```python
labels = df["KMeans_Cluster"]

score = silhouette_score(X_scaled, labels)

print("Silhouette Score:", score)
```

The silhouette score should be interpreted alongside visual inspection and domain knowledge. It does not establish that clusters are useful for a particular business or scientific purpose.

### 10.9.9 Apply Hierarchical Clustering

```python
hierarchical = AgglomerativeClustering(
    n_clusters=4,
    linkage="ward"
)

df["Hierarchical_Cluster"] = hierarchical.fit_predict(X_scaled)

print(df[[
    "Annual_Income",
    "Spending_Score",
    "Hierarchical_Cluster"
]])
```

### 10.9.10 Visualize Hierarchical Clusters

```python
plt.figure(figsize=(8, 5))

plt.scatter(
    df["Annual_Income"],
    df["Spending_Score"],
    c=df["Hierarchical_Cluster"],
    s=60
)

plt.xlabel("Annual Income (illustrative units)")
plt.ylabel("Spending Score")
plt.title("Hierarchical Clustering")
plt.grid(True)
plt.show()
```

### 10.9.11 Apply DBSCAN

```python
dbscan = DBSCAN(
    eps=0.7,
    min_samples=3
)

df["DBSCAN_Cluster"] = dbscan.fit_predict(X_scaled)

print(df[[
    "Annual_Income",
    "Spending_Score",
    "DBSCAN_Cluster"
]])
```

In the DBSCAN output, a label of `-1` represents an observation identified as noise.

The values of `eps` and `min_samples` used here are illustrative. They should be examined and adjusted for the dataset being analysed.

### 10.9.12 Visualize DBSCAN Results

```python
plt.figure(figsize=(8, 5))

plt.scatter(
    df["Annual_Income"],
    df["Spending_Score"],
    c=df["DBSCAN_Cluster"],
    s=60
)

plt.xlabel("Annual Income (illustrative units)")
plt.ylabel("Spending Score")
plt.title("DBSCAN Clustering")
plt.grid(True)
plt.show()
```

### 10.9.13 Practical Observations

After running the practical, students should examine:

1. How the K-Means clusters differ from the hierarchical clusters.
2. How changing \(K\) affects the K-Means result.
3. How the Elbow plot helps in selecting a possible value of \(K\).
4. How DBSCAN identifies noise observations.
5. How changing `eps` and `min_samples` changes DBSCAN results.
6. Why feature scaling is important.
7. Whether the clusters have a meaningful interpretation.

The algorithms may produce different groupings because they use different definitions of a cluster. Differences do not automatically mean that one algorithm is incorrect.

---

## 10.10 Applications of Clustering

### 10.10.1 Banking and Financial Services

Clustering can be used to explore customer groups based on:

- Account balances.
- Transaction frequency.
- Product holdings.
- Loan characteristics.
- Repayment behaviour.
- Digital banking usage.

For example, customers may be grouped according to their transaction activity and product usage. These groups can support customer service planning and product analysis.

Credit risk teams may also explore groups with similar repayment patterns. However, a cluster should not be treated as a validated risk grade or used as a substitute for a properly developed and validated credit risk model.

### 10.10.2 Retail and Marketing

Retail businesses can group customers according to:

- Purchase frequency.
- Average spending.
- Product preferences.
- Recency of purchase.
- Response to promotional campaigns.

The resulting groups can help businesses understand customer behaviour and plan marketing activities.

### 10.10.3 Healthcare

Clustering can be used to explore groups of patients with similar measured characteristics, clinical observations or patterns of healthcare usage.

The resulting groups may support exploratory analysis, but they should not be treated as medical diagnoses.

### 10.10.4 Manufacturing and Semiconductor Applications

Clustering can help explore patterns in manufacturing and semiconductor process data.

Examples include:

- Grouping production batches with similar process measurements.
- Identifying recurring patterns in sensor readings.
- Exploring similarities in electrical characteristics of devices.
- Identifying unusual observations for further investigation.

Clustering can support process exploration and quality analysis, but technical conclusions require validation using process knowledge and appropriate measurements.

---

## 10.11 General Limitations and Good Practices

Before applying clustering, the analyst should:

1. Understand the objective of the analysis.
2. Examine the variables and their measurement scales.
3. Handle missing values and invalid observations appropriately.
4. Examine outliers.
5. Decide whether numerical, categorical or mixed-data methods are required.
6. Scale numerical variables where appropriate.
7. Select a suitable distance or dissimilarity measure.
8. Compare more than one clustering solution when useful.
9. Evaluate cluster quality using suitable measures and visual inspection.
10. Interpret the resulting clusters using domain knowledge.

Clustering is an exploratory technique. It identifies structure according to the variables, distance measure and algorithm used. It does not automatically establish that the discovered groups are natural, permanent or useful categories.

---

## 10.12 Chapter Summary

- Unsupervised learning identifies patterns in data without a predefined target variable.
- Clustering divides observations into groups based on similarity or distance.
- Distance measures such as Euclidean and Manhattan distance are used to compare numerical observations.
- Feature scaling is important when variables have different measurement scales.
- K-Means forms a predefined number of clusters using centroids and minimizes within-cluster sum of squares.
- The Elbow method is one approach for selecting a possible value of \(K\).
- Business requirements may also determine a predefined number of groups, but the resulting clusters must be interpreted and validated before assigning business labels.
- Hierarchical clustering creates a hierarchy of groups and is commonly visualized using a dendrogram.
- Linkage methods define how distances between clusters are calculated.
- K-Prototypes is designed for mixed numerical and categorical data.
- DBSCAN identifies dense regions and can label observations that do not belong to a cluster as noise.
- Dimensionality reduction represents data using fewer dimensions. PCA is a commonly used technique.
- The choice of clustering algorithm depends on the dataset, the structure of the data and the purpose of the analysis.
- Clustering results require interpretation and validation.

---

## 10.13 Review Questions

### A. Multiple-Choice Questions

1. Which type of learning is generally used when the dataset does not contain a target variable?

   a) Supervised learning  
   b) Unsupervised learning  
   c) Reinforcement learning  
   d) Rule-based learning

2. What is the main purpose of clustering?

   a) To predict a continuous target  
   b) To classify observations using known labels  
   c) To group similar observations  
   d) To calculate correlation

3. In K-Means, what does \(K\) represent?

   a) Number of variables  
   b) Number of observations  
   c) Number of clusters  
   d) Number of iterations

4. Which quantity does the K-Means algorithm attempt to minimize?

   a) Total number of observations  
   b) Within-cluster sum of squares  
   c) Number of variables  
   d) Classification error

5. Which method can help identify a possible value of \(K\) in K-Means?

   a) Elbow method  
   b) Confusion matrix  
   c) ROC curve  
   d) Linear regression

6. What is the tree-like diagram used in hierarchical clustering called?

   a) Histogram  
   b) Dendrogram  
   c) Scatter matrix  
   d) Box plot

7. Which clustering algorithm is designed for mixed numerical and categorical data?

   a) K-Means  
   b) DBSCAN  
   c) K-Prototypes  
   d) Linear regression

8. Which algorithm uses the parameters epsilon and MinPts?

   a) K-Means  
   b) Hierarchical clustering  
   c) K-Prototypes  
   d) DBSCAN

9. In DBSCAN, what does a label of -1 commonly represent in scikit-learn?

   a) The first cluster  
   b) A core point  
   c) Noise  
   d) The centroid

10. Which technique is commonly used for dimensionality reduction?

    a) PCA  
    b) K-Means  
    c) DBSCAN  
    d) Logistic regression

### B. Short-Answer Questions

1. Define unsupervised learning with an example.
2. Differentiate between labelled and unlabelled data.
3. What is clustering?
4. Explain the importance of distance measures in clustering.
5. Define Euclidean distance and Manhattan distance.
6. Why is feature scaling important in K-Means?
7. Explain the role of a centroid in K-Means.
8. Describe the Elbow method.
9. Explain how business requirements can determine the value of \(K\).
10. What is a dendrogram?
11. Differentiate between agglomerative and divisive hierarchical clustering.
12. Explain single linkage and complete linkage.
13. Why is K-Prototypes suitable for mixed-data clustering?
14. Define epsilon and MinPts in DBSCAN.
15. Differentiate between core points, border points and noise points.
16. What is dimensionality reduction?
17. Explain the basic idea of PCA.

### C. Long-Answer Questions

1. Explain the concept, applications and limitations of unsupervised learning.
2. Describe the K-Means algorithm with its objective function and steps.
3. Explain the Elbow method and discuss data-driven and business-driven approaches to selecting \(K\).
4. Explain hierarchical clustering with agglomerative and divisive approaches, dendrograms and linkage methods.
5. Explain K-Prototypes clustering, including numerical and categorical dissimilarity.
6. Describe the DBSCAN algorithm and explain its parameters and types of points.
7. Compare K-Means, hierarchical clustering, K-Prototypes and DBSCAN.
8. Explain dimensionality reduction and introduce PCA.

### D. Programming Exercises

1. Create a dataset containing two numerical variables and apply K-Means clustering.
2. Plot the observations before and after clustering.
3. Apply the Elbow method for values of \(K\) from 1 to 10.
4. Calculate the silhouette score for a K-Means clustering solution.
5. Apply agglomerative hierarchical clustering to a numerical dataset.
6. Apply DBSCAN and identify observations labelled as noise.
7. Change the values of `eps` and `min_samples` and compare the DBSCAN results.
8. Create a dataset containing numerical and categorical variables. Apply a K-Prototypes implementation using an appropriate Python package.
9. Apply PCA to a dataset and visualize the first two principal components.
10. Write a short comparison of the clusters obtained using K-Means, hierarchical clustering and DBSCAN.

---

## 10.14 Practical Assignment

**Title: Customer Segmentation Using Clustering**

### Objective

To apply unsupervised learning techniques to a customer dataset and interpret the resulting clusters.

### Instructions

1. Obtain or create a dataset containing at least two numerical customer variables, such as annual income and spending score.
2. Inspect the dataset and identify missing or invalid values.
3. Standardize the numerical variables.
4. Apply K-Means clustering for at least three different values of \(K\).
5. Plot the Elbow curve.
6. Select a suitable value of \(K\) and justify the choice.
7. Apply hierarchical clustering and compare the results.
8. Apply DBSCAN and identify noise observations.
9. Compare the clusters produced by the three algorithms.
10. Write a brief interpretation of the clusters and explain the limitations of the analysis.

### Submission Requirements

- Python source code.
- Dataset used.
- Elbow plot.
- Cluster visualizations.
- Comparison of the algorithms.
- Short written interpretation and conclusion.

**Important:** Cluster labels are algorithm-generated identifiers. A cluster labelled 0 is not inherently better, worse, higher-risk or lower-risk than a cluster labelled 1. Interpret clusters using their actual characteristics and relevant domain knowledge.
