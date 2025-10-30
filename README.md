# PLASTISENSE  
**AI-Based Plastic Waste Detection System in Water Bodies**  
## Introduction

Plastic pollution is one of the largest environmental challenges affecting all forms of life on Earth. Since plastic is non-biodegradable, it releases toxic gases that harm the environment and contaminate water bodies. Detecting and removing **microplastics** from water sources is crucial for maintaining ecological balance.

To address these concerns, we developed **PlastiSense**, an **AI-based system for real-time plastic waste detection** in water bodies. Traditional water quality monitoring methods are often **time-consuming, expensive**, and require **human intervention**. PlastiSense overcomes these limitations by using machine learning to automatically analyze water quality data and detect plastic contamination.

---

## Dataset and Preprocessing

We used the **Water Quality Prediction** dataset from **Kaggle**, which contains approximately **1 million data points**. The dataset required significant preprocessing due to **missing values** and **outliers**.

## The dataset used in this project can be downloaded from [Kaggle](https://www.kaggle.com/).

### Data Cleaning Steps:
- **Missing Values:** Removed or imputed using data preprocessing techniques  
- **Outlier Detection:** Applied **Interquartile Range (IQR)** and **Isolation Forest algorithms**  
- **Feature Scaling:** Used **StandardScaler** for normalization  

### Key Features Used:
| Feature | Description |
|----------|-------------|
| **pH** | Indicates water acidity or alkalinity |
| **Turbidity** | Measures water transparency; high value indicates contamination |
| **TDS (Total Dissolved Solids)** | Includes dissolved matter like microplastics |
| **Conductivity** | Indicates contamination through electrical conductivity |

---

## Model Selection and Implementation

We initially trained a **Random Forest Classifier** but achieved better performance using **XGBoost Classifier**, which reached **86.09% accuracy**.

### Model Details:
- **Model:** XGBoost Classifier  
- **Train-Test Split:** 80-20  
- **Hyperparameter Tuning:** Applied for optimal performance  
- **Prediction Output:**  
  - `0` → No plastic waste detected  
  - `1` → Plastic waste detected  

### Confidence Scaling:
```python
raw_confidence = max(xgb_model.predict_proba(scaled_features)[0])

# If no plastic waste detected
if prediction == 0:
    confidence = raw_confidence * 65
# If plastic waste detected
else:
    confidence = 65 + (raw_confidence * 35)