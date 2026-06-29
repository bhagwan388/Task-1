# Task 1: Data Cleaning & Preprocessing

## AI & ML Internship - Task 1

### Objective
The objective of this task is to clean and preprocess raw data to make it suitable for Machine Learning models. Data preprocessing is an essential step in the ML pipeline because real-world datasets often contain missing values, categorical variables, inconsistent formats, and outliers.

---

## Dataset

**Dataset Used:** Titanic Dataset

The dataset contains information about passengers aboard the Titanic, including:

- PassengerId
- Survived (Target Variable)
- Pclass
- Name
- Sex
- Age
- SibSp
- Parch
- Ticket
- Fare
- Cabin
- Embarked

---

## Tools & Libraries

- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

## Project Structure

```
Task-1-Data-Preprocessing/
│
├── Titanic-Dataset.csv
├── data_preprocessing.py
├── README.md
└── output/
    ├── boxplot_before.png
    └── cleaned_dataset.csv
```

---

## Steps Performed

### 1. Import Dataset

- Loaded the Titanic dataset using Pandas.

---

### 2. Data Exploration

- Displayed dataset information
- Checked data types
- Checked missing values
- Displayed statistical summary

---

### 3. Handle Missing Values

- Filled missing values in **Age** using the median.
- Filled missing values in **Embarked** using the mode.
- Removed the **Cabin** column due to excessive missing values.

---

### 4. Remove Unnecessary Columns

Dropped columns that are not useful for prediction:

- PassengerId
- Name
- Ticket

---

### 5. Encode Categorical Variables

Used Label Encoding to convert:

- Sex
- Embarked

into numerical values.

---

### 6. Feature Scaling

Applied StandardScaler to numerical columns:

- Age
- Fare

This standardizes the data with mean = 0 and standard deviation = 1.

---

### 7. Outlier Detection

Used Seaborn Boxplots to visualize outliers.

---

### 8. Outlier Removal

Applied the Interquartile Range (IQR) method to remove extreme values from the Fare column.

---

## Output

After preprocessing:

- No missing values remain.
- Categorical variables are converted into numerical form.
- Numerical features are standardized.
- Outliers are reduced.
- Dataset is ready for Machine Learning.

---

## Sample Output

```
Dataset Shape Before Cleaning:
(891, 12)

Dataset Shape After Cleaning:
(775, 8)
```

*(Shape may vary depending on preprocessing choices.)*

---


## Author

**Name:** Bhagwan Arsewad  
**Institute:** IIT Jodhpur  
**Internship:** AI & ML Internship  
**Task:** Task 1 – Data Cleaning & Preprocessing
