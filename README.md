  
  # Dental Caries Risk Prediction & Analytics
  
  An end-to-end healthcare analytics and machine learning project focused on identifying factors associated with untreated dental caries using structured NHANES survey data.
  
  ## Overview
  
  This project analyses healthcare, demographic, dietary and dental-care data to identify patterns associated with dental caries in children and adolescents.
  
  The project covers:
  
  - Data integration, cleaning and preprocessing
  - Exploratory Data Analysis (EDA)
  - Feature selection using permutation importance
  - Class imbalance handling
  - Predictive modelling and performance evaluation
  - Hyperparameter tuning and cross-validation
  - Explainable AI using SHAP
  
  ## Dataset
  
  - **Source:** CDC NHANES 2013–2014
  - **Participants:** 2,651
  - **Age group:** 6–19 years
  - **Initial features:** 15
  - **Selected features:** 7
  - **Positive cases:** 536 (20.2%)
  - **Train-test split:** 80:20
  
  ## Methodology
  
  1. Integrated multiple NHANES datasets using participant identifiers.
  2. Created a binary target variable representing untreated dental caries.
  3. Performed data cleaning and exploratory data analysis.
  4. Reduced 15 candidate features to 7 using permutation importance.
  5. Applied imputation, feature scaling, one-hot encoding and class weighting.
  6. Evaluated four machine learning models using 5-fold cross-validation and GridSearchCV.
  7. Applied SHAP to interpret model predictions and rank influential features.
  
  ## Model Performance
  
  | Model | Test ROC-AUC |
  |---|---:|
  | Logistic Regression | 0.682 |
  | Random Forest | 0.667 |
  | Gradient Boosting | 0.665 |
  | Decision Tree | 0.629 |
  
  Logistic Regression achieved the highest test ROC-AUC of 0.682, an F1-score of 0.423 and a recall of 55.1%.
  
  ## Key Findings
  
  - Reduced feature dimensionality by 53.3% while maintaining predictive performance.
  - Time since the last dental visit emerged as the most influential feature.
  - Dental visit recency had 2.25 times the average absolute SHAP value of the next-ranked feature.
  - Removing dental-care behaviour features substantially reduced predictive performance.
  - More complex models did not meaningfully outperform Logistic Regression.
  
  ## Visualizations
  
  ### Exploratory Data Analysis
  ![EDA](figures/eda.png)
  
  ### Model Performance Comparison
  ![Model Comparison](figures/model_comparison.png)
  
  ### SHAP Feature Importance
  ![SHAP Analysis](figures/shap_importance.png)
  
  ## Tech Stack
  
  Python, Pandas, NumPy, Scikit-learn, Matplotlib, SHAP, Jupyter Notebook
  
  ## Known Limitations
  
  - The analysis uses a single NHANES survey cycle.
  - Dietary information is based on a single day of recall.
  - NHANES survey weights were not applied.
  - Dental-care behaviour may partly reflect existing dental problems.
  - Identified relationships represent associations, not causation.
  - Models have not been independently validated for clinical use.
  
  ## Future Work
  
  - Expand the dataset using additional NHANES survey cycles.
  - Evaluate additional demographic and oral hygiene variables.
  - Develop an interactive healthcare analytics dashboard.
  - Explore integration with image-based dental caries detection models.
  
  ## Technical Report
  
  [View the complete technical report](docs/dental_caries_technical_report.pdf)
  
  ## Data Source
  
  [CDC — National Health and Nutrition Examination Survey (NHANES)](https://wwwn.cdc.gov/nchs/nhanes/)
  
  ## Getting Started
  
  Clone the repository:
  
  ```bash
  git clone https://github.com/kartiiksinghal/dental-caries-predictive-analytics.git
  cd dental-caries-predictive-analytics
  pip install -r requirements.txt
  jupyter lab
  ```
  
  Open `01_load_and_label.ipynb` and run all cells.
  
