# Implement the Text classification with CNN model with new data set (minimum 5 classes)
## Introduction:
In this assignment I performed multi - class text classification with CNN, RNN on the dataset of Kaggle San Francisco Crime. We are classifying the Crime description data of San Francisco to 39 different categories like according to the given description as input it will predict it’s category.
## Dataset:
Dataset: Kaggle San Francisco Crime Description
Input: Description
Output: Category
 
## Approaches/Methods:
Developed model has multiple layers in which first layer has embeds words into low dimensional vectors and then using multiple filter sizes convolution is performed by the next layers.

## Workflow:
After collecting the required data I ran below commands on the model to train and predict the result.
### Train:
Command: python3 train.py train_data.file train_parameters.json
Exp: python3 train.py ./data/train.csv.zip ./training_config.json
A directory will be created during training and the trained model will be saved in this directory.

![](https://github.com/Akshayvamshi/Python/blob/master/Deep-Learning/Lab2/Documentation/train-code.png)

### Predict: 
To predict the results provide the model directory which generated while running train.py and new data to predict. 
Command: python3 predict.py ./trained_results_directory/ new_data.file

![](https://github.com/Akshayvamshi/Python/blob/master/Deep-Learning/Lab2/Documentation/categories.png)
<br>
![](https://github.com/Akshayvamshi/Python/blob/master/Deep-Learning/Lab2/Documentation/predict1.png)
<br>
Here based on the description i.e. type of crime committed it is classified into different categories.
<br>
![](https://github.com/Akshayvamshi/Python/blob/master/Deep-Learning/Lab2/Documentation/predict2.png)

