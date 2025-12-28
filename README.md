# Adey Innovations Inc. - Fraud Detection Mastery
**10 Academy AI Mastery: Week 5 & 6 Challenge**

## 🎯 Overview
This project focuses on building a robust fraud detection system for e-commerce and bank transactions. As a data scientist at Adey Innovations Inc., the goal is to improve the detection of fraudulent activities while maintaining a seamless user experience by balancing the trade-off between security and transaction speed.

## 🚀 Key Features
- **Geolocation Integration:** Mapping IP addresses to countries to identify high-risk regions.
- **Advanced Feature Engineering:** Creating time-based and velocity features to capture fraud patterns.
- **Handling Class Imbalance:** Implementing SMOTE and stratified sampling to manage highly skewed datasets.
- **Machine Learning Pipelines:** Comparison between Baseline (Logistic Regression) and Ensemble (XGBoost) models.
- **Model Explainability:** Using SHAP to interpret model decisions and provide actionable business insights.

## 📂 Project Structure
```text
fraud-detection/
├── .vscode/
│   └── settings.json
├── .github/
│   └── workflows/
│       └── unittests.yml
├── data/
│   ├── raw/               # Original datasets (not tracked by git)
│   └── processed/         # Cleaned and feature-engineered data
├── notebooks/
│   ├── eda-fraud-data.ipynb
│   ├── eda-creditcard.ipynb
│   ├── feature-engineering.ipynb
│   ├── modeling.ipynb
│   ├── shap-explainability.ipynb
│   └── README.md
├── models/                # Saved model artifacts (.pkl files)
├── scripts/               # Helper scripts for automation
├── requirements.txt       # Python dependencies
├── README.md              # Project documentation
└── .gitignore

🛠️ Installation & Setup

    Clone the repository:
    code Bash

    
git clone https://github.com/your-username/fraud-detection.git
cd fraud-detection

  

Create and Activate Virtual Environment:
code Bash

    
python -m venv venv
# Windows:
venv\Scripts\activate
# Mac/Linux:
source venv/bin/activate

  

Install Dependencies:
code Bash

    
pip install -r requirements.txt

  

Register Kernel for Jupyter:
code Bash

        
    python -m ipykernel install --user --name=fraud_env --display-name "Python (Fraud Detection)"

      

📊 Results Summary

    E-commerce Fraud Model: XGBoost achieved an F1-Score of 0.67 and AUC-PR of 0.59.

    Credit Card Fraud Model: XGBoost achieved an F1-Score of 0.77 and AUC-PR of 0.81.

👥 Team & Tutors

    Tutors: Kerod, Mahbubah, Filimon