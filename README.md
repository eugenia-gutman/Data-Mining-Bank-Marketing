# **DATA MINING FOR BANK DIRECT MARKETING**


## EXECUTIVE SUMMARY


**Project overview and goals**

Portugese banks are experiencing increasing competitive and economic pressures to sell
Advanced Deposit investment product to their customers. The increase in number of telemarketing campaigns seems to reduce the effect of those promotions. The goal of this data mining project is to improve potential customer targeting to make the campaigns more efficient.

\
**Findings**

The recommended machine learning model for improving telemarketing campaign efficiency is Logistic Regression with manual feature engineering and selection. At a classification threshold of 0.5, the model achieved 89.7% test accuracy, 66.7% precision and 21.5% recall for successful conversions, compared with 26.2% recall for KNN. Although the optimized Decision Tree achieved slightly higher test accuracy (89.78% versus 89.73%), Logistic Regression achieved the highest conversion precision among the evaluated models and is the model used in the lift-curve analysis.

\
**Recommendations**

Apply the Logistic Regression model with a Targeting Level of 75% to improve estimated campaign conversion from 11% to approximately 14%. Based on the lift curve, targeting the 75% of contacts with the highest predicted conversion probabilities is estimated to capture approximately 90% of the Advanced Deposit sales that would have been obtained by contacting the entire population.

\
![Lift Curve](images/lift_curve.png)

\
Most powerful predictors of the sales phone call outcome are:


*   **Economic conditions.** During the times of low Employment Variation Rate and high Consumer Price Index customers are more likely to purchase Advanced Deposit
*   **Previous calls results.** Customers who previously declined Advance Deposit are more likely to decline it in the future
*   **Month when call is made.** Most successes are achived in March, August and December



\
*

# METHODOLOGY

\
**Data**

The dataset comes from the UCI Machine Learning repository [link](https://archive.ics.uci.edu/ml/datasets/bank+marketing). The data is from a Portuguese banking institution and is a collection of the results of multiple marketing campaigns. After data preparation, 4,640 of 40,907 contacts (11.3%) resulted in a successful conversion.

**Conversion Rate**

![Conversion Rate](images/conversion.png)

**Categorical Variable Conversion Rates**

![Categorical Variable Conversion Rates](images/conversion_cat_vars.png)

The stacked horizontal bars show the number of converted and non-converted contacts within each category.

\
**Machine Learning Models**


The analysis follows a **classification modeling approach** to predict whether a bank customer will subscribe to a term deposit. After cleaning the data, removing the post-call duration variable to avoid data leakage, encoding categorical variables, and splitting the data into training and test sets, four baseline models were compared: **K-Nearest Neighbors (KNN), linear Support Vector Machine (SVM), Decision Tree, and Logistic Regression**.

The Decision Tree model was optimized using GridSearchCV with five-fold cross-validation on the training data, evaluating 72 hyperparameter combinations (360 cross-validation fits). The best combination used Gini impurity, a maximum depth of 5, a minimum split size of 1% of training samples. Test accuracy improved from 83.95% to 89.78%, while training accuracy decreased from 99.56% to 90.25%, indicating substantially reduced overfitting. Precision for successful conversions improved from 30.96% to 63.41%, while recall decreased from 32.12% to 26.51%.

Logistic Regression model enhancements included feature scaling, removal of redundant/correlated variables, polynomial features and interactions, L1 regularization for feature selection, and statistical significance testing. The selected model with manual feature engineering (Log Reg 3) achieved approximately 89.7% test accuracy, 66.7% positive-class precision, and 21.5% positive-class recall at the classification threshold of 0.5; by comparison, KNN achieved 26.2% positive-class recall.

\
**Classification Models Comparison**
| Model | Train Time | Train Accuracy | Test Accuracy | Conversion Precision | Conversion Recall |
| ----- | ---------- | -------------: | ------------: | -------------------: | ----------------: |
| Base Model (KNN) | 3.4 sec | 91.24% | 88.74% | 52.09% | 26.20% |
| Simple Model (SVM) | 2 min 45 sec | 87.38% | 87.21% | 39.45% | 20.84% |
| Decision Tree (Baseline) | 0.3 sec | 99.56% | 83.95% | 30.96% | 32.12% |
| Decision Tree (GridSearchCV) | 31.8 sec | 90.25% | 89.78% | 63.41% | 26.51% |
| Logistic Regression (Feature Engineering) | 2 min 6 sec | 90.06% | 89.73% | 66.67% | 21.54% |


\
**Python Code**


[CRISP_DM_bank_marketing.ipynb](CRISP_DM_bank_marketing.ipynb)






---


