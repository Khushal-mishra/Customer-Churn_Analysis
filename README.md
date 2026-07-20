# 📊 Customer Churn Analysis using SQL & Python

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![SQLite](https://img.shields.io/badge/Database-SQLite-green?logo=sqlite)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-blue)
![License](https://img.shields.io/badge/License-MIT-yellow)

An end-to-end **Customer Churn Analysis** project that leverages **SQL**, **Python**, and **Exploratory Data Analysis (EDA)** to uncover customer behavior, identify churn patterns, and generate actionable business insights.

---

# 📌 Project Overview

Customer churn directly impacts revenue and long-term business growth. This project demonstrates a complete data analytics workflow by integrating customer, subscription, and support data from a SQLite database.

The project focuses on:

- Extracting data using SQL
- Cleaning and preprocessing datasets
- Feature engineering
- Merging relational tables
- Calculating business KPIs
- Exploratory Data Analysis (EDA)
- Generating business insights
- Providing data-driven recommendations

---

# 🎯 Business Problem

Businesses often struggle to identify customers who are likely to discontinue their services.

This project answers questions such as:

- What is the overall customer churn rate?
- Which subscription plans have the highest churn?
- Which states experience the highest customer churn?
- How do customer complaints relate to churn?
- What are the monthly churn trends?
- Which business areas require immediate attention?

---

# 📂 Dataset

The analysis combines three relational datasets.

## 👤 Customer Dataset

- Customer ID
- Name
- Age
- Gender
- State
- Join Date

## 💳 Subscription Dataset

- Subscription Plan
- Monthly Charges
- Contract Type
- Payment Method
- Churn Status

## 🎧 Support Dataset

- Complaint Count
- Escalation Status
- Complaint Date

---

# 🛠 Tech Stack

- Python
- SQLite
- SQL
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

---

# 🔄 Project Workflow

```
SQLite Database
        │
        ▼
Data Extraction using SQL
        │
        ▼
Data Cleaning & Preprocessing
        │
        ▼
Feature Engineering
        │
        ▼
Merge Customer Tables
        │
        ▼
KPI Analysis
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Business Insights
        │
        ▼
Conclusion
```

---

# 📈 Key Performance Indicators

The following KPIs were calculated:

- Customer Churn Rate
- Customer Retention Rate
- Revenue by Subscription Plan
- Customer Count by Plan
- Complaint Analysis
- Monthly Churn Trend
- State-wise Churn Analysis

---

# 📊 Visualizations

## Customer Churn by Plan

![Plan Type](images/plan%20type.png)

---

## State-wise Churn

![State Wise](images/state%20wise.png)

---

## Monthly Churn Trend

![Monthly Churn](images/Monthly%20churn.png)

---

## Correlation Heatmap

![Heatmap](images/heatmap.png)

---

# 💡 Key Business Insights

- Customer churn differs across subscription plans, indicating that plan type influences customer retention.
- Complaint history appears to be associated with higher churn, making it a useful early warning indicator.
- Monthly churn trends help identify periods where customer attrition increases.
- Regional analysis highlights opportunities for targeted retention strategies.
- Monitoring churn KPIs enables businesses to make informed, data-driven decisions.

---

# 📁 Repository Structure

```
Customer-Churn-Analysis/
│
├── images/
│   ├── Monthly churn.png
│   ├── heatmap.png
│   ├── plan type.png
│   └── state wise.png
│
├── customer_churn.ipynb
├── customer_churn.db
├── exported_churn_data.csv
├── requirements.txt
└── README.md
```

---

# ▶️ Getting Started

### Clone the Repository

```bash
git clone https://github.com/Khushal-mishra/Customer-Churn-Analysis.git
```

### Navigate to the Project

```bash
cd Customer-Churn-Analysis
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Notebook

Open the notebook using:

- Google Colab
- Jupyter Notebook
- Visual Studio Code

---

# 🚀 Future Improvements

- Build a Machine Learning model to predict customer churn.
- Deploy an interactive Power BI dashboard.
- Perform customer segmentation using clustering techniques.
- Automate reporting with scheduled data pipelines.

---

# 👨‍💻 Author

**Khushal Mishra**

- GitHub: https://github.com/Khushal-mishra
- LinkedIn: https://www.linkedin.com/in/khushal-mishra-267996206/

---

# ⭐ Support

If you found this project helpful or interesting, consider giving it a **⭐ Star** on GitHub. Your support is appreciated!
