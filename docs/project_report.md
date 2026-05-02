# Project Report

## Clustering of Socioeconomic Profiles

**Author:** Rodrigo Pinto Aguilera

---

## 1. Introduction

The main goal of this project is to apply clustering techniques on a socioeconomic dataset to identify patterns and group individuals based on the available features. This kind of work can be useful for decision-making in fields such as labor economics or social research, since detecting different population groups gives a clearer picture of the underlying structure of the data.

The dataset (`data-odd.csv`) contains both categorical and numerical variables. The categorical ones include marital status (`MaritalStatus`), family relationship type (`Relationship`), gender (`Gender`) and education level (`Education`). The numerical ones are age (`Age`), education level in numeric format (`EducationNum`), capital gains (`CapitalGain`) and number of hours worked per week (`HoursPerWeek`). Because the variables live on very different scales and have different representations, the data needs to be properly prepared before being fed into algorithms that are sensitive to scale and to variable encoding.

---

## 2. Data preprocessing

Preprocessing started with an initial exploration and cleaning of the data. The dimensions and presence of missing values were inspected first, in order to decide whether imputation or removal would be needed depending on whether the missingness was MCAR, MAR or MNAR. This turned out not to be necessary because no null values were found.

Duplicates were then removed to avoid biasing the distributions, and the `Education` variable was dropped because it is redundant with `EducationNum`. Keeping both would have given educational information disproportionate weight in the analysis.

A study of the variables was then carried out using histograms, box plots and density plots. This study made it possible to spot outliers and strongly skewed distributions, especially in the `CapitalGain` variable, and informed the choice of the most suitable scaling strategy in each case.

Regarding variable transformation, the categorical variables were encoded using **One-Hot Encoding**, distinguishing nominal from binary variables. One-hot encoding was chosen because there is no natural order in these variables, and using an ordinal encoder would have introduced an artificial relationship among them. The `drop="first"` variant was used to avoid multicollinearity between the dummy variables and to make the result easier to interpret.

The numerical variables were scaled using different strategies depending on their characteristics:

- **Age, EducationNum and HoursPerWeek** were scaled with `RobustScaler`. Because it relies on the median and the interquartile range, this scaler is robust to the outliers present in those variables.
- **CapitalGain** was normalized with `MinMaxScaler`, transforming its values into the [0, 1] range. At first sight `RobustScaler` would have looked like the better fit because of the many outliers, but it could not be used: the interquartile range of `CapitalGain` was zero, which makes `RobustScaler` fail. `MinMaxScaler` was the practical alternative.

Finally, an **L1 Normalizer** was applied to the one-hot columns to reduce their variance so that they wouldn't dominate over the numerical variables. The L1 norm rescales each sample so that the sum of the absolute values of its components equals one.

---

## 3. Methods

### 3.1. K-Means

K-Means was the first clustering algorithm applied. It minimizes inertia and, although it assumes roughly convex and similarly sized groups, it provides a solid baseline for comparing different values of `k`.

To pick `k`, the **elbow method** was explored over the range `k ∈ [3, 14]`. The algorithm was fitted with `KMeans(n_clusters=k, random_state=9, n_init=40)` — `random_state` for reproducibility and `n_init=40` to mitigate local minima — and the inertia was recorded for each `k`. Inertia decreases monotonically as `k` grows, but the goal is to spot where the marginal gain starts to flatten out. The curve shows a soft change of slope around `k ∈ [4, 6]`, beyond which each new cluster contributes progressively smaller reductions.

The **Silhouette score** was also computed for each fit. It rises from `k = 3` up to a peak at `k = 5`, and then slowly decreases.

Combining both pieces of evidence, **`k = 5` was adopted as a compromise between fit and simplicity**: it captures the elbow on the inertia curve without hyper-segmenting the data and yields a Silhouette of about 0.22.

After fitting with `k = 5`, the labels were stored and cluster sizes were inspected. This step is important to make sure that an apparently good global metric is not hiding residual or extraordinarily small clusters.

A Silhouette plot was then generated, showing individual coefficients sorted by cluster against the global mean. With `k = 5`, the bands have moderate widths and a small number of coefficients close to zero or negative, which suggests that some structure exists but it is weak (global Silhouette ~0.22). This points to overlap between some of the groups.

To make interpretation easier, **PCA with `n_components=2`** was applied. Projecting the observations colored by their cluster label helps spot dense regions, overlap and potential linear boundaries or gradients. The PCA confirms that there is some structure but with noticeable overlap between clusters, which matches the moderate Silhouette score.

### 3.2. Hierarchical Clustering

Next, an **agglomerative hierarchical clustering** was applied with Ward linkage and Euclidean metric. Ward linkage tends to produce compact and balanced clusters by minimizing within-cluster variance at each merge, which in this case yields a more interpretable structure than other linkage methods.

The dendrogram shows how small subgroups are formed first and then progressively merged into larger and homogeneous subsets, finally collapsing into three large clusters. This suggests that the population shares similarities at multiple levels and that there is a real underlying hierarchy.

