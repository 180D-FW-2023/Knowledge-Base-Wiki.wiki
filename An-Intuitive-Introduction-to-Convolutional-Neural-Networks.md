Ever wondered how Autonomous Vehicles are able to detect objects and respond accordingly? Or how AI is able to classify cancers based on images? These and other applications in AI are based on a type of Neural Network called the Convolutional Neural Network, or CNN for short.

![CNN Autonomous Car](https://miro.medium.com/v2/resize:fit:720/format:webp/1*7APuC3ktqxPNnO0IadUoLQ.jpeg)

# Image Basics

When a computer processes an image, it does so in terms of pixels. Oftentimes, the information in each pixel is stored in a number ranging from 0-255. In this black-and-white image representation of the number 3, 0 represents white and 255 represents black, with shades of gray in between.

![MNIST Image Number](https://miro.medium.com/v2/resize:fit:640/format:webp/1*-TktKs_yQqEhPpqVofOpJA.jpeg)

For color images, recall that they are typically split into RGB format, that is, Red, Green and Blue, with each pixel having 3 numbers representing how much of each color is in that pixel. This will result in a pixel 3 layers "thick", that is, it has 3 _channels_.

![RGB pixels](https://e2eml.school/images/image_processing/three_d_array.png)

# Feature Detection

When you or I see an object, for example a cat, how do we determine it is a cat? Is it the pointy ears? The shape of its nose and whiskers? One can say that the pointy ears and whiskers are defining _features_ of a cat. Thus, if we see an object with pointy ears, a triangular shaped nose and whiskers, we classify that object as a cat (or some cat-like object). Similarly, this is how computers classify images. 

![Feature Detection](https://i.stack.imgur.com/T3a83.png)

CNNs can be set up to extract lower level features, mid-level features, and high-level features just like a human processes objects. Lower level features would include smaller details like a mole, mid-level features like ear shape, and high level features like the whole face. How exactly does it work, though?  We see that we can extract different features through the use of _kernels_. By doing so, we can overcome many of the challenges associated with object detection outlined below.

![Challenges](https://cs231n.github.io/assets/challenges.jpeg)

# Learning Features

If you are familiar with Fully Connected Neural Networks, you may know that between different layers of such a network, the matrix that multiplies from one layer to the next is equal to the dimensions of the sizes of the two layers (e.g. if each data point in layer 1 had 10 variables and each data point in layer 2 had 15 variables, then the matrix connecting them is of size 10x15, which is equivalent to 150 trainable parameters). This does not scale well with larger images; furthermore, the fact that all parts of an image are used as input to the next layer means that there is no spatial information processed.

In contrast, in a CNN the matrix used is a small kernel matrix typically of size 3x3, 5x5, or 7x7. This kernel matrix is then "dragged" across an image to produce a convolved result that is passed on to further layers. If you have learned about the "flip and drag" technique when learning about convolutions in your systems and signals class, this is where the "Convolutional" in Convolutional Neural Networks comes from (minus the flip part)! As each pixel at the output of the convolutional layer is based on a portion of the input, we are able to encode information spatially, which we could not do with Fully Connected Neural Networks.

![Kernel](https://media4.giphy.com/media/i4NjAwytgIRDW/giphy.gif)

Each kernel can be used to extract an individual feature of the image, for example, pointy ears or triangular-shaped nose of a cat. By adding multiple layers of kernels, we are able to extract multiple features of an image.

![Different Layers](https://miro.medium.com/max/1641/1*md0LLXeexbcA8AnUC7It8w.png)

In general, to detect lower level features we use smaller kernel sizes, while to detect higher level features larger kernel sizes can be used as they can incorporate more information at once. 

If an image has multiple channels, say a color RGB image, our 3x3 matrix would be replaced with a 3x3x3 tensor (for a 3 channel image). The dragging mechanism is the same as for a 2D kernel matrix.

![3D kernel](https://miro.medium.com/v2/resize:fit:1400/1*MD3v02UY8-3iqsxPWto8vQ.png)

# Additional layers present in a typical CNN model
## The Max-pool layer
asdf
## Fully Connected Layers
asdf

# Putting it all together
asdf

# Applications
asdf

# Sample Code
Below is some sample code of a Convolutional Neural Network Model.



