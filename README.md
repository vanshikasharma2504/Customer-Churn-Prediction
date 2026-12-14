# 📊 Customer Churn Prediction (Telecom)

## 📌 Project Overview

This project focuses on predicting customer churn in the telecommunications industry using Machine Learning techniques.

Customer churn refers to customers discontinuing a company's services. The objective is to identify customers who are likely to leave so that businesses can take preventive actions and improve customer retention.

The project uses customer demographic, account, and service-related information to build classification models that predict whether a customer will stay or churn.

## 🎯 Objectives

- Analyze customer data to identify churn patterns.
- Perform data cleaning and exploratory data analysis.
- Identify important factors influencing customer churn.
- Build and compare multiple machine learning classification models.
- Evaluate models using appropriate performance metrics.
- Select a suitable model and decision threshold using validation data.

## 📂 Dataset Information

The project uses the **Telco Customer Churn Dataset**.

| Description | Value |
|---|---:|
| Total Customers | 7,043 |
| Total Features | 33 |
| Churn Rate | Approximately 26.5% |
| Non-Churn Rate | Approximately 73.5% |

**Target Variable: `Churn Value`**

- `0` – Customer stayed
- `1` – Customer churned

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Jupyter Notebook

## ⚙️ Project Workflow

### 1. Data Loading and Exploration
- Loaded the telecom customer dataset.
- Examined dataset dimensions, feature types, and distributions.
- Analyzed customer churn patterns.

### 2. Data Cleaning and Preprocessing
- Handled missing values in the `Total Charges` column.
- Removed irrelevant customer identifiers and location-related columns.
- Excluded target-related features such as `Churn Label`, `Churn Score`, `Churn Reason`, and `CLTV` to prevent data leakage.
- Prepared numerical and categorical features for model training.

### 3. Exploratory Data Analysis (EDA)
- Analyzed the distribution of churned and retained customers.
- Explored relationships between customer services, account information, and churn.
- Identified patterns associated with customer retention and churn.

### 4. Model Development

Implemented and compared the following classification models:

- Logistic Regression
- Random Forest Classifier
- Hist Gradient Boosting Classifier

A majority-class baseline was also used for comparison.

### 5. Model Evaluation

The dataset was divided into three stratified subsets:

| Dataset | Proportion |
|---|---:|
| Training | 60% |
| Validation | 20% |
| Testing | 20% |

To prevent data leakage:
- Preprocessing was fitted only on training data using Scikit-learn Pipelines.
- Model selection and decision threshold selection were performed using validation data.
- The test dataset was reserved for final evaluation and used only once.

## 📈 Model Performance

The following are the validation ROC-AUC results:

| Model | Validation ROC-AUC |
|---|---:|
| Majority Class Baseline | 0.500 |
| Logistic Regression | 0.850 |
| Random Forest | 0.851 |
| Hist Gradient Boosting | 0.857 |

Hist Gradient Boosting achieved the highest validation ROC-AUC among the evaluated models.

**Evaluation Metrics:**

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Precision-Recall Curve
- Confusion Matrix

Special attention was given to recall and precision because identifying customers likely to churn while controlling false alarms is important for customer retention strategies.

## ⚠️ Challenges and Limitations

**Challenges:**
- Handling missing values and mixed data types.
- Preventing data leakage from target-related features.
- Handling the imbalance between churned and retained customers.
- Balancing precision and recall when selecting the decision threshold.

**Limitations:**
- The analysis is based on a single telecom customer dataset.
- Model performance may vary on data from other telecom companies.
- Further cross-validation and hyperparameter tuning could improve model generalization.

## ▶️ How to Run the Project

1. Clone or download this repository.
2. Open `CustomerChurnPrediction_Full.ipynb` in Google Colab or Jupyter Notebook.
3. Upload the telecom customer churn dataset.
4. Update the dataset path if required.
5. Execute the notebook cells sequentially.

## 📁 Repository Structure

```text
Customer-Churn-Prediction/
│
├── CustomerChurnPrediction_Full.ipynb
├── README.md
└── .gitignore
```

## 👩‍💻 Author

**Vanshika Sharma**

Integrated M.Tech – Computer Science and Engineering  
Specialization: Computational and Data Science

GitHub: https://github.com/vanshikasharma2504

---

*This project demonstrates the practical application of Machine Learning, data preprocessing, classification, and model evaluation techniques for customer churn prediction.*
