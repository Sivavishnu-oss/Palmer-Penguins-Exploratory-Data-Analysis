# 🐧 Palmer Penguins — Exploratory Data Analysis

A structured EDA project exploring the [Palmer Penguins](https://allisonhorst.github.io/palmerpenguins/) dataset using Python. The notebook uncovers morphological patterns across three penguin species observed in the Palmer Archipelago, Antarctica (2007–2009).

---

## 📁 Project Structure

```
.
├── penguins.csv          # Raw dataset
├── penguins_eda.ipynb    # Main EDA notebook
└── README.md             # This file
```

---

## 📊 Dataset Overview

| Property | Value |
|----------|-------|
| Rows | 344 |
| Columns | 8 (after dropping row index) |
| Species | Adelie (152), Gentoo (124), Chinstrap (68) |
| Islands | Biscoe, Dream, Torgersen |
| Years | 2007, 2008, 2009 |
| Missing Values | ~0.6% in measurements, ~3.2% in sex |

**Features:**

| Column | Type | Description |
|--------|------|-------------|
| `species` | Categorical | Penguin species |
| `island` | Categorical | Island of observation |
| `bill_length_mm` | Numeric | Bill length in mm |
| `bill_depth_mm` | Numeric | Bill depth in mm |
| `flipper_length_mm` | Numeric | Flipper length in mm |
| `body_mass_g` | Numeric | Body mass in grams |
| `sex` | Categorical | Penguin sex |
| `year` | Integer | Year of observation |

---

## 🧪 Analysis Sections

| # | Section | What It Covers |
|---|---------|---------------|
| 1 | Setup & Imports | Libraries and visual theme configuration |
| 2 | Load Data | Reading CSV, dropping unused columns |
| 3 | Dataset Overview | Data types, statistical summary |
| 4 | Missing Value Analysis | Count, percentage, bar chart |
| 5 | Species & Island Distribution | Count plots, sex pie chart |
| 6 | Univariate Distributions | Histograms with per-species breakdown |
| 7 | Box Plots | Species comparison across all 4 metrics |
| 8 | Bivariate Scatter Plots | Bill dimensions & flipper vs mass |
| 9 | Correlation Heatmap | Pearson correlations among numeric features |
| 10 | Species-wise Mean Comparison | Normalized grouped bar chart |
| 11 | Gender Effect | Body mass & flipper length by sex + species |
| 12 | Island × Species Heatmap | Cross-tabulation heatmap |
| 13 | Year-wise Trend | Observations per year by species |
| 14 | Pair Plot | All numeric features pairwise with KDE |
| 15 | Statistical Tests | ANOVA & Pearson correlation with p-values |
| 16 | Insights & Conclusions | Summary table + next steps |

---

## 🔍 Key Findings

1. **Gentoo penguins are the largest** — highest body mass (~5,100 g) and longest flippers (~217 mm).
2. **Flipper length and body mass are strongly correlated** (r ≈ 0.87) — useful for size estimation.
3. **Bill length vs depth shows Simpson's Paradox** — negative overall correlation reverses within species.
4. **Island habitat is species-specific**: Chinstrap → Dream only; Gentoo → Biscoe only; Adelie → all three islands.
5. **Sexual dimorphism is consistent**: males are heavier and have longer flippers across all species.
6. **Species differences in body mass are statistically significant** (ANOVA, p < 0.001).

---

## ⚙️ Requirements

```
Python >= 3.8
pandas
numpy
matplotlib
seaborn
scipy
jupyter
```

Install all dependencies:

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

---

## 🚀 Getting Started

```bash
# Clone or download the project files
# Place penguins.csv in the same folder as the notebook

# Launch Jupyter
jupyter notebook penguins_eda.ipynb

# Or with JupyterLab
jupyter lab penguins_eda.ipynb
```

---

## 💡 Next Steps

- **Classification**: Train a Random Forest or KNN model to predict species from measurements.
- **Temporal Analysis**: Investigate whether body mass or bill dimensions changed over 2007–2009.
- **Dimensionality Reduction**: Apply PCA to visualise species clusters in 2D space.
- **Outlier Detection**: Identify and examine statistical outliers per species.

---

## 📚 Data Source

Horst AM, Hill AP, Gorman KB (2020). *palmerpenguins: Palmer Archipelago (Antarctica) penguin data.*  
R package version 0.1.0. https://allisonhorst.github.io/palmerpenguins/

Original data collected by Dr. Kristen Gorman and the Palmer Station LTER Program.
