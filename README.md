# AI Credit Card Fraud Detection

## Project Overview
AI Credit Card Fraud Detection is a machine-learning project designed to identify potentially fraudulent financial transactions.

The project analyses transaction details such as transaction type, amount, and sender and receiver account balances to predict whether a transaction is fraudulent or genuine.

## Objectives
- Analyse financial transaction data.
- Identify patterns related to fraudulent transactions.
- Handle imbalanced transaction data.
- Build a machine-learning model to classify transactions.
- Develop a simple interface to make predictions.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Logistic Regression
- Streamlit
- Joblib
- Jupyter Notebook

## Dataset
The project uses a financial transaction dataset containing transaction details and fraud labels.

Important columns include:
- `type` – Transaction type.
- `amount` – Transaction amount.
- `oldbalanceOrg` – Sender's balance before the transaction.
- `newbalanceOrig` – Sender's balance after the transaction.
- `oldbalanceDest` – Receiver's balance before the transaction.
- `newbalanceDest` – Receiver's balance after the transaction.
- `isFraud` – Indicates whether the transaction is fraudulent.

## Data Analysis and Preprocessing
- Checked the dataset for missing values.
- Analysed genuine and fraudulent transaction distributions.
- Explored transaction types and transaction amounts.
- Visualised fraud patterns using graphs and charts.
- Removed unnecessary columns such as transaction IDs and `isFlaggedFraud`.
- Applied feature scaling to numerical columns.
- Used One-Hot Encoding for categorical transaction types.

## Machine Learning Model
Logistic Regression was used for fraud classification.

A Scikit-learn Pipeline was created using:
- StandardScaler for numerical features.
- OneHotEncoder for categorical features.
- Logistic Regression with `class_weight='balanced'` to address class imbalance.

The model was evaluated using:
- Classification Report
- Confusion Matrix
- Accuracy

## Prediction Application
A simple Streamlit application was developed.

Users can enter transaction details such as transaction type, amount and account balances. The saved machine-learning pipeline then predicts whether the transaction may be fraudulent or genuine.

## Project Files
- `analysis_model.ipynb` – Exploratory Data Analysis and model development.
- `fraud_detection.py` – Streamlit prediction application.
- `fraud_detection_pipeline.pkl` – Saved machine-learning pipeline.
- `AIML Dataset.csv` – Original dataset (not included in this repository).

## Future Scope
- Improve fraud detection performance.
- Explore advanced machine-learning algorithms.
- Add real-time transaction monitoring.
- Improve the prediction interface.
- Evaluate the model using additional performance metrics.

## Conclusion
This project demonstrates how machine learning can be used to analyse financial transactions and identify potentially fraudulent activities. It also provides a simple prediction interface for testing transaction details.
