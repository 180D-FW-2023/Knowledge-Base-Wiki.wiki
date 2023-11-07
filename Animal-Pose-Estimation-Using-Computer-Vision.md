This Wiki page aims to provide an overview of animal pose estimation technology, including its fundamental principles, existing tools and resources, and sample code on how to develop fine tune estimation for animals.

# Table of Contents
Overview of Animal Pose Estimation 
Fundamental Technologies Behind Pose recognition
Utilize Existing Tools for Animal Pose Estimation
Sample Code

# Overview of Animal Pose Estimation 
Pose estimation is one of the computer vision techniques that aims for detection and identification of spatial position and pose of objects. It is achieved by identifying body joints or body parts in a captured image frame. Unlike object recognition, it produces a skeleton animation and provides precise coordinates of the object rather than the bounding box. Some of the main types of pose estimation such as human pose estimation and object pose estimation. Human pose estimation is used in many virtual reality and human-computer interaction technologies. 

Animal pose estimation is an emerging area derived from human pose estimation. It imposes challenges to researchers as there is a wide variety of animal types, each characterized by its own distinct body size and skeleton. However, the development of this technique on animals benefits humans as it provides aid to agriculture, animal research, and animal health improvements by monitoring and analyzing animal behaviors. Machine Learning researchers have been actively developing it by establishing animal pose dataset as well as fine tuning technology tailored for specific animals.

# Fundamental Technology Behind Pose Recognition: Transformer and Vision Transformer(Vit)
The deep learning architect transformer was developed for Natural Language Processing(NLP). It is a semi-supervised learning technique, and it works by transforming one sequence into another. It takes input as sequences of tokens and uses an encoder to predict the next sequence. Through iterating in encoder layers, it passes down the predicted sequence to the next layers. and a decoder will generate an output. Noticeably, since it uses an attention mechanism that draws global dependencies between input and output rather than sequential, it can run multiple sequences in parallel, which also improves scalability.

Now it is also widely used for computer vision.  Specifically ViT, a vision transformer, is used for most pose estimation techniques. For image processing, it splits an image into fixed-size patches and feeds the resulting sequence of vectors to a standard transformer encoder. It also adds a “classification token” to complete any classification process. 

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

The Animal Body Pose API by Apple Vision supported in iOS17 and macOS Sonoma. Apple Vision identifies 19 body joints for humans and 25 for animals. It is a complete API that is able to identify animal types and animal pose. It also identifies groups of body parts.

# Sample Code
`git clone https://github.com/RizwanMunawar/yolov7-pose-estimation.git
`

`python pose-estimate.py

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
python pose-estimate.py --source 1 --view-img`





