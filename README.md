# AI Hiring Bias Audit

## Project Overview
This project examines demographic bias in an AI-based hiring classification system using IBM AI Fairness 360 and SHAP.

## Objectives
- Detect demographic disparities in hiring predictions.
- Measure Demographic Parity and Equalized Odds.
- Apply Reweighing to reduce bias.
- Apply Equalized Odds Post-processing.
- Explain individual predictions using SHAP.

## Technologies Used
- Python
- Pandas and NumPy
- Scikit-learn
- IBM AI Fairness 360
- SHAP
- Matplotlib and Seaborn
- Jupyter Notebook

## Methodology
1. Dataset loading and preprocessing
2. Exploratory Data Analysis
3. Logistic Regression classification
4. Fairness evaluation
5. Reweighing
6. Equalized Odds Post-processing
7. SHAP Explainability
8. Final comparison and conclusion

## Dataset
Predicting Hiring Decisions in Recruitment Data – [Kaggle Dataset](https://www.kaggle.com/datasets/rabieelkharoua/predicting-hiring-decisions-in-recruitment-data)

Download the dataset and place `recruitment_data.csv` in the project folder before running the notebook.

## How to Run
1. Clone this repository.
2. Install dependencies using `pip install -r requirements.txt`.
3. Download the Kaggle dataset.
4. Place the CSV file beside the notebook.
5. Open the notebook in VS Code.
6. Run all cells.

## Note
This project is for educational purposes. The dataset is synthetic and should not be used for real hiring decisions.
