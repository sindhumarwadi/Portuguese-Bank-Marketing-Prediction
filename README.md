# Portuguese Bank Marketing Prediction

## Project Overview
This project uses Machine Learning to predict whether a customer will subscribe to a bank term deposit based on customer information, previous marketing campaigns, and economic indicators.

## Problem Statement
Banks conduct direct marketing campaigns to promote term deposits. Contacting every customer is time-consuming and costly. This project aims to identify potential subscribers and improve marketing campaign efficiency.

## Project Objectives
- Perform data cleaning and exploratory data analysis.
- Identify important customer and campaign-related factors.
- Apply feature engineering and data preprocessing.
- Build and compare multiple classification models.
- Optimize Random Forest hyperparameters.
- Optimize the decision threshold.
- Generate business insights and recommendations.

## Dataset Description
- Dataset: Portuguese Bank Marketing Dataset
- Original Records: 41,188
- Records after duplicate removal: 41,176
- Independent Features: 20
- Target Variable: `y` (Yes / No)
- Missing Values: 0

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Joblib

## Machine Learning Algorithms
1. Logistic Regression
2. Decision Tree
3. Random Forest
4. K-Nearest Neighbors
5. Linear Support Vector Machine
6. Gradient Boosting

## Best Model
**Optimized Random Forest Classifier**

Hyperparameter tuning was performed using RandomizedSearchCV, followed by decision threshold optimization.

**Decision Threshold:** 0.55

## Final Model Performance

| Metric | Score |
|---|---:|
| Accuracy | 87.72% |
| Precision | 46.54% |
| Recall | 60.13% |
| F1-score | 52.47% |
| ROC-AUC | 80.82% |
| PR-AUC | 48.27% |

## Key Features
- euribor3m
- nr.employed
- age
- emp.var.rate
- cons.price.idx
- cons.conf.idx
- campaign
- previously_contacted

## Business Recommendations
- Target customers with higher predicted subscription probabilities.
- Segment customers based on relevant characteristics.
- Avoid excessive repeated marketing calls.
- Analyze previous campaign outcomes.
- Allocate marketing resources efficiently.

## Project Structure
- `models/` – Saved Random Forest model, preprocessor, and decision threshold.
- `Project4_Bank_Marketing.ipynb` – Project analysis and model development.
- `requirements.txt` – Required Python libraries.
- `.gitignore` – Files excluded from Git tracking.

## How to Run
1. Clone or download this repository.
2. Install dependencies:

   `pip install -r requirements.txt`

3. Open the Jupyter Notebook.
4. Run notebook cells in sequence.

Note: The original dataset is not included in this repository. Obtain the Portuguese Bank Marketing dataset separately and update the notebook dataset path if required.

## Conclusion
The optimized Random Forest model achieved 87.72% accuracy and a 52.47% F1-score at the selected threshold of 0.55. This project demonstrates how machine learning can help banks identify potential term-deposit subscribers and improve marketing campaign efficiency.

## Author
Sindhutai Marwadi