# Bank-Term-Deposit-Subscription-Prediction
ML Project which predicts Bank's Term Deposit Subscription by analysing the customer's Demographic,Financial and Campaign related Attributes.
# Bank Term Deposit Subscription Prediction

## Project Overview
This project uses machine learning to predict whether a customer will subscribe to a bank term deposit based on historical marketing campaign data.

The main objective is to help banks improve customer targeting, reduce unnecessary marketing calls, and increase campaign success rates.

## Objectives
- Predict the likelihood of customers subscribing to a term deposit.
- Improve the effectiveness of marketing campaigns.
- Reduce unnecessary marketing costs.
- Support data-driven customer targeting.

## Dataset
- **Total Records:** 45,211
- **Total Features:** 17
- **Target Variable:** `y`
- **Target Classes:** Yes (Subscribed) and No (Not Subscribed).

The dataset contains customer demographic, financial, and marketing campaign information.

The target distribution is:
- No subscription: 88.3%
- Subscription: 11.7%

## Project Workflow
1. Data loading and inspection.
2. Exploratory Data Analysis (EDA).
3. Missing values and duplicate checks.
4. Numerical and categorical feature analysis.
5. Data preprocessing and encoding.
6. Train-test splitting.
7. Model building and comparison.
8. Classification threshold optimization.
9. Hyperparameter tuning.
10. Final model evaluation.

## Data Preprocessing
- Applied One-Hot Encoding to categorical features.
- Applied binary mapping to binary categorical features.
- Used RobustScaler for numerical features.
- Capped extreme values in the `previous` feature using the 99th percentile.
- Used stratified train-test splitting to maintain class distribution.

## Models Evaluated
- Logistic Regression
- Weighted Logistic Regression
- Decision Tree
- Weighted Decision Tree
- Random Forest
- Weighted Random Forest
- Gradient Boosting
- Support Vector Machine (SVM)
- Weighted SVM

## Final Model and Results

The **Untuned Random Forest with a classification threshold of 0.4** was selected as the final model.

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 90.57% |
| Precision | 60.17% |
| Recall | 57.26% |
| F1-score | 58.68% |

The model was selected because it provided a good balance between precision and recall compared with the other shortlisted models.

## Business Recommendations
- Prioritize customers with higher predicted subscription probabilities.
- Use predictions to reduce unnecessary marketing calls.
- Monitor campaign performance to improve future targeting.

## Limitations
- The dataset is imbalanced.
- The model may produce incorrect predictions.
- Performance may vary with new campaign data.
- The `duration` feature may cause data leakage when predicting before a call.

## Future Work
- Improve feature selection.
- Explore techniques to handle class imbalance.
- Optimize the classification threshold.
- Test the model using newer campaign data.
- Develop a simple interface for customer targeting.

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

## Project Files
- `Bank_Term_Deposit_Subscription_Prediction.ipynb` – Complete project notebook.
- `README.md` – Project documentation.
- `Banking-call_data.xlsx` - Dataset.

## Conclusion
This project demonstrates how machine learning can help banks predict customer term deposit subscriptions and improve the effectiveness of direct marketing campaigns.
