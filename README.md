# upstart-task-04-capstone-analysis
Capstone public biological dataset analysis addressing a defined biological question using hypothesis testing, multiple-testing correction, and cautious interpretation of limitations and confounders.
# Task 04: Capstone — Public Dataset Analysis

## 1. Stated Biological Question
Which quantitative cellular and nuclear morphology phenotypes differ significantly between **Malignant** ($n = 212$) and **Benign** ($n = 357$) breast mass biopsy samples in a public clinical dataset, and which differences remain statistically robust after controlling for multiple hypothesis testing?

## 2. Dataset & Statistical Methodology
* **Public Dataset:** UCI / Wisconsin Diagnostic Breast Cancer public dataset (`N = 569` patient fine-needle aspirate samples; `30` quantitative cellular/nuclear features).
* **Statistical Test:** Two-sided Mann–Whitney $U$ test comparing Malignant vs. Benign distributions across all 30 features (chosen because biological measurements are non-normally distributed).
* **Multiple-Testing Control:** Benjamini–Hochberg False Discovery Rate (**BH-FDR**, $\alpha = 0.05$) applied across all 30 tests to control expected false positives.
* **Files Included:**
  * `capstone_analysis.ipynb` (or `.py`): Reproducible analysis script.
  * `capstone_statistical_results.csv`: Full table of group means, $\log_2$ fold changes, raw $p$-values, and FDR-adjusted $q$-values.

## 3. Key Results & Cautious Biological Interpretation
Out of 30 tested features, **27 features** remain statistically significant after Benjamini–Hochberg FDR correction ($q < 0.05$), led by nuclear size and contour irregularity metrics (`worst perimeter`, `worst radius`, `worst area`, `worst concave points`, and `mean concave points`, all $q < 10^{-60}$). Biologically, enlarged nuclear dimensions and irregular nuclear borders reflect well-established hallmarks of malignancy, including chromatin disorganization, altered nuclear envelope architecture, and dysregulated cell-cycle progression.

## 4. Limitations & Confounders
* **Observational & Diagnostic Scope:** Associations in cross-sectional biopsy measurements identify phenotypic correlates of malignancy rather than causal molecular drivers.
* **Unmeasured Clinical Confounders:** Patient age, tumor stage, molecular subtype (e.g., ER/PR/HER2 status), and biopsy collection batch are not available in this public feature table and may confound effect sizes.
* **Feature Collinearity:** Several radius, perimeter, and area measurements are geometrically correlated, meaning multiple significant hits partially reflect shared underlying nuclear size variation rather than 27 independent biological pathways.
