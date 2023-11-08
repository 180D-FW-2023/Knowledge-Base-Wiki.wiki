Word Count: 814
# Introduction
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Neural networks have made many transformative changes in various data-driven industries. TensorFlow, a widely used machine learning framework, gives a robust way of building and training these networks. In this article, we will discuss how one could harness TensorFlow to create basic neural networks for classification tasks. </p>

# Inspiration
<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;To grasp the concept of neural networks, we must first understand the inspiration behind them.  The human brain consists of an intricate network of cells called neurons. These neurons communicate with each other with a variety of different connections by passing on electrical signals from one another. In a similar sense, a neural network passes values through perceptrons (neurons) which reside on the layers of a given network. Each layer can be configured differently to process data and will forward the data to the subsequent hidden layer.
</p>

# Activation Functions
<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Another key component of numerous neural networks is the use of activation functions. Activation functions can be thought of as the decision makers in a network that decide if a given neuron should “fire” or not. Common functions like the step, sigmoid, and RELU functions are used at the output of a neuron and can change the overall behavior of a network. For example, with RELU, if the output is positive, then the neuron fires, otherwise it will output zero. Each of these activation functions serves as a unique "decision-maker" within the neural network, enabling it to learn and make predictions effectively.
</p>

![](https://miro.medium.com/v2/resize:fit:720/format:webp/1*ZafDv3VUm60Eh10OeJu1vw.png)

# Data Preprocessing
<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Finally, to build a neural network, we must first install the TensorFlow and NumPy Python package using the various methods available. Afterwards, we must have some labeled data that can be processed in Python using  TensorFlow. This data can be preprocessed with various augmentations or filters that could help with performance of the model. Additionally, the data must be split into training,validation, and test sets. The training set is used to teach the model, the validation set helps fine-tune the model and prevent overfitting, and the test set evaluates the model's performance on unseen data. TensorFlow provides functions to help with the data preparation steps mentioned above, and can be found in the documentation.
</p>

# Network Construction
<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Now that the data is ready, we can construct a network corresponding to the data. Let’s consider a simple feed-forward network for image classification. The input layer would be the neurons that are the input pixels in the image. The hidden layers would perform complex computations on the input pixels it acquires and is able to learn specific features and forwards them to the next layer. Finally, at the output layer, a value between 0 and 1 is outputted for each possible label, and the model would choose the highest value. The number of neurons in each layer, the choice of activation functions, and the network's depth are critical design decisions that impact the network's ability to learn from the data. TensorFlow offers many ways to define a network, and typically the Sequential Class is used to link all the layers together.
</p>

![](https://static.sciencelearn.org.nz/images/images/000/005/156/full/ART_Artificial_intelligence_Neural_network_explain_%281%29.png?1678746405)


# Model Compilation
<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;After the architecture is defined, the next step is to compile the model. The three main components of this are the loss function, optimizer, and the evaluation metrics. The loss function determines how good the network’s predictions are compared to the labels. For instance, for regression, mean-squared error is used as the loss function whereas in classification tasks, cross-entropy loss is used. The optimizer is responsible for adjusting the weights and biases in the network to minimize the loss function. The specific optimizer can greatly impact the training speed as well as the general performance of the model. Lastly, the evaluation metrics such as the accuracy, f1-score, precision, recall are necessary to quantify the performance of the model. In TensorFlow, the compile function can be used and has to be called with the parameters loss, optimizer, and metrics in order to specify specific options.
</p>
<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Training a network requires multiple iterations over the dataset. It involves forward propagating input into the network, computing the loss function, and back propagating the gradients of the network to modify weights and biases. This process is repetitively done until the loss function is optimized as much as possible. The TensorFlow equivalent to this is the fit function, which takes in the training and validation set.
</p>

# Model Evaluation
<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;After training, you'll need to evaluate the model's performance. You can use the validation set to fine-tune the model and select the best model based on its performance. Subsequently, the test set is used to assess the model's ability to generalize to new, unseen data. TensorFlow provides tools to make predictions and calculate various metrics to evaluate your model's accuracy, precision, recall, and other performance indicators like the confusion matrix below.
</p>

![](https://miro.medium.com/v2/resize:fit:720/format:webp/1*fxiTNIgOyvAombPJx5KGeA.png)

<p>
	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;To conclude, TensorFlow is a powerful tool that enables the creation of neural networks for various types of classification tasks. With a good fundamental understanding, the full potential of this technology can be fully utilized among different types of tasks.
</p>

References:  
https://www.sciencelearn.org.nz/images/5156-neural-network-diagram  
https://medium.com/@shrutijadon/survey-on-activation-functions-for-deep-learning-9689331ba092  
https://towardsdatascience.com/confusion-matrix-for-your-multi-class-machine-learning-model-ff9aa3bf7826  
