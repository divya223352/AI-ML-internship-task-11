# AI-ML-internship-task-11
. The SVM Objective
Support Vector Machine (SVM) is a supervised learning algorithm used for classification. The primary goal is to find the optimal hyperplane that separates classes with the maximum distance (margin) between them.
2. Support Vectors and the Margin
Support Vectors: These are the data points closest to the hyperplane. If these points were removed, the position of the dividing line would change.
The Margin: The "buffer zone" between the hyperplane and the support vectors. SVM is often called a Large Margin Classifier because it maximizes this distance to improve model robustness.
Since the Breast Cancer dataset has 30 features, the data is rarely separable by a simple straight line.
Linear Kernel: Useful if the data is already linearly separable. It is computationally efficient.
RBF Kernel (Radial Basis Function): It transforms the data into a higher-dimensional space where a linear split becomes possible. It is the default choice for complex datasets.
📊 Evaluation Metrics
For medical classification (like Breast Cancer), a simple "Accuracy" score isn't enough. We look at:
Confusion Matrix: A table showing True Positives (correctly identified cancer), False Positives (healthy identified as cancer), etc.
Recall (Sensitivity): Crucial in medicine! It measures how many actual cancer cases the model caught. A high recall means we missed very few cases.
ROC-AUC Curve:
ROC: A plot of the True Positive Rate vs. False Positive Rate.
AUC (Area Under Curve): A single number representing model quality. 1.0 is a perfect model; 0.5 is as good as a random guess.
