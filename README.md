# Uncovering Academic Profiles via Dimensionality Reduction

## Problem statement

Eight separate grades per student are hard to read, and a simple average hides strengths and weaknesses. This project compresses the grades of 100 students into two or three dimensions with **PCA**, **t-SNE** and **UMAP**, and uses the result to find recognisable student profiles.

## Summary of findings

- **Three dimensions keep 96% of the information**, also for students the model has not seen.
  - PC1 (66%): overall academic level
  - PC2 (22%): band and PE, unrelated to academic grades
  - PC3 (7%): STEM against humanities
- **Three profiles emerge:** all-round high performers (9 students), humanities-leaning (45) and students needing broad support (46).
- **There are no STEM specialists.** 59 students are at least 10 points better in humanities, and only 3 are better in STEM by that margin.
- **PCA is the best tool here**, because the structure is almost linear and its axes can be explained. t-SNE and UMAP confirm that the high performers are a separate group.

**Recommendation:** targeted STEM tutoring for the humanities-leaning group, general mentoring for the group needing broad support, and a review of why STEM grades are lower overall.

![Student profiles](images/student_profiles.png)
![Embedding comparison](images/embedding_comparison.png)
![Loadings](images/pca_loadings_biplot.png)

## Notebooks

| Notebook | Content |
|---|---|
| `01_eda_and_preprocessing.ipynb` | quality checks, EDA, train/holdout split |
| `02_pca.ipynb` | number of components, held-out check, loadings, profiles |
| `03_tsne.ipynb` | perplexity and learning rate tuning, UMAP, comparison, recommendations |

Run them in this order, since each one saves its results for the next.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook notebooks/
```

The original dataset is in `data/student_grades.csv`, and generated files are in `data/processed/`.

**Tech stack:** Python, pandas, NumPy, Matplotlib, seaborn, Plotly, scikit-learn, umap-learn
