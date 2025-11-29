# Comparing_Classifiers

# Overview

This project aims to assess how well different classification
algorithms---Logistic Regression, KNN, Decision Trees, Random Forests,
and SVM---perform on a phone-based bank marketing dataset. The primary
objective is to predict whether a customer will agree to open a term
deposit.

The working notebook is available here: *Comparing Classifiers*.

# Dataset

The analysis uses the **Bank Marketing Dataset** from the UCI Machine
Learning Repository. It includes the following features:

-   **Age:** Customer's age\
-   **Job:** Type of occupation\
-   **MaritalStatus:** Marital status\
-   **Education:** Education level\
-   **Default:** Whether the customer has credit in default\
-   **Housing:** Whether they hold a housing loan\
-   **Loan:** Whether they hold a personal loan\
-   **Contact:** Communication type (cellular or telephone)\
-   **Month:** The month of the last contact attempt\
-   **DayOfWeek:** Day of the week of the last contact\
-   **Duration:** Length of the most recent call (seconds)\
-   **Campaign:** Number of contacts made during this campaign\
-   **DaysSinceLastContact:** Days since the previous campaign contact\
-   **PreviousContacts:** Total contacts from earlier campaigns\
-   **OutcomeOfPreviousCampaign:** Result of the previous campaign\
-   **EmploymentVariationRate:** Quarterly employment variation
    indicator\
-   **ConsumerPriceIndex:** Quarterly CPI\
-   **ConsumerConfidenceIndex:** Quarterly consumer confidence\
-   **EuriborThreeMonthRate:** Quarterly 3-month Euribor rate\
-   **NumberOfEmployees:** Quarterly number of employees\
-   **Subscribed:** Whether the customer subscribed to a term deposit
    (target)

In total, the dataset includes **21 variables** (including the target)
and **41,188 observations**.

# Methods

The project was organized into several key steps:

1.  Understanding the Data\
2.  Loading the Dataset\
3.  Reviewing the Features\
4.  Clarifying the Task\
5.  Feature Engineering\
6.  Creating Train/Test Splits\
7.  Establishing a Baseline Model\
8.  Building an Initial Model\
9.  Evaluating Model Performance\
10. Comparing Multiple Models\
11. Improving Model Accuracy

## Problem 1: Understanding the Data

**Question:** Based on the UCI documentation and the paper's "Materials
and Methods" section, how many marketing campaigns are represented?

**Answer:**\
The dataset covers telemarketing efforts by a Portuguese bank between
May 2008 and June 2013, totaling **52,944 phone calls**. The exact
number of individual marketing campaigns isn't specified; instead, the
documentation describes the overall multi-year marketing process.

## Problem 2: Reading the Data

The dataset was successfully loaded.

# Data Exploration

Several steps were performed to better understand and clean the dataset:

-   Feature names were standardized and made more descriptive.\
-   The **Duration** column was removed due to data leakage: \> It
    heavily influences the target but is only known after a call is
    completed. It should be excluded for realistic prediction.\
-   Summary statistics were computed.\
-   Categorical variables were inspected, cleaned, and normalized.\
-   Numerical variables were evaluated for distribution patterns and
    potential outliers.

# Data Quality Assessment

-   **Missing values:** None found.\
-   **Duplicate rows:**
    -   1,784 duplicates (\~4.33%) identified and removed\
    -   Resulting dataset size: **39,404 rows**\
-   **Class imbalance:**
    -   "No": 34,806 (≈88.33%)\
    -   "Yes": 4,598 (≈11.67%)

# Data Visualization

Multiple plots and charts were created to explore relationships among
variables and better understand dataset structure. These visualizations
are included in the working notebook.

![histograms](images/01-histograms.png)
![box plots](images/02-box-plots.png)
![kde plots](images/03-kde-plots.png)
![bar plots](images/04-bar-plots.png)
![correlation matrix](images/05-correlation-matrix.png)
![scatter plots for employment](images/06-scatter-plots-01.png)
![scatter plots for euribor](images/07-scatter-plots-02.png)

## Problem 3: Understanding the Features
A refined overview of the dataset’s characteristics was created:

