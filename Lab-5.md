# Lab Assignment 5:

* 1.Spark Programming: 
* Write a spark program for the following Machine Learning Task. 
* Create  your  own  dataset  for  Image  Classification  Problem.  Use  the  workflow  as  discussed  in  the Tutorial  4 Session  using  any  classification  algorithm  (e.g.,  Random  Forest,  Naïve  Bayes)  excluding Decision Tree. Report the accuracy and confusion matrix obtained.
* 2.Client Application using Spark API 
* Write a client application using the Spark API to connecting between Spark and your client. Your client can be either Web application or Android application. Refer to Tutorial 5 Spark API tutorial. 
* 3.Google Conversion Actions API 
* Build a simple application to have a conversion using Google Conversation Actions API about the summary you had generated about your video. Refer to Tutorial 5 Conversion Actions API tutorial.

# Question:

* Some images look good on google image, but when I download it, they will display nothing when they are opened on the apps then they cannot be used for image classification neither training or testing, it will give "Exception in thread "main" java.lang.NullPointerException" exception, it confused me a lot of time. When I replace those images with others, the system worked very well.

# Brief Description about your Implementation:

* 1.Spark Programming: The image classification with three kinds of things: spoon, fork and knife. Based on training data train the system, model of these daily supplies has been established. Then using this model to test data and get the final predicting test image result and confusion matrix. This system can help kid to recognize and daily supplies and it can also help users to find the specified things in the finding games or other places.
* 2.Client Application using Spark API: It is a web application that can count words in the sentence, user can input anything based on their interest, then the application can help user to analyze the word frequency.
* 3.Google Conversion Actions API: An application that can help the user summary their video and images. It will give the main topic and some other details about the video.

# Screenshots:

https://github.com/wangchen2317199/5542-Lab/tree/master/Lab_5/Document
* 1.Spark Programming Output:
![Image_Classification_Output](https://github.com/wangchen2317199/5542-Lab/blob/master/Lab_5/Document/Image_Classification_Output.png)
Datasets of spark programming:
![fork](https://github.com/wangchen2317199/5542-Lab/blob/master/Lab_5/Source/Machine_Learning_Task/data/train/fork/1.jpg)
![knife](https://github.com/wangchen2317199/5542-Lab/blob/master/Lab_5/Source/Machine_Learning_Task/data/train/knife/1.jpg)
![spoon](https://github.com/wangchen2317199/5542-Lab/blob/master/Lab_5/Source/Machine_Learning_Task/data/train/spoon/17.jpg)
* 2.Client Application using Spark API: 
![Client_Application_Output](https://github.com/wangchen2317199/5542-Lab/blob/master/Lab_5/Document/Client_Application_Output.png)
* 3.Google Conversion Actions API:
![Google_Conversion_Output](https://github.com/wangchen2317199/5542-Lab/blob/master/Lab_5/Document/Google_Conversion_Output.png)