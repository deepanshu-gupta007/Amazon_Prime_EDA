# 🎬 Amazon Prime Video — Exploratory Data Analysis

<div align="center">

> ### **Data Science with AI Internship @ Labmentix** · Project 1 of the Portfolio Series

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-2.0-150458?style=flat&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Internship](https://img.shields.io/badge/Internship-Labmentix-0A66C2?style=flat)](https://www.labmentix.in)
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat)]()

</div>

---

## 🏢 About the Organisation

**[Labmentix](https://www.labmentix.in)** is an **ISO 9001:2015 certified** ed-tech and industry training organisation headquartered in **Bengaluru, Karnataka (560029)**. Founded by **Swaraj Phatangade**, Labmentix bridges the gap between academic theory and industry-ready data science practice by immersing interns in real-world, production-grade problem statements from day one.

| Detail | Info |
|---|---|
| 🏙️ **Location** | Bengaluru, Karnataka 560029 |
| 🌐 **Website** | [www.labmentix.in](https://www.labmentix.in) |
| 🏅 **Certification** | ISO 9001:2015 |
| 👤 **Founder & CEO** | Swaraj Phatangade |
| 💼 **Internship Role** | Data Science with AI Intern |
| 📅 **Duration** | 15 Mar 2026 → 15 Jun 2026 (3 Months) |
| 👨‍💻 **Intern** | Deepanshu Gupta |

---

## 📌 Project Overview

This project is a comprehensive **Exploratory Data Analysis (EDA)** of the **Amazon Prime Video** content library. The goal is to uncover actionable insights about platform content strategy, audience targeting, regional production trends, and rating distributions — entirely through structured, reproducible data analysis.

| Attribute | Detail |
|---|---|
| 📦 **Dataset 1** | `titles.csv` — 9,871 movies and TV shows |
| 📦 **Dataset 2** | `credits.csv` — 124,235 cast & crew records |
| 🔗 **Merged Dataset** | 125,354 rows × 19 columns (outer join on `id`) |
| 🗓️ **Data Span** | 1912 – 2022 |
| 🎯 **Objective** | Surface platform content strategy patterns from raw streaming data |

---

## 🗂️ Repository Structure

```
Project_1_Amazon_Prime_EDA/
│
├── Amazon Prime TV Shows and Movies.pptx   # Presentation deck with key findings
├── credits.csv                             # Cast & crew credits (124,235 records)
├── titles.csv                              # Content metadata (9,871 titles)
├── Development_Code.ipynb                  # Main annotated Jupyter Notebook
├── Explanatory_Video.mp4                   # Narrated video walkthrough
├── Sample_EDA_Submission_Template.ipynb    # EDA reference template (Labmentix)
├── Sample_ML_Submission_Template.ipynb     # ML reference template (Labmentix)
└── README.md                               # You are here
```

---

## 🔬 Project Pipeline

The project follows a structured, end-to-end pipeline across **5 stages**, mirroring an industry-standard data science workflow.

---

### Stage 1 · 📥 Know Your Data

**Goal:** Load both datasets, understand their schema, shape, and surface-level data quality before any processing.

- Loaded `titles.csv` (9,871 rows × 15 columns) and `credits.csv` (124,235 rows × 5 columns) with robust validation — confirming required columns exist and no empty files were loaded
- Performed an **outer merge** on the shared `id` key, yielding a unified dataset of 125,354 rows × 19 columns — preserving all 9,871 titles (including 1,007 with no cast data) and all 124,235 credit rows
- Inspected the first and last 5 rows (`.head()`, `.tail()`) to confirm merge integrity
- Verified **zero duplicate rows** across all 19 columns
- Conducted a **missing value audit** — `age_certification` had the highest missingness (~54.6%), `seasons` ~93% (expected, as it only applies to shows), and `person_id / name / role` missing for 1,007 title-only rows; visualised with a sorted horizontal bar chart using a `Reds_r` palette

---

### Stage 2 · 🔎 Understanding Your Variables

**Goal:** Deeply understand each column's semantics, data type, value range, and uniqueness before modelling any analysis.

| Column | Type | Description |
|---|---|---|
| `id` | object | Unique JustWatch title ID (merge key) |
| `title` | object | Movie / show name |
| `type` | object | `MOVIE` or `SHOW` |
| `release_year` | int64 | Year of original release (1912–2022) |
| `age_certification` | object | Audience rating (R, PG-13, TV-MA, etc.) |
| `runtime` | float64 | Duration in minutes (episode length for shows) |
| `genres` | object | Stringified list of genre tags |
| `production_countries` | object | Stringified list of producing countries |
| `seasons` | float64 | Number of seasons (shows only) |
| `imdb_score` | float64 | IMDb rating (0–10) |
| `imdb_votes` | float64 | Total IMDb vote count |
| `tmdb_score` | float64 | TMDB rating (0–10) |
| `tmdb_popularity` | float64 | TMDB popularity score |
| `name` | object | Cast / crew member name (from credits) |
| `role` | object | `ACTOR` or `DIRECTOR` |

- Used `.info()` for dtype overview, `.describe(include='number')` for numeric summary, and `.describe(include='object')` for categorical summary
- Checked unique value counts per column to identify high-cardinality fields

---

### Stage 3 · 🧹 Data Wrangling

**Goal:** Transform raw, messy columns into analysis-ready structures before visualisation.

- **Genre & country parsing** — `genres` and `production_countries` stored as Python list-strings; safely converted using `ast.literal_eval()` into actual Python lists, then exploded into individual rows (`titles_genres`, `titles_countries`) for per-genre and per-country counting
- **Decade column** — derived from `release_year` using integer division (`release_year // 10 * 10`) to enable decade-level trend analysis
- **Role split** — credits separated into two focused DataFrames: `actors` (role == `ACTOR`) and `directors` (role == `DIRECTOR`) for targeted talent analysis
- **Log transformation** — `imdb_votes` log10-transformed for pair plot analysis, compressing the extreme range (5 → 1,133,692) to a plottable scale

---

### Stage 4 · 📊 Data Visualisation & Storytelling

**Goal:** Generate 15 purposeful charts — each with a justification, insight, and business impact assessment.

| # | Chart | Type | Key Insight |
|---|---|---|---|
| 1 | Content Type Distribution | Donut Chart | Movies dominate at **86.3%** (8,514 titles) vs Shows at 13.7% |
| 2 | Top 10 Genres | Horizontal Bar | **Drama (4,764)** leads by a wide margin; Comedy & Thriller follow |
| 3 | Content Growth by Decade | Stacked Bar | Content surged in the **2010s (4,315 titles)**; minimal pre-2000 catalog |
| 4 | Top 10 Production Countries | Horizontal Bar | **US (5,334)** dominates; India (1,072) & UK (928) are strong #2 and #3 |
| 5 | IMDb Score Distribution by Type | Histogram + KDE | Shows avg **7.1** vs Movies avg **5.8** — shows are consistently better rated |
| 6 | IMDb Score Boxplot by Content Type | Boxplot | Movies have a wider spread and more low-score outliers below 3 |
| 7 | Age Certification Distribution | Bar Chart | **R-rated (1,249)** leads; platform skews adult; family content gap evident |
| 8 | Top 10 Most Credited Actors | Horizontal Bar | Roy Rogers & Gene Autry lead — reflecting deep classic B-Western library |
| 9 | IMDb Score vs TMDB Score | Scatter Plot | Strong positive correlation **(r = 0.645)**; quality is consistent across platforms |
| 10 | Runtime Distribution by Content Type | Boxplot | Movies median **91 min**; Shows median **33 min** per episode |
| 11 | Top 10 Most Active Directors | Horizontal Bar | Joseph Kane (41 titles) leads — predominantly classic B-movie era directors |
| 12 | IMDb Votes Distribution | Log-Scale Histogram | Log-normal distribution; median ~1,227 votes; blockbuster cluster at 100K+ |
| 13 | Top 10 Titles by TMDB Popularity | Horizontal Bar | *All the Old Knives* leads (1,438); popularity ≠ IMDb rating quality |
| 14 | Correlation Heatmap | Heatmap | IMDb ↔ TMDB: **0.65**; TMDB popularity weakly correlates with quality scores |
| 15 | Pair Plot | Pair Plot | Shows cluster at higher scores & shorter runtimes; movies span wider ranges |

**Key libraries:** `matplotlib`, `seaborn`, `pandas`, `numpy`

---

### Stage 5 · 💡 Solution to Business Objective & Conclusion

**Goal:** Translate EDA findings into actionable, data-backed recommendations for Amazon Prime Video's content strategy.

**Business Objective:** Amazon Prime Video aims to grow its subscriber base and maximise content engagement across diverse global audiences — requiring insights around content diversity, regional availability, time trends, and rating drivers.

**Recommendations:**

1. **Invest in TV Shows** — Shows score 1.3 IMDb points higher on average. A stronger original series pipeline (especially Drama) will improve platform perception and subscriber retention through serialised engagement
2. **Expand Family Content** — R-rated titles dominate, but PG/G content is severely underrepresented. A dedicated family content push can attract multi-member household subscriptions
3. **Double down on Indian Originals** — India is the #2 production country. Regional Indian language content investment can drive subscription growth across South Asia
4. **Curate a Classics Section** — The most credited actors and directors are from the B-Western era. Packaging this content as a curated *Classics* section adds perceived depth without new acquisition costs
5. **Use TMDB Popularity for Discovery** — High-popularity titles correlate with social media buzz. Featuring them prominently on the home screen captures high-intent viewers browsing after online discussions
6. **Review Low-Score Movie Catalog** — A cluster of movies scoring below 3 on IMDb drags down platform NPS. De-promoting or removing this content can measurably improve perceived catalog quality

**Conclusion:** The Amazon Prime Video catalog is movie-heavy (86%) but increasingly investing in shows, which consistently outperform movies on ratings. The platform is US-dominated in production, with India as a fast-growing second market, skewed toward mature audiences, 2010s-era focused in catalog depth, and filled with a large classical-era content base that may require repackaging for modern streaming audiences.

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| 🐍 Language | Python 3.10+ |
| 🗃️ Data Computation | Pandas, NumPy |
| 📊 Visualisation | Matplotlib, Seaborn |
| 💻 Environment | Jupyter Notebook, Google Colab |
| 🔀 Version Control | Git, GitHub |
| 📽️ Reporting | PowerPoint, Video Documentation |

---

## 📦 Key Deliverables

| Deliverable | Description |
|---|---|
| 📓 **Development_Code.ipynb** | Fully annotated Jupyter Notebook with 15 charts and per-chart business insights |
| 🎥 **Explanatory_Video.mp4** | Narrated video walkthrough of the entire notebook and findings |

---

## 👨‍💻 Author

**Deepanshu Gupta**  
Data Science with AI Intern @ Labmentix  

---

*© 2026 Deepanshu Gupta · Labmentix Internship Portfolio · All Rights Reserved*