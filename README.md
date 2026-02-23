Human Resources Analyst: Employee Attrition & Diversity Analysis
📌 Project Overview
This project focuses on analyzing a synthetic Human Resources dataset to provide data-driven insights into employee demographics, turnover rates, and performance metrics. The primary goal is to help HR departments make informed decisions regarding talent retention and recruitment strategies.





🎯 Objectives

Diversity Profiling: Analyze the organization's diversity across gender and ethnicity.



Attrition Analysis: Identify the core reasons for employee termination and predict high-risk zones.




Recruitment Optimization: Evaluate the best recruiting sources for long-term retention.





Managerial Impact: Explore the relationship between leadership (managers) and employee performance scores.




Pay Equity: Assess whether compensation is distributed equitably across departments.

🛠️ Tools & Technologies
Language: Python

Libraries: Pandas (Data Manipulation), NumPy (Numerical Analysis), Seaborn & Matplotlib (Data Visualization)


Domain: Business Analytics / HR Analytics 

📂 Dataset Information
The dataset used in this project is the HR Dataset v14, created by Dr. Carla Patalano and Dr. Rich Huebner.



Content: It contains information on 300+ employees, including DOB, gender, department, position, salary, performance scores, and reasons for termination.



New Features: Includes employee engagement scores and absence records.



⚙️ Feature Engineering & Logic
To enhance the analysis, several "Calculated Fields" were engineered in Python:



Tenure in Years: Calculated from DateofHire and DateofTermination.



Disengagement Index: A ratio of Absences to SatisfactionScore to identify "quiet quitting".


Salary per Year of Experience: To check if veteran employees are compensated fairly relative to their tenure.


Retention Status: Categorizing employees as 'Active' or 'Terminated'.



📊 Key Insights from Visualizations

Departmental Risk: The Production department exhibits the highest attrition count, suggesting a need for workload review.



Source Quality: Referrals and LinkedIn are identified as top-performing recruitment sources for diverse and stable hiring.




Gender Diversity: The organizational profile shows a strong representation of female employees, though retention patterns vary.


🚀 How to Run the Project
Clone this repository.

Ensure you have the HRDataset_v14.csv in the same directory.

Open Human_Resources.ipynb in Jupyter Notebook or VS Code.

Run all cells to generate analysis and plots.

🤝 Acknowledgements
Special thanks to Dr. Carla Patalano and Dr. Rich Huebner for providing this dataset for learning purposes.

