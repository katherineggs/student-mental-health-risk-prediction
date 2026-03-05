# Student Mental Health Risk Prediction Using Machine Learning
Master’s Degree in Data Science and Business Analytics  
Thesis Project – Depression Risk Factors and Predictive Modeling

## Executive Summary

Mental health disorders among university students have become a growing global concern. Academic pressure, financial stress, emotional instability, and lifestyle factors contribute to an increased risk of depression in young adults.

This master's thesis develops a supervised machine learning model to predict depression risk among university students using structured demographic, academic, and behavioral data.

Using the **Student Depression Dataset (Kaggle, Shamim 2025)** with more than 27,000 observations, two classification algorithms were implemented and optimized:

- Random Forest  
- XGBoost (with GridSearchCV hyperparameter tuning)

Both models achieved strong predictive performance, with overall accuracy above **84%**.

⚠️ This project is for academic research purposes only and is not intended for clinical diagnosis.

---

## Table of Contents

1. [Research Motivation](#research-motivation)  
2. [Dataset](#dataset)  
3. [Methodology](#methodology)  
4. [Model Performance](#model-performance)  
5. [Model Comparison & Selection](#model-comparison--selection)  
6. [Key Insights](#key-insights)  
7. [Institutional Implications](#institutional-implications)  
8. [Language Note](#language-note)  
9. [Version Control Note](#version-control-note)  
10. [Author](#author)

---

## Research Motivation

Adolescence and early adulthood are critical developmental stages in which emotional and neurological stability are essential.

Students face overlapping risk factors that may impact:

- Academic performance  
- Emotional wellbeing  
- Social relationships  
- Long-term personal stability  

Early detection of risk patterns could allow educational institutions to design preventive and targeted mental health support systems.

---

## Dataset

- Source: Student Depression Dataset (Kaggle)  
- Observations: 27,000+  
- Type: Structured tabular dataset  
- Target Variable: Depression Risk (binary classification)

---

## Methodology

Two supervised classification algorithms were trained and evaluated:

### Random Forest  
### XGBoost Classifier  

Both models were selected for:

- Robustness to noisy variables  
- Ability to handle mixed data types  
- Capability to capture non-linear interactions  

Hyperparameter tuning was performed using **GridSearchCV** to optimize performance.

### Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib / Seaborn
- GridSearchCV

---

## Model Performance

Both models achieved strong and balanced predictive performance.

### Random Forest

- Accuracy: 84%  
- Precision (Depression class): 86%  
- Recall (Depression class): 88%  
- F1-score (Depression class): 87%  

### XGBoost

- Accuracy: 84%  
- Precision (Depression class): 86%  
- Recall (Depression class): 87%  
- F1-score (Depression class): 86%  

Both models demonstrated a strong balance between sensitivity (recall) and precision, indicating the ability to correctly identify students at risk while minimizing false positives.

The results indicate strong model generalization and robustness across evaluation metrics, supporting the feasibility of machine learning approaches for structured mental health risk prediction.

---

## Model Comparison & Selection

- **Random Forest** showed slightly higher recall, prioritizing sensitivity and maximizing detection of at-risk students.
- **XGBoost** demonstrated slightly stronger precision and overall prediction stability.

Although both models performed similarly, **XGBoost was selected as the final model** due to its ability to reduce false negatives while maintaining high overall performance — a critical factor in mental health risk detection contexts.

This highlights the importance of contextual decision-making when selecting machine learning models.

---

## Key Insights

- Behavioral and stress-related variables had greater predictive impact than purely demographic features.
- Academic and financial stress are strong contributors to depression risk.
- Machine learning models can effectively capture complex interactions between emotional and contextual factors.

---

## Institutional Implications

The results demonstrate the potential of predictive analytics to support:

- Early-warning systems in universities  
- Targeted mental health intervention programs  
- Resource allocation optimization  
- Preventive wellbeing strategies  

---

# Version Control Note

This repository contains a single consolidated submission.

The thesis was developed and validated in a private academic environment. The final approved version of the code was uploaded after academic evaluation.

---

# Language Note
The full written thesis document is in Spanish.

However, this repository contains the complete implementation and codebase in English.

---

# Author

Katherine García Granados