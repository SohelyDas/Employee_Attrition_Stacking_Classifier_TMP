# Employee Attrition Prediction using Stacking Classifier
**Author:** Sohely Das | The Manhattan Project | Project 10

## Problem statement
Benchmark historical employee attrition classification using four tuned base learners, simple logistic stacking, and nested SVM stacking. Academic analysis only.

## Workflow
EDA, cleaning, fold-local preprocessing, randomized hyperparameter tuning, out-of-fold stacking, validation-only threshold selection, independent test metrics, permutation importance and aggregate subgroup audit.

## Actual findings
- 1,470 records; 237 attrition cases (16.12%). Development/validation/test: 882/294/294.
- Tuned base learners: Random Forest, Gradient Boosting, LightGBM, XGBoost; each optimized by stratified 3-fold CV.
- Simple stack test ROC-AUC 0.7979, average precision 0.5475.
- Nested stack test ROC-AUC 0.8122, average precision 0.6158.
- Selected stack by validation AP: Nested stacking; validation-selected cutoff 0.26.
- Held-out selected cutoff: accuracy 84.01%, precision 50.00%, recall 55.32%, F1 0.5253, ROC-AUC 0.8122, average precision 0.6158.
- Top validation permutation features: OverTime, EnvironmentSatisfaction, JobSatisfaction, JobInvolvement, RelationshipSatisfaction. Importance is model-specific and noncausal.

## Recommendations and limitations
- Investigate aggregate workplace satisfaction, overtime, compensation and work-life balance through voluntary feedback and controlled workplace improvements.
- Prefer simpler architectures when nested stacking does not provide meaningful validation benefit; monitor calibration and uncertainty in future independent samples.
- Do not make employment decisions based on predictions. The small, imbalanced, historical dataset has no prospective validation, and demographic exclusion alone does not ensure fairness. Subgroup metrics are exploratory and noisy.
- Compact tuning and a single held-out split limit generalization. No individual predictions or employment decision deployment are released.

## Reproduce
Open Employee_Attrition_Stacking_Classifier.ipynb in Google Colab, upload HR_Employee_Attrition.csv and run all cells. Dependencies: pandas, numpy, matplotlib, seaborn, scikit-learn, lightgbm and xgboost. The original uploaded CSV is included unchanged with a simplified filename.
