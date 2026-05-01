# 15-Minute Presentation Outline

## Slide 1 — Title
Predictive Analytics System for Customer Churn Risk Assessment  
Industrial Practice Final Presentation  
Amanzholova Dilnaz

## Slide 2 — Workplace Overview
- Company: [Insert Company Name]
- Location: Astana, Kazakhstan
- Department: Data Analytics / IT Department
- Position: Data Analytics / Machine Learning Intern
- Advisor: [Insert Advisor Name], [Insert Technical Role]

## Slide 3 — Internship Objective
The objective was to develop a machine learning prototype for predicting customer churn risk using structured customer data.

## Slide 4 — Business Problem
Customer churn means that a customer stops using a service.
The company can use churn prediction to identify high-risk customers and plan retention actions.

## Slide 5 — Technologies Used
- Python
- pandas, NumPy
- scikit-learn
- matplotlib, seaborn
- Jupyter Notebook
- GitHub
- Overleaf / LaTeX

## Slide 6 — Dataset
Explain:
- number of rows and columns after running the notebook;
- target variable: Churn;
- examples of features: tenure, monthly charges, total charges, contract type, support calls.

## Slide 7 — ML Pipeline
Show `figures/ml_pipeline.png`.

Explain:
Data input → cleaning → preprocessing → model training → evaluation → interpretation.

## Slide 8 — Data Cleaning
Mention:
- duplicate removal;
- missing value handling;
- conversion of TotalCharges to numeric;
- target encoding: Yes = 1, No = 0.

## Slide 9 — Preprocessing
Explain:
- numerical features: median imputation + scaling;
- categorical features: most frequent imputation + one-hot encoding;
- ColumnTransformer and Pipeline were used to avoid data leakage.

## Slide 10 — Models
Models used:
- Logistic Regression as baseline;
- Random Forest as improved non-linear model.

## Slide 11 — Evaluation Metrics
Explain:
- Accuracy;
- Precision;
- Recall;
- F1-score;
- ROC-AUC.

For churn prediction, recall is important because missing a risky customer can be costly.

## Slide 12 — Results
Show your model comparison table.
After running code, insert real metrics from `model_results.csv`.

## Slide 13 — Feature Importance
Show `figures/feature_importance.png`.

Explain which features had the highest impact.

## Slide 14 — My Contribution
- Built the ML workflow;
- cleaned data;
- created preprocessing pipeline;
- trained and compared models;
- prepared visualizations;
- documented the work.

## Slide 15 — Challenges
- Mixed feature types;
- class imbalance;
- avoiding data leakage;
- making technical results understandable.

## Slide 16 — Reflection and Conclusion
This internship helped connect mathematics, statistics, and machine learning with real business analytics.
Future work: dashboard, model tuning, database integration, deployment.