- The dataset originally had 41,188 rows and was reduced to 41,176 after removing duplicates.
- It includes 21 total columns with a combination of numeric, categorical, and binary variables.
- No missing values were detected.
- **Numeric features:** Age, Duration, Campaign, DaysSinceLastContact, PreviousContacts, EmploymentVariationRate, ConsumerPriceIndex, ConsumerConfidenceIndex, EuriborThreeMonthRate, NumberOfEmployees.
- **Categorical features:** Job, MaritalStatus, Education, Default, Housing, Loan, Contact, Month, DayOfWeek, OutcomeOfPreviousCampaign, Subscribed.
- All categorical columns require encoding. Binary-like columns (Default, Housing, Loan, Subscribed) can be treated as yes/no indicators. Ordered features like Education may be encoded as ordinal, while unordered features like Job should be one-hot encoded.
- Several features contain “Unknown” entries that must be imputed or handled as missing.
- The target variable **Subscribed** is highly imbalanced: ~88.73% “No” vs. 11.26% “Yes”.
- High-cardinality columns (Job, Education) may require special encoding.
- Initial visualizations indicate outliers and varied distributions, suggesting normalization or preprocessing may improve modeling.

## Problem 4: Understanding the Task
**Business Objective:**  
Predict whether a customer will subscribe to a term deposit using the given feature set. Multiple classification models will be trained and compared to determine the most effective approach.

## Problem 5: Engineering Features
Feature engineering steps included:

- Inspection of categorical variables for “Unknown” values:

| Feature        | Unknown Count |
|----------------|----------------|
| Job            | 325            |
| MaritalStatus  | 79             |
| Education      | 1,686          |
| Default        | 8,266          |
| Housing        | 980            |
| Loan           | 980            |

- The **Default** column contained only 3 “Yes” entries. These rows were removed, as they provide negligible predictive value.
- Remaining “No” and “Unknown” values for Default were retained.
- For Job, MaritalStatus, Education, Housing, and Loan, a Decision Tree Classifier was used to impute Unknown values:
  - Data was split into known/unknown subsets.
  - Categorical variables were encoded.
  - A Decision Tree was trained on known values and used to predict missing ones.
- Binary encoding was applied to Default, Housing, Loan, and Subscribed.
- Education, Month, and DayOfWeek were label-encoded.
- Remaining categorical features were one-hot encoded.

## Problem 6: Train/Test Split
The dataset was divided into 80% training data and 20% testing data.

## Problem 7: A Baseline Model
A dummy model predicting only the majority class (“No”) was created to establish baseline performance.  
- Baseline accuracy: **88.33%**, matching the dominant class proportion.

## Problem 8: A Simple Model
A Logistic Regression model was trained as the first true predictive model and used as a benchmark for comparison.

## Problem 9: Model Performance
Logistic Regression results:

- **Training time:** 0.1337 seconds  
- **Training accuracy:** 89.7335%  
- **Test accuracy:** 89.4810%

## Problem 10: Model Comparisons
Additional models—KNN, Decision Tree, Random Forest, and SVM—were trained using the same data split and no hyperparameter tuning. Their performance metrics were compared to evaluate relative effectiveness.

# Model Performance Comparison

| Model Name         | Training Time (Seconds) | Training Accuracy (%) | Test Accuracy (%) |
|--------------------|--------------------------|-------------------------|---------------------|
| Logistic Regression | 0.1611                   | 89.7335                | 89.4937            |
| KNN                | 0.0440                   | 90.9772                | 88.6309            |
| Decision Tree      | 0.1189                   | 99.4924                | 82.8448            |
| Random Forest      | 1.3042                   | 99.4829                | 88.4025            |
| SVM                | 13.9500                  | 89.6796                | 89.3288            |

![training time comparison](images/08-training-time-comparison.png)
![training accuracy score comparison](images/09-training-accuracy-score-comparison.png)
![test accuracy score comparison](images/10-test-accuracy-score-comparison.png)

# Problem 11: Improving the Model

The Random Forest model initially demonstrated the strongest performance, achieving a training accuracy of **99.4892%** and a test accuracy of **88.4786%**.

To attempt further improvement, all models were retrained with **hyperparameter tuning**, optimizing parameters specific to each algorithm:

- **Logistic Regression:** C, penalty  
- **KNN:** n_neighbors, weights, metric  
- **Decision Tree:** criterion, max_depth, min_samples_split, min_samples_leaf  
- **Random Forest:** n_estimators, max_depth, min_samples_split, min_samples_leaf  
- **SVM:** kernel, C  

## Tuned Model Results

