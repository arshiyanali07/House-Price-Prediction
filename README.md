# 🏠 House Price Prediction

## 📌 Project Overview
This project focuses on predicting house prices using Python and Machine Learning techniques.

The project uses a housing dataset to perform data analysis, explore patterns, and develop a predictive model.

## 🎯 Objectives
- Understand the housing dataset.
- Perform data cleaning and preprocessing.
- Conduct Exploratory Data Analysis (EDA).
- Identify important features affecting house prices.
- Apply Machine Learning techniques for price prediction.

## 📂 Project Files

| File | Description |
|---|---|
| House_Price_Prediction.csv | Housing dataset |
| House_Price_Prediction.ipynb | Jupyter Notebook containing project analysis and code |

## 🛠️ Technologies Used
- Python
- Pandas
- Jupyter Notebook
- Data Visualization
- Machine Learning

## ⚙️ Project Workflow
1. Data Loading
2. Data Understanding
3. Data Cleaning
4. Exploratory Data Analysis
5. Feature Preparation
6. Machine Learning Model Development
7. Model Evaluation

## 🚀 How to Run the Project

1. Clone this repository.
2. Install Python and Jupyter Notebook.
3. Install the required libraries used in the notebook.
4. Open `House_Price_Prediction.ipynb`.
5. Run the notebook cells.

## 👨‍💻 Author
**Arshiyan Ali**

Data Analyst | Python | SQL | Power BI | Machine Learning

## 📊 Model Performance

The project uses a Linear Regression model with a Scikit-learn Pipeline.

### Evaluation Metrics

| Metric | Result |
|---|---:|
| R² Score | 0.6529 |
| MAE | 970043.40 |
| RMSE | 1324506.96 |

### Model Configuration
- Algorithm: Linear Regression
- Train-Test Split: 80:20
- Random State: 42
- Numerical Scaling: StandardScaler
- Categorical Encoding: OneHotEncoder

### Visualization
An Actual vs Predicted House Prices scatter plot is used to evaluate model predictions.

### Conclusion
The Linear Regression model achieved an R² score of approximately 0.653 on the test dataset. The results indicate that the model captures some variation in house prices, with scope for further improvement.
