# 🚢 Titanic Dataset – Exploratory Data Analysis (EDA)

## 📌 Project Overview

This project performs Exploratory Data Analysis (EDA) on the Titanic passenger dataset using Python. The objective is to explore passenger information, clean the dataset, identify patterns, analyze survival rates, and visualize insights through statistical analysis and graphical representations.

The project demonstrates practical data analysis skills using Pandas, NumPy, Matplotlib, and Seaborn.

---

## 🎯 Objectives

- Explore and understand the dataset.
- Identify and handle missing values.
- Detect and remove duplicate records.
- Perform statistical analysis.
- Analyze survival rates based on passenger characteristics.
- Visualize patterns and relationships.
- Export the cleaned dataset.

---

## 📂 Project Structure

```text
Titanic EDA/
│
├── data/
│   └── titanic.csv
│
├── outputs/
│   ├── cleaned_titanic.csv
│   ├── survival_by_gender.png
│   ├── survival_by_class.png
│   ├── age_distribution.png
│   ├── passenger_class_distribution.png
│   └── correlation_heatmap.png
│
├── main.py
└── README.md
```

---

## 📊 Dataset Description

The dataset contains information about passengers aboard the Titanic.

- **Total Records:** 891
- **Original Features:** 12
- **Dataset Source:** Titanic passenger dataset

### Important Features

| Feature | Description |
|---|---|
| PassengerId | Unique passenger identification |
| Survived | Survival status (0 = No, 1 = Yes) |
| Pclass | Passenger class |
| Name | Passenger name |
| Sex | Passenger gender |
| Age | Passenger age |
| SibSp | Number of siblings/spouses aboard |
| Parch | Number of parents/children aboard |
| Ticket | Ticket number |
| Fare | Ticket fare |
| Cabin | Cabin information |
| Embarked | Port of embarkation |

---

## 🧹 Data Cleaning

The following data cleaning techniques were applied:

- Missing Age values were replaced with the median age.
- Missing Embarked values were replaced with the most frequent value.
- Cabin column was removed due to a high percentage of missing values.
- Duplicate records were checked and removed.
- Missing values were verified after cleaning.

### Missing Value Analysis

| Column | Missing Values | Percentage |
|---|---:|---:|
| Age | 177 | 19.87% |
| Cabin | 687 | 77.10% |
| Embarked | 2 | 0.22% |

---

## 📈 Exploratory Data Analysis

The project includes:

- Dataset inspection using `head()`, `tail()`, and `info()`.
- Statistical analysis using `describe()`.
- Dataset shape and column analysis.
- Missing value analysis.
- Grouping and aggregation using Pandas.
- Survival rate analysis.
- Passenger age analysis.
- Fare analysis by passenger class.

---

## 📉 Visualizations

### 1. Survival Rate by Gender

Compares survival rates between male and female passengers.

### 2. Survival Rate by Passenger Class

Analyzes survival rates across first, second, and third passenger classes.

### 3. Age Distribution

Displays the age distribution of passengers aboard the Titanic.

### 4. Passenger Distribution by Class

Illustrates the distribution of passengers across the three passenger classes.

### 5. Correlation Heatmap

Visualizes correlations between numerical features.

---

## 🔍 Key Findings

- The overall passenger survival rate was approximately **38.38%**.
- Female passengers had a survival rate of approximately **74.20%**.
- Male passengers had a survival rate of approximately **18.89%**.
- First-class passengers had a survival rate of approximately **62.96%**.
- Second-class passengers had a survival rate of approximately **47.28%**.
- Third-class passengers had a survival rate of approximately **24.24%**.
- First-class passengers paid the highest average fare.
- Age and Embarked missing values were successfully handled.
- The Cabin column was removed due to substantial missing data.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

## ▶️ How to Run the Project

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project folder

```bash
cd Titanic-EDA
```

### 3. Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn
```

### 4. Run the program

```bash
python main.py
```

---

## 📁 Output

The project generates:

- A cleaned Titanic dataset in CSV format.
- Survival rate visualizations.
- Passenger age distribution.
- Passenger class distribution.
- Correlation heatmap.

All generated files are stored in the `outputs` directory.

---

## 👩‍💻 Author

**Dharshini Nanthakumar**

BE Computer Science and Engineering

---

## 📌 Project Status

Completed – Exploratory Data Analysis and Data Cleaning.