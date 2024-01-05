This Wiki page aims to provide an overview of using a vision transformer for animal pose estimation technology, including its fundamental principles, existing tools and resources, discussion of advantages and challenges and sample code on how to develop fine tune estimation for animals.

# Overview of Animal Pose Estimation 
Pose estimation is one of the computer vision techniques that aims for detection and identification of spatial position and pose of objects. It is achieved by identifying body joints or body parts in a captured image frame. Unlike object recognition, it produces a skeleton animation and provides precise coordinates of the object rather than the bounding box. Some of the main types of pose estimation such as human pose estimation and object pose estimation. Human pose estimation is used in many virtual reality and human-computer interaction technologies. 

<img width="631" alt="Screen Shot 2023-11-06 at 11 06 39 PM" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/72956522/a56c0f9a-7592-4340-914e-dabef33f14a5">

Animal pose estimation is an emerging area derived from human pose estimation. It imposes challenges to researchers as there is a wide variety of animal types, each characterized by its own distinct body size and skeleton. However, the development of this technique on animals benefits humans as it provides aid to agriculture, animal research, and animal health improvements by monitoring and analyzing animal behaviors. Machine Learning researchers have been actively developing it by establishing animal pose dataset as well as fine tuning technology tailored for specific animals.

<img width="631" alt="Screen Shot 2023-11-06 at 11 06 49 PM" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/72956522/f26c863b-cc62-425c-9990-dfd9d292cabc">

# Fundamental Technology Behind Pose Recognition: Transformer and Vision Transformer(Vit)
One of the main technologies behind Pose Recognition is built on top of the idea of a transformer. 

The deep learning architect transformer was originally developed for Natural Language Processing (NLP). Some of its widely known applications include the language models ChatGPT and BERT. It is a semi-supervised learning technique, and it works by transforming one sequence into another. It takes input as sequences of tokens and uses an encoder to predict the next sequence. Through iterating in encoder layers, it passes down the predicted sequence to the next layers. and a decoder will generate an output. Noticeably, since it uses an attention mechanism that draws global dependencies between input and output rather than sequential, so it can run multiple sequences in parallel, which also improves scalability.


<img width="340" alt="Screen Shot 2023-11-06 at 11 07 20 PM" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/72956522/08c87008-2f80-4e60-8164-9c0f0f96bbe5">


Now it is also widely used for computer vision. Specifically ViT, a vision transformer, is used for most pose estimation techniques. For image processing, instead of splitting strings in language models, ViT splits an image into fixed-size patches and feeds the resulting sequence of vectors to a standard transformer encoder. It also adds a “classification token” to complete any classification process. The specific architecture of ViT includes:
1. Split the image into patches
2. Flatten the patches
3. Create lower dimensional embedding from the patches
4. Feed the embeddings to a encoder 
5. Pre-train models with image labels, then supervised on a large dataset
6. Finetune result dataset for classification


<img width="426" alt="Screen Shot 2023-11-06 at 11 07 28 PM" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/72956522/b40b7f1e-9eab-4968-b1b7-bb310a313c4e">

# Utilize Existing Tools for Animal Pose Estimation
## Dataset
It is possible to use the Common Object in Context(COCO) dataset as a benchmark for development of human pose estimation models. It includes a substantial amount of human posture data.

For animal pose recognition, AP-10K is typically used. It consists of 10,015 images of 23 animal families and 60 species. It was originally dedicated for animal identification tasks, now can also be used for animal pose estimation. 

## Human Pose Recognition
For human pose recognition, some of the common models and tools used include Alpha Pose, OpenPose, Deep Pose. This wiki looks at some of the more advanced models: YOLOv7 Pose and Mediapipe Pose, which both are trained on the COCO dataset.

YOLOv7 Pose is developed based off of the seventh version of the You Only Look Once model, and it is a single-stage, multi-person person recognition model. Mediapipe Pose is a single-person recognition framework. Compared to YOLOv7 Pose, it is better at detecting pose for far away objects.

## Animal Pose Recognition
Most animal pose estimations are developed based on human pose estimation. Some of the possible techniques include: VitPose with YOLOv8 and Animal Body Pose API by Apple Vision. 

