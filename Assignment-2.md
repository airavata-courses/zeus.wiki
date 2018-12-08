## Architecture Diagram
![](https://github.com/airavata-courses/zeus/blob/master/Images/ArchitectureDiagram.png)


## Things Achieved:

* Automated CI/CD using Jenkins (webhook and Jenkins file)
* Containerized the microservices
* Containerized MySql and RabbitMQ servers
* Hosted the application on JetStream
* Added a new feature to play video

## Quick Links
* [Jenkins URL](http://149.165.170.230:8080/)
* [RabbitMQ Management Console](http://149.165.170.230:15672/) 
* [ZeusTube](http://149.165.170.230:3001/)


**Note:** Email us for credentials

## Steps to test our CI/CD:
* Login to our [Jenkins URL](http://149.165.170.230:8080/)
* Goto Zeus_Pipeline project and click Build Now in the left pane
* Once the build is completed the application goes live at [ZeusTube](http://149.165.170.230:3001/)
* The pipeline will kill existing docker containers and create new containers again.


**Jenkins Pipeline:**
![Jenkins Pieline](https://github.com/airavata-courses/zeus/blob/master/Images/Jenkins-Pipeline.png)


**Docker Containers:**
![Docker Containers](https://github.com/airavata-courses/zeus/blob/master/Images/DockerContainers.png)


## Steps to test our Messaging:
* We have implemented RabbitMQ between our Java and Python Microsevice where Java Microservice acts as Producer and Python Microservice is Consumer
* You can see the Message rates via the [RabbitMQ Management Console](http://149.165.170.230:15672/) 
![RabbitMQ](https://github.com/airavata-courses/zeus/blob/master/Images/Rabbit%20MQ.png)
* Our consumer increases count each time a video is searched using the search bar of a particular video category in userpreferences table to test it we have opened an endpoint which can be accessed here [UserPreferences Table](http://149.165.170.230:4000/getPrefs)
* The number in the last field of the JSON is the count which will increase each time you search a video.


## To Replicate the project in your JetStream instance.
* Start your JetStream instance. We have used `JS-API-Featured-Ubuntu16-Sep-18-2018`	
* Install Jenkins. Follow the instructions mentioned in this website https://websiteforstudents.com/install-jenkins-on-ubuntu-16-04-17-10-18-04-lts-server/
* Add Jenkins to the list of sudoers file.
* Install Maven (This is a bug. This step which will be automated in future release).
* Login into Jenkins and create a pipeline project. You can replicate our pipeline configuration in your jenkins pipeline.
* After setting it up. You can click Build Now in the left pane to deploy our project.