| Model Name           | Training Time (Seconds) | Train Score | Train Accuracy (%) | Test Score | Test Accuracy (%) | Precision | Recall | F1 Score | ROC AUC |
|----------------------|--------------------------|-------------|---------------------|------------|---------------------|-----------|--------|----------|---------|
| Logistic Regression  | 2.0850                   | 0.897018    | 89.7589             | 0.895064  | 89.5064            | 0.613000  | 0.220000 | 0.323800 | 0.601000 |
| KNN                  | 7.7249                  | 0.885692    | 99.4924             | 0.882502  | 88.2502            | 0.475096  | 0.275556 | 0.348805 | 0.618153 |
| Decision Tree        | 24.2677                  | 0.896129    | 90.0222             | 0.897094  | 89.7094            | 0.610422  | 0.273333 | 0.377590 | 0.625422 |
| Random Forest        | 126.8920                 | 0.898223    | 91.3832             | 0.894683  | 89.4683            | 0.597765  | 0.237778 | 0.340223 | 0.608575 |
| SVM                  | 12.7968                  | 0.894956    | 89.4956             | 0.889989  | 88.9989            | 0.552716  | 0.192222 | 0.285243 | 0.586084 |

## Best Hyperparameters Identified

| Model Name           | Optimal Hyperparameters |
|----------------------|--------------------------|
| Logistic Regression  | C = 0.1, penalty = "l2" |
| KNN                  | weights = "uniform", n_neighbors = 11, metric = "manhattan" |
| Decision Tree        | criterion = "gini", max_depth = 5, min_samples_leaf = 1, min_samples_split = 2 |
| Random Forest        | n_estimators = 200, min_samples_split = 2, min_samples_leaf = 2, max_depth = 10 |
| SVM                  | C = 0.1, kernel = "rbf" |

![optimized models training time comparison](images/11-optimized-models-training-time-comparison.png)
![optimized_models training_accuracy score comparison](images/12-optimized-models-training-accuracy-score-comparison.png)
![optimized_models test_accuracy score comparison](images/13-optimized-models-test-accuracy-score-comparison.png)
![optimized models precision recall f1 score rocauc comparison](images/14-optimized-models-precision-recall-f1-score-roc-auc-comparison.png)

# Analysis of Results

## Overall Model Performance

A review of the tuned model results highlights several important insights:

- **Accuracy:**  
  While the Random Forest model achieved the highest training accuracy (91.1612%), the **Decision Tree** stood out with the best test accuracy (**89.7094%**), indicating stronger performance on unseen data.

- **Precision and Recall:**  
  The Decision Tree classifier showed a better balance between precision (0.6104) and recall (0.2733) relative to other models. This balance suggests it identifies true positive cases more reliably without generating excessive false positives.

- **F1 Score and ROC AUC:**  
  The Decision Tree also recorded the highest F1 Score (0.3776) and ROC AUC (0.6254), demonstrating its effectiveness in managing class imbalance and distinguishing between subscribed and non-subscribed clients.

**Conclusion:**  
Considering all performance metrics together—accuracy, precision, recall, F1 score, and ROC AUC—the **Decision Tree model** provides the most well-rounded results. Its stronger test accuracy further reinforces its reliability for real-world prediction tasks.

---

## Feature Importances (Decision Tree)

Examining the Decision Tree model’s feature importances helps highlight which inputs had the greatest influence on predictions:

| Feature                                 | Importance (%) |
|-----------------------------------------|----------------|
| NumberOfEmployees                       | 64.12          |
| DaysSinceLastContact                    | 13.85          |
| ConsumerConfidenceIndex                 | 5.96           |
| EuriborThreeMonthRate                   | 5.07           |
| Month                                   | 2.82           |
| DayOfWeek                               | 2.57           |
| Contact_Telephone                       | 2.18           |
| ConsumerPriceIndex                      | 1.45           |
| OutcomeOfPreviousCampaign_Nonexistent   | 1.09           |
| Age                                     | 0.73           |
| Campaign                                | 0.09           |
| Housing                                 | 0.08           |
| Job_Unemployed                          | 0.00           |
| Job_Student                             | 0.00           |
| Job_Technician                          | 0.00           |
| MaritalStatus_Single                    | 0.00           |
| MaritalStatus_Married                   | 0.00           |
| Job_Self-Employed                       | 0.00           |
| Job_Services                            | 0.00           |
| Job_Blue-Collar                         | 0.00           |
| Job_Retired                             | 0.00           |
| Job_Management                          | 0.00           |
| Job_Housemaid                           | 0.00           |
| Job_Entrepreneur                        | 0.00           |
| Education                               | 0.00           |
| EmploymentVariationRate                 | 0.00           |
| PreviousContacts                        | 0.00           |
| Loan                                    | 0.00           |
| Default                                 | 0.00           |
| OutcomeOfPreviousCampaign_Success       | 0.00           |

