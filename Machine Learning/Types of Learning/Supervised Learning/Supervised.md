			The phrase "Supervised - inferential/Data Driven" refers to approaches in data science and machine learning that utilize labeled data to make predictions or draw conclusions about a population based on sample data, using statistical reasoning and robust data-driven models


#### **INTRO:**
Supervised learning is a type of ML technique in which the model learns from **Labeled Data** [i.e. every input is paired with a corresponding output]. The entire goal of this type of learning is to build a model that can predict the correct output for an un-known input, by determining the relation between the input and output data of the already given dataset.

##### **How Does it Work?**

The process generally follows these steps:

1. **Collect labeled data:** Gather a dataset where both inputs (features) and correct outputs (labels) are known. Example: Photos of fruits along with their names (apple, banana, etc.).[cloud.google+1](https://cloud.google.com/discover/what-is-supervised-learning)
<br>
2. **Split the dataset:** Data is divided, often with 80% for training and 20% for testing. The testing data checks how well the model generalizes to new examples.[geeksforgeeks](https://www.geeksforgeeks.org/machine-learning/supervised-machine-learning/)
<br>
3. **Train the model:** A supervised learning algorithm (like Decision Trees, Support Vector Machines, or Linear Regression) learns the mapping from inputs to outputs by finding patterns in the training data.[coursera+1](https://www.coursera.org/articles/supervised-learning)
   <br>
4. **Validate and test:** The model is evaluated on the test data. Its predictions are compared to the true labels to measure accuracy or error.
<br>
5. **Deploy/use the model:** When the model performs well, it can predict outcomes for brand new inputs that it never saw during training.[ibm+1](https://www.ibm.com/think/topics/supervised-learning)

### **Types of Supervised Learning**
1. [[Classification]] : Predicts a class that belongs to [i.e. Spam or not                                   Spam, Cat or a Dog or some multi class predictions]
	1. when y is discreet/non continuous 
2. [[Regression]] :   Predicts a continuous value for the inputs[i.e. House price prediction, Temperature forecast]
	1. when y is continuous
	

| Aspect         | Supervised Learning                                                                                                         |
| -------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Data           | Labeled (input-output pairs)[geeksforgeeks+2](https://www.geeksforgeeks.org/machine-learning/supervised-machine-learning/)  |
| Output         | Known during training                                                                                                       |
| Major subtypes | Classification, Regression[oracle](https://www.oracle.com/in/artificial-intelligence/machine-learning/supervised-learning/) |
| Example        | Email spam filter, house price prediction                                                                                   |
| Key advantage  | High accuracy if enough data is available                                                                                   |
| Limitation     | Needs lots of quality labeled data                                                                                          |