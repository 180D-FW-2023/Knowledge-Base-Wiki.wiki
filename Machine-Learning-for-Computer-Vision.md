![image](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/118077001/57e50e2b-9a8c-420f-b558-778c9c2ca780)

# Introduction

Computer vision is what allows our computers to see. At the core of computer vision is machine learning, a subset of artificial intelligence, that allows that vision to not just act like a picture but information that can be comprehended, in some cases even superior to that of humans. Driving this new era is the machine learning techniques and methodologies that allow the computer to process and learn from large sets of visual data, giving it the power to recognize patterns, objects, and context.

# Background
While knowledge of these topics is becoming more commonplace there are still large populations even in fields of electrical and computer engineering, which are degrees closely associated with this work, that do not completely understand what these terms “machine learning” or “computer vision” even mean.

Turn to your left and state what objects you see. Computers, unlike us, do not have the natural ability to have an image presented to them and then instantly identify everything in that image. This is where computer vision in general comes into play, it is an attempt to take an image of something for example an orange and a dog, and to be able to know there is an orange and a dog in that image and or what that orange and dog are doing. It allows a computer to pick out faces in a crowd of people, enable the ability to use augmented reality, and even help cars drive without a human driver.

![image](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/118077001/21fc5c15-c84f-4ed3-9ef4-6570ce40c662)

Yet another thing we take for granted is our brains. We form complex thoughts and make decisions. A computer on the other hand can only follow commands, it typically does not learn from its successes and its mistakes but instead will continue to try and do the same thing over and over again unless someone tells it to do something differently. Machine learning, which is once again a subsect of artificial intelligence, is an attempt to allow a computer to imitate the way that humans learn, and to hopefully gradually improve its accuracy, through the use of data and algorithms.

# Machine Learnings Role in Computer Vision
## Types of Machine Learning in Computer Vision
Computer vision has come to be referred to as a subsect of machine learning but there is a distinction. Nearly everything done in computer vision can theoretically be done using old methods prior to the usage of machine learning with a more image processing approaches. The difference now is with machine learning the same things are done quicker and to a higher level of reliability.

There are many different ways to categorize computer vision algorithms with different ideologies on why or how they should be categorized. We will talk about the more traditional descriptions of supervised, unsupervised, and semi-supervised learning. In the realm of machine learning reinforcement learning is also very popular but is currently less used in the realm of computer vision.
## Supervised Learning
With supervised we provide a labeled dataset that gets divided into a training set and an answer key or validation set.

This Process follows the following steps.
1. Collecting data i.e. pictures of what we are trying to have our model be able to “see” and or distinguish for example pictures of animals. We must annotate each image with its correct answer; dog, horse, cat etc.
2. We then train an AI/ML model to associate features with specific items using both the training and testing data set; which are pieces of information about the content of an image , such as color or shape etc.
3. Finally we test the model on a new never before seen data set to see how accurately it can identify our targets. 
4. If the model is accurate we are done, otherwise our options are to retrain on the current data set further, train on new labeled images to further train, or modify how our model is trained.

<img width="612" alt="image" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/118077001/388a6414-627d-41ba-9dbe-cd53458a1676">


## Unsupervised Learning

Unlike in supervised learning with unsupervised learning we do not label datasets the model must determine relationships on its own.

The process for unsupervised learning follows the same as supervised except labels are missing from the provided data and the model is forced to categorize on its own.

## Semi-Supervised learning
Semi-supervised learning is the middle ground between the supervised and unsupervised where some of our images would be labeled and some would not.

# Paradigms for Computer Vision
While machine learning is now used for many of the paradigms of computer vision two of the big ones that I will touch on are vector machines, and  neural networks.

## Support Vector Machines
SVMs work to create a binary between our data, a dichotomy of true and false. With the goal to create a hyperplane that maximizes our margin between the two categories. Our margin is built through support vectors which are the data points closest to the hyperplane. One advantage to SVMs is it can handle nonlinear classification tasks by way of a kernel to transform the input into higher dimensions for division into the two categories. Some common kernels are linear, polynomial, and sigmoid.

![image](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/118077001/a37f2662-d724-49d9-a816-66da20cae84f)

## Neural networks 
A structure that is modeled after the human brain, with a network made from interconnected nodes called neurons. An overview of a neural network is the input layer which is where we pass the features to the network, output layer where the predictions and or outcomes based on the inputs are finalized, and the hidden layers in-between the input and output layers. There are weights between connections of neurons, the neurons use activation functions, like ReLU to introduce non-linearity to the network, and there is backpropagation of the error to adjust weights all in an attempt to reduce the difference between our predicted and actual outputs. 

![image](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/118077001/6a73da26-49f2-43ec-8901-fcd5e6f41775)

Deep learning is a subset of this that uses a multitude of hidden layers in order to create a more hierarchical representation of data. A good example of a deep learning convolutional neural network (The convolutional aspect makes it better suited for images) model used in computer vision is ResNet. Convolutional neural networks or CNNs are used in image recognition and classification. 

<img width="898" alt="image" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/118077001/76c09487-fb24-4650-94fd-b81fbe4b4746">

# Challenges and Limitations
Even with the leaps and bounds machine learning and deep learning specifically have pushed computer vision forward it is not without its own faults. 

The first is finding or developing high quality diverse datasets that the models can be trained on. It is time-consuming and costly to label the vast amounts of data needed to train accurate models but without it the models can be inaccurate or biased.

A complex neural network acts like a black box which makes it challenging to understand how a  model arrives at a specific decision. The lack of this understanding can create a distrust or lackluster confidence in the model's outputs, especially where the decision making process is crucial.

Finally the outputs of models are based on the inputs they receive if a would be harm doer can figure out what features are used to make a determination they can be influenced to either circumvent or deceive the model.

# Application and Conclusion
Machine learning has become an integral part of computer vision so much so as machine learning evolves so does computer vision with it. The models machine learning allows us to produce allows us to efficiently do image classification, object detection and recognition, facial recognition, image segmentation, video analysis, medical image analysis, and augmented reality at accuracy levels never seen before. While machine learning has brought computer vision to unprecedented levels, there are still critical challenges that need addressing. These include decision transparency, data quality, and security, to ensure ethical and effective use of this technology in its various environments. The evolution and application of these technologies holds momentous potential, but a continued effort is necessary to navigate the challenges in order to leverage the full capabilities of machine learning in the realm of computer vision.


# References/Sources

1. https://www.youtube.com/watch?v=1FZ0A1QCMWc
2. https://www.sciencedirect.com/science/article/pii/S1877050920308218
3. https://intellipaat.com/blog/supervised-learning-vs-unsupervised-learning-vs-reinforcement-learning/
4. https://arxiv.org/pdf/2108.11510.pdf
5. https://viso.ai/deep-learning/supervised-vs-unsupervised-learning/
6. https://www.wolfram.com/language/introduction-machine-learning/machine-learning-paradigms/
7. https://youtu.be/efR1C6CvhmE
8. https://adatis.co.uk/introduction-to-deep-learning-neural-network-basics/
9. https://www.rileynwong.com/blog/2019/3/5/dogspotting-using-machine-learning-to-draw-bounding-boxes-around-dogs-in-pictures