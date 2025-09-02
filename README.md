🏥 Medical Cost Prediction

This project predicts individual medical expenses based on demographic and lifestyle attributes using machine learning techniques. The dataset used is the Medical Cost Personal Dataset from Kaggle, which includes information such as age, BMI, smoking status, and region.

🔗 Dataset Source: Medical Cost Personal Dataset (Kaggle)

📖 Project Overview

Healthcare costs vary widely based on individual habits and health indicators. This project leverages regression models to estimate medical charges, helping us:

Understand which features impact healthcare costs the most.

Build a predictive system that can aid insurance companies and healthcare providers in cost estimation.

Explore the role of lifestyle choices (like smoking) in determining expenses.

📊 Dataset Description

The dataset contains 1,338 observations and 7 features:

Feature	     Description
age	         Age of the individual
sex	         Gender (male/female)
bmi	         Body Mass Index (BMI)
children	   Number of dependents covered by insurance
smoker	     Smoking status (yes/no)
region	     Residential region (northeast, northwest, southeast, southwest)
charges	     Medical cost billed (target variable)

⚙️ Workflow

Exploratory Data Analysis (EDA)

Summarized statistics and visualizations.

Examined the distribution of charges.

Explored correlations between features.

Data Preprocessing

Encoded categorical features (sex, smoker, region).

Cleaned and transformed the dataset.

Modeling

Implemented multiple regression models:

Linear Regression

Decision Tree Regressor

Random Forest Regressor

Compared model performances.

Evaluation

Metrics: R² Score, Mean Absolute Error (MAE), Mean Squared Error (MSE).

Identified best-performing models.

🚀 Results & Insights

Smoking status is the strongest driver of higher medical charges.

BMI and age also significantly impact medical costs.

Among tested models, Random Forest Regressor achieved the best predictive performance.

💻 Installation & Usage

Clone the repository and install the required dependencies:

git clone [https://github.com//medical-cost-prediction.git](https://github.com/Ansuman-DS/Med_cost_prediction)
cd medical-cost-prediction
pip install -r requirements.txt


Run the notebook:

jupyter notebook med_cost_prediction.ipynb

📦 Requirements

Python 3.7+

pandas

numpy

matplotlib

seaborn

scikit-learn

jupyter

Install dependencies:

pip install -r requirements.txt

🙌 Acknowledgements

Dataset: Medical Cost Personal Dataset (Kaggle)
 by mirichoi0218

Tools: Python, pandas, scikit-learn, matplotlib, seaborn