The feature ranking indicates that **NumberOfEmployees** plays the most dominant role in the model’s decisions, followed by **DaysSinceLastContact** and several economic indicators such as **ConsumerConfidenceIndex** and **EuriborThreeMonthRate**. In contrast, many job-related attributes and demographic variables contributed minimally.

![feature importances](images/15-feature-importances.png)

# Interpretation of Feature Importance

The Decision Tree model places most of its predictive emphasis on a small group of features. The variables **NumberOfEmployees**, **DaysSinceLastContact**, **ConsumerConfidenceIndex**, and **EuriborThreeMonthRate** collectively account for roughly **89%** of the model’s total feature importance, making them the primary drivers of its predictions. The remaining **11%** of importance is distributed among features such as **Month**, **DayOfWeek**, **Contact_Telephone**, **ConsumerPriceIndex**, **OutcomeOfPreviousCampaign_Nonexistent**, **Age**, **Campaign**, and **Housing**.

It is notable that a large number of attributes carry an importance score of **0%**, indicating that they provide no meaningful contribution to the Decision Tree's decisions. This concentration of influence among only a few features illustrates how decision trees tend to prioritize variables that offer the highest information gain, often disregarding less informative features entirely. This is consistent with the model’s optimized configuration—**criterion='gini', max_depth=5, min_samples_leaf=1, min_samples_split=2**—which results in a relatively shallow tree. Such a structure naturally limits the number of features utilized, leading the model to rely heavily on the most impactful predictors while ignoring those that do not meaningfully improve split quality.

---

# Conclusion

This project set out to predict whether customers would subscribe to term deposits using a multi-year marketing dataset from the UCI Machine Learning Repository. Several machine learning models—including Logistic Regression, KNN, Decision Tree, Random Forest, and SVM—were developed and evaluated to determine which provided the best performance in terms of accuracy, efficiency, and interpretability.

## Key Findings

### **Data Understanding and Preparation**
Comprehensive preprocessing revealed critical insights. For example, the **Duration** feature was removed due to its leakage risk, and categorical variables containing many `'Unknown'` values were cleaned through imputation or selective removal.

### **Model Building and Evaluation**
A baseline Dummy Classifier established an initial benchmark accuracy of **88.33%**. Logistic Regression then served as a simple benchmark model. Although more complex models like Random Forest and SVM required considerably more computation, they did not dramatically outperform simpler alternatives in terms of test accuracy.

### **Hyperparameter Tuning**
Model optimization led to noticeable improvements across evaluation metrics. After tuning, the **Decision Tree** model delivered the most balanced performance—achieving the highest test accuracy and strongest F1-score while also maintaining relatively fast training times.

### **Feature Importance**
The Decision Tree’s feature importance analysis demonstrated that only a handful of variables—most notably **NumberOfEmployees** and **DaysSinceLastContact**—played a major role in predictions. These findings suggest that internal bank dynamics and engagement timing have a substantial impact on customer conversion outcomes.

---

# Business Implications

Because of its strong predictive performance and straightforward interpretability, the Decision Tree model provides insights that can guide marketing strategy. The bank could improve telemarketing effectiveness by:

- Prioritizing follow-up timing based on **DaysSinceLastContact**
- Monitoring internal workforce indicators like **NumberOfEmployees**
- Incorporating broader economic variables such as interest rates and consumer confidence

These insights can help refine campaign targeting, increase response efficiency, and improve conversion rates.

---

# Recommendations for Future Work

### **1. Investigate Zero-Importance Features**
A deeper dive into underperforming features may reveal whether alternative encodings or transformations could make them more useful.

### **2. Address Class Imbalance**
Methods such as SMOTE, class weighting, or balanced sampling could enhance sensitivity to the minority class—an important factor when the goal is to identify potential term-deposit subscribers.

### **3. Expand Feature Engineering**
Exploring interaction terms, polynomial features, or domain-specific transformations may uncover additional predictive relationships.

### **4. Conduct Temporal Analysis**
Given the dataset spans multiple years, analyzing trends over time could help adapt the model to evolving economic conditions and changing consumer behavior.
