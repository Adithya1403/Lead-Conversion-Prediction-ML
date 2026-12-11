# Lead Conversion Prediction using Machine Learning

## Project Overview

This project aims to predict lead conversion using historical customer lead data and machine learning techniques. The system helps businesses identify potential customers, prioritize sales follow-ups and improve resource allocation.

## Project Objectives

- Analyse historical lead conversion patterns.
- Identify important predictive features.
- Develop and compare machine learning classification models.
- Predict the conversion potential of pending leads.
- Categorize leads based on sales priority.

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## Dataset Overview

- Total records: 27,375
- Original columns: 15
- Target variable: Converted
- Problem type: Binary Classification

## Project Workflow

1. Data understanding
2. Data cleaning and preprocessing
3. Feature engineering
4. Exploratory Data Analysis
5. Categorical encoding
6. Train-test split
7. Model development
8. Model evaluation and comparison
9. Cross-validation
10. Feature importance analysis
11. Lead conversion prediction
12. Model saving

## Model Performance

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 91.99% | 43.60% | 64.50% | 52.03% | 82.64% |
| Decision Tree | 91.31% | 40.68% | 63.31% | 49.54% | 77.33% |
| Random Forest | 94.82% | 61.27% | 62.72% | 61.99% | 84.05% |

Random Forest was selected as the best-performing model based on F1 Score, achieving an average cross-validation F1 Score of 64.60%.

## Key Insights

- Random Forest achieved the highest accuracy, precision, F1 Score and ROC-AUC.
- Salesperson assignment and marketing campaigns were important predictive features.
- Lead creation month and day also contributed to model predictions.

## Lead Priority Distribution

The selected model was applied to 14,832 pending leads.

| Priority | Number of Leads |
|---|---:|
| High | 447 |
| Medium | 1,175 |
| Low | 13,210 |
| Total | 14,832 |

## Business Recommendations

- Prioritize high-scoring leads for follow-up.
- Develop targeted engagement strategies for medium-priority leads.
- Analyse marketing campaign performance.
- Monitor actual conversion outcomes.
- Regularly retrain the model using updated lead data.

## Project Limitations

- Imbalanced target classes.
- Predefined lead priority thresholds.
- Pending lead predictions are not yet verified against actual outcomes.
- Further independent validation is required before production deployment.

## Future Scope

- Hyperparameter tuning
- Probability calibration
- Real-time lead prediction
- Interactive sales dashboard
- CRM system integration

## Conclusion

The project successfully developed a machine learning-based lead conversion prediction system. Random Forest demonstrated the best overall performance among the evaluated models. The system can support data-driven sales decisions and effective lead prioritization.

## Author

Aditha Shaju
