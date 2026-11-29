# Employee Turnover Prediction System

## Project Overview
An end-to-end Machine Learning project that predicts whether an employee is likely to leave a company based on factors such as job satisfaction, salary, age, work-life balance, performance, and training hours.

The project uses Logistic Regression with L1 and L2 regularization to compare model performance and identify a suitable prediction model.

## Business Problem
TalentCore Pvt. Ltd. is experiencing an increase in employee resignations, resulting in higher recruitment costs, project delays, and loss of skilled employees.

This project aims to use machine learning to identify employees who may be at risk of leaving, helping the company make better employee retention decisions.

## Project Objectives
- Analyze employee-related factors.
- Prepare and clean the dataset.
- Apply feature engineering.
- Build a baseline Logistic Regression model.
- Compare L1 and L2 regularization.
- Evaluate models using classification metrics.
- Recommend the best-performing model.

## Dataset Description
The dataset contains **900 employee records** and **16 columns**, including 15 input features and one target variable.

### Features
- Job_Satisfaction
- Performance_Rating
- Years_At_Company
- Work_Life_Balance
- Distance_From_Home
- Monthly_Income
- Education_Level
- Age
- Num_Companies_Worked
- Employee_Role
- Annual_Bonus
- Training_Hours
- Department
- Annual_Bonus_Squared
- Annual_Bonus_Training_Hours_Interaction

### Target Variable
**Employee_Turnover**
- `1` = Employee Left
- `0` = Employee Stayed

## Technologies & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Machine Learning Methodology

1. Data Loading
2. Exploratory Data Analysis (EDA)
3. Data Preprocessing
4. Feature Engineering
5. Train-Test Split (80/20)
6. Model Training
7. Model Evaluation
8. Model Comparison

## Models Implemented

### 1. Baseline Logistic Regression
A standard Logistic Regression model used as the baseline for comparison.

### 2. L1 Regularization (Lasso)
Logistic Regression with L1 regularization, which can reduce less important feature coefficients to zero.

### 3. L2 Regularization (Ridge)
Logistic Regression with L2 regularization, which penalizes large coefficients to reduce overfitting.

## Evaluation Metrics
The models were evaluated using:

- **Accuracy:** Overall percentage of correct predictions.
- **Precision:** Percentage of predicted resignations that were correct.
- **Recall:** Percentage of actual resignations correctly identified.
- **F1 Score:** Balance between precision and recall.

## Model Performance Comparison

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Baseline | 88.15% | 89.23% | 86.57% | 87.88% |
| L1 Regularization | 88.15% | 89.23% | 86.57% | 87.88% |
| L2 Regularization | 88.15% | 89.23% | 86.57% | 87.88% |

## Recommended Model

**Baseline Logistic Regression**

All three models achieved identical evaluation scores on the test dataset.

The Baseline Logistic Regression model was selected because it achieved the same performance without additional regularization.

### Final Performance
- Accuracy: 88.15%
- Precision: 89.23%
- Recall: 86.57%
- F1 Score: 87.88%

## Key Findings
- The baseline model achieved 88.15% accuracy.
- L1 and L2 regularization produced identical evaluation results.
- Regularization did not provide a measurable improvement in this experiment.
- The selected model can help identify employees who may be at risk of leaving.

## Project Structure

```text
Employee-Turnover-Prediction/
│
├── dataset/
│   └── employee_turnover.csv
│
├── notebooks/
│   └── employee_turnover_prediction.ipynb
│
├── README.md
└── requirements.txt
```

## Installation & Usage

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Employee-Turnover-Prediction.git
```

### 2. Navigate to the Project Directory

```bash
cd Employee-Turnover-Prediction
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Notebook

```bash
jupyter notebook
```

Open the notebook and run the cells to explore the analysis and model implementation.

## Future Improvements
- Apply feature scaling and compare its impact.
- Improve categorical feature encoding.
- Experiment with other classification algorithms.
- Perform hyperparameter tuning.
- Explore feature importance and employee turnover patterns.
- Develop a simple interface for employee turnover predictions.

## Project Information
- **Project Type:** Academic Minor Project
- **Domain:** Machine Learning
- **Problem Area:** Human Resource Analytics
- **Primary Algorithm:** Logistic Regression
- **Regularization Techniques:** L1 and L2
- **Dataset Size:** 900 records

---

*Developed as a Machine Learning academic project.*
