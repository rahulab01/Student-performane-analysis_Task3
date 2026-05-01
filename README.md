# Student-performane-analysis_Task3
Data analysis using python- internship task 3
Here’s a clean and professional **README.md** file for your Titanic Mini EDA project 👇

---

````markdown
# 🚢 Titanic Mini Exploratory Data Analysis (EDA)

## 📌 Project Overview
This project performs a Mini Exploratory Data Analysis (EDA) on the Titanic dataset to understand survival patterns based on different features like age, family size, and embarkation port.

---

## 📂 Dataset
- Dataset used: **Titanic Dataset (CSV)**
- Contains passenger details such as Age, Gender, Class, Fare, Survival status, etc.

---

## ⚙️ Technologies Used
- Python 🐍
- Pandas
- NumPy
- Matplotlib

---

## 🧹 Data Cleaning
- Filled missing values in **Age** using mean.
- Dropped irrelevant column **Cabin**.
- Created new features:
  - **FamilySize = SibSp + Parch**
  - **AgeGroup** (Child, Teen, Young Adult, Adult, Senior)

---

## 📊 Analysis Performed

### 1. Survival Rate by Age Group
- Children had the highest survival rate.
- Seniors had the lowest survival rate.

### 2. Survival Rate by Embarkation Port
- Passengers from Cherbourg (C) had higher survival chances.
- Southampton (S) had lower survival rate.

### 3. Survival Rate by Family Size
- Small families (1–3 members) had better survival.
- Large families had lower survival chances.

---

## 📈 Visualizations

### 📌 Age Distribution
- Histogram showing most passengers were between 20–40 years.

### 📌 Correlation Heatmap
- Shows relationships between numerical features like Fare, Pclass, FamilySize, etc.

### 📌 Survival by Family Size
- Bar chart showing highest survival for moderate family sizes.

---

## ▶️ How to Run

1. Install required libraries:
```bash
pip install pandas numpy matplotlib
````

2. Place dataset file:

```
Titanic-Dataset.csv
```

3. Run the Python script:

```bash
python your_script_name.py
```

---

## 📌 Key Insights

* Age plays an important role in survival.
* Passengers with smaller families survived more.
* Socio-economic factors (like class and embarkation port) influenced survival.

---

## 📎 Future Improvements

* Use Seaborn for better visualizations
* Apply Machine Learning models for prediction
* Build an interactive dashboard using Streamlit

---

## 🙌 Author

Rahul Prajapat

---



Just tell me 👍
```
