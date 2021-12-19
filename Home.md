# Intelligent Traffic System Project

## Context and Problem
The road used for autonomous vehicle (AV) trials is considered public roads so they need to be blocked. Currently, manned roadblocks are needed when AV trials are conducted. Therefore, a lot of manpower and coordination work is needed. In this project, traffic lights are placed at roadblock positions which will work together as a system with the use of vehicle detection technology. These dynamic roadblocks need to keep human-driven vehicles away from AV, automate roadblocks and manage traffic based on real-time traffic conditions. I was working on the vehicle detection part of the project while my partner worked on the communication between Vehicle to Infrastructure (V2I) using Bluetooth Low Energy (BLE). 

## Procedure
The objective of vehicle detection and counting is to use a deep learning object recognition model to detect vehicles. After detecting the vehicles, the model will extract information such as the number of vehicles to determine the traffic conditions. With this information, the traffic light system can decide how to control traffic lights to manage traffic efficiently. The decision making of the traffic light will be handled by the ESP32 and NVIDIA® Jetson Nano™ Developer Kit will be used to do detection and counting. NVIDIA® Jetson Nano™ Developer Kit allows fast parallel computing which can be used in this deep learning project. Later in the project, Jetson V2 is used to increase the speed of detection. For vehicle detection, we will be using the YOLO which is one of the fastest object detection models. To ensure that the model can detect base on the need of the project such as incoming and outgoing vehicles and buggy detection we will need to train the model with a custom dataset. 

## Development Phase
### Setting Up
For the start of the project, the goal was to able to start detection with using the darknet framework by pjreddie. There are instructions on the website on how to setup and pretrained weights can be downloaded to start detection without training anything yet. More information of the dependences version and how to download can be founded in the README file. For Cuda, there is a need to make sure the version is compatible with the GPU and for all dependences needed to be installed refer to the installation guide in the README file.  

### Why did I use dual boot?
Training deep learning model and object detection are CPU/GPU intensive tasks. Compared to virtual machines, dual boot will be more preferable. When dual boot, make sure up to 20G space should be allocated to ensure that there is enough space to do training.

### Increasing speed of detection
To increase the speed of detection, the darknet framework by pjreddie was changed to AlexeyAB as AlexeyAB version is optimized further which helped to increase speed of detection. Tests was also made between tiny-yolov3, yolov3 and yolov4. I did not use yolov4 at that time as the time taken was longer than yolov3 using my laptop which I still do not know why. Thus, either tiny-yolov3 which detect faster but less accurate or yolov3 which detect slower but more accurate will be used for the rest of the project. 

## Training 
### Type of training made
1. Car(500) from OpenImageData Set with yolov3
2. Car(500) , Truck(500), Motorcycle(500) with yolov3 (1500 Image)
3. Car(500) , Truck(500), Buggy(500) with yolov3 (1500 Image)
4. Car(500) , Truck(500), Motorcycle(500), Buggy(500) with yolov3 (2000 Image)
5. Incoming(100), outgoing car(100) with yolov3 (200 Images) 
6. Two Front Head Light (500), One Front Head Light(500) with tiny yolov3 (1000 Images)
7. Two Front Head Light (500), Two Back Head Light(500), One Front Head Light(500), Back of Motorcycle(500) with tiny yolov3 (2000 Images)
8. Two Front Head Light (1000), Two Back Head Light(1000), One Front Head Light(1000), Back of Motorcycle(1000) with tiny yolov3 (4000 Images)
 
### Car detection (Training 1)
In the beginning, I wanted the model to be able to detect car only and to familiarize with the pipeline of training a model. I used the OpenImageData (OIDv4) as my dataset to train the weights without the need of labelling. The process is quick as there is no need of labelling and the number of image downloaded can be decided. I have tried to train the model using 500 images and yolov3 and the detection was definitely not that great. The training took almost 24hours. 

### Training on Google Colab (Training 2)
Since training took a lot of time using my laptop, I decided to try Google Colab which have free GPU. Even though Google Colab will stop running after a period of time, a code is added to make fake click on the page so it does stop running. The problem with Google Colab was that it is very inconsistent when the code will work. There are times when it can train but there are times when even everything is in the correct file the code it is unable to detect the object in the file to run. There are also times when it crash when it was training halfway. For times which are successful, it did took a shorter time to train compared to using my laptop. Normally if I have to train with tiny yolov3 I will use my laptop and if I have to train with yolov3 I just try my luck with Google Colab. 

### Buggy Detection (Training 3 and 4)
Since there are buggy in school, I will need to add image of buggy into the dataset. Since OpenImageData set does not have buggy, I will have to do web scraping to download multiple picture of buggy. After downloading 100 buggy images I did some data augmentation on the images to produce another 400 images. After that I labelled all the buggy image which produce a annotation which have the coordinate of the object in each image. 

### Identifying Direction of Vehicle (Training 5)
#### Method 1: Recognizing incoming and outgoing vehicle 
I did tried to use this method but with a very small dataset. Even with a very small dataset I think it work well however it can be very tedious to do 8 class with 500 image each where I have to annotate 4000 Images. 

#### Method 2: Recognize the front and backlight of vehicle (Training 6,7,8)
I did thought that the front and backlight is quite similar and the detection might not be accurate but it did work well enough. One of the advantage is one do not have to train the model again if there is different vehicle as as long as the vehicle have one or two headlight. This means that detecting buggy or utility buggy will not be a problem since they have two headlight.

## Testing
After every training a loss graph is produce. From my limited knowledge, I only understand that the loss graph represent the error of the model in predicting the dataset and the lower the loss is better. I do not know where the model get it test case because in some of the training I did not allocated test images. Most of the time how I test my model was to take some image and video outside my house to test with just to make sure the train and test image is not the same. I am not sure how to judge if a model is doing well enough. How I did it was to look at the type of error that was made and the percentage of recognition provide manually. However, this can cause human error and few test cases it being made. 

## Improvement
1. Mainly I have improved the dataset base on the need of the project. After the first and second training, I improved the quality of the dataset by removing vehicle which are rarely seen in Singapore. 
2. I also did data augmentation to the data set. I understand that data argumentation is to increase variety of input images without more new images. However I am unsure of what kind of argumentation need to be done. What I did was to change the image to different colour and rotation angle. Furthermore, I am not sure if having 400/500 augmented image will be a good dataset.
3. I did knew that I can tune hyperparameter to improve the model. However, I did not know how to tune and how to test the model to know if there is improvement.  

## Vehicle Counting
Part of the vehicle counting code is added to draw box around the vehicle and display the count of the vehicle. 

## Reflection
This project was done with not much prior knowledge of software programming. There are different model such as model built with tensorflow and pytorch. Part of the reason why I use yolov3 was what my supervisor ask me to use and it was the fastest object detection model at that time. Currently there are even higher version such yolov4 and yolov5. The main reason why I did not try to use tensorflow or pytorch was I don't really know how to use it so I did not try to train to compare which model work better. Overall, it felt like this is the toughest project to do as I have very little prior knowledge even though the objective can seems simple. I did learn a lot such as the pipeline of training a model and documentation in this project and would like to explore furthermore about computer vision and deep learning model in the future.

 






