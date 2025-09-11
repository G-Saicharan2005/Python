# 📉 Customer Churn Prediction – Lloyds Banking Group Simulation

This project focuses on predicting **customer churn** – identifying customers likely to leave a business.  
The work follows a structured approach inspired by the **Forage Lloyds Banking Group Data Science Simulation**, covering **data exploration, preprocessing, model development, and evaluation**.


## 🗂️ Project Tasks

### 🔹 Task 1 – Data Preparation & EDA
- **Data Selection:** Chose datasets covering **customer demographics, transaction history, and service interactions** to capture behaviour patterns relevant to churn.  
- **Exploratory Data Analysis (EDA):**
  - Visualised trends using **histograms, scatter plots, and boxplots**.  
  - Identified **key features** correlated with churn (e.g., service usage, complaints, tenure).  
- **Data Cleaning & Preprocessing:**
  - Handled missing values (imputation/removal as appropriate).  
  - Detected and addressed **outliers** to avoid skewed predictions.  
  - Standardised numerical features for consistency.  
  - Encoded categorical variables using **one-hot encoding** for ML compatibility.  


### 🔹 Task 2 – Model Development & Evaluation
- **Algorithm Selection:** Considered Logistic Regression, Decision Trees, Random Forests, Gradient Boosting, and Neural Networks.  
  - Final choice balanced **accuracy and interpretability**, critical for a banking context.  
- **Model Training:**
  - Used **cross-validation** to ensure generalisation.  
  - Performed **hyperparameter tuning** for performance optimisation.  
- **Evaluation Metrics:**
  - Precision, Recall, F1-score, ROC-AUC, and **confusion matrix**.  
  - Special focus on **imbalanced data challenges** (false negatives carry higher risk in churn prediction).  
- **Business Insights:**
  - Model can help identify **at-risk customers**.  
  - Enables **retention strategies** such as personalised offers, improved support, and proactive engagement.  


## 📊 Tech Stack
- **Languages & Libraries:** Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn  
- **Techniques:** EDA, feature engineering, supervised learning, model evaluation, hyperparameter tuning  


## 📈 Results
- Built and compared multiple models for churn prediction.  
- Achieved strong performance with **balanced accuracy and interpretability**.  
- Delivered actionable insights for **customer retention strategies**.  

   git clone https://github.com/your-username/churn-prediction.git
   cd churn-prediction
