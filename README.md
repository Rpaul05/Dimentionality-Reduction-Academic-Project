# 🎓 Uncovering Academic Profiles via Dimensionality Reduction

An unsupervised machine learning project that uses dimensionality reduction techniques to uncover meaningful academic profiles among students based on their subject-wise grades.

The project analyzes **100 students across eight academic subjects** and applies three dimensionality reduction techniques:

- **Principal Component Analysis (PCA)**
- **t-Distributed Stochastic Neighbor Embedding (t-SNE)**
- **Uniform Manifold Approximation and Projection (UMAP)**

Instead of relying on a simple average of all subject grades, the project examines how students perform across different academic areas and identifies patterns that reveal their strengths, weaknesses, and subject preferences.

By transforming eight-dimensional grade data into two- and three-dimensional representations, the project aims to make complex academic patterns easier to understand and interpret.

The analysis identifies three broad student profiles and explores how dimensionality reduction can support more targeted academic mentoring and educational planning.

---

## 🎯 Problem Statement

Academic performance is often summarized using a total score or an average percentage.

However, a single average can hide important differences between students.

For example:

- Two students may have the same overall average but very different subject-wise strengths.
- A student may perform exceptionally well in humanities but struggle with STEM subjects.
- Another student may demonstrate balanced performance across all subjects.
- Some students may need academic support across multiple areas.

When each student is represented by eight separate subject grades, identifying these patterns becomes difficult through simple tabular analysis.

This project addresses the problem using dimensionality reduction.

The objective is to transform the original eight-dimensional academic data into two- or three-dimensional representations while preserving meaningful information about student performance.

### Questions Addressed

1. Can eight subject grades be represented using fewer dimensions?
2. How much information is retained after dimensionality reduction?
3. What do the principal components represent?
4. Can students be grouped into recognizable academic profiles?
5. Are there students who specialize in STEM subjects?
6. How do STEM and humanities performances differ?
7. How consistently do PCA, t-SNE, and UMAP represent student relationships?
8. Can the discovered profiles support more targeted academic interventions?

---

## 📊 Dataset Overview

The project uses a student grades dataset containing **100 students**, with each student represented by grades across eight academic subjects.

These subject-wise grades form the original feature space used for dimensionality reduction.

### Dataset Information

| Property | Details |
|---|---|
| Dataset | Student Grades Dataset |
| Original File | `data/student_grades.csv` |
| Number of Students | 100 |
| Number of Features | 8 |
| Feature Type | Numerical academic grades |
| Learning Type | Unsupervised Learning |
| Problem Type | Dimensionality Reduction and Student Profiling |
| Algorithms | PCA, t-SNE, UMAP |
| Generated Files | `data/processed/` |

### Why Dimensionality Reduction?

A dataset with eight features represents each student as a point in an eight-dimensional space.

It is difficult to visualize and interpret relationships between students directly in this space.

Dimensionality reduction transforms the original features into a smaller number of dimensions.

This provides several benefits:

- Makes complex data easier to visualize.
- Helps identify relationships between observations.
- Reduces redundant information.
- Reveals major patterns in academic performance.
- Supports the identification of student profiles.
- Makes high-dimensional datasets easier to interpret.

The objective is not simply to reduce the number of columns, but to preserve meaningful patterns while making the data more understandable.

---

## 📈 Summary of Findings

The analysis reveals meaningful academic patterns among the 100 students.

### 1. Three Dimensions Retain 96% of the Information

PCA shows that three principal components retain approximately **96% of the information** represented by the original eight subject grades.

The three components provide an interpretable representation of student performance.

| Principal Component | Variance Explained | Interpretation |
|---|---:|---|
| PC1 | 66% | Overall academic level |
| PC2 | 22% | Band and PE performance, largely unrelated to academic grades |
| PC3 | 7% | STEM versus humanities orientation |
| **Total** | **95% (approximately 96%)** | |

The reported percentages are rounded.

### 2. Three Academic Profiles Emerge

The analysis identifies three broad student profiles.

| Student Profile | Number of Students | Description |
|---|---:|---|
| All-Round High Performers | 9 | Students with consistently strong overall academic performance |
| Humanities-Leaning | 45 | Students whose performance is relatively stronger in humanities than in STEM |
| Broad Academic Support Needed | 46 | Students who may benefit from wider academic support |
| **Total** | **100** | |

