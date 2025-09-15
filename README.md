# assignment-04-Ajay-Sreenivas

Name : Prudhvi VVR Ajay Sreenivas

Roll NO. DA25M023

📌 Project Overview

This project explores the use of resampling methods to handle severe class imbalance in the popular Credit Card Fraud Detection dataset. We compare a baseline Logistic Regression classifier against models trained with Gaussian Mixture Model (GMM)-based oversampling combined with cluster-based undersampling.

Our goal is to evaluate whether synthetic data generation using GMM can improve the model’s ability to detect fraud cases (minority class) without overly sacrificing precision.

⚙️ Methodology
1. Baseline Model

Classifier: Logistic Regression (with StandardScaler)

Training: 80/20 stratified split

Evaluation: Precision, Recall, F1-score for minority class

2. Resampling Approaches

GMM Oversampling combined with CBU

Apply KMeans/ClusterCentroids to majority class and undersample the majority class.(undersampled the majority class such that no.of majority class datapoints equal to 5 times the no.of minority class datapoints). Reduce majority class while preserving diversity.

Fit a Gaussian Mixture Model to the minority class and balance with the majority class.

Sample synthetic fraud transactions from the estimated density. 

📊 Results (Minority Class)

| Model                 | Precision | Recall | F1-score |
| --------------------- | --------- | ------ | -------- |
| **Baseline Logistic** | 0.827     | 0.633  | 0.717    |
| **GMM1**              | 0.048     | 0.908  | 0.090    |
| **GMM2**              | 0.004     | 0.918  | 0.007    |


📈 Visualizations

The notebook also includes performance comparison plots for precision, recall, and F1-score across models:

