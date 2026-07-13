# 🛒 Optimizing Retail Growth: End-Aisle Display Effectiveness

This repository contains the completion of the **Design of Experiments (DOE) 101 Challenge** hosted by Insight Receh.

## 📌 Project Overview
A soft drink distributor wants to test the effectiveness of three new end-aisle display designs across 15 stores. The goal is to determine if there is a significant difference in sales performance and identify the winning design.

## 🛠️ Tools & Methods Used
* **Language:** Python
* **Libraries:** Pandas, SciPy, Statsmodels, Seaborn, Matplotlib
* **Statistical Methods:** Completely Randomized Design (CRD), One-Way ANOVA, Tukey HSD Post-Hoc Test
* **Assumption Checks:** Shapiro-Wilk (Normality), Levene's Test (Homogeneity)

## 📊 Key Findings
1. Data passed both normality and homogeneity assumptions.
2. The One-Way ANOVA test showed a highly significant difference ($p < 0.05$) among the three display designs.
3. Post-Hoc Analysis (Tukey HSD) isolated **Design 3** as the clear winner, driving an average sales increase of **8.32%**, significantly outperforming both Design 1 and Design 2.

## 📂 Files in this Repository
* `DOE_Retail_Analysis.ipynb` : The full Python code containing EDA, assumption testing, and ANOVA analysis.
