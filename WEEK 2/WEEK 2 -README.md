# WEEK 2: TELCO CUSTOMER CHURN ANALYSIS

## 1\. Project Overview

Telco Customer Churn Analysis is a data analysis and machine learning project that focuses on identifying customers who are likely to leave a telecommunications company.

The project uses customer information such as tenure, monthly charges, total charges, contract type, and internet service to understand customer churn.

## 2\. Objectives

* Load and understand the customer churn dataset.
* Perform basic data exploration.
* Check missing values and data types.
* Select important features for analysis.
* Convert the TotalCharges column into numeric format.
* Prepare input and output variables for machine learning.

## 3\. Dataset Description

The project uses the **Telco Customer Churn Dataset**.

* Total Records: 7,043
* Total Columns: 21
* Target Variable: Churn

Important columns used:

* Tenure
* MonthlyCharges
* TotalCharges
* Contract
* InternetService
* Churn

## 4\. Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Scikit-learn
* Jupyter Notebook

## 5\. Project Workflow

### Step 1: Import Libraries

Imported NumPy, Pandas, Matplotlib, and machine learning libraries.

### Step 2: Load Dataset

Loaded the Telco Customer Churn dataset using Pandas.

### Step 3: Data Exploration

* Checked dataset shape.
* Viewed column information.
* Checked missing values.
* Examined data types.

### Step 4: Data Preprocessing

Selected important columns and converted the TotalCharges column into numeric format using Pandas.

### Step 5: Feature Selection

Selected customer details as input features (X) and Churn as the target variable (y).

The Churn column was converted into numerical values:

* Yes = 1
* No = 0

## 6\. Machine Learning Algorithm

Logistic Regression was imported for the planned customer churn prediction task.

The notebook also imports train\_test\_split, accuracy\_score, and confusion\_matrix for model evaluation. However, model training and evaluation are not completed in the current notebook.

## 7\. Expected Outcome

The project prepares customer data for a machine learning model that can help identify customers who may leave a telecommunications service.

## 8\. Conclusion

This project demonstrates the basic steps of customer churn analysis, including data loading, exploration, preprocessing, and feature selection. It provides a foundation for developing a customer churn prediction model.

## 9\. How to Run the Project

1. Install Python.
2. Install the required libraries.
3. Open Jupyter Notebook.
4. Load the Telco Customer Churn dataset.
5. Open the Week 2 notebook.
6. Run the cells in order.

**Install required libraries:**

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
```

