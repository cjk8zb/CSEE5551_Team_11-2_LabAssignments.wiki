# Advanced Software Engineering Lab Assignment 2
## Cameron Knight
## Class ID: 29
## Tonderai Kambarami
## Class ID: 21
***

[YouTube Video](https://youtu.be/2mKVHiKlm18)

***

### 1. Objective
Create an android application with Login/Sign up using realtime storage and machine learning API embedded.
***
### 2. Login and Registration
Login and registration for the main application was done using Firebase. We created twp functions to handle the Login and Register actions which are saved within Firebase.
 [[https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab2/RegisterCode.png]]
 [[https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab2/LoginCode.png]]
***
### 3. Home Activity
For the Machine learning API we used Kairos Emotion analysis tool, which allowed us to take a picture using the android device with the following code,
 [[https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab2/CaptureCode.png]]
Then upload and save it within Firebase
[[https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab2/UploadCode.PNG]]
Then send it to the API to retrieve the Face Recognition analysis
[[https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab2/AnalyzeCode.PNG]]
This application was built using Android Studio
***
## Part 2
### 1. Main Page
We built the main page using a mash up of the following Services: 

- Clarifai: Food Image Recognition Model
- Edamam: Food Database API

![MainPage](https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab2/MainPage.jpeg)

***
### 2. Testing
Below you will find the unit test we used to test our web application:

1. Tap 'Take a Picture' and it should open the camera.
2. Tap 'Info' and see nutrition info.
3. Send image data to api.

![CameraPermission](https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab2/Specs.png)

![CameraPermission](https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab2/AllCoverage.png)

![CameraPermission](https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab2/HomeCoverage.png)

***
### 3. Plugin
We used the following cordova plugin seen in our code which improved the functionality of our Web application

- Cordova Camera Plugin: Used to access native camera.


![CameraPermission](https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab2/CameraPermission.PNG)
![CameraImage](https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab2/CameraImage.PNG)

***
**Tonderai Kambarami**
* Part 1
* Wiki page

**Cameron Knight**
* Part 2
* Video
