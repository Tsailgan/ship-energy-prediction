# Machine Learning for Ship Energy Consumption Prediction

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Tsailgan/ML-ship-energy-prediction/blob/main/ship_energy_prediction.ipynb)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📌 Project Overview
This project develops a data-driven model to predict the real-time energy consumption of the Danish ro-ro passenger ship (**MS Smyril**). Using sensor data from 2010, the model enables optimization of navigation parameters (like propeller pitch and speed) to reduce fuel consumption and environmental impact.

## 🚀 Quick Start (Google Colab)
This project is designed to run directly in the cloud without any local environment setup. 

1.  **Click the "Open In Colab" button above.**
2.  Run the cells in `ship_energy_prediction.ipynb`.
3.  The notebook will automatically handle data loading and model training.

## 📊 Key Highlights
* **Data Processing:** Cleaned and resampled 1.6M+ sensor records into 1-minute intervals.
* **Feature Engineering:** Selected 11 physical features including `Pitch`, `Speed`, `Wind`, and `Trim`.
* **Model Comparison:** Evaluated **Random Forest, XGBoost, DNN, and 1D-CNN**.
* **Result:** Tree-based models (Random Forest/XGBoost) achieved the best performance with an **$R^2$ score > 98%**.
* **Insight:** Propeller Pitch was identified as the most critical feature influencing energy consumption.

## 📂 File Structure
* `ship_energy_prediction.ipynb`: The complete pipeline including data cleaning, feature engineering, modeling, and evaluation.

---

**Author:** Ligan Cai  
**Project Date:** 2026
