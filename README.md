Insurance Dataset - Exploratory Data Analysis & Data Preprocessing

Overview

This project performs an end-to-end Exploratory Data Analysis (EDA) and data preprocessing pipeline on an insurance dataset using Python. The objective is to understand the dataset, identify data quality issues, visualize feature distributions, and prepare the data for machine learning models through feature engineering and transformation.

---

Dataset

The dataset contains customer information related to insurance charges, including:

- Age
- Gender
- BMI
- Number of Children
- Smoker Status
- Region
- Insurance Charges (Target Variable)

---

Project Workflow

1. Data Loading

- Imported dataset using Pandas.
- Examined dataset shape and structure.

2. Exploratory Data Analysis (EDA)

Performed:

- Summary statistics
- Data type inspection
- Missing value analysis
- Distribution plots (Histograms + KDE)
- Count plots for categorical variables
- Box plots for outlier detection
- Correlation heatmap

3. Data Cleaning

- Created a cleaned copy of the dataset.
- Removed duplicate records.
- Verified missing values.

4. Feature Encoding

Converted categorical variables into numerical format:

- Label Encoding
  
  - Gender → is_female
  - Smoker → is_smoker

- One-Hot Encoding
  
  - Region

5. Feature Engineering

Created a new feature:

- BMI Category
  - Underweight
  - Normal
  - Overweight
  - Obese

Converted BMI categories into numerical features using One-Hot Encoding.

6. Feature Scaling

Applied StandardScaler on:

- Age
- BMI
- Children

to normalize numerical features for machine learning.

---

Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

---

Libraries

numpy
pandas
matplotlib
seaborn
scikit-learn

---

Data Preprocessing Techniques

- Duplicate Removal
- Feature Engineering
- Label Encoding
- One-Hot Encoding
- Standardization
- Correlation Analysis
- Distribution Analysis
- Outlier Visualization

---

Output

The notebook generates:

- Cleaned dataset
- Encoded categorical features
- Engineered BMI categories
- Scaled numerical features
- Visualizations for data understanding

The processed dataset is ready for training machine learning models such as Linear Regression, Decision Trees, Random Forests, or Gradient Boosting algorithms.

---

Future Improvements

- Outlier treatment
- Feature selection using statistical methods
- Model training and evaluation
- Hyperparameter tuning
- Model deployment using Flask or Streamlit