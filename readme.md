# Automated Fault Classification in the Tennessee Eastman Process

This repository contains the implementation and documentation of a course project completed as part of **CHE657: Machine Learning in Chemical Engineering**. The project focuses on automated fault classification in the Tennessee Eastman (TE) process using multivariate time-series sensor data.

The Tennessee Eastman process is a widely used benchmark in process control and fault diagnosis research, representing a realistic chemical plant with complex, nonlinear dynamics and strongly coupled process variables.

---

## Project Overview

Early and accurate fault diagnosis is essential for ensuring operational safety, maintaining product quality, and minimizing economic losses in chemical plants. In this project, each simulation run of the Tennessee Eastman process is treated as a **single multivariate time-series block**, allowing the model to learn fault signatures that evolve over time.

The task is formulated as a **29-class classification problem**, where each class corresponds to a distinct fault condition. Model performance is evaluated using both a standard train–test split and 5-fold stratified cross-validation to ensure robustness and generalization.

---

## Dataset

- **Source:** Tennessee Eastman Process Domain Adaptation Dataset (Kaggle)  
  https://www.kaggle.com/datasets/eddardd/tennessee-eastman-process-domain-adaptation
- **Number of simulations:** 2,854  
- **Time steps per simulation:** 600  
- **Process variables:** 34 (22 measured variables + 12 manipulated variables)  
- **Fault classes:** 29  
- **Data shape:** `(2854, 600, 34)`

The dataset is well balanced across all fault classes, making classification accuracy a reliable evaluation metric.

---

## Results Summary

| Evaluation Method | Test Accuracy |
|------------------|---------------|
| Train–Test Split (80/20) | 79.79% |
| 5-Fold Cross-Validation (Mean) | 78.07% |
| Cross-Validation Std. Dev. | 2.96% |

The low standard deviation across folds indicates stable and consistent generalization. Confusion matrix analysis shows strong diagonal dominance, with most misclassifications occurring between fault types with similar physical behavior.

---

## Insights Gained

- **Temporal representation is critical:**  
  Treating each simulation as a full time-series block significantly improves the model’s ability to learn realistic fault evolution patterns.

- **Alignment with process dynamics:**  
  The approach reflects core chemical engineering principles, where faults propagate through the system over time rather than appearing instantaneously.

- **Validation rigor matters:**  
  Stratified k-fold cross-validation with strict data leakage prevention provides a reliable estimate of real-world performance.

- **Balanced data simplifies evaluation:**  
  The absence of class imbalance allows accuracy to be used as a meaningful and interpretable metric.

---

## Course Information

- **Course:** CHE657 – Machine Learning in Chemical Engineering  
- **Institution:** Indian Institute of Technology Kanpur  
- **Project Type:** Course Project

---

## Authors

- Harshit Anand  
- Yadav Ankit Shivsurat  
- Adarsh Raj  
- Karan Keer  
- Vishesh Vishwakarma
