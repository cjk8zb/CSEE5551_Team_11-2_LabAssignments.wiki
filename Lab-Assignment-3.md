# Advanced Software Engineering Lab Assignment 3
## Cameron Knight
## Class ID: 29
## Tonderai Kambarami
## Class ID: 21
***

[YouTube Video](https://youtu.be/Jd5lySq07Ho)

***

### 1. Objective
Create a client server application (a Chatroom), with a MongoDB component using custom rest services for CRUD operations, implementing Node.js modules and a good UI/UX.
***
### 2. Database
The Database was built using MLAB and mongoDB.
[[https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab3/MLab.PNG]]
Using express we created custom REST operations as well as a socket connection to the UI to allow for the client to complete custom operations on the server. Here you can see the express server built out.
[[https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab3/ExpressSetup.PNG]]
While here you can see the code for the Express server listening to a port.
[[https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab3/ExpressServer.PNG]]
The custom Database operations allow for you to create/delete/edit users, create/delete/edit new topics on the message boards, and create/delete/edit messages.
[[https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab3/CustomRestOperations.PNG]] 
***
### 3. Home Page/UI/UX
The homepage and client side was built with Angular CLI and Bootstrap. The UI is clean and simple to use. The Welcome page allows us to create and join the session with a certain username. The client side was built using typescript.
[[https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab3/UIWelcome.PNG]]
Once our user name is decided we are taking to the home page.
[[https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab3/UIHome.PNG]]
From here we can create a new chat topic, join and view already created chat topics and write messages to those chat boards. The client talks to the server through the open socket from the express server. The component on the client side allows up to send custom REST calls the the database to read, write and alter data. All data is stored in JSON format.
[[https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab3/ClientSocket.PNG]]
[[https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab3/ClientRest.PNG]]
The application was then deployed to public cloud Heroku. Link can be found here:
http://cs5551team11lab3.herokuapp.com/join

***
### 4. Notable Node Modules
Some notable node modules in this project include:
* MongoDB
* Express
* Angular CLI
* karma (for unit testing)
* e2e (for end to end testing)
***
**Tonderai Kambarami**
* MongoDB and Express
* Wiki page
* Node
***
**Cameron Knight**
* UI/UX(Angular) and Express
* Video
* Node
