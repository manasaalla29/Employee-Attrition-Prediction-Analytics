# Employee Attrition & Workforce Insights Analysis

## 🧠 Project Overview
This project analyzes the IBM HR Analytics Employee Attrition dataset to uncover workforce patterns and identify key factors that drive employee attrition. Using Python, statistical analysis, and machine learning, the project predicts the likelihood of attrition and provides actionable insights for HR decision-making.

---

## 🎯 Objective
To build a data-driven framework that:
- Identifies top factors influencing employee attrition  
- Predicts the likelihood of employees leaving  
- Provides HR insights to improve satisfaction and retention  

---

## 🧩 Dataset
**Source:** IBM HR Analytics Attrition Dataset  
**Size:** 1,470 rows × 35 columns  
**Target Variable:** `Attrition` (Yes/No)

Key attributes include: Age, Department, JobRole, MonthlyIncome, JobSatisfaction, OverTime, YearsAtCompany, etc.

---

## ⚙️ Workflow

### 1. Data Loading & Cleaning
- Imported dataset using pandas  
- Removed inconsistencies and cleaned missing values  
- Encoded categorical variables  

### 2. Exploratory Data Analysis (EDA)
- Visualized attrition rates across demographics  
- Identified patterns in income, career progression, and overtime  
- Highlighted relationships using correlation matrices & heatmaps  

### 3. Statistical Testing
- **ANOVA:** Identified influential numerical variables  
- **Chi-Square:** Examined significance of categorical variables  

### 4. Feature Engineering
- Mapped Attrition to binary (1/0)  
- One-hot encoded categorical fields  
- Split data into training/testing sets  

### 5. Machine Learning Models
Implemented and compared multiple classification models:
- Logistic Regression  
- Random Forest  
- Support Vector Machine (SVM)

### 6. Model Evaluation
| Model | Accuracy |
|-------|----------|
| Logistic Regression | 86.3% |
| Random Forest | 84.1% |
| **SVM** | **86.6%** |

### 7. Key Insights  
- Employees working overtime are **twice as likely** to leave  
- Lower job satisfaction strongly correlates with attrition  
- Monthly income and work-life balance significantly impact retention  

---

## 📊 Tech Stack
- **Python**  
- **Pandas, NumPy**  
- **Seaborn, Matplotlib**  
- **Scikit-learn**  
- **Statistical Methods (ANOVA, Chi-Square)**  

---

## 📈 Results
- SVM achieved best overall performance  
- Clear identification of high-risk employee groups  
- Actionable insights for HR to improve retention  

---


```

---

## 🚀 How to Run
```
git clone https://github.com/<your-username>/Employee-Attrition-Analysis.git
cd Employee-Attrition-Analysis
pip install -r requirements.txt
jupyter notebook notebooks/Employee_Attrition_Analysis.ipynb
```

---

## ✨ Conclusion
This project demonstrates how analytics and machine learning can improve HR decision-making, reduce attrition, and create a more engaged workforce.

---

## 👩🏻‍💻 Author
**Alla Manasa**  
📍 Visakhapatnam, India  
🔗 LinkedIn: https://linkedin.com/in/alla-manasa  
🔗 GitHub: https://github.com/manasaalla29  
