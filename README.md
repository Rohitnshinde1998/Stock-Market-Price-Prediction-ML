# Stock-Market-Price-Prediction-ML
# 📈 Stock Market Price Prediction using Machine Learning

## 🔹 Brief One Line Summary
A Machine Learning project that analyzes historical stock market data and predicts stock prices using Random Forest Regression.

---

# 📌 Overview

This project focuses on analyzing stock market data and building a Machine Learning model to predict future stock prices using historical trading data.

The project includes:
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Machine Learning Modeling
- Model Evaluation

---

# ❓ Problem Statement

Stock market prices change continuously due to market trends, trading activity, and volatility.

The goal of this project is to:
- Analyze stock market behavior
- Identify important financial patterns
- Predict future stock prices using Machine Learning

---

# 📂 Dataset

### Dataset Size
- Total Rows: 72,070

### Features Used

| Feature | Description |
|---|---|
| Ngay | Date |
| stock_id | Stock/Company Name |
| adj_close | Adjusted Closing Price |
| volume | Trading Volume |
| return | Daily Return |
| log_return | Logarithmic Return |
| adj_open | Adjusted Opening Price |
| adj_high | Highest Price |
| adj_low | Lowest Price |

---

# 🛠️ Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

# ⚙️ Methods

## 🔹 Data Preprocessing
- Handled missing values
- Converted date format
- Encoded stock names

## 🔹 Exploratory Data Analysis (EDA)
Performed:
- Price Trend Analysis
- Volume Analysis
- Correlation Heatmap
- Return Distribution
- Volatility Analysis

## 🔹 Feature Engineering
Created new features:
- MA_7 (7-Day Moving Average)
- MA_30 (30-Day Moving Average)
- Volatility
- Price Range
- Target Class

## 🔹 Machine Learning Model
Model Used:
- RandomForestRegressor

## 🔹 Model Evaluation
Metrics Used:
- MAE
- RMSE

---

# 📊 Key Insights

## 🔹 Model Performance

| Metric | Value |
|---|---|
| MAE | 0.7985 |
| RMSE | 1.6260 |

### Interpretation
- The model predicts stock prices with relatively low error.
- Average prediction error is around 0.8 price units.

---

## 🔹 Feature Importance

| Feature | Importance |
|---|---|
| adj_close | 0.989624 |
| adj_high | 0.004586 |
| adj_low | 0.004162 |

### Insight
- Adjusted Closing Price is the most important feature for prediction.

---

# 📈 Dashboard / Model / Output

The project includes:
- Stock Price Trend Charts
- Moving Average Analysis
- Correlation Heatmaps
- Volatility Visualization
- Actual vs Predicted Price Comparison

### Machine Learning Output
- Next Day Stock Price Prediction
- UP/DOWN Market Movement Classification

---

# ▶️ How to Run this Project?

## 🔹 Step 1: Clone Repository

```bash
git clone https://github.com/Rohitnshinde1998/Stock-Market-Price-Prediction-ML.git
```

---

## 🔹 Step 2: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl
```

---

## 🔹 Step 3: Download Dataset

📂 Raw Dataset:  
https://github.com/Rohitnshinde1998/Stock-Market-Price-Prediction-ML/blob/main/Stocks_Row_Data.xlsx

Download the dataset and place it inside the project folder.

---

## 🔹 Step 4: Open Jupyter Notebook

```bash
jupyter notebook
```

---

## 🔹 Step 5: Open Project Notebook

📘 Project Notebook:  
https://github.com/Rohitnshinde1998/Stock-Market-Price-Prediction-ML/blob/main/Stock_Market_ML_Project.ipynb

Run all notebook cells step by step.

---

## 🔹 Step 6: Final Output

The project will:
- Analyze stock market data
- Create financial features
- Train Random Forest Model
- Predict stock prices
- Evaluate model performance using MAE and RMSE

# ✅ Result & Conclusion

The Random Forest Regression model successfully predicted stock prices with good accuracy.

### Final Results
- MAE: 0.7985
- RMSE: 1.6260

### Conclusion
This project demonstrates:
- Stock market data analysis
- Financial feature engineering
- Machine Learning-based stock prediction
- Time-series data handling

The project achieved promising prediction performance using historical stock market data.

---

# 👨‍💻 Author & Contact

## Author
Rohit Shinde

## Contact
- Email: rohitnshinde1998@gmail.com
