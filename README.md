# Menopause Prediction Using Machine Learning

Binary classification model to predict menopausal status based on clinical and lifestyle features.

## Project Overview

This project develops and compares multiple machine learning algorithms to predict whether a woman has reached menopause based on 14 clinical and lifestyle features including age, BMI, hormone levels, sleep patterns, and menstrual history.

**Best Model:** Random Forest Classifier  
**Test Accuracy:** 76.3%  
**Training Accuracy:** 76.5%  
**Overfitting Gap:** 0.2%

## Dataset

- **Samples:** 1,500 (balanced synthetic data)
- **Features:** 14 numerical and categorical features
- **Target:** Binary classification (0 = Not Menopausal, 1 = Postmenopausal)
- **Split:** 60% class 0, 40% class 1

### Key Features

- Demographics: age, BMI, smoking status
- Hormones: FSH, LH, estradiol levels
- Lifestyle: sleep hours, exercise minutes, stress level
- Health metrics: systolic blood pressure, vitamin D
- Reproductive history: age at menarche, pregnancies, menstrual periods

## Machine Learning Models

Six algorithms were trained and evaluated:

| Model | Test Accuracy | Train-Test Gap | Status |
|-------|---------------|----------------|--------|
| Random Forest | 76.3% | 0.2% | Best Model |
| XGBoost | 76.0% | 8.5% | Overfitting |
| SVM | 73.7% | 0.4% | Good |
| Logistic Regression | 74.7% | 1.7% | Good |
| KNN | 72.0% | 0.2% | Baseline |
| Decision Tree | 75.0% | 0.5% | Good |

## Best Model Performance

Random Forest with hyperparameter tuning:
- max_depth=7
- min_samples_leaf=27
- min_samples_split=17

**Classification Metrics:**
- Precision: 0.74 (class 0), 0.78 (class 1)
- Recall: 0.71 (class 0), 0.80 (class 1)
- F1-Score: 0.72 (class 0), 0.79 (class 1)

## Technologies Used

- Python 3.8+
- pandas, numpy
- scikit-learn
- XGBoost
- matplotlib, seaborn
- Jupyter Notebook

## Methodology

1. Data preprocessing (encoding, standardization)
2. Train-test split (80-20)
3. Model training with 6 different algorithms
4. Hyperparameter tuning (RandomizedSearchCV and manual)
5. Model evaluation using accuracy, precision, recall, F1-score
6. Selection of best model based on accuracy and generalization

## Results

The Random Forest model achieved 76.3% test accuracy with minimal overfitting, making it the most reliable model for menopause prediction. This accuracy aligns with published research on menopause prediction using similar features.

## Future Work

- Validate with real clinical data
- Add more features (genetic markers, additional hormones)
- Deploy as web application using Streamlit
- Implement ensemble methods