These profiles provide a more informative view of student performance than a single overall average.

### 3. STEM Specialists Are Rare

The comparison between STEM and humanities performance reveals a strong imbalance.

- 59 students perform at least 10 points better in humanities.
- Only 3 students perform at least 10 points better in STEM.

This indicates that humanities-oriented performance patterns are considerably more common in the dataset.

No distinct STEM-specialist profile emerges from the analysis.

### 4. PCA Is the Most Suitable Primary Method

PCA provides the most useful representation for this dataset because:

- The academic structure is largely linear.
- Its principal components can be interpreted.
- It retains approximately 96% of the information using three dimensions.
- Its representation can be checked on held-out students.

t-SNE and UMAP provide complementary visualizations and confirm that high-performing students form a distinguishable group.

### 5. Dimensionality Reduction Supports Academic Planning

The discovered profiles suggest that students may benefit from different types of academic support.

Rather than applying the same intervention to every student, educational support can be aligned with the patterns observed in their subject-wise performance.

---

## 🧠 Understanding the Dimensionality Reduction Techniques

The project compares three dimensionality reduction algorithms with different mathematical approaches.

### 1. Principal Component Analysis (PCA)

Principal Component Analysis is a linear dimensionality reduction technique that transforms correlated input features into a smaller set of new, uncorrelated variables called principal components.

Each principal component represents a direction in the original feature space.

PCA selects these directions based on the amount of variance they explain.

#### How PCA Works

1. Start with the original student-grade dataset.
2. Prepare the numerical features.
3. Center the features and apply scaling where appropriate.
4. Calculate the covariance structure of the data.
5. Determine the principal directions using eigenvectors and eigenvalues, or an equivalent singular value decomposition.
6. Rank the components according to the variance they explain.
7. Select the required number of principal components.
8. Transform the original student data into the reduced-dimensional space.

#### Important Concepts

**Principal Components**

Principal components are new variables created as linear combinations of the original features.

They represent directions along which the data varies.

**Explained Variance**

Explained variance measures how much of the original data's variation is represented by a particular principal component.

**Cumulative Explained Variance**

Cumulative explained variance is the total proportion of variance explained by the selected components.

For this project, the first three components retain approximately 96% of the original information.

#### Mathematical Representation

The PCA transformation can be represented as:

\[
Z = XW
\]

Where:

- \(X\) = Original feature matrix after appropriate preprocessing.
- \(W\) = Matrix containing the selected principal component directions.
- \(Z\) = Reduced-dimensional representation.

The first principal component captures the largest possible variance.

The second captures the largest remaining variance while being orthogonal to the first, and subsequent components follow the same principle.

#### Interpretation in This Project

**PC1 – Overall Academic Level (66%)**

The first principal component captures the largest portion of variation in the student grades.

It represents the overall academic performance dimension.

**PC2 – Band and PE (22%)**

The second component is primarily associated with band and physical education performance.

These subjects show a pattern that is largely unrelated to the other academic grades.

**PC3 – STEM versus Humanities (7%)**

The third component captures the contrast between STEM and humanities performance.

It helps distinguish students whose relative strengths lie in different academic areas.

#### Why PCA?

- Retains a large proportion of information using fewer dimensions.
- Provides interpretable principal components.
- Supports two-dimensional and three-dimensional visualization.
- Helps identify major directions of variation.
- Provides a useful basis for academic profile analysis.

**Role in this Project:** PCA is the primary dimensionality reduction method and provides the most interpretable representation of the student-grade dataset.

---

### 2. t-Distributed Stochastic Neighbor Embedding (t-SNE)

t-SNE is a nonlinear dimensionality reduction technique primarily used for visualizing high-dimensional datasets.

Unlike PCA, which focuses on preserving global variance, t-SNE attempts to preserve local relationships between observations.

In other words, students who are similar in the original high-dimensional feature space should generally remain close together in the reduced-dimensional representation.

#### How t-SNE Works

