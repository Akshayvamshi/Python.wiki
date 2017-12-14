## Implement the Text classification with RNN model with new data set which is not used in class.
## Implement the Text classification with LSTM model with new data set which is not used in class.
## Compare results of CNN, RNN and LSTM for text classification (same data set for 3 models for comparison) and describe, which model is best for text classification based on your results.

<br>
## Dataset: IMDB
<br>
# RNN:
![](https://github.com/Akshayvamshi/Python/blob/master/Deep-Learning/Lab3/Documentation/RNN.PNG)
![](https://github.com/Akshayvamshi/Python/blob/master/Deep-Learning/Lab3/Documentation/RNN.PNG)
<br>
<br>
![](https://github.com/Akshayvamshi/Python/blob/master/Deep-Learning/Lab3/Documentation/RNN2.PNG)
<br>
# LSTM:
<br>
![](https://github.com/Akshayvamshi/Python/blob/master/Deep-Learning/Lab3/Documentation/LSTM.PNG)
<br>
![](https://github.com/Akshayvamshi/Python/blob/master/Deep-Learning/Lab3/Documentation/LSTM2.PNG)
<br>
# CNN:
<br>
![](https://github.com/Akshayvamshi/Python/blob/master/Deep-Learning/Lab3/Documentation/CNN.PNG)
<br>
![](https://github.com/Akshayvamshi/Python/blob/master/Deep-Learning/Lab3/Documentation/CNN2.PNG)
<br>
## Comparion:
<br>
Model Dataset	No.of Epoch	Accuracy	Loss	Rank
CNN	IMDB	  2	        0.8696	       0.3115	 1
LSTM	IMDB	  15	        0.8112	       1.0822	 3
RNN	IMDB	  2	        0.8428	       0.3658	 2

# Conclusion:
From the above results we can conclude that CNN yields more accurate text classification for our IMDB dataset then RNN and LSTM in order.