### . `report.md`
This is your technical documentation that "narrates the project story" as requested in the Final Submission instructions (Page 9).

```markdown
# Project Report: Improved Detection of Fraud Cases

## 1. Introduction
Fraud detection is a critical challenge in the financial sector. At Adey Innovations Inc., we aimed to solve the "Class Imbalance" problem where fraudulent transactions are a tiny fraction of total activity. Our mission was to minimize financial loss (False Negatives) without alienating legitimate customers (False Positives).

## 2. Data Analysis & Preprocessing
### 2.1 Datasets
- **Fraud_Data.csv:** E-commerce transactions.
- **IpAddress_to_Country.csv:** IP range mapping for geolocation analysis.
- **creditcard.csv:** Anonymized bank transactions (PCA-transformed).

### 2.2 Preprocessing Steps
- **Cleaning:** Handled missing values in geolocation data and removed duplicates in credit card data.
- **Geolocation Integration:** Converted IP addresses to integer format and performed a range-based merge (`merge_asof`) to map transactions to their origin country.
- **Feature Engineering:**
    - `time_since_signup`: Calculated the seconds between user registration and purchase.
    - `hour_of_day` & `day_of_week`: Extracted from timestamps to identify high-risk periods.

## 3. Modeling & Evaluation
### 3.1 Strategy for Class Imbalance
To handle the extreme imbalance (especially in the bank data), we applied **SMOTE (Synthetic Minority Over-sampling Technique)** to the training set only. This allowed our models to learn the characteristics of fraud rather than just guessing the majority class.

### 3.2 Model Comparison
We compared a baseline Logistic Regression against an XGBoost ensemble model.

| Dataset | Model | F1-Score | AUC-PR |
| :--- | :--- | :--- | :--- |
| E-commerce | Logistic Regression | 0.2774 | 0.2353 |
| **E-commerce** | **XGBoost (Best)** | **0.6700** | **0.5907** |
| Bank | Logistic Regression | 0.1002 | 0.7150 |
| **Bank** | **XGBoost (Best)** | **0.7692** | **0.8081** |

**Justification:** XGBoost was selected as the final model due to its superior ability to capture non-linear fraud patterns, resulting in much higher precision and F1-scores.

## 4. Model Explainability (SHAP Analysis)
Using SHAP, we identified the key drivers of fraud:
- **Immediate Purchases:** High fraud probability was strongly linked to very low `time_since_signup` values (e.g., transactions made 1 second after signing up).
- **Geographic Risk:** Countries like Japan, China, and Venezuela showed higher risk scores, whereas US-based transactions were statistically safer.
- **Account Age:** Long-term users had their risk scores significantly reduced by the model, acting as a "trust factor."

## 5. Business Recommendations
Based on the analysis, we recommend the following to Adey Innovations Inc.:
1. **New User Friction:** Implement a mandatory 24-hour verification hold for transactions made within 1 hour of account creation for values over a certain threshold.
2. **Enhanced IP Intelligence:** Invest in high-fidelity IP databases to reduce "Unknown" country matches, which currently correlate with higher risk.
3. **Regional MFA:** Trigger automated Multi-Factor Authentication (MFA) for transactions originating from high-risk countries identified in our SHAP summary.

## 6. Conclusion
The implementation of XGBoost combined with SMOTE successfully increased our fraud detection capabilities. By integrating model explainability, we move beyond "black-box" predictions and provide the business with actionable intelligence to protect assets and customers.