1. Calculate similarities between students in the original feature space.
2. Convert these similarities into probability distributions.
3. Construct a lower-dimensional representation.
4. Calculate similarities between students in the reduced space.
5. Optimize the lower-dimensional representation to make the similarity distributions as consistent as possible.
6. Repeat the optimization until the embedding stabilizes or the iteration limit is reached.

#### Important Parameters

**Perplexity**

Controls the effective number of nearby observations considered when constructing local similarities.

Different perplexity values can produce different visualizations.

**Learning Rate**

Controls the size of optimization updates during embedding construction.

An unsuitable learning rate may produce poor or unstable visualizations.

#### Why t-SNE?

- Captures nonlinear relationships.
- Helps visualize local neighbourhood structure.
- Can reveal groups that are difficult to identify in the original feature space.
- Provides a complementary perspective to PCA.

#### Role in This Project

t-SNE is used to visualize relationships between students in a lower-dimensional space.

It helps examine whether the student profiles identified through the broader analysis appear as distinguishable groups.

The analysis also explores perplexity and learning-rate settings to understand how parameter choices affect the embedding.

**Important:** t-SNE is primarily a visualization technique. Distances between widely separated groups and the overall geometry of its embedding should not be interpreted as direct measurements of academic differences.

---

### 3. UMAP

UMAP stands for **Uniform Manifold Approximation and Projection**.

It is a nonlinear dimensionality reduction technique that uses ideas from manifold learning and topological data analysis.

UMAP attempts to preserve important local relationships while also representing broader structure in a lower-dimensional space.

#### How UMAP Works

1. Construct a neighbourhood graph using the original feature space.
2. Estimate relationships between nearby observations.
3. Represent the neighbourhood structure in a lower-dimensional space.
4. Optimize the embedding to preserve the important relationships identified in the original data.

#### Important Parameters

**n_neighbors**

Controls the approximate size of the local neighbourhood considered when constructing the embedding.

**min_dist**

Controls how closely points can be positioned together in the reduced-dimensional representation.

#### Why UMAP?

- Captures nonlinear relationships.
- Supports two-dimensional and higher-dimensional embeddings.
- Can preserve useful neighbourhood structure.
- Provides a complementary visualization to PCA and t-SNE.

#### Role in This Project

UMAP is used alongside PCA and t-SNE to explore the relationships between students.

It provides another perspective on whether high-performing students and other academic profiles form recognizable structures in a reduced-dimensional space.

---

## ⚖️ PCA vs t-SNE vs UMAP

The three algorithms serve different purposes and preserve different aspects of the original data.

| Aspect | PCA | t-SNE | UMAP |
|---|---|---|---|
| Technique | Linear dimensionality reduction | Nonlinear dimensionality reduction | Nonlinear dimensionality reduction |
| Main Objective | Preserve maximum variance | Preserve local similarities | Preserve neighbourhood and manifold structure |
| Captures Nonlinear Relationships | Limited | Yes | Yes |
| Interpretability | High through component loadings | Relatively low | Relatively low |
| Explained Variance | Available | Not directly comparable | Not directly comparable |
| Main Use | Information compression and interpretation | Low-dimensional visualization | Low-dimensional visualization |
| Role in Project | Primary representation | Complementary visualization | Complementary visualization |

### Why Is PCA Preferred Here?

PCA is the most suitable primary technique for this dataset because the academic structure is largely linear.

Its first three components explain approximately 96% of the original information.

Additionally, each component can be interpreted through its relationship with the original subject grades.

t-SNE and UMAP are useful for exploring nonlinear neighbourhood structures and visually confirming the separation of high-performing students.

However, their embeddings are less directly interpretable than PCA components.

Therefore, PCA is used as the main analytical representation, while t-SNE and UMAP provide complementary visual evidence.

---

## 👥 Identified Student Profiles

One of the main objectives of the project is to translate the reduced-dimensional representation into understandable academic profiles.

The analysis identifies three broad groups.

### 1. All-Round High Performers

<badge color="success">9 Students</badge>

These students demonstrate strong overall academic performance.

Their profile is characterized by consistently high performance across the academic subjects.

**Interpretation:**

- Strong overall academic standing.
- Relatively balanced subject performance.
- Less immediate need for broad academic intervention based on the observed grades.

**Recommendation:**

Provide opportunities for advanced learning, enrichment activities, and continued academic development.

### 2. Humanities-Leaning Students

