# Advanced Software Engineering Lab Assignment 1
## Cameron Knight
### Class ID: 29
## Tonderai Kambarami
### Class ID: 21
 [YouTube Video](https://youtu.be/cz61G2h8YFE)
***
### 1. Objective
Create a Web Application using bootstrap framework and angularjs with the following features:
* OAuth Login and Registration using HTML5 local storage to store user details
We used local storage to save the the Google login details of the user
 [[https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab1/app/images/GoogleLogIn.PNG]]
This was a requirement for the assignment, below you will find the associated .js code
[[https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab1/app/images/LocalStorage.PNG]]
***
### 2. Home Page
The home page is where the Mashup Application lies. It will accept spoken language through the local microphone
[[https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab1/app/images/HomePage.PNG]]
This is done through a listening function connected to the Watson API, translating speech to text
[[https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab1/app/images/Listening.PNG]]
Which is then translated to a requested language through the translate function
[[https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab1/app/images/Translate.PNG]]
Finally the translated text is transformed to speech through the Watson API
[[https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab1/app/images/Speak.PNG]]
To get the speech to text to work we needed to create functions to open the socket and create a stream
[[https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab1/app/images/Stream.PNG]]
***
### 3. About & Contacts Page
We created an About page and Contact page for application, with the About page containing a brief description of the application and the Contact page containing a our contact information as well as a logo with a link to the github repository. 
[[https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab1/app/images/AboutPage.PNG]]
You can reach the Contact and About page from the navigation bar at the top of the application.
[[https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab1/app/images/ContactsPage.PNG]]
***
### 4. User Interface
We took advantage of CSS3 to improve the aesthetics of the webpage and UI interface.

***
### 5. Quality Check
We used the JSLint tool as a quality control tool for the js.
[[https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab1/app/images/JSLint.PNG]]
***
### 6. Creatly Tool and ZenHub
We used the Creatly tool to create a class diagram for a school library system. It is a modified version of the template found in Creately. ZenHub issues can be found on the ZenHub tab in GitHub.
[[https://github.com/cjk8zb/CSEE5551_Team_11-2_LabAssignments/blob/master/Lab1/app/images/Creately.png]]
***
### References
* https://www.ibm.com/watson/
***
### Contributions
**Tonderai Kambarami**
* Contacts and About Page
* JSLint tool to improve GUI and JS
* Creatly Diagram
* Wiki page

**Cameron Knight**
* Login and Home Page
* OAuth / Local Storage 
* Text to Speech and Translation API
* Integrated the overall application