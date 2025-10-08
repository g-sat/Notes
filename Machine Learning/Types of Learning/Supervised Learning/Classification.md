**Classification** is a [[Supervised]] Learning technique that is used to croup the datapoints into pre- defined classes or labels, based on their features. The algorithm learns from the Labeled data and groups the unlabeled data into their respective labels or classes.

---
### **Types of Classification Tasks:**
1. Binary Classification: The goal is to assign the input to one or two classes.
2. Multiclass classification: The input could belong to one or more than two categories
3. Multi-label Classification: Each input can belong to multiple classes at once

#### **The General Classification Workflow**

1. **Data Collection**: Gather labeled examples.
    
2. **Feature Extraction**: Turn raw data into useful features.
    
3. **Model Training**: Learn the mapping from features to class labels.
    
4. **Model Evaluation**: Test performance on unseen data.
    
5. **Prediction**: Use the trained model on new data.tutorialspoint+1

---
### **Common Types of Classification Algorithms**

Here’s a summary of some popular algorithms and their core ideas:geeksforgeeks+2

#### 1. [[**Logistic Regression**]]

- Linear model that predicts the probability an input belongs to a class (often binary).
    
- Interpretable, fast, works well with linearly separable data.
    

#### 2. [[**Decision Tree Classifier**]]

- Splits data using features to form a tree; each leaf represents a class.
    
- Easy to visualize, but can overfit on training data.
    

#### 3. [[**Random Forest Classifier**]]

- Builds an ensemble of many decision trees, combining their results.
    
- Reduces overfitting, more robust than a single tree.
    

#### 4. [[**Support Vector Machine (SVM)**]]

- Finds the best boundary (hyperplane) to separate classes.
    
- Powerful for high-dimensional data, can use different kernels for flexibility.
    

#### 5. [[**Naive Bayes Classifier**]]

- Probabilistic, based on Bayes' theorem; assumes features are independent.
    
- Often used for text classification and spam filtering.
    

#### 6. [[**K-Nearest Neighbors (KNN)**]]

- Non-parametric; assigns the class that’s most common among the nearest neighbors in the training set.
    
- Simple, but can be slow with large datasets.
    

#### 7. [[**Gradient Boosting Methods**]]

- Ensemble technique that builds trees sequentially, each correcting errors from previous ones (e.g., XGBoost, LightGBM).
    
- Excels on structured/tabular data; popular in competitions.
    