# Lab Assignment 11:

* 1.TensorFlow Programming:
* Write a TensorFlow program for the following Task.
* a. Generate captions for your own dataset that is not covered in class tutorial using the
* model provided.
* b. Generate 4 captions for each image. (Beam Search k=4)
* 2.Web based Q and A
* a. Develop a web based question and answering system similar to that covered in class.
* b. Develop Q & A that is related to your project.

# Question:

* Parts files in model of Tensorflow is larger than 100M, so it is not uploaded to the github.

# Brief Description about your Implementation:

* 1.MS COCO dataset has been used to train the model, and it is not just focus on one view of a single object such that objects in the background. So it is a good choice to be the caption dataset. Some photos about my traveling has been used to test the model and get the captions. The beam size has been changed and the system can give 4 captions for one image.
* 2.It's a web application that can give an image classification based on users' choice from their computer. It will classify the three different Emojis: Angry, Cry and Smile. User can choose images and give some simple questions to this system then it will feedback the topic about the Emoji.
 
# Sceenshots:

https://github.com/wangchen2317199/5542-Lab/tree/master/Lab_11/Documents

* 1.Tensorflow:
* Testing Images:![1](https://github.com/wangchen2317199/5542-Lab/blob/master/Lab_11/Source/Tensorflow/1.JPG)
![2](https://github.com/wangchen2317199/5542-Lab/blob/master/Lab_11/Source/Tensorflow/2.JPG)
![3](https://github.com/wangchen2317199/5542-Lab/blob/master/Lab_11/Source/Tensorflow/3.JPG)
* Output:
![Tensorflow_Output](https://github.com/wangchen2317199/5542-Lab/blob/master/Lab_11/Documents/Tensorflow.png)
* 2.WebApp:
![Web_App](https://github.com/wangchen2317199/5542-Lab/blob/master/Lab_11/Documents/Web_App.png)