# Credit Card Fraud Detection System

## Overview
This project focuses on detecting and analyzing fraudulent credit card transactions using Exploratory Data Analysis (EDA), Linear Regression, and Interactive Dashboard Visualization.

The system analyzes transaction patterns, identifies suspicious activities, and visualizes fraud-related insights using Python and Machine Learning techniques.

The project uses the real-world Credit Card Fraud Detection dataset from Kaggle.

---

# Features

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Fraud vs Normal Transaction Analysis
- Risk Classification System
- Correlation Analysis
- Linear Regression Model
- Model Evaluation
- Interactive Dashboard using Plotly
- High-Risk Transaction Detection
- Data Visualization with Charts and Graphs

---

# Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Pandas | Data Manipulation |
| NumPy | Numerical Computation |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Plotly | Interactive Dashboard |
| Scikit-learn | Machine Learning |
| Google Colab | Development Environment |

---

# Dataset Information

## Dataset Source
[Kaggle Credit Card Fraud Dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

## Dataset Description

The dataset contains anonymized credit card transactions made by European cardholders.

### Columns Used

| Column | Description |
|---|---|
| Time | Time elapsed between transactions |
| Amount | Transaction amount |
| V1 - V28 | Anonymized transaction features |
| Class | Target variable (0 = Normal, 1 = Fraud) |

---

# Project Workflow

## 1. Data Collection
- Download dataset using KaggleHub
- Load dataset into Pandas DataFrame

## 2. Data Preprocessing
- Remove duplicate records
- Check missing values
- Analyze dataset structure

## 3. Exploratory Data Analysis
- Fraud distribution analysis
- Transaction amount analysis
- Time-based transaction analysis
- Correlation heatmap visualization

## 4. Risk Analysis
Transactions are categorized into:
- Low Risk
- Medium Risk
- High Risk

## 5. Machine Learning
- Linear Regression Model
- Train-Test Split
- Prediction Analysis

## 6. Model Evaluation
- R² Score
- Mean Squared Error
- Residual Analysis

## 7. Dashboard Visualization
Interactive charts created using Plotly:
- Pie Charts
- Histograms
- Scatter Plots
- Bar Charts

---

# Visualizations Included

- Fraud vs Normal Transactions
- Transaction Amount Distribution
- Risk Level Distribution
- Correlation Heatmap
- Actual vs Predicted Graph
- Residual Analysis

---

# Installation

## Clone Repository

```bash
git clone https://github.com/your-username/credit-card-fraud-detection.git
```

## Open Project

```bash
cd credit-card-fraud-detection
```

## Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn plotly scikit-learn kagglehub
```

---

# Run the Project

Run the program in:
- Google Colab
- Jupyter Notebook
- VS Code

Execute:

```bash
python fraud_detection.py
```

---

# Output

The project generates:
- Fraud analysis reports
- Interactive visualizations
- Risk classification
- Prediction results
- Cleaned dataset CSV file

---

# Machine Learning Model

## Linear Regression

The project uses Linear Regression for transaction trend prediction.

### Formula

```math
y = mx + c
```

---

# Project Structure

```plaintext
Credit-Card-Fraud-Detection/
│
├── fraud_detection.py
├── cleaned_creditcard_dataset.csv
├── README.md
└── requirements.txt
```

---

# Results

- Successfully analyzed fraud transaction patterns
- Identified suspicious transaction behavior
- Visualized transaction insights interactively
- Performed predictive analysis using Machine Learning

---

# Future Improvements

- Add Logistic Regression
- Add Random Forest Classifier
- Improve fraud prediction accuracy
- Deploy using Streamlit
- Real-time fraud detection system
- Deep Learning integration

---

# Screenshots

Add screenshots of:
- Dashboard
- Heatmap
- Fraud Distribution
- Prediction Graphs

---

# Conclusion

This project demonstrates how Data Analysis, Machine Learning, and Visualization techniques can help identify fraudulent credit card transactions efficiently.

The system improves fraud analysis by providing:
- Better transaction monitoring
- Risk analysis
- Fraud visualization
- Predictive insights

---

# Author

## Mukesh Krishna

- BCA AIML Student
- Python Developer
- UI/UX Web Designer
- Machine Learning Enthusiast

---

# License

This project is developed for educational and learning purposes.