The maximum Silhouette score is reached at `k = 3` with an approximate value of 0.24. This choice is also visually backed by the dendrogram, where the population can be seen merging into three groups. Although this is a moderate value, it is higher than the ones obtained at larger `k`.

The PCA projection in two components shows three distinguishable groups: a larger central cluster, another group separated at one extreme of the principal components, and an intermediate group with some overlap. There is heterogeneity in the population, although the overlap is also visible.

### 3.3. DBSCAN

For DBSCAN, several combinations of `eps` and `min_samples` were tried:

- With `eps > 1`, DBSCAN merges almost everything into a single cluster and tags the rest as noise.
- With `eps ≈ 0.6`, `min_samples` becomes more relevant: high values still collapse into one cluster plus noise, but lowering it from 200 to around 50 reveals one big cluster of about 8000 samples and a few smaller ones of around 500.
- With `eps ≈ 0.25`, many small clusters appear and the noise becomes extremely high (around 8000 samples).

The final choice was **`eps = 0.5` and `min_samples = 50`**, which splits the data into three clusters — a large cluster of around 7000 samples and two smaller ones near 500 — plus around 4500 noise points. The Silhouette score for these parameters is **−0.079**, indicating poor cohesion and separation.

The conclusion is that **DBSCAN is not well suited to this data**, most likely because the clusters do not have a well-defined density.

### 3.4. Gaussian Mixture Models

A `GridSearchCV` was used to select the number of components and the type of covariance, scoring with **BIC**. The best BIC was obtained for **8 components and `covariance_type="full"`**. The resulting Silhouette score is around **−0.02**, indicating that the model does not separate the clusters cleanly. The PCA projection confirms this: the components heavily overlap.

---

## 4. Results

The chosen final model was **K-Means with `k = 5`**. K-Means was preferred over Hierarchical Clustering because, although Hierarchical produced three well-defined groups, one of them concentrated **67.64%** of all samples, which limits its usefulness for differentiating socioeconomic profiles. K-Means provides a more granular and informative segmentation.

The five resulting profiles are:

### Cluster 1 — Upper-middle professional class

People around **40 years old** on average, with **very high education** and an average **CapitalGain of €3,572**, which places them among the highest earners. They work an average of **43 hours per week**. Men make up about **63%** of this cluster, in line with the original dataset's gender distribution. `Married-civ-spouse` dominates the marital status, suggesting stable family units. This cluster represents the **upper-middle professional class**, with economic and family stability and high education.

### Cluster 2 — Middle working class

Average age of **38 years**, intermediate education and **CapitalGain of €1,074**, with **41-hour** weeks. The gender balance mirrors the dataset overall. Marital status is split between three main groups (divorced, married and never-married), which doesn't add a lot of distinguishing information. Socioeconomically, this is the **middle working class**, with stable income and an intermediate position. It is also the **largest cluster** (around 5,000 samples), reflecting the most common profile in the dataset.

### Cluster 3 — Lower working class

Average age of **42 years**, low education and **CapitalGain of €361**. They work **39 hours per week** and are mostly men (around **70%**). In family relationships, `Husband` and `Not-in-family` stand out, and most are married. These traits point to lower-skill jobs and more vulnerable socioeconomic conditions. They represent the **lower working class**, with fewer educational opportunities and less capital accumulation.

### Cluster 4 — Young / emerging segment

Younger people with **medium education**, a **CapitalGain of €345** and **part-time** schedules of **20 hours per week**. There is a high proportion of single people, with women being the majority, and most relationships are `Not-in-family` or `Unmarried`. This cluster captures a group **in economic transition** — likely students or young people looking for stable employment. From an economic perspective, they belong to an **emerging or precarious segment** but with significant future potential.

### Cluster 5 — High-effort earners

Middle-aged people (**38 years** on average) with **medium-high education** and a high **CapitalGain of €2,330**. Men dominate, and they are characterized by an **extremely high working load — 65 hours per week** on average. The social profile is dominated by `Husband` and `Married-civ-spouse`, suggesting individuals supporting their families economically. They represent the **most productive and demanding** segment of the dataset.

---

## 5. Conclusion

This project provided the opportunity to apply different clustering techniques on a real socioeconomic dataset. The full process — cleaning, transforming and scaling the data, comparing several models, and analyzing the resulting groups — gave a comprehensive view of unsupervised learning in practice.

From a data-scientist perspective, the project was particularly enriching. It involved hands-on experimentation with different techniques and required making methodological decisions at every step. One clear takeaway is that **preprocessing really does take around 80%** of the total time, and that doing it well is far from trivial.

The final selection of **K-Means with `k = 5`** uncovered five distinct socioeconomic profiles: upper-middle class, middle class, lower class, young/emerging individuals, and high-effort earners. These results reflect plausible real-world divisions and could feed into research or labor-market analysis.

Possible improvements for future iterations include exploring other clustering techniques such as **Spectral Clustering** or **Affinity Propagation**, and finding a better scaling strategy for the `CapitalGain` variable, whose extremely skewed distribution and zero IQR were the main difficulty during preprocessing.