<badge color="info">45 Students</badge>

These students demonstrate relatively stronger performance in humanities than in STEM subjects.

The analysis suggests that humanities-oriented academic strengths are common within the dataset.

**Interpretation:**

- Relative strength in humanities subjects.
- STEM performance is generally weaker than humanities performance.
- The profile may reflect subject preference, teaching differences, or differences in academic preparation.

**Recommendation:**

Provide targeted STEM support through additional practice, subject-specific tutoring, and individualized learning plans.

The aim should be to strengthen STEM performance without overlooking students' existing humanities strengths.

### 3. Students Needing Broad Academic Support

<badge color="warning">46 Students</badge>

This group contains students who may benefit from wider academic support rather than intervention in only one subject area.

**Interpretation:**

- Academic support may be required across multiple subjects.
- A single subject-specific intervention may not be sufficient.
- Individual learning needs should be examined before assigning a support plan.

**Recommendation:**

Provide general mentoring, regular academic progress reviews, and structured support across subjects.

---

## 📊 STEM vs Humanities Analysis

The project examines the difference between STEM and humanities performance to identify subject-specific strengths.

### Main Findings

| Observation | Number of Students |
|---|---:|
| Students at least 10 points better in Humanities | 59 |
| Students at least 10 points better in STEM | 3 |

The results indicate a substantial imbalance in the distribution of relative subject strengths.

### Interpretation

A considerably larger number of students perform at least 10 points better in humanities than in STEM.

Only three students demonstrate the reverse difference by the same margin.

This suggests that STEM performance deserves additional attention in the analyzed student population.

However, these findings do not establish why the difference exists.

Potential explanations could include differences in preparation, subject difficulty, teaching approaches, assessment methods, or individual interests.

Further educational investigation would be necessary before drawing causal conclusions.

---

## 📈 Visualizations

The project includes visualizations to understand student profiles, compare dimensionality reduction methods, and interpret PCA components.

### 1. Student Profiles

Visualizes the three identified academic profiles.

It helps understand how students are distributed across the different performance groups.

![Student Profiles](images/student_profiles.png)

### 2. Embedding Comparison

Compares the lower-dimensional representations produced by PCA, t-SNE, and UMAP.

This visualization helps examine how different dimensionality reduction methods represent relationships between students.

![Embedding Comparison](images/embedding_comparison.png)

### 3. PCA Loadings Biplot

Displays the relationships between the original academic subjects and the principal components.

The loadings help interpret the meaning of each principal component and understand which original subjects contribute to the reduced-dimensional representation.

![PCA Loadings Biplot](images/pca_loadings_biplot.png)

---

## ⚙️ Project Workflow

The project is divided into three Jupyter Notebooks.

Each notebook performs a specific stage of the analysis and saves intermediate outputs for subsequent notebooks.

The notebooks must be executed in the specified order.

### Notebook 1: Exploratory Data Analysis and Preprocessing

File: `01_eda_and_preprocessing.ipynb`

The first notebook focuses on understanding the dataset and preparing the student grades for dimensionality reduction.

Key activities:

- Load the student grades dataset.
- Inspect the dataset structure and feature types.
- Perform data quality checks.
- Examine missing values and potential inconsistencies.
- Analyze the distribution of subject grades.
- Explore relationships between academic subjects.
- Investigate correlations between features.
- Split the dataset into training and held-out portions.
- Prepare the features for dimensionality reduction.
- Save processed data for subsequent notebooks.

**Objective:** Understand the academic data and prepare a reliable feature representation.

### Notebook 2: PCA

File: `02_pca.ipynb`

The second notebook applies Principal Component Analysis to reduce the dimensionality of the student-grade dataset.

Key activities:

- Load the preprocessed student data.
- Fit PCA using the training data.
- Examine explained variance for individual components.
- Calculate cumulative explained variance.
- Determine the number of components required.
- Retain three principal components.
- Evaluate the representation on held-out students.
- Analyze principal component loadings.
- Interpret PC1, PC2, and PC3.
- Identify academic profiles using the reduced representation.
- Examine STEM and humanities performance differences.

**Objective:** Find an interpretable lower-dimensional representation while retaining approximately 96% of the original information.

