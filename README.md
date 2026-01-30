Machine Learning From Scratch: Penguin Classification \& Regression

Overview



This repository contains an end-to-end machine learning research project focused on implementing core ML algorithms entirely from scratch, without relying on high-level machine learning libraries. The project emphasizes data preprocessing, mathematical foundations, optimization, and evaluation, using real-world penguin datasets that include noise, missing values, and outliers.



All models, preprocessing pipelines, and evaluation metrics were designed and implemented independently using only fundamental Python libraries.



Key Highlights



Built a reusable data preprocessing pipeline for noisy real-world datasets



Implemented Logistic Regression, Linear Regression, Ridge Regression, and Elastic Net from first principles



Implemented gradient descent optimization manually



Evaluated models using accuracy, precision, recall, F1-score, MSE, and R²



Analyzed convergence behavior, regularization effects, and bias–variance tradeoffs



No use of scikit-learn or ML helper libraries





Part I: Data Analysis \& Preprocessing

Goals



Handle missing values, inconsistent strings, and outliers



Encode categorical variables



Normalize numerical features



Build a reusable preprocessing pipeline



Techniques Used



Missing value handling (dropping / statistical imputation)



Outlier detection using IQR and domain-aware thresholds



One-hot and label encoding



Min–max normalization



Exploratory visualizations (distributions, correlations, boxplots)



The preprocessing pipeline is reusable and applied consistently across multiple datasets.



Part II: Logistic Regression (Binary Classification)

Objective



Perform binary classification on penguin data (e.g., predicting biological or geographic attributes).



Implementation Details



Logistic regression implemented from scratch



Custom sigmoid function with numerical stability handling



Gradient descent optimization



Manual computation of:



Accuracy



Precision



Recall



F1-score



Confusion matrix



Analysis



Compared multiple learning rates and iteration counts



Visualized loss curves to analyze convergence



Diagnosed and resolved issues like divergence and NaNs



Part III: Linear \& Ridge Regression (OLS)

Objective



Predict continuous targets using regression models.



Models Implemented



Ordinary Least Squares (closed-form solution)



Ridge regression with L2 regularization



Evaluation



Mean Squared Error (MSE)



R² score



Predicted vs. actual plots



Effect of regularization strength on generalization



This section highlights numerical stability issues and how ridge regression mitigates them.



Part IV: Elastic Net Regression (Gradient Descent)

Objective



Combine L1 and L2 regularization for improved regression performance.



Experiments Conducted



Weight initialization strategies:



Zero initialization



Random initialization



Xavier initialization



Training stopping criteria:



Fixed iteration count



Gradient threshold-based early stopping



Key Findings



Xavier initialization converged faster and more reliably



Elastic Net handled high-dimensional encoded features effectively



Early stopping reduced computation time without hurting performance



Results Summary



Strong classification performance on penguin datasets



Stable convergence across optimization strategies



Improved generalization with regularization



Fully reusable preprocessing and modeling framework



Technologies Used



Python



NumPy



Pandas



Matplotlib / Seaborn



Pickle (model persistence)



No machine learning libraries (e.g., scikit-learn) were used.





