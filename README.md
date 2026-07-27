# 📈 Sales Demand Forecasting using Machine Learning

## 📌 Project Overview

This project focuses on forecasting retail sales using Machine Learning techniques. The objective is to analyze historical sales data, identify important sales patterns, and build a predictive model that can estimate future sales. Such forecasting helps businesses improve inventory management, demand planning, and decision-making.

---

## 🎯 Objectives

- Analyze retail sales data.
- Perform data cleaning and preprocessing.
- Explore sales trends using visualizations.
- Build a Machine Learning model for sales prediction.
- Evaluate model performance using regression metrics.
- Provide business recommendations based on analysis.

---

## 📂 Dataset Information

**Dataset Name:** Online Retail Dataset

**Source:** Kaggle

### Dataset Features

- Invoice
- StockCode
- Description
- Quantity
- InvoiceDate
- Price
- Customer ID
- Country

### New Features Created

- Sales
- Month
- Day
- Hour
- Weekday

---

## 📁 Project Structure

```
Sales_Demand_Forecasting/
│
├── data/
│   └── online_retail_ll.xlsx
│
├── images/
│   ├── sales_distribution.png
│   ├── monthly_sales_trend.png
│   ├── top_products.png
│   ├── top_countries.png
│   ├── hourly_sales_trend.png
│   ├── correlation_heatmap.png
│   ├── actual_vs_predicted.png
│   └── feature_importance.png
│
├── notebook.ipynb
├── sales_forecasting.py
├── sales_forecasting_model.pkl
├── README.md
└── requirements.txt
```

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- OpenPyXL
- Jupyter Notebook

---

## 📊 Exploratory Data Analysis (EDA)

The following analyses were performed:

- Sales Distribution
- Monthly Sales Trend
- Top Selling Products
- Top Countries by Sales
- Hourly Sales Trend
- Weekday Sales Analysis
- Correlation Heatmap

---

## 🤖 Machine Learning Model

**Algorithm Used**

- Random Forest Regressor

### Model Workflow

- Data Cleaning
- Feature Engineering
- Train-Test Split
- Model Training
- Prediction
- Performance Evaluation

---

## 📈 Model Performance

| Metric | Value |
|---------|------:|
| MAE | 0.22 |
| MSE | 77.13 |
| RMSE | 8.78 |
| R² Score | 98.56% |

---

## 📷 Project Outputs

The project generates the following visualizations:

- Sales Distribution
- Monthly Sales Trend
- Top Selling Products
- Top Countries
- Hourly Sales Trend
- Weekday Sales Analysis
- Correlation Heatmap
- Actual vs Predicted Sales
- Feature Importance

---

## 💡 Business Recommendations

- Maintain sufficient inventory for high-demand products.
- Increase stock during peak sales hours.
- Launch promotional offers during low-sales periods.
- Focus marketing efforts on top-performing countries.
- Use sales forecasting to improve inventory planning.

---

## 🚀 Future Improvements

- Hyperparameter tuning
- XGBoost Regression
- LightGBM Regression
- Deep Learning based forecasting
- Real-time sales prediction dashboard

---

## 👨‍💻 Author

**Gorav Singh**

B.Tech Computer Science Engineering

Vivekananda Global University, Jaipur

---

## ⭐ If you found this project useful, don't forget to star the repository.