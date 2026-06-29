# Lumina HealthPath: Predictive Metabolic Risk MOdeling
Lumina HealthPath specializes in providing non-invasive diagnostic insights through wearable device data and longitudinal health records. This project transitions the company's initial triage system from lagacy, hard-coded 'if-else' Excel macros to an automated , auditable, and risk -sensitive Logistic Regression machine learning pipeline.
## Business Challenge & Objectives
* **Problem**: Scaling diagnostic accuracy to handle an expected 500% spike in patient data next quarter.
* **Financial Impact**: Failure to automate results  in a $1.2M annual operatonal deficit due to manual medical staffingbottlenecks.
* **Core Constraint**: Regulatory auditors require highly interpretable feature coefficient.Patient safety mandates a strict minimum **Recall score of ≥ 0.85 to ensure high-risk cases are rarely missed.
---
## Key Project Milestones & Implementation
### Phase 1: Data Engineering & Exploratory Analysis
* **Cohort Audit** Handled missing values (3% in BMI, 4% in Glucose) systematically using imputation  learned solely from the trainig data.
* **Leakage Prevention**: Enforced strict train-test splits before performing any feature modifications.
* **Feature Scaling**: Implemented'StandardScaler' to bring metabolic markers into identical variance bounds, ensuring stable gradient descent convergence.
### Phase 2: Model Development & Weight Analysis
* **Algorithm Chosen**: Transparent Logistic Regression optimized with 'class_weight='balanced'' to prioritize high-risk metabolic anomalies.
* **Interpretable Odds Ratios**: Extracted explicite feature coefficients mapping clinical impact:
   * **Glucose Levels**: Multiplies log-odds of risk significantly(strongest biomarker catalyst).
   * **BMI & Age**: Display positive coefficients matching real- world clinical baseline.
   * **Activity Metrics**: Display a protective negative weight, proving increased activity reduces overall metabolic risk.
### Phase 3: Clinical Validation & Performance Visualizations
* **Recall Score Achieved**: **0.96** (Significantly exceeding the strict **≥ 0.85** benchmark).
* **False Negative Rate**: Restricted to just **112cases** out of a 10,000 patient test set (well under the **<15%** maximum safety threshold).
---
## Expected Business Outcome
Replacing manual clinical triage thresholds with this validated framework automates **90% of initial screenings**, trimspatient records manual review time by **75%**, and provides a scalable system ready to roll out across 200+ partner hospitals.
## Tech Stack & Dependencies
* **Environment**: Python (Scikit-Learn, Pandas, Numpy,Matplotlib, Seaborn)
* **IDE**: VS Code Jupyter Notebook Ecosystem