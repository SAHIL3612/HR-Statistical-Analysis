# Week 2 – Statistical Analysis & Trend Identification (HR Analytics)

## Project Overview
This project delivers a complete descriptive, inferential, outlier, and trend analysis of the **Week 1 cleaned HR dataset** (`HR_Cleaned_Dataset.xlsx`, sheet `HR_Cleaned_Data`, *n* = 120 unique employees, 11 columns, 0 missing values, 0 duplicates). All computations, visualizations, statistical tests, and report artifacts are grounded strictly in observed data with zero fabricated outputs.

---

## Deliverables Included
| Deliverable | Description |
|---|---|
| `Week2_Statistical_Analysis.ipynb` | Fully executed, reproducible Jupyter Notebook (`RANDOM_SEED = 42`) covering data auditing, descriptive statistics, outlier detection, 9 visualizations, inferential hypothesis tests, cross-sectional cohort analysis, and Excel export. |
| `Week2_Statistical_Summary.xlsx` | Formatted 13-sheet Excel workbook containing the cleaned data, descriptive statistics, department & job role breakdowns, Pearson/Spearman correlation matrices, ANOVA/Kruskal-Wallis, Welch's *t*/Mann-Whitney *U*, Chi-Square/Monte Carlo tests, outlier audit, cohort profiles, and HR insights. |
| `Week2_Statistical_Analysis_Report.docx` | Comprehensive 17-section Word report with executive summary, formulas, actual tables, embedded charts, hypothesis test decisions ($\alpha = 0.05$), insights, recommendations, and limitations. |
| `Week2_Statistical_Analysis_Report.pdf` | Print-ready PDF export of the final Word report. |
| `HR_Analysis_Charts/` | Directory containing 9 high-resolution (300 DPI) PNG charts with titles, axis units, legends, and annotations. |
| `README.md` | Project documentation and step-by-step execution instructions. |

---

## Tools & Technologies Used
- **Python 3.15** (`pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`, `openpyxl`, `python-docx`)
- **Jupyter Notebook** (`nbconvert`, `ipykernel`)
- **Microsoft Excel** (workbook structure and formatting)
- **Microsoft Word** (technical report formatting and PDF generation)

*(No Power BI was used in this Week 2 analysis, per assignment rules.)*

---

## Charts Inventory (`HR_Analysis_Charts/`)
1. `01_age_salary_histograms.png` — Age (symmetric) & Annual Salary (right-skewed) histograms with KDE and mean/median markers.
2. `02_attendance_experience_histograms.png` — Attendance (%) and Experience (Years) histograms with KDE.
3. `03_outlier_boxplots.png` — 2×2 boxplots inspecting salary/attendance/performance across departments and attrition status (marking Operations salary outliers).
4. `04_scatter_relationships.png` — Bivariate scatter/regression plots (Age vs. Experience, Experience vs. Salary, Attendance vs. Performance).
5. `05_department_distribution_attrition.png` — Uniform department headcount (*n* = 20 each) vs. department attrition rates (10%–35%).
6. `06_correlation_heatmap.png` — Side-by-side Pearson (*r*) and Spearman ($\rho$) correlation matrices.
7. `07_salary_by_job_role.png` — Mean annual salary across all 25 job roles ($\eta^2 = 0.8736$).
8. `08_performance_by_gender_and_attrition.png` — Performance rating disparities across Attrition Status (*p* = 0.036) and Gender (*p* = 0.0003).
9. `09_cross_sectional_joining_cohorts.png` — Cross-sectional hire-year cohort profile (2016–2025), explicitly distinguished from longitudinal time-series trends.

---

## How to Reproduce the Analysis

### 1. Prerequisites
Ensure Python 3.10+ is installed along with required packages:
```bash
pip install pandas numpy scipy matplotlib seaborn openpyxl jupyter nbconvert ipykernel python-docx
```

### 2. Verify Primary Dataset Location
Keep `HR_Cleaned_Dataset.xlsx` in the project root (`d:\HR_Data_Cleaning_Week1\`).

### 3. Execute the Jupyter Notebook
Run the entire notebook from top to bottom (re-generating all outputs, charts in `HR_Analysis_Charts/`, and `Week2_Statistical_Summary.xlsx`):
```bash
python -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=180 Week2_Statistical_Analysis.ipynb
```
Or open interactively:
```bash
jupyter notebook Week2_Statistical_Analysis.ipynb
```

### 4. Key Methodology Notes
- **Random Seed:** Fixed at `RANDOM_SEED = 42` for reproducible bootstrap confidence intervals and 10,000-iteration Monte Carlo permutation Chi-Square p-values.
- **Significance Level:** $\alpha = 0.05$, paired with effect sizes (Cohen's *d*, rank-biserial *r*, $\eta^2$, Cramér's *V*, Pearson *r*, Spearman $\rho$) and 95% confidence intervals.
- **Cross-Sectional Scope:** `Joining Date` reflects hire cohorts at a single snapshot rather than repeated longitudinal observations over time.