VitPose extends the capacity of plain vision transformers. It incorporates a streamlined decoder, which balances inference speed and performance. YOLOv8 is an updated version of YOLO, and it can take the result of VitPose and fine tune it with animal-specific dataset such as the Stanford Dogs Dataset.

<img width="615" alt="Screen Shot 2023-11-06 at 11 07 43 PM" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/72956522/1f765ce4-1f4a-4d5b-882d-2e7bdebda543">



The Animal Body Pose API by Apple Vision supported in iOS17 and macOS Sonoma. Apple Vision identifies 19 body joints for humans and 25 for animals. It is a complete API that is able to identify animal types and animal pose. It also identifies groups of body parts.

<img width="355" alt="Screen Shot 2023-11-06 at 11 07 54 PM" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/72956522/74286f3e-869a-4caf-be7e-dcae73ad68a5">

# Sample Code
## YOLOv7
`git clone https://github.com/RizwanMunawar/yolov7-pose-estimation.git
`

```
python pose-estimate.py

#if you want to change source file
python pose-estimate.py --source "your custom video.mp4"

#For CPU
python pose-estimate.py --source "your custom video.mp4" --device cpu

#For GPU
python pose-estimate.py --source "your custom video.mp4" --device 0

#For View-Image
python pose-estimate.py --source "your custom video.mp4" --device 0 --view-img

#For LiveStream (Ip Stream URL Format i.e "rtsp://username:pass@ipaddress:portno/video/video.amp")
python pose-estimate.py --source "your IP Camera Stream URL" --device 0 --view-img

#For WebCam
python pose-estimate.py --source 0 --view-img

#For External Camera
python pose-estimate.py --source 1 --view-img
```
<img width="621" alt="Screen Shot 2023-11-06 at 11 08 15 PM" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/72956522/e0dea31c-7c78-4147-8535-5a6797df936f">

## Mediapipe
```
!pip install -q mediapipe==0.10.0

!wget -q -O efficientdet.tflite -q https://storage.googleapis.com/mediapipe-models/object_detector/efficientdet_lite0/int8/1/efficientdet_lite0.tflite

# Download test image
!wget -q -O image.jpg https://storage.googleapis.com/mediapipe-tasks/object_detector/cat_and_dog.jpg

IMAGE_FILE = 'image.jpg'

import cv2
from google.colab.patches import cv2_imshow

img = cv2.imread(IMAGE_FILE)
cv2_imshow(img)

# Running inference and visualizing the results
# STEP 1: Import the necessary modules.
import numpy as np
import mediapipe as mp
from mediapipe.tasks import python
from mediapipe.tasks.python import vision

# STEP 2: Create an ObjectDetector object.
base_options = python.BaseOptions(model_asset_path='efficientdet.tflite')
options = vision.ObjectDetectorOptions(base_options=base_options,
                                       score_threshold=0.5)
detector = vision.ObjectDetector.create_from_options(options)

# STEP 3: Load the input image.
image = mp.Image.create_from_file(IMAGE_FILE)

# STEP 4: Detect objects in the input image.
detection_result = detector.detect(image)

# STEP 5: Process the detection result. In this case, visualize it.
image_copy = np.copy(image.numpy_view())
annotated_image = visualize(image_copy, detection_result)
rgb_annotated_image = cv2.cvtColor(annotated_image, cv2.COLOR_BGR2RGB)
cv2_imshow(rgb_annotated_image)
```

# Reference
1. "Attention Is All You Need" by Vaswani et al. in 2017.
2. AP-10K: A Benchmark for Animal Pose Estimation in the Wild by Yu et al. in 2021
3. https://machinelearningmastery.com/the-transformer-model/ 
4. https://supervisely.com/blog/animal-pose-estimation/ 
5. https://supervisely.com/blog/vitpose-state-of-the-art-pose-estimation-model-in-supervisely/ 
6. https://supervisely.com/blog/train-yolov8-on-custom-data-no-code/ 
7. https://learnopencv.com/yolov7-pose-vs-mediapipe-in-human-pose-estimation/ 
8. https://www.youtube.com/watch?v=kb03ufEkOdA 
9. https://developers.google.com/mediapipe/solutions/vision/pose_landmarker/python
