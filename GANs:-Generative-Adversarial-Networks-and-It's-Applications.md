# Introduction

Generative Adversarial Networks or GANs is a deep learning method that allows generative modeling. In a GAN, two neural networks contest with each other in the form of a zero-sum game, where one agent's gain equals another agent's loss. These two neural networks are called generator and discriminator.

* The **generator** learns to generate plausible data. The generated instances become negative training examples for the discriminator.
* The **discriminator** learns to distinguish the generator's fake data from real data. The discriminator penalizes the generator for producing implausible results.

![image](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/98363154/c020f3db-1e88-40c6-baf0-d4bfbb609c3d)
![image](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/98363154/cd93ee35-c651-485f-b666-78965aaa499a)

Since the generator and discriminator are trained in an adversarial manner, these models becomes as good as possible at their respective tasks. The adversarial training process forces the generator to create increasingly realistic data. This is because the discriminator is constantly getting better at distinguishing between real and fake data, so the generator has to work harder to fool it.

# GAN Architecture

The generator output is connected directly to the discriminator input. Through backpropagation, a backward pass to adjust a neural network model's parameters, the discriminator's classification provides a signal that the generator uses to update its weights.

![image](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/98363154/f8f551ba-24d5-49b1-96c1-5a8c7f9ac86a)


# Applications of GANs

GANs have become really popular these days due to its ability to generate a variety of impressive results, including:

* Photorealistic images: GANs can be used to generate images that are indistinguishable from real photographs.
![image](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/98363154/79373f1d-0bb8-4d56-913c-46014941cf75)

* Realistic videos: GANs can also be used to generate realistic videos.
* New music: GANs can even be used to generate new music.

    [GANSynth: Making music with GANs](https://magenta.tensorflow.org/gansynth)

In addition to these creative applications, GANs are also being used in a variety of research applications, such as:

* Drug discovery: GANs can be used to generate new molecules that may have desirable properties.
* Medical imaging: GANs can be used to improve the quality of medical images.

# Open-source GAN Implementations

There are a number of open-source GAN implementations available, such as:

* [Tensor Flow GAN](https://www.tensorflow.org/tutorials/generative/dcgan)
* [PyTorch GAN](https://pytorch.org/tutorials/beginner/dcgan_faces_tutorial.html)

# Future Directions for GANs
GANs are a rapidly developing field, and there are a number of exciting research directions being pursued. Some of these directions include:

* Improved training stability: GANs can be difficult to train, and often suffer from instability.
* New GAN architectures: New GAN architectures are being developed that may improve the performance of GANs.
* Applications of GANs to new domains: GANs are being applied to a variety of new domains, such as natural language processing and robotics.