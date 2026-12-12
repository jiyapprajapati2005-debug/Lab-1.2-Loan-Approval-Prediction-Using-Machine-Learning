Lab-1.2-Loan-Approval-Prediction-Using-Machine-Learning
Analyzed the Loan Approval Dataset using Python and Machine Learning. Applied Logistic Regression, Decision Tree, Random Forest, and Linear Regression. Decision Tree and Random Forest achieved the highest classification accuracy of 97.78%, while Linear Regression achieved an R-squared value of 85.52%.

Loan Approval Prediction Using Machine Learning

Project Overview
This project focuses on predicting loan approval status using Machine Learning techniques. The analysis uses applicant information such as annual income, loan amount, CIBIL score, employment status, education, dependents, and asset values to identify whether a loan application is likely to be approved or rejected.

Objectives
- Analyze and clean the loan approval dataset.
- Handle categorical variables using Label Encoding.
- Prepare and scale data for machine learning.
- Build classification models to predict loan approval.
- Compare model performance using accuracy and classification reports.
- Identify important features influencing loan approval.
- Apply Linear Regression to predict loan amounts.

Dataset Information
- Dataset: Loan Approval Dataset
- Total Records: 4,269
- Features: Applicant details, financial information, assets, and credit score.
- Target Variable: `loan_status`

Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Google Colab / Jupyter Notebook

Methodology
1. Imported the required Python libraries.
2. Loaded and explored the dataset.
3. Checked missing values and duplicate records.
4. Cleaned column names and encoded categorical variables.
5. Divided the classification dataset into 80% training and 20% testing data.
6. Applied StandardScaler to numerical features.
7. Built Logistic Regression, Decision Tree, and Random Forest models.
8. Evaluated models using accuracy, precision, recall, and F1-score.
9. Analyzed feature importance using Random Forest.
10. Applied Linear Regression to predict loan amounts.

Model Performance
| Classification Model | Accuracy |
|---|---:|
| Logistic Regression | 90.52% |
| Decision Tree | 97.78% |
| Random Forest | 97.78% |

**Best Classification Performance:** Decision Tree and Random Forest achieved the highest accuracy of approximately 97.78%.

Regression Results

Linear Regression was used to predict loan amounts.

- RMSE: 3,397,790.81
- R-squared: 0.8552 (approximately 85.52%)

Key Findings
- Decision Tree and Random Forest performed better than Logistic Regression in this dataset.
- CIBIL score, income, loan amount, and asset values are among the financial variables considered by the models.
- Random Forest feature importance analysis helps identify influential prediction features.
- Linear Regression explained approximately 85.52% of the variation in loan amounts on the test dataset.

Conclusion
This project demonstrates how Machine Learning can support loan approval analysis and loan amount prediction. Classification models help predict approval status, while Linear Regression estimates loan amounts based on applicant information.
