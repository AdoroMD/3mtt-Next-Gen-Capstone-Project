# 3mtt-Next-Gen-Capstone-Project
3MTT Data Science Capstone Project on Daily Sales ETL Pipeline, demonstrating exploratory data analysis and machine learning skills

3MTT Data Science Capstone Project

Daily Sales ETL Pipeline

Project Overview

This project was completed as my capstone project under the 3MTT Data Science Programme.

The project focuses on developing a Daily Sales ETL Pipeline using Python to clean, transform and analyse retail sales data, explore sales patterns and apply machine learning techniques for sales prediction.

It demonstrates my practical application of data analysis and data science skills, from raw data preparation to predictive modelling and deployment of an interactive web application.

Project Objectives

- Clean and prepare raw sales data for analysis.
- Identify and handle missing values and duplicate records.
- Perform exploratory data analysis (EDA).
- Explore sales patterns and business insights.
- Develop a machine learning model for net sales prediction.
- Evaluate model performance using regression metrics.
- Develop an interactive Streamlit application.

Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Streamlit

Project Workflow

1. Data Cleaning and Preprocessing

The original dataset contained 1,500 records and 19 columns.

The data preparation process involved:

- Identifying and removing duplicate records.
- Handling missing values.
- Filling 370 missing promotion entries with "No promotion".
- Checking data consistency and preparing the dataset for analysis.

The cleaned dataset contained 1,483 records and 19 columns, with no remaining missing values or duplicate records.

2. Exploratory Data Analysis (EDA)

Exploratory data analysis was performed to understand the dataset, examine sales patterns and identify useful insights.

Some key findings included:

- Return rate: 24.88%.
- Average delivery time: approximately 6.04 days.
- Net sales represented by the total price variable.

3. Machine Learning

A Random Forest Regressor was developed to predict net sales.

The selected model (Model C) used 100 estimators and included relevant features such as promotion and customer type.

Care was taken to exclude shipping cost and lag-based features that could introduce data leakage.

4. Model Evaluation

The selected model produced the following evaluation results:

Evaluation Metric| Result
MAE| 1,882.70
RMSE| 2,326.90
R²| 0.0116

The results indicate that the model had limited predictive explanatory power. This provides an opportunity for further feature investigation and model improvement.

Project Deliverables

The project includes:

- A Jupyter Notebook documenting the data science workflow.
- A cleaned sales dataset.
- A trained machine learning model.
- Sales prediction output.
- An interactive Streamlit web application.

Project Links

📂 Complete Capstone Project:
[Google Drive Link – Insert Here]

💻 Live Streamlit Application:
[Streamlit App Link – Insert Here]

Key Learning Outcomes

This project strengthened my practical understanding of:

- Data cleaning and preprocessing.
- Exploratory data analysis.
- Data visualisation.
- Feature selection and engineering.
- Machine learning and regression modelling.
- Model evaluation and interpretation.
- Streamlit application development.

Conclusion

This capstone project provided an opportunity to apply the knowledge gained during my 3MTT Data Science training to a practical project.

It strengthened my ability to work through an end-to-end data science workflow, identify challenges, interpret results and communicate findings.

I look forward to building on this experience through continuous learning and practical projects.

---

A HEARTFELT APPRECIATION ❤️

I sincerely appreciate the 3MTT programme for providing me with this opportunity to learn, grow and develop practical technology skills.

My special appreciation goes to my mentor, Dr Victor Araoye, and Barr. Pius for their guidance, encouragement and support throughout my learning journey.

I am equally grateful to Black Innovation Africa (BIA), Plateau State, my learning hub, for providing a supportive learning environment throughout the programme.

To the 3MTT Community Manager for Plateau State, Mr Victor (Ninjabox), thank you for your encouragement, support and commitment to the 3MTT community.

And to my fellow colleagues, it was great learning with you all, you made my learning journey easier and fun. I appreciate you all.

I do not take your contributions for granted. Thank you all for being part of my learning journey.

---

Author: Melisa Adoro David
Programme: 3MTT Data Science Programme
