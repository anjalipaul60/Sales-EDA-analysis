# Sales-EDA-analysis

# 📊 Exploratory Data Analysis (EDA)

## 📌 Project Overview

This project focuses on **Exploratory Data Analysis (EDA)** to understand, clean, and analyze a dataset using Python. The main objective is to explore the data, identify important patterns and trends, detect anomalies, and generate meaningful insights through statistical analysis and visualization.

EDA helps in understanding the dataset before applying machine learning or further data analysis techniques.

---

## 🎯 Objectives

The main objectives of this project are:

* Understand the structure of the dataset.
* Identify variables and their data types.
* Analyze missing and duplicate values.
* Explore relationships between different variables.
* Identify trends, patterns, and anomalies.
* Perform statistical analysis.
* Create meaningful data visualizations.
* Test basic hypotheses using data.
* Identify potential data-quality issues.
* Generate useful insights from the dataset.

---

## 🛠️ Technologies Used

* **Python**
* **Pandas** – Data manipulation and analysis
* **NumPy** – Numerical operations
* **Matplotlib** – Data visualization
* **Seaborn** – Statistical visualization
* **Jupyter Notebook / Google Colab**

---

## 📂 Project Structure

```text
EDA-Project/
│
├── dataset.csv
├── EDA_Analysis.ipynb
├── README.md
└── images/
    ├── distribution.png
    ├── correlation.png
    └── analysis.png
```

---

## 🔍 EDA Process

### 1. Data Collection

The dataset is collected from a publicly available data source and loaded into Python using Pandas.

```python
import pandas as pd

df = pd.read_csv("dataset.csv")
```

### 2. Understanding the Dataset

Basic information about the dataset is explored using:

```python
df.head()
df.tail()
df.shape
df.columns
df.info()
df.describe()
```

This helps understand the number of rows, columns, variables, and statistical properties of the dataset.

### 3. Data Cleaning

The dataset is checked for:

* Missing values
* Duplicate records
* Incorrect data types
* Invalid values
* Inconsistent data

Example:

```python
df.isnull().sum()
df.duplicated().sum()
```

### 4. Univariate Analysis

Individual variables are analyzed to understand their distribution.

Examples include:

* Histograms
* Count plots
* Box plots
* Bar charts

```python
import matplotlib.pyplot as plt
import seaborn as sns

sns.histplot(df["column_name"])
plt.show()
```

### 5. Bivariate Analysis

Relationships between two variables are analyzed using:

* Scatter plots
* Bar plots
* Box plots
* Line charts

```python
sns.scatterplot(data=df, x="column1", y="column2")
plt.show()
```

### 6. Correlation Analysis

Correlation is used to identify relationships between numerical variables.

```python
corr = df.corr(numeric_only=True)

sns.heatmap(corr, annot=True)
plt.show()
```

### 7. Outlier Detection

Box plots and statistical methods are used to identify unusual or extreme values.

```python
sns.boxplot(x=df["column_name"])
plt.show()
```

Outliers are examined carefully to determine whether they represent genuine observations or data-quality problems.

---

## 📈 Key Analysis Questions

The following questions are considered during the analysis:

1. What is the overall structure of the dataset?
2. Which variables are numerical and categorical?
3. Are there any missing values?
4. Are there duplicate records?
5. What are the major trends in the dataset?
6. Which variables have the strongest relationships?
7. Are there any unusual or extreme values?
8. What patterns can be observed from the visualizations?
9. Are there any data-quality issues?
10. What useful insights can be obtained from the dataset?

---

## 📊 Visualizations

The project includes different visualizations such as:

* 📌 Distribution plots
* 📌 Bar charts
* 📌 Histograms
* 📌 Box plots
* 📌 Scatter plots
* 📌 Correlation heatmaps
* 📌 Line charts

These visualizations make it easier to understand patterns and communicate insights.

---

## 💡 Insights

The EDA process helps identify:

* Important trends and patterns.
* Relationships between variables.
* Distribution of numerical features.
* Differences between categories.
* Potential outliers.
* Missing or inconsistent data.
* Important factors that may influence the target variable.

The detailed findings are documented in the Jupyter Notebook.

---

## ⚠️ Data Quality Issues

During the analysis, the following potential issues are checked:

* Missing values
* Duplicate records
* Outliers
* Incorrect data types
* Inconsistent values
* Invalid or unrealistic observations

These issues are addressed where necessary before further analysis.

---

## 📌 Conclusion

This **Exploratory Data Analysis (EDA)** project provides a detailed understanding of the dataset through statistical analysis and visualization. The analysis helps discover meaningful patterns, trends, relationships, and anomalies while identifying potential data-quality problems.

EDA is an important step in the data-analysis process because it helps ensure that the dataset is properly understood before performing further analysis or building machine-learning models.

---

## 👩‍💻 Author

**Anjali Paul**

Engineering Student | Data Analytics Enthusiast

### Skills

`Python` `Pandas` `NumPy` `Matplotlib` `Seaborn` `SQL` `Data Analysis` `Data Visualization`
