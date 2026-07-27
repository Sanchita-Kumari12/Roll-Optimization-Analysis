# # 🏭 Roll Life Management & Predictive Maintenance using Machine Learning

> 🚀 Predicting the Remaining Useful Life (RUL) of steel mill work rolls using **Linear Regression** and integrating predictive maintenance with inventory & procurement planning.

## 📌 Project Overview

This project demonstrates a **Predictive Maintenance System** for work rolls used in steel rolling mills. A **Linear Regression** model predicts the **Remaining Useful Life (RUL)** based on key operating parameters. The predicted RUL is further used to generate procurement recommendations for maintenance planning and inventory management.

💡 **Inspired by my Vocational Training at Bokaro Steel Plant (BSL), RGBS on **Roll Life Management and Optimization Process**.


## 🎯 Objectives

✔ Predict Remaining Useful Life (RUL) of work rolls

✔ Support Preventive Maintenance

✔ Reduce Equipment Downtime

✔ Improve Maintenance Planning

✔ Optimize Spare Roll Inventory

✔ Demonstrate Industrial Predictive Analytics

---

## 🛠️ Technologies Used

- 🐍 Python
- 📊 Pandas
- 🔢 NumPy
- 📈 Matplotlib
- 📉 Linear Regression
- 📑 Jupyter Notebook

---

## 📂 Dataset Features

| 📌 Feature | 📖 Description |
|------------|----------------|
| ⚙ Current Tonnage Processed | Total workload experienced by the roll |
| 📏 Wear (mm) | Material loss due to rolling |
| 🌡 Temperature (°C) | Operating temperature |
| 📳 Vibration Level | Machine & roll health indicator |
| 🎯 Actual RUL (Days) | Target variable |

---

## ⚙ Machine Learning Workflow

```
Historical Roll Data
        │
        ▼
📊 Data Preprocessing
        │
        ▼
✂ Train-Test Split
        │
        ▼
🤖 Linear Regression Model
        │
        ▼
📈 Predict Remaining Useful Life
        │
        ▼
🛒 Procurement Decision Logic
        │
        ▼
📊 Visualization & Reports
```

---

## 🧠 Procurement Logic

```
If Predicted RUL ≤ Safety Stock Buffer
        🔴 Critical
        ➜ Expedite Purchase Order

Else If Predicted RUL ≤ Reorder Point
        🟠 Trigger Purchase Order

Else
        🟢 Operational Status: Stable
```

---

## 📊 Outputs

✅ Predicted Remaining Useful Life

✅ Inventory Operations Report

✅ Procurement Recommendations

✅ RUL Distribution Chart

✅ Procurement Status Chart

---

## 📈 Visualizations

📉 Distribution of Predicted Remaining Useful Life

📊 Procurement Action Pipeline Status

📑 Inventory Operations Report

---

## 📚 Skills Demonstrated

- 🔧 Predictive Maintenance
- ⚙ Mechanical Engineering Concepts
- 🤖 Machine Learning
- 📊 Data Analysis
- 📉 Linear Regression
- 📦 Inventory Management
- 🏭 Steel Manufacturing
- 📈 Data Visualization

---

## 📁 Project Structure

```
Roll-Life-Management/
│
├── 📄 Historical_Roll_Data.xlsx
├── 📓 Roll_Life_Prediction.ipynb
├── 📄 README.md
├── 📄 requirements.txt
│
└── 📁 Results
     ├── 📊 RUL_Distribution.png
     ├── 📈 Procurement_Status.png
     └── 📑 Inventory_Report.png
```

---

## 🎓 Learning Outcomes

During this project I learned:

- ✔ Industrial Predictive Maintenance
- ✔ Remaining Useful Life (RUL) Prediction
- ✔ Machine Learning using Linear Regression
- ✔ Data Preprocessing
- ✔ Procurement Decision Logic
- ✔ Inventory Planning
- ✔ Engineering Data Analytics

