# Lab Assignment 8:

* 1.TensorFlow Programming: Write a TensorFlow program for the following Task. 
* a. Implement SoftMax Classification for Image Dataset that is not covered in class. Report accuracy
* b.Visualizations(Tensor Board): training and testing both.
* 2.Develop a Cardboard App that is relevant to your own project
* 360 Video Viewer with an additional feature such as
* a.Spatial audio: 
* i.https://developers.google.com/vr/android/spatial-audio
* ii.https://developers.google.com/vr/ios/ndk/reference/group/audiob.
* Head tracking. 
* i.https://developers.google.com/vr/ios/ndk/reference/group/headtracking 
* c.User input event handling. 
* i.https://developers.google.com/vr/android/samples/treasure-hunt#handling_inputs 
* d.Game:  
* i.https://developers.google.com/vr/android/samples/treasure-hunt 

# Question:

None.

# Brief Description about your Implementation:

* 1. Using the softmax to process my own data sets. The data sets are knifes, spoons and forks. The softmax do the linear classifier and used for the final layer of neural networks, the system analyse the accuracy of the those sets and output it. 
* Visualizations has been showed, the accuracy and cost scalars, main graph and auxiliary nodes of the Tensor Board has been output.
* 2. Android application of the audios: this application can play audios and can mute it, and there is a new function used cardboard is that jump function, use this button the audio will jump to the front of the audio immediately.

# Screenshots:

* https://github.com/wangchen2317199/5542-Lab/tree/master/Lab_8/Document

* 1. Softmax:
* Input:![fork](https://github.com/wangchen2317199/5542-Lab/blob/master/Lab_8/Source/Softmax/data/1.jpg) 
![knife](https://github.com/wangchen2317199/5542-Lab/blob/master/Lab_8/Source/Softmax/data/21.jpg)
![spoon](https://github.com/wangchen2317199/5542-Lab/blob/master/Lab_8/Source/Softmax/data/47.jpg)
* Output:![Softmax_output](https://github.com/wangchen2317199/5542-Lab/blob/master/Lab_8/Document/Softmax_Output.png)
* Tensor Board:![TensorBoard_Scalars](https://github.com/wangchen2317199/5542-Lab/blob/master/Lab_8/Document/TensorBoard_Scalars.png)
![TensorBoard_Scalars](https://github.com/wangchen2317199/5542-Lab/blob/master/Lab_8/Document/TensorBoard_Scalars.png)
* 2. Cardboard App:
* Before jump:
![Cardboard_beforejump](https://github.com/wangchen2317199/5542-Lab/blob/master/Lab_8/Document/Cardboard_beforejump.png)
* After jump:
![Cardboard_afterjump](https://github.com/wangchen2317199/5542-Lab/blob/master/Lab_8/Document/Cardboard_afterjump.png)