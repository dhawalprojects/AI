# AI Ethics Lab – Explanation of All 10 Practicals

## Lab 1: Exploratory Data Analysis for Identifying Demographic Imbalances

### Aim
To analyze a dataset and identify demographic imbalances among different groups using Exploratory Data Analysis (EDA).

### Working
1. Load the dataset using Pandas.
2. Examine the dataset using `head()`, `info()`, and `describe()`.
3. Identify demographic attributes such as gender, age, or ethnicity.
4. Count the number of records in each demographic group.
5. Calculate the percentage distribution of each group.
6. Visualize the demographic distribution using bar charts or pie charts.
7. Identify underrepresented or overrepresented groups.

### Tools Used
- Python
- Pandas
- Matplotlib
- Jupyter Notebook

### Result
Demographic distributions were analyzed and potential imbalances in the dataset were identified.

---

## Lab 2: Measurement of Demographic Parity in Machine Learning Predictions

### Aim
To evaluate the fairness of a machine learning model by measuring demographic parity across different demographic groups.

### Working
1. Load a dataset containing demographic attributes.
2. Identify the sensitive attribute, such as gender.
3. Train a machine learning classification model.
4. Generate predictions for the dataset.
5. Calculate the positive prediction rate for each demographic group.
6. Compare the prediction rates using Demographic Parity Difference (DPD) and Demographic Parity Ratio (DPR).
7. Analyze whether the model treats different demographic groups fairly.

Demographic Parity Difference:

DPD = P(Y_pred = 1 | Group A) - P(Y_pred = 1 | Group B)

A value closer to zero indicates equal positive prediction rates.

### Tools Used
- Python
- Pandas
- Scikit-learn
- Matplotlib
- Fairness metrics

### Result
The model's prediction rates across demographic groups were compared to identify possible fairness disparities.

---

## Lab 3: Detection and Analysis of Bias in Historical Datasets for Fair Machine Learning

### Aim
To identify historical bias in datasets and understand how biased historical decisions can influence machine learning models.

### Working
1. Load a historical dataset.
2. Examine its features and target variables.
3. Identify sensitive attributes such as gender or age.
4. Analyze the distribution of historical outcomes across demographic groups.
5. Calculate outcome rates for different groups.
6. Identify patterns of potential historical bias.
7. Discuss how such bias may affect machine learning predictions.

### Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

### Result
Potential historical biases in the dataset were analyzed, and their possible effects on machine learning models were identified.

---

## Lab 4: Comprehensive Evaluation of Model Fairness Using Multiple Fairness Metrics

### Aim
To evaluate the fairness of a machine learning model using multiple fairness metrics.

### Working
1. Load the dataset.
2. Identify sensitive attributes and target variables.
3. Train a machine learning classification model.
4. Generate predictions.
5. Calculate Demographic Parity.
6. Calculate Equal Opportunity and Equalized Odds.
7. Calculate Disparate Impact and Statistical Parity Difference.
8. Compare the fairness metrics.
9. Visualize and analyze the fairness results.

### Tools Used
- Python
- Pandas
- Scikit-learn
- Matplotlib
- Fairlearn or AIF360 (depending on implementation)

### Result
The fairness of the machine learning model was evaluated using multiple metrics, revealing different forms of potential bias.

---

## Lab 5: Local Interpretability and Explanation of Model Predictions Using LIME

### Aim
To explain individual machine learning predictions using the LIME (Local Interpretable Model-Agnostic Explanations) technique.

### Working
1. Load a dataset.
2. Train a machine learning model.
3. Select an individual prediction to explain.
4. Generate perturbed samples around the selected data point.
5. Obtain predictions from the original model for these samples.
6. Assign weights to the samples based on their proximity to the original data point.
7. Fit a simple interpretable model locally.
8. Identify the features that positively or negatively influence the prediction.
9. Visualize the explanation.

### Tools Used
- Python
- Scikit-learn
- LIME
- Pandas
- Matplotlib
- Jupyter Notebook

### Result
Individual model predictions were explained using LIME, identifying the important features influencing the decisions.

---

## Lab 6: Global Feature Importance and Interpretability of Machine Learning Models Using SHAP

### Aim
To explain machine learning predictions and identify important features using SHAP (SHapley Additive exPlanations).

### Working
1. Load the dataset.
2. Train a machine learning model.
3. Initialize a suitable SHAP explainer.
4. Calculate SHAP values for the model predictions.
5. Analyze the contribution of individual features.
6. Generate a SHAP summary plot.
7. Generate a feature importance plot.
8. Interpret how different features influence model predictions.

