# Healthcare Employee Attrition Prediction & AI Strategy

## Project overview

This collaborative Business Intelligence capstone evaluates whether machine learning can identify patterns associated with healthcare employee attrition and provide useful information for workforce retention planning. The project covers business problem framing, model development, evaluation, operational planning and responsible AI governance.

**Executive recommendation: GO WITH CONDITIONS.** Approve a six-month silent validation pilot using actual healthcare employee data before considering operational use.

## Dataset

The Employee Attrition for Healthcare dataset contains 1,676 synthetic employee records and 35 variables.

- Retained employees: 1,477 (88.13%)
- Employee attrition: 199 (11.87%)
- Target variable: Attrition (Yes/No)
- Missing values: None identified
- Dataset file: `watson_healthcare_modified.csv`

### Data source

- Dataset: [Employee Attrition for Healthcare](https://www.kaggle.com/datasets/jpmiller/employee-attrition-for-healthcare)
- Published by: jpmiller on Kaggle
- License: CC0 (Public Domain), as documented during project development
- Data type: Synthetic employee and workplace data

Some attrition outcomes were modified within the source dataset to improve model performance. This limits real-world generalizability and reinforces the need for validation using actual healthcare workforce data.

## Methodology

- Exploratory analysis, data quality checks and removal of identifiers and constant predictors
- One-hot encoding and numerical standardization for logistic regression
- Stratified 80/20 train-test split and five-fold stratified cross-validation
- Logistic Regression and Random Forest comparison against a majority-class baseline
- Reduced models excluding age, gender and marital status
- Classification threshold analysis and predictor sensitivity testing

## Model performance

Reported evaluation results at the standard classification threshold:

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
| --- | ---: | ---: | ---: | ---: | ---: |
| Majority-class baseline | 88.1% | N/A | 0% | N/A | N/A |
| Logistic Regression | 91.4% | 67.7% | 52.5% | 59.2% | 0.893 |
| Random Forest | 90.2% | 70.6% | 30.0% | 42.1% | 0.901 |
| **Reduced Logistic Regression** | **92.3%** | **75.0%** | **52.5%** | **61.8%** | **0.889** |

The selected model identified 21 of 40 departures, missed 19 and incorrectly flagged seven employees. Recall and the consequences of missed departures were important considerations beyond accuracy. Overtime was an important predictor, but this does not establish causality.


## Analytical visualizations

### Feature importance

Permutation importance evaluates how individual predictors contribute to logistic regression performance.

![Logistic Regression Permutation Importance](logistic_permutation_importance.png)

### Overtime and employee attrition

Employees working overtime experienced higher observed attrition rates in the synthetic dataset.

![Attrition Rate by Overtime Status](attrition_by_overtime.png)

### Department-level analysis

Comparing attrition rates across departments and overtime status illustrates how workforce analytics could support more targeted HR investigations.

![Attrition Rate by Department and Overtime Status](attrition_by_department_overtime.png)

These findings represent associations within synthetic data and do not establish causality.

## Business recommendation and governance

The proposed six-month silent pilot would generate monthly predictions using actual employee data, compare predictions with observed departures, evaluate fairness and operational costs, and assess incremental value beyond existing HR practices. No individual employee follow-up would be triggered by pilot predictions.

Any subsequent operational use would require separate approval, restricted access, human oversight and safeguards against adverse employment decisions. Department leadership would receive appropriately aggregated findings. A separate evaluation would be needed to establish whether model-informed support reduces voluntary turnover; the team's proposed 20% relative reduction is a future target, not an achieved result.

## Project deliverables

- [Complete Python analysis and modeling notebook](employee_attrition_analysis.ipynb)

- [Final executive presentation](final_presentation.pdf)
- [Problem framing](problem_framing.pdf)
- [Model development and evaluation](model_development_and_evaluation.pdf)
- [Operationalization plan](operationalization_plan.pdf)
- [Team executive recommendation](executive_recommendation.pdf)
- [Individual executive decision brief by India Ehrhardt](individual_executive_brief.pdf)
- [Synthetic dataset](watson_healthcare_modified.csv)

## Individual perspective

India's individual executive brief proposes an aggregate-first approach to HR reporting, a separate controlled evaluation of department-level retention outcomes at a 5% significance level, and explicit financial, privacy and fairness decision criteria. This individual proposal is distinct from the team's operational recommendation.

## Limitations and reproducibility

The dataset is synthetic, predictor timing is unknown, and removing sensitive variables does not eliminate proxy bias. Real-world performance, retention improvements and ROI have not been established. Results above are reported from the original team evaluation. The original team notebook includes exploratory analysis and model training. Install dependencies with `pip install -r requirements.txt` from the repository root, then open the notebook in Jupyter and run cells in order from the repository root. Original outputs are preserved; the adapted notebook has not been rerun to verify reproducibility.

## Contributors

Hannah Werden, India Ehrhardt and Mj Cruz. Collaborative CIS 4070 capstone, Metropolitan State University of Denver, Fall 2026. The individual executive decision brief was authored by India Ehrhardt.

