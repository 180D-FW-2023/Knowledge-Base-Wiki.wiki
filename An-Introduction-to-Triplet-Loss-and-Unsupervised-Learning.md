# An Introduction to Triplet Loss and Unsupervised Learning

## Overview
A traditional computer vision classifier learns by training upon a dataset with different categories, each with a distinct label. With each iteration of the training loop, the model makes predictions which are compared against the labeled ground truth labels. This is considered supervised learning since the training requires the training program to explicitly tell the model whether it was correct in its prediction or not. 

On the other hand, unsupervised learning is when the model tries to learn the underlying patterns and structure from data without being explicitly told what to look for. Imagine you have a large pile of different colored and shaped blocks and you're asked to organize them. No one tells you how to do it. There are no rules laid out for sorting by color, shape, or size. You look at the blocks, start to notice patterns, and decide to group them in a way that makes sense to you—Maybe all the red blocks together, the square blocks in another group, and so on. You're learning to categorize the blocks based on the features you observe. Most importantly, unsupervised training requires no labels, the most time-intensive step of creating large datasets. 


## Triplet Loss

The triplet loss function takes three input examples; an anchor, a positive example, and a negative example. 
- **Anchor**: A reference example.
- **Positive**: An example that is similar to the anchor.
- **Negative**: An example that is different from the anchor.
  
#### Visual Representation of Triplet Loss (https://arxiv.org/abs/1503.03832)
![triplet_loss_diagram](https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/25555688/ead665bb-d0da-48b9-91ae-4c782bb35a23)

The goal of the loss function is to ensure the distance between the anchor and the positive example is smaller than the distance between the anchor and the negative example by at least a margin α. The triplet loss equation for a triplet (anchor a, positive p, and negative n) is:

```
L(a, p, n) = max(d(a, p) − d(a, n) + α, 0)
```
where `d(x, y)` is the distance between the embeddings of `x` and `y`, and `α` is the margin that is enforced between positive and negative pairs.


## Data Augmentation
If there are no labels in the dataset, then how does the model know which images should be considered similar and which should be different? The trick is to feed in the same example as the anchor and the positive. However, by performing data augmentation on the anchor and the positive we can create a positive and anchor that are similar, but visually distinct from each other and the original example. The negative is chosen as a random image in the dataset.

#### Example data augmentations (https://arxiv.org/pdf/2002.05709)
<img width="618" alt="Screenshot 2024-01-09 at 10 45 25 PM" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/25555688/00fb61ab-cbfe-473a-9990-da3d249e496e">

The figure shows different types of data augmentations that can be applied to an original image. These augmentations train the model to learn the defining features of the dog, regardless of color, orientation, and more. For example, if we take examples (a) and (b), we can see that the model is taught that both the rear and the frontal view of the dog are the same. This teaches the model to learn the underlying features that make a dog a dog, the leg shape, head shape, and more. 

## TensorFlow Code Example
Below is a simple TensorFlow code snippet that illustrates how to use the tensorflow_addons triplet loss function. We create a simple neural network with a single dense layer for embedding the MNIST handwritten dig
![Uploading Screenshot 2024-01-09 at 10.45.25 PM.png…]()
it dataset. The dataset contains a large collection of handwritten digits commonly used for training various image processing systems.

<img src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/25555688/350d71d6-9899-41ef-b00b-81eed003bd3d" alt="mnist" width="500"/>

The TripletSemiHardLoss() function calculates the triplet loss and the model is a Keras model that computes the embeddings for the anchor, positive, and negative input images from the MNIST dataset. Our goal is to be able to have the model learn the distinctions between the various digits.
```
pip install -U tensorflow-addons
```
```python
import io
import numpy as np
import tensorflow as tf
import tensorflow_addons as tfa
import tensorflow_datasets as tfds

def _normalize_img(img, label):
    img = tf.cast(img, tf.float32) / 255.
    return (img, label)

train_dataset, test_dataset = tfds.load(name="mnist", split=['train', 'test'], as_supervised=True)

# Build your input pipelines
train_dataset = train_dataset.shuffle(1024).batch(32)
train_dataset = train_dataset.map(_normalize_img)

test_dataset = test_dataset.batch(32)
test_dataset = test_dataset.map(_normalize_img)

model = tf.keras.Sequential([
    tf.keras.layers.Conv2D(filters=64, kernel_size=2, padding='same', activation='relu', input_shape=(28,28,1)),
    tf.keras.layers.MaxPooling2D(pool_size=2),
    tf.keras.layers.Dropout(0.3),
    tf.keras.layers.Conv2D(filters=32, kernel_size=2, padding='same', activation='relu'),
    tf.keras.layers.MaxPooling2D(pool_size=2),
    tf.keras.layers.Dropout(0.3),
    tf.keras.layers.Flatten(),
    tf.keras.layers.Dense(256, activation=None), # No activation on final dense layer
    tf.keras.layers.Lambda(lambda x: tf.math.l2_normalize(x, axis=1)) # L2 normalize embeddings

])

# Compile the model
model.compile(
    optimizer=tf.keras.optimizers.Adam(0.001),
    loss=tfa.losses.TripletSemiHardLoss())

# Train the network
history = model.fit(
    train_dataset,
    epochs=5)

# Evaluate the network
results = model.predict(test_dataset)

# Save test embeddings for visualization in projector
np.savetxt("vecs.tsv", results, delimiter='\t')

out_m = io.open('meta.tsv', 'w', encoding='utf-8')
for img, labels in tfds.as_numpy(test_dataset):
    [out_m.write(str(x) + "\n") for x in labels]
out_m.close()


try:
  from google.colab import files
  files.download('vecs.tsv')
  files.download('meta.tsv')
except:
  pass

```

### Model Embedding Outputs
<img src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/25555688/4c358741-cb65-4542-b809-c6581b6b49e2" alt="mnist" width="500"/>


As shown in the visualized embeddings, the model was able to cluster the various digits without having to ever see the labels.
## Practical Applications
Triplet Loss has proven useful in various real-world scenarios:

- **Face Recognition:** It helps in identifying specific individuals in large crowds by learning distinct facial features.
- **Image Search Engines:** Powers the ability to find visually similar images in vast databases.
- **Surveillance:** Assists in recognizing abnormal behavior by learning what constitutes normal patterns.
  
**Example:** Face Recognition

<img src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/25555688/42b21165-2c2c-46e7-89d8-8db3951174d0" alt="Face Recognition" width="500"/>

In a face recognition system, Triplet Loss enables the model to distinguish between different individuals' facial features, even when those features are subject to changes in lighting, expression, and angle.



## Conclusion
Triplet loss is a versatile loss function in machine learning, pivotal for applications that demand the ability to discern subtle differences between data points. It's extensively used in face recognition, person re-identification, signature verification, recommendation systems, image retrieval, and speaker verification. This technique enables models to learn a space where similar items are closer together, facilitating tasks like identifying individuals in varied scenarios or tailoring product suggestions in e-commerce. With TensorFlow, we can implement triplet loss effectively, creating models that are robust to new classes and capable of handling real-world variability without the need for retraining.

References:
- https://arxiv.org/abs/1503.03832
- https://arxiv.org/abs/2002.05709
- https://medium.com/@mehranziadloo/training-a-siamese-model-with-a-triplet-loss-function-on-mnist-dataset-using-pytorch-225908e59bda
- https://www.tensorflow.org/addons/tutorials/losses_triplet
- https://www.v7labs.com/blog/triplet-loss