SHAP assigns a contribution value to each feature based on Shapley values from game theory.

### Tools Used
- Python
- SHAP
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

### Result
The important features influencing model predictions were identified, and the model's behavior was explained using SHAP values.

---

## Lab 7: Identification and Detection of Spurious Correlations Using Explainable AI

### Aim
To identify misleading or irrelevant correlations learned by machine learning models using Explainable AI techniques.

### Working
1. Load a dataset and train a machine learning model.
2. Generate predictions on test data.
3. Apply explainability techniques such as LIME or SHAP.
4. Identify the features that strongly influence predictions.
5. Examine whether the model relies on irrelevant or misleading features.
6. Modify selected input features or conditions.
7. Observe changes in the model predictions.
8. Analyze whether the model has learned spurious correlations.

### Tools Used
- Python
- Scikit-learn
- SHAP
- LIME
- Pandas
- Matplotlib

### Result
Potential spurious correlations learned by the model were identified and analyzed using Explainable AI techniques.

---

## Lab 8: Implementation and Application of Differential Privacy Mechanisms to Aggregate Queries

### Aim
To implement differential privacy mechanisms for protecting individual data privacy while performing aggregate queries.

### Working
1. Load a dataset containing individual records.
2. Define an aggregate query such as counting records or calculating a sum.
3. Calculate the actual query result.
4. Determine the sensitivity of the query.
5. Select a privacy budget (epsilon).
6. Generate random noise using the Laplace mechanism.
7. Add the noise to the actual query result.
8. Compare the original result with the privacy-preserving result.
9. Analyze the effect of the privacy budget on data utility.

Laplace Mechanism:

Noisy Result = Actual Result + Laplace Noise

### Tools Used
- Python
- NumPy
- Pandas
- Matplotlib
- Differential Privacy mechanisms

### Result
Differential privacy was applied to aggregate queries by adding controlled noise, helping protect individual privacy while preserving statistical usefulness.

---

## Lab 9: Analysis of Privacy–Accuracy Trade-offs in Privacy-Preserving Machine Learning Models

### Aim
To analyze the trade-off between privacy protection and predictive accuracy in machine learning models.

### Working
1. Load a dataset.
2. Train a baseline machine learning model without privacy protection.
3. Evaluate the baseline model using accuracy and other performance metrics.
4. Apply a privacy-preserving technique.
5. Train or evaluate the privacy-protected model.
6. Measure the model's accuracy under different privacy settings.
7. Compare privacy levels and model performance.
8. Plot a graph showing the relationship between privacy and accuracy.
9. Identify a suitable balance between privacy and model utility.

### Tools Used
- Python
- Scikit-learn
- NumPy
- Pandas
- Matplotlib
- Differential Privacy libraries (depending on implementation)

### Result
The impact of privacy-preserving techniques on model accuracy was analyzed, demonstrating the trade-off between privacy and utility.

---

## Lab 10: Demonstration and Evaluation of Membership Inference Attacks in Machine Learning Models

### Aim
To demonstrate membership inference attacks and evaluate whether an attacker can determine if a record was used during model training.

### Working
1. Load a dataset.
2. Divide the data into training and testing sets.
3. Train a target machine learning model.
4. Identify member records (training data) and non-member records (unseen data).
5. Obtain model predictions or confidence scores for both groups.
6. Analyze differences in model confidence.
7. Build or apply a membership inference attack.
8. Predict whether a record belongs to the training dataset.
9. Evaluate the attack using accuracy, precision, recall, and AUC.
10. Analyze the privacy vulnerability of the target model.

### Tools Used
- Python
- Scikit-learn
- NumPy
- Pandas
- Matplotlib
- Membership inference attack techniques

### Result
A membership inference attack was demonstrated, and its effectiveness in identifying training data membership was evaluated using performance metrics.

---

# Overall Conclusion

The ten AI Ethics practicals cover three major areas:

1. **Fairness in Machine Learning:** Labs 1–4 analyze demographic imbalance, historical bias, and model fairness.
2. **Explainable Artificial Intelligence (XAI):** Labs 5–7 explain model predictions and identify misleading correlations using LIME and SHAP.
3. **Privacy and Security in Machine Learning:** Labs 8–10 demonstrate differential privacy, privacy–accuracy trade-offs, and membership inference attacks.

These practicals provide an understanding of how machine learning models can be evaluated for fairness, transparency, and privacy, helping develop more responsible and trustworthy AI systems.
