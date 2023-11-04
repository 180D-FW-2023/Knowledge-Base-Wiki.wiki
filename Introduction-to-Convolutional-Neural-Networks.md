# Introduction to Convolutional Neural Networks

Ever wondered how Autonomous Vehicles are able to detect objects and respond accordingly? Or how AI is able to classify cancers based on images? These and other applications in AI are based on a type of Neural Network called the Convolutional Neural Network, or CNN for short.

![CNN Autonomous Car](https://miro.medium.com/v2/resize:fit:720/format:webp/1*7APuC3ktqxPNnO0IadUoLQ.jpeg)

# Image Basics

When a computer processes an image, it does so in terms of pixels. Oftentimes, the information in each pixel is stored in a number ranging from 0-255. In this black-and-white image representation of the number 3, 0 represents white and 255 represents black, with shades of gray in between.

![MNIST Image Number](https://miro.medium.com/v2/resize:fit:640/format:webp/1*-TktKs_yQqEhPpqVofOpJA.jpeg)

For color images, recall that they are typically split into RGB format, that is, Red, Green and Blue, with each pixel having 3 numbers representing how much of each color is in that pixel. This will result in a pixel 3 layers "thick", that is, it has 3 _channels_.