### Notebook 3: t-SNE, UMAP, and Comparison

File: `03_tsne.ipynb`

The third notebook explores nonlinear dimensionality reduction techniques and compares their visualizations with PCA.

Key activities:

- Load the prepared student-grade data.
- Apply t-SNE.
- Explore different perplexity values.
- Examine learning-rate settings.
- Generate lower-dimensional embeddings.
- Apply UMAP.
- Compare PCA, t-SNE, and UMAP representations.
- Examine the separation of high-performing students.
- Interpret the resulting visual patterns.
- Summarize findings and educational recommendations.

**Objective:** Compare linear and nonlinear dimensionality reduction methods and determine how effectively they reveal recognizable student structures.

### Workflow Summary

```text
Student Grades Dataset
          |
          v
Data Quality Checks and EDA
          |
          v
Feature Preparation
          |
          v
Train / Holdout Split
          |
          v
   Principal Component Analysis
          |
          v
 Three Components Retain ~96%
          |
          v
   Academic Profile Analysis
          |
          +----------------------+
          |                      |
          v                      v
        t-SNE                  UMAP
          |                      |
          +----------+-----------+
                     |
                     v
          Embedding Comparison
                     |
                     v
          Academic Interpretation
                     |
                     v
          Educational Recommendations
```

---

## 🧪 Held-Out Validation

Dimensionality reduction should not only describe the data used to fit the transformation.

It should also provide a meaningful representation of previously unseen observations.

For this reason, the project uses a training and held-out evaluation approach.

### Evaluation Approach

1. Split the original student dataset into training and held-out portions.
2. Fit the PCA transformation using the training data.
3. Transform the training data into the reduced-dimensional representation.
4. Apply the fitted transformation to the held-out students.
5. Examine the variance retained by the selected components.
6. Compare the representation and its usefulness for interpreting student profiles.

### Main Finding

Three principal components retain approximately **96% of the information**, including when the representation is evaluated on students not used to fit the transformation.

This suggests that the reduced representation captures a substantial amount of the academic structure beyond the training observations.

### Why This Matters

A dimensionality reduction method that works only on the data used to construct it may not provide a useful representation for future students.

The held-out evaluation provides additional evidence that the three-component PCA representation is useful for describing unseen observations from the same dataset.

---

## 💡 Educational Insights and Recommendations

The project uses the discovered academic profiles to suggest different approaches to student support.

The recommendations are based on the observed grade patterns and should be treated as guidance for further academic assessment rather than fixed labels.

### 1. Targeted STEM Support for Humanities-Leaning Students

The humanities-leaning group contains 45 students.

Additionally, 59 students perform at least 10 points better in humanities than in STEM.

**Recommendation:**

- Provide additional STEM practice.
- Introduce subject-specific tutoring.
- Identify difficult concepts through individual assessments.
- Use practical examples and applied learning activities.
- Monitor progress over time.

The objective is to improve STEM performance while continuing to support students' humanities strengths.

### 2. General Mentoring for Students Needing Broad Support

The broad-support group contains 46 students.

**Recommendation:**

- Develop individualized academic improvement plans.
- Provide regular mentoring sessions.
- Identify subject-specific learning gaps.
- Monitor performance across all academic areas.
- Encourage consistent study habits.

A broader support strategy may be more appropriate than focusing on only one subject.

### 3. Enrichment for All-Round High Performers

The all-round high-performing group contains nine students.

**Recommendation:**

- Provide advanced learning opportunities.
- Encourage interdisciplinary projects.
- Support independent academic exploration.
- Offer enrichment activities.
- Develop opportunities for leadership and peer learning.

### 4. Investigate the STEM Performance Gap

The difference between humanities and STEM performance is substantial.

**Recommendation:**

Educational institutions should investigate possible reasons for lower STEM performance.

Areas worth examining include:

- Teaching methods.
- Subject difficulty.
- Availability of learning resources.
- Student preparation.
- Assessment patterns.
- Student confidence and subject engagement.

The analysis identifies a pattern, but further research is needed to understand its causes.

---

## 🗂️ Project Structure

The repository is organized into separate directories for the original dataset, processed outputs, notebooks, and visualizations.

