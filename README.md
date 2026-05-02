# 📊 Clustering of Socioeconomic Profiles

An **unsupervised learning** project applying multiple clustering algorithms (K-Means, Hierarchical, DBSCAN, Gaussian Mixture Models) on a socioeconomic dataset to identify distinct population profiles based on age, education, capital gains, working hours, gender, marital status and family relationship.

The full workflow — exploratory analysis, preprocessing, model comparison and cluster interpretation — is laid out in a single Jupyter Notebook. The final model (**K-Means with k = 5**) reveals five interpretable socioeconomic profiles, ranging from upper-middle class professionals to a young/emerging segment.

> 📄 **Full project report:** [`docs/project_report.md`](docs/project_report.md) ([PDF version](docs/project_report.pdf))

---

## 🛠️ Tech stack

- **Python 3** · **scikit-learn** (clustering, preprocessing, PCA, BIC selection)
- **pandas** + **NumPy** (data manipulation)
- **Matplotlib** + **Seaborn** (visualizations)
- **SciPy** (dendrogram)
- **Jupyter Notebook** (analysis environment)

---

## 📁 Project structure

```
.
├── notebooks/
│   └── socioeconomic_clustering.ipynb   # Full analysis: EDA, preprocessing, 4 clustering models, cluster profiling
│
├── data/
│   └── data-odd.csv                     # Source dataset
│
├── docs/
│   ├── project_report.md                # Full report (also as PDF)
│   └── project_report.pdf
│
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

---

## 🔬 Methods applied

The notebook compares four clustering approaches and selects the most informative one:

| Algorithm | Configuration | Silhouette | Notes |
|---|---|---|---|
| **K-Means** | `k = 5` | **0.22** | ✅ Final choice — best balance of separation and interpretability |
| **Hierarchical (Ward)** | `k = 3` | 0.24 | One cluster held 67% of samples — too imbalanced |
| **DBSCAN** | `eps = 0.5`, `min_samples = 50` | −0.08 | Density-based clusters not present in this data |
| **Gaussian Mixture** | 8 components, full covariance | −0.02 | Heavy overlap between components |

`k` was selected for K-Means using the elbow method on inertia together with Silhouette analysis, and BIC was used to pick GMM's components via `GridSearchCV`.

---

## 🚀 How to reproduce

### 1. Clone and install dependencies

```bash
git clone https://github.com/<your-username>/socioeconomic-clustering.git
cd socioeconomic-clustering

python -m venv .venv
source .venv/bin/activate     # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Run the analysis

```bash
jupyter notebook notebooks/socioeconomic_clustering.ipynb
```

The notebook is fully self-contained: it loads `data/data-odd.csv`, runs the entire preprocessing and modeling pipeline, and produces every figure and table referenced in the report.

---

## 📊 The five socioeconomic profiles

The final K-Means model (`k = 5`) identifies these profiles:

1. **Upper-middle professional class** — ~40 years old, high education, high capital gains, married with stable family units.
2. **Middle working class** *(largest cluster, ~5,000 samples)* — ~38 years old, intermediate education, balanced gender, mixed marital status.
3. **Lower working class** — ~42 years old, low education, mostly men, lower-skill jobs.
4. **Young / emerging segment** — younger, part-time hours, mostly single, often women, in economic transition (likely students or early-career).
5. **High-effort earners** — middle-aged, medium-high education, very high working hours (~65/week), mostly married men supporting their families.

Detailed numbers and reasoning are in the [project report](docs/project_report.md).

---

## 📊 About the data

- **Source file:** `data-odd.csv` — a socioeconomic dataset originally derived from US Census-style data.
- **Features:**
  - **Numerical:** `Age`, `EducationNum`, `CapitalGain`, `HoursPerWeek`
  - **Categorical:** `Education` (dropped, redundant with `EducationNum`), `MaritalStatus`, `Relationship`, `Gender`
- **Size:** ~22,700 rows after duplicate removal.
- **Missing values:** none.

---

## 👤 Author

**Rodrigo Pinto Aguilera**

---

## 📝 License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.
