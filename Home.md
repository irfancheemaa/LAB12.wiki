Welcome to the LAB12 wiki!

a. Description about the ICP

--- Creating a sequential model with basic LSTM, RNN, and apply sentiment analysis on the Twitter dataset. 

b. Objective 

--- For this ICP three questions were asked. For the first question we had to save the model and predict the tweet sentiment using the h5 file. For the second question GridSearchCV was applied on the source code and compared the accuracy with the previous question. For the last question spam data was used on the source code provided, and making  few changes to the code to make it run.   

c. Design/ implementation(include screenshots with explanations) [The following images are in order of the questions that were asked in the ICP]

Question 1 Images:

1. In the first image we can see that the required packages and libraries were loaded. The sentiment dataset was then read using pandas and creating two columns [['text', 'sentiment]]. After that the 'text' was lower cased for all the rows and unnecessary information removed. A max feature was set to 2000 and the 'text' data tokenized and padded. 
![](https://github.com/irfancheemaa/LAB12/blob/main/screenshots/1.JPG)

2. The model was created using with an LSTM layer with dropput rate of 0.2 and recurrent dropout of 0.2 as well. The model was compiled where loss was set to 'categorical_crossentropy, optimizer to 'adam, and metrics 'accuracy. Then model summary was generated. 
![](https://github.com/irfancheemaa/LAB12/blob/main/screenshots/2.JPG)

3. Label encoder was used to encode the y target values, and then train_test_split function was used with test size of 0.33 and random state set to 42. The model was fit with only 1 epoch with batch size of 32. Then the saved 'model.h5' was loaded and a random tweet was passed to the predict function to find out the sentiment.
![](https://github.com/irfancheemaa/LAB12/blob/main/screenshots/3.JPG)

[The following images are for question 2.]

4. The following image is for the GridSearchCV model that created to generate the best_score and best_params. The entire code images are not shown because it is very similar to question one, the only difference is adding the GridSearchCV model. To see the full code please see sourcecode folder. 
![](https://github.com/irfancheemaa/LAB12/blob/main/screenshots/7.JPG)

5. This image show the scores and data generated after it finished. 
![](https://github.com/irfancheemaa/LAB12/blob/main/screenshots/8.JPG)

[The images below are for question 3]

6. The required packages and libraries are loaded. A generate_set function is created which accepts 5 variables. In the function a fixed number of word are assigned, the text is encode, padded, and tokenized. Then the in_text is returned. After the function is created the spam dataset is read using pandas and drop any unnecessary columns in the data frame. Then the entire dataset is tokenized and generated a vocabulary size of 14350. 
![](https://github.com/irfancheemaa/LAB12/blob/main/screenshots/9.JPG)

7. Next the sequence list is created and data split where there is a new line and the line encoded. The total sequence length is 93582. Then the y values are converted to categorical Finally the model is created with LSTM layer (50) and compiled using loss 'categorical_crossentropy', optimizer 'adam' and metrics 'accuracy. The model is fit using 500 epochs. 
![](https://github.com/irfancheemaa/LAB12/blob/main/screenshots/10.JPG)

8. Results for the model 
![](https://github.com/irfancheemaa/LAB12/blob/main/screenshots/11.JPG)



d. Video link 

-----------https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=1bb5cf0c-a87f-4140-886c-ad13003a029c

e. Conclusion 

--- i. What you have learned from the ICP

--- One of the things I learned was how an LSTM Network can improve the overall model. The LSTM contains four interacting layers compared to a standard RNN which contains a single layer. The core idea behind LSTM is that it has a cell state running in a horizontal line and does have the ability to remove or add information to the cell state, which is regulated by structures called gates. Also, how to avoid overfitting, which can be done by obtaining more data, reduce the network's capacity, apply regularization, and use dropout layers. 

--- ii. What the challenges you have faced

--- One of the challenges I faced was how to correctly read the h5 file and predict the tweet sentiment. Getting the GridSearchCV setup was a bit confusing and tying that with the previous model. Also, for the spam I had to change few things in the code so the entire dataset could be read. Overall, it wasn't too bad except it took way to long to run each model. 