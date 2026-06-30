# Employee-Attrition-Prediction-using-Machine-Learning
Machine Learning system that predicts whether an employee is likely to leave the company based on factors like job satisfaction, salary, work-life balance, years at the company, and performance ratings.
Purpose
This project analyzed employee data to identify patterns associated with employees leaving the company (attrition). The goal is to help HR proactively retain valuable employees and reduce recruitment and training costs.

Key Findings
• Around 16% of employees in the dataset left the company, indicating attrition is relatively uncommon but significant.
• Employees who worked frequent overtime, reported lower job satisfaction or work-life balance, and had lower monthly income were more likely to leave.
• Attrition was highest in certain job roles, particularly within Sales-related positions, suggesting targeted retention efforts would be more effective than company-wide initiatives.
• Many employees who left had relatively fewer years at the company, highlighting the importance of early-career engagement.

Model Outcome
Three machine learning models were evaluated: Logistic Regression, Random Forest, and Gradient Boosting. The best-performing model achieved the strongest balance of precision, recall, and ROC-AUC, making it the most suitable for identifying employees at risk of leaving while minimizing false alarms.

Recommendations for HR
1. Prioritize retention conversations with employees showing multiple risk factors such as overtime, low satisfaction, and shorter tenure.
2. Review workload and work-life balance policies, especially for high-attrition departments and job roles.
3. Strengthen onboarding, mentoring, and career development during employees' first few years.
4. Use the prediction model as an early-warning tool alongside manager feedback rather than as the sole basis for HR decisions.

Limitation
The model identifies statistical patterns from historical data and cannot capture every reason an employee may leave, such as personal circumstances or external job opportunities. It should support, not replace, human judgment.
