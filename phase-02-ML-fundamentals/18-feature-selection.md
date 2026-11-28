> More features is not better. The right features is better.

*** Variance Threshold
The simplest filter. If a feature barely varies across samples, it carries almost no information.

Consider a feature that is 0.0 for 999 out of 1000 samples. Its variance is near zero. No model can use it to distinguish between classes. Remove it. ***

 # Mutual Information
Mutual information measures how much knowing the value of feature X reduces uncertainty about target Y.

> Recursive Feature Elimination (RFE)
RFE is a wrapper method. It uses a model's own feature importance to iteratively prune:

1. Train the model with all features
2. Rank features by importance (coefficients for linear models, impurity reduction for trees)
3. Remove the least important feature(s)
4. Repeat until the desired number of features remains

***L1 (Lasso) Regularization***
L1 regularization adds the absolute value of weights to the loss function

> Permutation Importance
A model-agnostic method:

- Train the model and record baseline performance on validation data
- For each feature: shuffle its values randomly, measure the drop in performance
- The bigger the drop, the more important the feature

