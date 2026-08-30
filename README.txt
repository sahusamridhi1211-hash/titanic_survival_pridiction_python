# 🚢 Titanic Survival Prediction

## CodSoft Data Science Internship - Task 1

### 📌 Project Overview

This project is part of the **CodSoft Data Science Internship**.

The objective of this project is to build a machine learning model that predicts whether a passenger survived the Titanic disaster based on passenger information such as passenger class, gender, age, family details, fare, and embarkation port.

---

## 🎯 Objective

To develop a supervised machine learning classification model that predicts whether a Titanic passenger:

- Survived
- Did Not Survive

---

## 📊 Dataset

The project uses the **Titanic Dataset**, which contains information about passengers who were aboard the RMS Titanic.

The dataset contains **891 passenger records** and **12 columns**.

### Important Features

| Feature | Description |
|---|---|
| Pclass | Passenger class |
| Sex | Gender of passenger |
| Age | Age of passenger |
| SibSp | Number of siblings/spouses aboard |
| Parch | Number of parents/children aboard |
| Fare | Passenger fare |
| Embarked | Port of embarkation |

### Target Variable

**Survived**

- `0` = Did Not Survive
- `1` = Survived

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 🤖 Machine Learning Algorithm

### Random Forest Classifier

A Random Forest Classifier was used to predict whether a passenger survived based on the selected passenger features.

---

## 🔄 Project Workflow

1. Import required libraries
2. Load the Titanic dataset
3. Explore the dataset
4. Analyze dataset information
5. Check for missing values
6. Visualize survival distribution
7. Analyze survival by gender
8. Analyze survival by passenger class
9. Select relevant features
10. Handle missing values
11. Encode categorical variables
12. Split data into training and testing sets
13. Train the Random Forest model
14. Generate predictions
15. Evaluate model performance
16. Create a confusion matrix
17. Analyze feature importance
18. Test a sample passenger

---

## 📈 Model Evaluation

The dataset was divided into:

- **80% Training Data**
- **20% Testing Data**

The model was evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

### Model Accuracy

**81.01%**

### Classification Report

| Class | Precision | Recall | F1-Score |
|---|---:|---:|---:|
| Did Not Survive (0) | 0.83 | 0.87 | 0.85 |
| Survived (1) | 0.78 | 0.71 | 0.74 |
| **Overall Accuracy** | | | **0.81** |

---

## 📊 Data Analysis

Several visualizations were created to understand the Titanic dataset, including:

- Survival distribution
- Survival by gender
- Survival by passenger class
- Feature importance

These visualizations helped identify patterns in passenger survival.

---

## 🧹 Data Preprocessing

The following preprocessing techniques were applied:

- Missing values in `Age` were replaced using the median.
- Missing values in `Embarked` were replaced using the most frequent value.
- Categorical variables such as `Sex` and `Embarked` were converted into numerical values using one-hot encoding.
- The dataset was divided into training and testing sets.

---

## 📁 Project Structure

```text
Task_Titanic/
│
├── train.csv
├── Titanic_Survival_Prediction.ipynb
└── README.md