```text
Uncovering-Academic-Profiles-via-Dimensionality-Reduction/
│
├── data/
│   ├── student_grades.csv
│   │
│   └── processed/
│       └── [Generated intermediate datasets and results]
│
├── notebooks/
│   ├── 01_eda_and_preprocessing.ipynb
│   ├── 02_pca.ipynb
│   └── 03_tsne.ipynb
│
├── images/
│   ├── student_profiles.png
│   ├── embedding_comparison.png
│   └── pca_loadings_biplot.png
│
├── requirements.txt
│
└── README.md
```

### Directory Description

| Directory / File | Description |
|---|---|
| `data/` | Contains the original student grades dataset. |
| `student_grades.csv` | Dataset containing grades across eight academic subjects for 100 students. |
| `data/processed/` | Stores processed data and intermediate outputs generated during notebook execution. |
| `notebooks/` | Contains the three notebooks implementing preprocessing and dimensionality reduction. |
| `01_eda_and_preprocessing.ipynb` | Performs data quality checks, EDA, and training/held-out splitting. |
| `02_pca.ipynb` | Performs PCA, component selection, held-out evaluation, loading analysis, and student profiling. |
| `03_tsne.ipynb` | Performs t-SNE, UMAP, embedding comparison, and recommendations. |
| `images/` | Contains student profile, embedding comparison, and PCA loading visualizations. |
| `requirements.txt` | Lists the Python dependencies required to run the project. |
| `README.md` | Provides project documentation, methodology, results, and conclusions. |

**Note:** The exact filenames inside `data/processed/` depend on the outputs generated by the notebooks.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data loading, cleaning, manipulation, and analysis |
| NumPy | Numerical computations and array operations |
| Matplotlib | Data visualization and plotting |
| Seaborn | Statistical visualization and exploratory analysis |
| Plotly | Interactive data visualization |
| Scikit-learn | PCA, t-SNE, preprocessing, and dimensionality reduction utilities |
| UMAP-learn | UMAP dimensionality reduction |
| Jupyter Notebook | Interactive development and experimentation |

### Important Libraries and Components

**Scikit-learn**

- `PCA` for linear dimensionality reduction.
- `TSNE` for nonlinear dimensionality reduction.
- Preprocessing utilities for preparing numerical features.
- Train-test splitting utilities for held-out evaluation.

**UMAP-learn**

- `UMAP` for nonlinear manifold learning and low-dimensional embedding.

---

## 🚀 Getting Started

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd <your-repository-folder>
```

### 2. Install Dependencies

Ensure Python and pip are installed.

Install the required libraries:

```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter Notebook

Start Jupyter Notebook from the project directory:

```bash
jupyter notebook notebooks/
```

### 4. Execute the Notebooks in Order

Run the notebooks sequentially:

```text
01_eda_and_preprocessing.ipynb
              |
              v
02_pca.ipynb
              |
              v
03_tsne.ipynb
```

**Important:** Execute the notebooks in this order because each notebook saves intermediate outputs that are used by subsequent notebooks.

### 5. Explore the Results

After running the notebooks, examine:

- Subject-wise grade distributions.
- Correlations between academic subjects.
- PCA explained variance.
- Cumulative explained variance.
- Principal component loadings.
- Student profiles.
- STEM versus humanities performance.
- t-SNE embeddings.
- UMAP embeddings.
- Comparison of dimensionality reduction methods.
- Educational recommendations.

---

## 🎯 Project Objectives

- Analyze academic performance across eight subject grades.
- Explore relationships between different academic subjects.
- Reduce the dimensionality of student-grade data.
- Apply PCA to identify the major directions of academic variation.
- Retain as much information as possible using fewer dimensions.
- Interpret principal components through feature loadings.
- Apply t-SNE and UMAP to explore nonlinear student relationships.
- Compare linear and nonlinear dimensionality reduction methods.
- Identify recognizable academic profiles.
- Investigate differences between STEM and humanities performance.
- Evaluate the usefulness of PCA on held-out students.
- Translate analytical findings into targeted educational recommendations.

---

## ⚠️ Limitations and Considerations

Although dimensionality reduction reveals useful academic patterns, several limitations should be considered.

### 1. Small Dataset

The analysis includes only 100 students.

The identified profiles may not represent a larger student population or students from different educational institutions.

