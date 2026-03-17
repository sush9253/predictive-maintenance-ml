# Predictive Maintenance using Machine Learning

## Overview

In this project I built a machine learning model to predict whether an engine will fail within the next 30 cycles using sensor data.

The goal is to detect failures early so that maintenance can be done before breakdown happens.

---

## Dataset

The dataset is based on the NASA C-MAPSS turbofan engine data.

Each row contains:

* Engine ID
* Cycle number
* 3 operational settings
* 21 sensor readings

The training data contains full engine lifecycles until failure, while the test data contains partial lifecycles.

---

## Approach

* Performed exploratory data analysis to understand sensor behavior
* Calculated Remaining Useful Life (RUL)
* Converted the problem into a classification problem
* Created new features like rolling mean, standard deviation, and rate of change
* Removed low variance and non-informative features

---

## Models Used

* Logistic Regression
* Random Forest
* Gradient Boosting

---

## Key Improvements

* Used cross-validation to check model stability
* Applied threshold optimization to improve recall
* Compared multiple models to select the best one
* Interpreted model using feature importance

---

## Results

* Final model: Gradient Boosting
* Recall improved using threshold tuning
* High ROC-AUC (~0.98+)
* Model can detect most failing engines

---

## Conclusion

The model is able to identify engines that are close to failure with good accuracy.

This can help in predictive maintenance and reduce unexpected breakdowns.

---

## Future Work

* Try advanced models like XGBoost
* Improve feature engineering
* Deploy the model using Streamlit

