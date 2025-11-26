# 📊 Student Performance Analysis

## 📌 **Project Overview**
This project analyzes factors influencing student exam scores using **Python**, **data mining**, and **visualization techniques**.  
We explore how study habits, attendance, motivation, and social factors impact academic success.

---

## 📂 **Repository Structure**
student-performance-analysis/
├── README.md
├── requirements.txt
├── data/
│   └── StudentPerformanceFactors.csv
├── report/
│   └── Semestralni_prace.pdf
├── notebooks/
│   └── pr5.ipynb
---

## 🛠 **Technologies Used**
- **Python** (pandas, numpy, matplotlib, seaborn)
- **Scikit-learn** (linear regression for imputation)
- **CleverMiner** (CF-Miner & 4ft-Miner for rule mining)
- **Jupyter Notebook** (interactive analysis)
- **Power BI** (additional dashboards)

---

## 🚀 **How to Run**
1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/student-performance-analysis.git
   cd student-performance-analysis```
2. **Install dependencies**
   pip install -r requirements.txt
3. **Open Jupyter Notebook**
   jupyter notebook notebooks/pr5.ipynb
---
## 📈 **Dataset**

Rows: 6607
Columns: 20
Includes study habits, attendance, family income, motivation level, and exam scores.
---
## 🔍 **Key Analysis Steps**
✔ Data Cleaning & Imputation (Linear Regression for missing Teacher_Quality)
✔ Exploratory Data Analysis (EDA)
✔ Correlation Analysis
✔ Visualization (Heatmaps, Distribution Plots)
✔ Discretization of numeric attributes
✔ Rule Mining with CF-Miner and 4ft-Miner
---
## 🖼 **Visualizations**
✅ **Correlation Heatmap**

sns.heatmap(pd_f[numeric_cols].corr(), annot=True, cmap='coolwarm')
plt.title('Correlation Matrix')
plt.show()

✅ **Motivation Level by School Type**

sns.heatmap(pivot_table, annot=True, cmap='YlGnBu', fmt='.1f')
plt.title('Percent of Motivation Levels by School Type')
---
## 📊 **Data Mining Examples**
**CF-Miner Rule**
Condition: Hours_Studied_cat(Medium) & Attendance_cat(High) & Previous_Scores_cat(High)
Result: High Exam Score → Probability ↑ to 58.1% (vs 16.4% overall)

**4ft-Miner Rule**
Condition: Parental_Involvement(High) & Motivation_Level(High) & Access_to_Resources(High)
Result: High Exam Score → Confidence = 0.417, AAD = 2.54

---

## ✅ **Key Findings**

Attendance has the strongest correlation with exam score (r ≈ 0.58).
Hours studied also significantly impacts performance (r ≈ 0.45).
Previous scores and tutoring sessions have moderate influence.
Sleep hours and physical activity have minimal effect.
Social factors matter: high parental involvement + high motivation + good resources → 2.5× higher chance of success.
CF-Miner and 4ft-Miner confirmed that study habits + motivation are more critical than lifestyle factors.
---
## 📄 **Report**
Full academic report:
📂 report/Semestralni_prace.pdf
