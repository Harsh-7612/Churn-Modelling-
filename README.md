# Customer Churn Predictive Model

![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-1.2%2B-orange.svg)
![Imbalanced-Learn](https://img.shields.io/badge/imbalanced--learn-supported-yellow.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

## About the Project

The Customer Churn Predictive Model is a complete machine learning pipeline engineered to identify at-risk customers before they leave a service. By analyzing demographic, financial, and behavioral data, this tool enables businesses to implement proactive retention strategies.

Designed for scalability and reproducibility, the repository decouples exploratory data analysis from the core modeling pipeline, featuring automated data preprocessing, robust class-imbalance handling, and streamlined inference.

### Core Features
* **Automated Preprocessing:** Handles missing values, categorical encoding, and feature scaling dynamically.
* **Imbalance Correction:** Utilizes techniques like SMOTE to ensure minority class (churned customers) representation during training.
* **Model Evaluation:** Tracks precision, recall, and F1-scores, prioritizing the identification of false negatives.
* **Deployable Inference:** Exports serialized models for easy integration into backend systems.

## Prerequisites

* Python 3.8+
* Pip or Conda for dependency management

## Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Harsh-7612/Churn-Modelling-.git](https://github.com/Harsh-7612/Churn-Modelling-.git)
   cd Churn-Modelling-
