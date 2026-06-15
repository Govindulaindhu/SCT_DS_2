# SCT_DS_2
# Titanic Dataset – Data Cleaning & Exploratory Data Analysis (EDA)

## Project Overview
This project performs **data cleaning and exploratory data analysis (EDA)** on the famous **Titanic dataset** from Kaggle.  
The goal is to understand the structure of the data, handle missing values, explore relationships between variables, and identify patterns and trends that influenced passenger survival.

The analysis is implemented using **Python** and popular data science libraries such as **Pandas, NumPy, Matplotlib, and Seaborn**.

---

##  Dataset Description
- **Dataset Name:** Titanic Dataset  
- **Source:** Kaggle  
- **File Name:** `titanic.csv`  
- **Total Records:** 891  
- **Total Features:** 12 (after cleaning: 11)

### Key Columns
| Column | Description |
|------|-------------|
| PassengerId | Unique passenger ID |
| Survived | Survival status (0 = No, 1 = Yes) |
| Pclass | Passenger class (1st, 2nd, 3rd) |
| Name | Passenger name |
| Sex | Gender |
| Age | Age in years |
| SibSp | Number of siblings/spouses aboard |
| Parch | Number of parents/children aboard |
| Fare | Ticket fare |
| Embarked | Port of embarkation |

---

##  Tools & Libraries Used
- Python 3.x
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

---

## Project Workflow

### 1️.Data Loading & Inspection
- Loaded dataset using Pandas
- Inspected first few records
- Checked shape, data types, and structure

### 2️. Data Cleaning
- Handled missing values:
  - Filled missing **Age** values with median
  - Filled missing **Embarked** values with mode
- Dropped **Cabin** column due to excessive missing values
- Checked and confirmed no duplicate records

### 3️.Exploratory Data Analysis (EDA)
A total of **20+ programs** were used to visualize and analyze the data, including:

####  Univariate Analysis
- Survival distribution
- Gender distribution
- Passenger class distribution
- Age and fare distributions

####  Bivariate Analysis
- Survival vs Gender
- Survival vs Passenger Class
- Survival vs Age
- Survival vs Fare
- Survival vs Embarked

####  Multivariate Analysis
- Correlation heatmap
- Pairplots
- Age vs Fare scatter plot colored by survival

####  Feature Engineering
- Created a new feature: **FamilySize**
- Analyzed survival trends based on family size

---

##  Visualizations Included
- Bar charts
- Histograms
- Box plots
- Scatter plots
- Heatmaps
- Pair plots

All visualizations help in understanding **patterns, trends, and relationships** within the dataset.

---

##  Key Insights
- **Females had a significantly higher survival rate than males**
- **1st class passengers survived more than 2nd and 3rd class**
- **Higher ticket fare increased survival probability**
- **Children had better chances of survival**
- **Passengers with small families survived more than solo travelers or large families**
