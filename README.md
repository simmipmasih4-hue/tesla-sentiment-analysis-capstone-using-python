# Tesla ($TSLA$) Stock Sentiment & Price Prediction Analysis

## 📌 Project Overview
This repository contains a **Capstone Project** focused on analyzing and predicting Tesla ($TSLA$) stock prices. The project combines historical financial data with web-scraped sentiment insights, training Machine Learning models to understand market trends and make data-driven future price predictions[cite: 1].

---

## 🛠️ Tech Stack & Libraries
*   **Data Gathering:** `yfinance`, `BeautifulSoup`, `Selenium`[cite: 1]
*   **Data Manipulation & Analysis:** `pandas`, `numpy`[cite: 1]
*   **Data Visualization:** `matplotlib`, `seaborn`[cite: 1]
*   **Machine Learning:** `scikit-learn` (`LinearRegression`, `RandomForestRegressor`, `train_test_split`, `mean_squared_error`)[cite: 1]

---

## 🚀 Key Features

### 1. Data Collection & Web Scraping
*   **Historical Market Data:** Automatically downloads Tesla's historical stock data using the `yfinance` API[cite: 1].
*   **Web Scraping:** Utilizes `Selenium` (with Chrome WebDriver) and `BeautifulSoup` to parse dynamically rendered web elements for sentiment gathering[cite: 1].

### 2. Exploratory Data Analysis (EDA)
*   Cleans and processes raw financial data[cite: 1].
*   Visualizes stock trends, moving averages, and volatility using `matplotlib` and `seaborn`[cite: 1].

### 3. Predictive Modeling
*   Splits the historical datasets into training and testing segments[cite: 1].
*   Implements **Linear Regression** and **Random Forest Regressor** architectures to evaluate and predict stock prices based on historical trends[cite: 1].
*   Evaluates model accuracy using standard performance metrics like Mean Squared Error (MSE)[cite: 1].

---

## 📂 Project Structure
```text
├── Capstone_Project_notebook.ipynb  # Main Jupyter Notebook containing all project code
├── README.md                        # Project documentation
└── requirements.txt                 # List of required dependencies
