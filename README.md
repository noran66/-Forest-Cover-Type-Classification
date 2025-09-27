# Forest Cover Type Classification

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.2%2B-orange)
![XGBoost](https://img.shields.io/badge/XGBoost-1.7%2B-green)
![Machine Learning](https://img.shields.io/badge/Machine-Learning-purple)

## 📖 Project Overview
This project implements a multi-class classification system to predict forest cover types based on cartographic and environmental features. The model helps in forest management and conservation efforts.

## 🎯 Business Problem
Accurate forest cover classification is essential for:
- Sustainable forest management
- Wildlife habitat conservation
- Climate change research
- Resource allocation planning

## 📊 Dataset
- **Source**: UCI Covertype Dataset
- **Samples**: 581,012 observations
- **Features**: 54 cartographic variables
- **Target**: 7 forest cover types

### Key Features:
- Elevation, Aspect, Slope
- Distance to hydrology
- Hillshade indices
- Wilderness area (4 types)
- Soil type (40 types)

## 🛠 Technical Implementation

### Models Used:
1. **Random Forest Classifier**
2. **XGBoost Classifier**

### Preprocessing:
- Handling categorical features
- Train-test split (80-20)
- Feature scaling (where applicable)

### Evaluation Metrics:
- Accuracy Score
- Classification Report
- Confusion Matrix
- Feature Importance Analysis

## 📈 Results

### Model Performance:
| Model | Accuracy | Precision | Recall | F1-Score |
|-------|----------|-----------|--------|----------|
| Random Forest | 0.8945 | 0.8921 | 0.8945 | 0.8928 |
| XGBoost | 0.9012 | 0.8998 | 0.9012 | 0.9001 |

### Key Findings:
- XGBoout performed slightly better than Random Forest
- Elevation was the most important feature
- Model achieved over 90% accuracy on test data

## 🚀 How to Run

### Prerequisites:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost joblib