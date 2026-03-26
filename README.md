# AgroForecast: Commodity Price Forecasting System

AgroForecast is a full-stack predictive dashboard designed to forecast crop prices and assist in agricultural decision-making. This project was developed as a group collaboration at Pune Institute of Computer Technology (PICT).

## 🚀 Features
* **Time-Series Forecasting:** Implements a **SARIMAX** machine learning model in Flask to forecast crop prices based on seasonal market patterns.
* **Interactive Dashboard:** A predictive UI built with **React** and **Chart.js** for dynamic data visualization.
* **Data Processing:** Robust data cleaning and preprocessing using **Pandas** and **NumPy** to handle multi-variate datasets, missing values, and outliers.
* **Decision Support:** Includes statistical thresholding to calculate **Minimum Support Price (MSP)** and market volatility markers for informed decision-making.
* **Modular Backend:** Built with **Flask Blueprints** to ensure seamless frontend-backend integration and modularity.

## 🛠️ Tech Stack
* **Frontend:** React, Chart.js, JavaScript, CSS.
* **Backend:** Python, Flask, SARIMAX (Statsmodels), Pandas, NumPy.
* **Data:** CSV-based historical market data.

## 📁 Project Structure
* `/sa_backend`: Contains the Flask server, machine learning models, and Python data scripts.
* `/sa_frontend`: Contains the React application and UI components.

## ⚙️ Installation & Setup

### Backend (Flask)
1. Navigate to the backend folder: `cd sa_backend`
2. Create a virtual environment: `python -m venv venv`
3. Activate it:
   - Windows: `venv\Scripts\activate`
   - Mac/Linux: `source venv/bin/activate`
4. Install dependencies: `pip install -r requirements.txt`
5. Run the server: `python app.py`

### Frontend (React)
1. Navigate to the frontend folder: `cd sa_frontend/sarima-react-app`
2. Install dependencies: `npm install`
3. Start the application: `npm start`