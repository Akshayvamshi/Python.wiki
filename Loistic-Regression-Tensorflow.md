# Implement the Logistic regression with new data set which is not used in class

## Introduction:
In this assignment we implemented Logistic Regression on Iris dataset and computed the accuracy of this model.
	Logistic regression is predictive analysis which is conducted when the dependent variable is binary so that we can categorize the data. This technique is used to describe the relationship between one dependent binary variable and one or more independent variables. <br>


We initially load the iris dataset from a .txt file with the help of numpy, define the X_data and Y_data. And next to fit in the data into the model we will define x, y placeholders.
Next we initialize the model parameters Weight(W) and bias(b) with values as zero. Then we define our model, in this as it is a Logistic Regression we defined model as:
logits = tf.matmul(x, W) + b

<br>
We define the function to calculate the loss and accuracy of our model. To calculate the accuracy we take the values of predicted and output values and compute the accuracy values.
In this model we have taken the number epochs to be 100 and learning rate as 0.01 and then to optimize the model using Gradient Descent Optimizer.
We initialize the session and run it, we then define the function to minimize the loss for every epoch in the model and finally we predict the results of dependent variable.
def predict(x_):
	    return 1 * sess.run(predict_op, {x: x_})
## Model predict
	labels = predict(X_data)[:,0]

Finally we collect the data, results and label them on axes and plot the result of our model here we get our data plotted in two categories.

## Parameters in our Model:
Learning rate: 0.01, No.of epochs: 100. 
Weight W = tf.Variable(tf.zeros([2,1]))
Bias b = tf.Variable([0.0])

![](https://github.com/Akshayvamshi/Python/blob/master/Deep-Learning/Lab1/Documentation/LogisticReg-output.PNG)
![](https://github.com/Akshayvamshi/Python/blob/master/Deep-Learning/Lab1/Documentation/Logistic_Regression.png)