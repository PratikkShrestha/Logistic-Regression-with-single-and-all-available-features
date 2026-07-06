\# Heart Disease Prediction using Logistic Regression



\## Project Overview



This project applies \*\*Logistic Regression\*\* to predict the presence of heart disease using a medical dataset.



The goal is to understand the complete \*\*Machine Learning pipeline\*\* and compare:

\- A single-feature model (Cholesterol only)

\- A multi-feature model (all available features)



\---



\## Dataset



The dataset contains medical attributes such as:

\- Age

\- Sex

\- Blood Pressure

\- Cholesterol

\- Chest Pain Type

\- Maximum Heart Rate

\- Exercise Induced Angina

\- ST Depression

\- Thallium Test results



\*\*Target Variable:\*\*

\- Heart Disease  

&#x20; - 1 → Presence  

&#x20; - 0 → Absence  



\---



\## Machine Learning Pipeline



The project follows these steps:



1\. Data Collection  

2\. Data Cleaning  

3\. Feature Engineering  

4\. Model Selection (Logistic Regression)  

5\. Model Training  

6\. Model Evaluation  



\---



\## Models Implemented



\### Task 1: Single Feature Model

\- Feature: Cholesterol only

\- Goal: Predict heart disease using one biomarker



\### Task 2: Multiple Feature Model

\- Features: All available attributes

\- Goal: Improve prediction accuracy using full dataset



\---



\## Model Evaluation Results



| Metric      | Task 1 (Cholesterol only) | Task 2 (All features) |

|------------|--------------------------|------------------------|

| Accuracy   | \~0.57                    | \~0.85                  |

| Precision  | \~0.57                    | \~0.78                  |

| Recall     | \~0.16                    | \~0.91                  |

| F1-score   | \~0.25                    | \~0.84                  |



\---



\## Key Insights



\- Task 2 significantly outperforms Task 1

\- Using multiple features improves model learning

\- Cholesterol alone is not enough for accurate prediction

\- Recall improves greatly in multi-feature model (important for medical diagnosis)



\---



\## Visualizations Included



\- Confusion Matrix (Task 1 \& Task 2)

\- Sigmoid Curve (Task 1)

\- Performance Comparison Bar Chart



\---



\## Conclusion



Logistic Regression performs significantly better when trained on multiple features. This demonstrates that heart disease prediction is a \*\*multi-factor medical problem\*\*, not dependent on a single variable.



\---



\## Author



Pratik Shrestha

