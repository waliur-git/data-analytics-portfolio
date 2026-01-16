Project Title: Predicting Employee Attrition at Salifort Motors
📌 Project Overview
The goal of this project was to analyze a dataset from Salifort Motors, a large consulting firm, to identify the factors driving employee turnover. By building a predictive model, I aimed to provide data-driven recommendations to the HR department to improve employee retention and satisfaction.

🏢 Business Problem
Salifort Motors is experiencing high turnover, which is costly in terms of recruitment, training, and lost productivity. The HR department wanted to understand why employees leave and which employees are most likely to quit in the future.

📊 Data Understanding
The dataset consists of approximately 15,000 employee records with the following features:

Satisfaction Level: Self-reported employee satisfaction (0–1).

Last Evaluation: Performance score at the last review (0–1).

Number of Projects: Count of projects assigned to the employee.

Average Monthly Hours: Average hours worked per month.

Tenure: Number of years at the company.

Work Accident: Whether the employee had a work accident (0/1).

Left: Whether the employee left the company (Target variable).

Promotion: Whether the employee was promoted in the last 5 years.

Department: The specific department the employee works in.

Salary: Salary level categorized as low, medium, or high.

🛠️ Methodology (PACE Framework)
1. Plan
Identified the stakeholders (HR Department).

Defined the primary objective: Build a model to predict whether an employee will leave.

2. Analyze (EDA)
Data Cleaning: Checked for missing values and duplicates.

Univariate Analysis: Analyzed the distribution of workload and satisfaction.

Bivariate Analysis: Investigated the relationship between satisfaction, workload, and turnover.

3. Construct
Feature Engineering: Encoded categorical variables (Department, Salary).

Modeling: Developed and compared multiple models, including:

Logistic Regression (Baseline)

Random Forest

XGBoost

Hyperparameter Tuning: Optimized models using GridSearchCV.

4. Execute
Evaluation: Assessed models using Accuracy, Precision, Recall, F1-score, and AUC.

Interpretation: Analyzed feature importance to understand the key drivers of churn.

📈 Key Insights & Results
Top Predictors: The most critical factors predicting turnover were Satisfaction Level, Tenure, and Workload (Average Monthly Hours and Number of Projects).

Overworked Employees: Employees working more than 250 hours per month or handling 6-7 projects were significantly more likely to leave.

Under-challenged Employees: Conversely, employees with very low workloads and low tenure also showed higher churn rates.

Model Performance: The champion model (e.g., Random Forest/XGBoost) achieved high predictive power, allowing HR to proactively identify at-risk employees.

💡 Recommendations
Cap Workload: Limit the number of projects to a maximum of 5 to prevent burnout.

Reward Tenure: Implement retention programs for employees reaching the 3-4 year mark.

Investigate Low Satisfaction: Conduct stay-interviews for employees with high performance but low satisfaction scores.