# Breast Cancer Classification using Decision Tree and SVM

## Team Members
- Rasel Alowais
- Reema Alduraibi
- Raghad Albaqami
- Shaima Sadiq
- Maya Ali Syoufi

## Overview
This project implements breast cancer classification using two machine learning algorithms: 
Decision Tree & Support Vector Machine (SVM).
The project includes model training, evaluation, visualization, and performance comparison.


## Features
- Load and inspect the dataset
- Train/Test split (70/30)
- Decision Tree model
- SVM model with feature scaling
- Confusion matrix visualization
- ROC AUC score calculation
- Model improvement:
  - Decision Tree pruning (`max_depth`)
  - SVM kernel modification (`linear`)


## Project Structure
- Load dataset  
- Preprocess data  
- Train models  
- Evaluate performance  
- Visualize confusion matrices  
- Compare accuracy and ROC AUC  
- Apply model improvements

## Results Summary
The Decision Tree model achieved an accuracy of approximately 0.93.  
The SVM model with the default RBF kernel achieved an accuracy of approximately 0.97.  
The SVM model with a linear kernel achieved an accuracy of approximately 0.96.

## Technologies Used
- Python  
- Pandas  
- Matplotlib  
- Scikit-learn  

## Dataset
This project uses the **Breast Cancer Wisconsin Diagnostic Dataset** available through the `scikit-learn` library.

## How to Run
Install dependencies:
```bash
pip install pandas matplotlib scikit-learn
