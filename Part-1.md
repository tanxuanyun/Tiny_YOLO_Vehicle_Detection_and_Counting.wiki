# Intelligent Traffic System Project

## Context and Problem
The road used for autonomous vehicle (AV) trials needs to be blocked as the route used are considered public roads. Currently, manned roadblocks are needed when AV trials are conducted. Therefore, a lot of manpower and coordination work are needed. In this project, traffic lights are placed at roadblock positions which will work together as a system with the use of vehicle detection technology. These dynamic roadblocks need to keep human-driven vehicles away from AV, automate roadblock and manage traffic base on real-time traffic condition. I was working on the vehicle detection part of the project while my partner worked on the communication between Vehicle to Infrastructure (V2I) using Bluetooth Low Energy (BLE). 

## Procedure
The objective of vehicle detection and counting is to use deep learning with object recognition model to detect vehicles. After detecting the vehicles, the model will extract information such as the number of vehicles to determine the traffic conditions. With this information, the traffic light system will be able to use it to decide how to control traffic lights to manage traffic efficiently. The decision making of the traffic light will be handled by the ESP32 and NVIDIA® Jetson Nano™ Developer Kit will be use to do detection and counting. NVIDIA® Jetson Nano™ Developer Kit allows fast parallel computing which can be used in this deep learning project. Later in the project Jetson V2 is used to increase speed of detection. For vehicle detection, we will be using the YOLO which is one of the fastest object detection models. To ensure that the model can detect base on the need of the project such as incoming and outgoing vehicles and buggy detection we will need to train the model with custom dataset. 

## Development Phase
### Setting Up
For the start of the project, the goal was to able to start detection with using the darknet framework by pjreddie. There are instructions on the website on how to setup and pretrained weights can be downloaded to start detection without training anything yet. More information of the dependences version and how to download can be founded in the the README file. For Cuda, there is a need to make sure the version is compatible with the GPU and for all dependences needed to be installed refer to the installation guide in the README file.  

### Why did I use dual boot?
Training deep learning model and object detection are CPU/GPU intensive tasks. Compared to virtual machines, dual boot will be more preferable. When dual boot, make sure up to 20G space should be allocated to ensure that there is enough space to do training.

### Increasing speed of detection
To increase the speed of detection, the darknet framework by pjreddie was changed to AlexeyAB as AlexeyAB version is optimized further which helped to increase speed of detection. Tests was also made between tiny-yolov3, yolov3 and yolov4. I did not use yolov4 at that time as the time taken was longer than yolov3 using my laptop which I still do not know why. Thus, either tiny-yolov3 which detect faster but less accurate or yolov3 which detect slower but more accurate will be used for the rest of the project. 

## Training 
### Car detection
In the beginning, I wanted the model to be able to detect car only and to familiarize with the pipeline of training a model. I used the OpenImageData (OIDv4) as my dataset to train the weights without the need of labeling. The process is quick as there is no need of labelling and the number of image downloaded can be decided. I have tried to train the model using 500 images and yolov3 and the detection was definitely not that great. The training took almost 24h. 

### Training on Google Colab 
Since training took a lot of time using my laptop, I decided to try Google Colab which have free GPU. Even thought Google Colab will stop running after a period of time, a code is added to make fake click on the page so it does stop running. The problem with Google Colab was that it is very inconsistent when the code will work. There are times when it can train but there are times when even everything is in the correct file the code it is unable to detect the object in the file to run. There are also times when it crash when it was training halfway. For times which are successful, it did took a shorter time to train compared to using my laptop. Normally if I have to train with tiny yolov3 I will use my laptop and if I have to train with yolov3 I just try my luck with Google Colab. 