### 2. Limited Number of Features

The analysis uses eight subject grades.

Other factors that may influence academic performance are not included, such as:

- Attendance.
- Study habits.
- Socioeconomic background.
- Access to learning resources.
- Previous academic preparation.
- Teaching methods.
- Extracurricular activities.
- Individual learning preferences.

Including additional information could provide a more complete understanding of student performance.

### 3. PCA Is a Linear Method

PCA identifies linear combinations of the original features.

If important relationships are nonlinear, PCA may not represent all of the underlying structure.

t-SNE and UMAP provide complementary nonlinear representations.

### 4. Principal Components Require Careful Interpretation

A principal component is a mathematical combination of original features.

Its interpretation depends on the component loadings.

A component should not be assigned a meaning based only on its explained variance.

### 5. t-SNE and UMAP Visualization Limitations

The embeddings produced by t-SNE and UMAP depend on algorithm parameters and initialization.

Different parameter settings may produce different visual patterns.

Distances between widely separated points should not automatically be interpreted as meaningful measures of academic difference.

### 6. Student Profiles Are Analytical Groupings

The three student profiles are interpretations of the observed academic patterns.

They are not permanent labels or validated psychological or educational classifications.

Individual students may have strengths and weaknesses that are not fully represented by their assigned profile.

### 7. Correlation Does Not Explain Causes

The analysis identifies patterns between academic subjects.

It does not establish why students perform differently across STEM and humanities.

Further educational investigation is needed to understand the reasons behind the observed differences.

### 8. Academic Recommendations Require Individual Assessment

A student identified as needing broad academic support may have specific strengths that are not reflected by the overall profile.

Educational interventions should be based on individual assessments rather than dimensionality reduction results alone.

---

## 📌 Project Information

| Category | Details |
|---|---|
| Project Name | Uncovering Academic Profiles via Dimensionality Reduction |
| Domain | Education / Academic Performance Analysis |
| Learning Type | Unsupervised Learning |
| Problem Type | Dimensionality Reduction and Student Profiling |
| Dataset | Student Grades Dataset |
| Number of Students | 100 |
| Original Features | 8 academic subjects |
| Primary Algorithm | Principal Component Analysis (PCA) |
| Additional Algorithms | t-SNE and UMAP |
| Selected PCA Components | 3 |
| Information Retained | Approximately 96% |
| PC1 Explained Variance | 66% |
| PC2 Explained Variance | 22% |
| PC3 Explained Variance | 7% |
| All-Round High Performers | 9 students |
| Humanities-Leaning | 45 students |
| Broad Academic Support Needed | 46 students |
| Humanities Advantage of at Least 10 Points | 59 students |
| STEM Advantage of at Least 10 Points | 3 students |
| Main Objective | Discover interpretable academic profiles using dimensionality reduction |
| Main Recommendation | Targeted STEM support and broader academic mentoring |

---

## 📄 Conclusion

This project demonstrates how dimensionality reduction can transform complex academic data into meaningful and interpretable student profiles.

By analyzing eight subject grades across 100 students, the project applies PCA, t-SNE, and UMAP to uncover patterns that would be difficult to identify using a simple average or direct inspection of the original dataset.

PCA provides the strongest overall analytical foundation for this dataset. Its first three components retain approximately 96% of the information and reveal three important dimensions: overall academic level, band and physical education performance, and the contrast between STEM and humanities.

The analysis identifies three broad profiles:

- 9 all-round high performers.
- 45 humanities-leaning students.
- 46 students who may need broader academic support.

The comparison between STEM and humanities performance also reveals that substantially more students perform better in humanities than in STEM.

The most important takeaway is that **academic performance should be understood through subject-wise patterns rather than a single average score**.

Overall, the project illustrates how dimensionality reduction can support academic data exploration, reveal hidden patterns, and provide a foundation for more targeted educational support.

---

## 📄 License and Attribution

Please refer to the original dataset source and its applicable license or usage terms.

If this repository is based on an existing project, retain the original author's attribution, copyright notices, and applicable license.

---

**Project Focus:** Unsupervised Learning | Dimensionality Reduction | PCA | t-SNE | UMAP | Academic Data Analysis | Student Profiling | Educational Analytics | Machine Learning
