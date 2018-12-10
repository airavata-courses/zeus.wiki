
## System Overview

The main idea of the project is to develop a video playing website using microservice architecture providing the user with functionalities to log in, signup, display all videos from the repository, search for a video, play a video and suggest a list of videos based on his search history.

## Architecture
![Final Architecture](https://github.com/airavata-courses/zeus/blob/master/Images/Architecture2-Zeus%20(2)%20(2).png)

## Implementation Details:

### Microservices and Controller Implementations:
* The three microservices are implemented in SpringBoot, NodeJS/Express, and Python/Flask.
* The SpringBoot microservice handles the search requests of the application. It queries the Elasticsearch cluster to get the results. It is also used as the producer to add user preferences to the RabbitMQ.
* The NodeJS/Express microservice handles the login and Signup feature by contacting MySQL database.
* The Python/Flask Microservice provides data for homepage and data for the recommendations screen from MySQL database. It also acts as Consumer for the RabbitMQ and generates user recommendations.
* The Controller is another Node/Express application which maintains a client-side session using cookies. It utilizes the endpoints exposed by these microservices and generates views for the application. Since we have a client-side authentication in our controller we were able to maintain session even after having replicas of our controller.

### CI/CD Approach:
* All our microservices and controllers have their own build and deploy Jobs on [Jenkins](http://js-170-230.jetstream-cloud.org:8080/login?from=%2F)
* Each microservice has its own branch and a Jenkinsfile pipeline is configured to watch the changes in Github via webhook and run the build job which tests and builds the docker images and pushes them to DockerHub. Each of our microservice has their build image repositories in [DockerHub Repository](https://hub.docker.com/search/?isAutomated=0&isOfficial=0&page=1&pullCount=0&q=aravindbharatha&starCount=0) 
* Coming to our deployment part, once the images are updated in the Dockerhub, we have configured a webhook in Dockerhub repository and used Cloudbees docker plugin in Jenkins to watch for changes in the Dockerhub repositories.
* Once our Jenkins job notices changes in the Dockerhub repository it runs Kuberenetes commands to update the docker images of the existing pods in our deployments with the newer(latest) image in docker hub. We have configured our Jenkins user to run Kubernetes commands.
* We have made a quick demo video showing our CI/CD approach ([Demo Video](https://www.youtube.com/watch?v=u1nUsIOf2pI&feature=youtu.be)).

### Sign in with Google Account using Google OAuth2:
* We have implemented Sign in with Google account using Google OAuth2 Web SDK. Once the client clicks on the sign in with Google button he/she will be redirected to the google authentication portal using the client keys.
* After the user is authenticated by google the user will be redirected back to our application using the redirect URL mentioned in the Google Application console and the user we will be able to access our application.

### Asynchronous Messaging using RabbitMQ:
*  We have implemented messaging service between our java microservice and python microservice, to recommend videos for a particular user. Whenever the user searches for a particular video on the website, an entry is pushed into the queue with userid and categoryid by java microservice. Thus it acts as producer. The consumer(Python Microservice) collects the data from queue and creates a record in the recommendations table. This table data is later used to recommend videos for a user.

### ElasticSearch:
* Our search is a character based search and our initial implementation used to hit the MySQL database for each character search resulting in an overhead.
* We wanted to reduce the overhead of having a DB connection executing a like query to get all results matching the query. We have used a single node Elastic Search 6.5 cluster and inserted data into the cluster and used ElasticSearch High-Level Rest Client to search for videos based on INDEX and TYPE.
* We have played with options by giving fuzziness attribute and found it easy to implement. The only missing part in our implementation is writing a script to insert newly added videos automatically into the cluster. We currently run a small script to insert records into our cluster.

### Zookeeper(replaced with Kubernetes):
* In our Project 3 milestone, we have implemented zookeeper for service discovery and load balancing. We have used kazoo client library for python, curator framework for Java, zkClient library for Node Js to implement zookeeper in the respective microservice. Below is the structure of our Zookeeper tree.

![](https://github.com/airavata-courses/zeus/blob/master/Images/zookeeper%20tree.png)

* Whenever a microservice is live, it attaches itself as an ephemeral node to the respective node in the zookeeper tree. Whenever a request needs to be served, controller queries the corresponding zookeeper node and gets one of the ephemeral child nodes where the actual IP address and port no. of the microservice is present to which the controller forwards the request. 

### Kubernetes:
In our Project 4, we have changed our service discovery and load balancing to Kubernetes from zookeeper. We have moved this move to achieve high availability and fault tolerance which was difficult to implement with zookeeper. Using Kuberenetes we have achieved zero downtime by rolling update strategy which is the default strategy in Kubernetes.
* **LoadBalancing:** 
We have used services of type load balancer which randomly redirects the request to any one of the pods running inside the deployments. We have 4 deployments one each for the three microservices and one for the controller which. All three deployments maintain 3 pods.
* **High Availability:**
Our system has almost zero downtime as we update our pods using the kubernetes default rolling update strategy. The Kubernetes node makes sure it brings up one node before terminating an existing node.
* **Scalability:**
We can easily scale our application by incrementing the no.of pods in each deployment by running kubernetes commands to increase the number of replicas.
* **Fault Tolerance:**
Kuberenetes deployments ensure that at any point of time in application state 3 replicas of each of our microservices and controller is maintained.
## For peer reviewers
Please have a look at our Jenkins file and Kubernetes yaml files at their respective branches.

[Jenkins URL](http://js-170-230.jetstream-cloud.org:8080/login?from=%2F)

Our Jenkins Homescreen Snapshot
![](https://github.com/airavata-courses/zeus/blob/master/Images/Final%20Jenkins%20Pipeline.png)

All our microservice builds are maintained at this [DockerHub Repository](https://hub.docker.com/search/?isAutomated=0&isOfficial=0&page=1&pullCount=0&q=aravindbharatha&starCount=0) where tag is the build number given by jenkins.

![](https://github.com/airavata-courses/zeus/blob/master/Images/dockerrepo.png)

**Kubernetes Implementations**

![](https://github.com/airavata-courses/zeus/blob/master/Images/pods.png)

![](https://github.com/airavata-courses/zeus/blob/master/Images/services.png)

We have created a demo video of our application and CI/CD approach can be accessed at below links
* [ZeusTubeWebsiteVideo](https://www.youtube.com/watch?v=EKs7HZsVyzA&feature=youtu.be)
* [CI/CD Demo](https://www.youtube.com/watch?v=u1nUsIOf2pI&feature=youtu.be)

## Steps to deploy System

* Set up Environment:
Spin up a new instance in the Jetstream. We use docker images for our MySQL, ElasticSearch Cluster, RabbitMQ server. We have made a pipeline file which is present in our Releasebranch3 which can be used to set up the above software. Configure a Jenkins build job to run the pipeline file present in Releasebranch3. This would kill existing docker images and spin up new images. 

* Install Kuberenetes cluster and run initial deployment and services:
You have to now install Kubernetes cluster and run the initial deployment and service yaml files present in each of the microservices branches. This would bring the initial replicas up and running.

## Evolution
### Milestone1

Things Achieved:
* Implemented microservices architecture.
* Shell scripts to pull and run our code(provided everything is installed locally)
* Travis set up to test code pushes.

**Summary:**
We have setup environment by installing the MySQL-8 database instance on our local system and installed all the prerequisites such as  Maven, Node, NPM, Python3, Java8 required for our microservices. Later we have built all the three microservices on our local system independently and able to serve the users. We have written test cases for every microservice and configured Travis CI for it. In this stage, peer reviewers had trouble installing the required versions on their systems and get the system up and running.

### Milestone2

Things Acheieved:
* Jenkins for CI/CD.
* Containerization of every microservice and softwares used
* All the containers are deployed using Jenkins pipeline.
* Implemented Messaging Queue RabbitMQ.

**Summary:**
In this stage, we have deployed our system to JetStream and have set up Jenkins to deploy our system on to the cloud and containerized each microservice using docker and the software required RabbitMQ, MySQL. We have added the feature to play a video and suggest recommendations to our application. We implemented asynchronous messaging between our microservices using RabbitMQ. We also rolled back our MySQL database from 8.0 to 5.7 version as NodeJS doesn't have proper support with MySQL 8. In this stage, peer reviewers were relieved from installing the required dependencies and could directly access and test our system on the JetStream. Our current pipeline kills all the docker images before bringing them up causing a downtime which was later addressed by Kubernetes. We also needed a way to scale our application on need basis and we decided to use zookeeper to achieve this.

### Milestone3

Things Achieved:
* Google login using OAuth2
* Zookeeper for service discovery and loadbalancing
* Profiling and Load testing using JMeter

**Summary:** In this stage, we added user recommendations feature, sign in with google using Google OAuth2 library, implemented service discovery and load balancing using zookeeper. We also included zookeeper docker image in our build step. All microservices get themselves attached to zookeeper and are available for the controller. We maintained two replicas of each of our microservice and they automatically get detached when something goes wrong. We also implemented load balancer in our controller to randomly pick one of the ephemeral nodes in a microservice. By doing this we achieved service discovery and were able to scale our microservices on need basis. We still lacked zero downtime as we still kill all our docker images before running and our system wasn't highly available and fault tolerant (the crashed nodes weren't automatically recovered). To address all the issues we decided to move to kuberenetes. 

### Milestone4

Things achieved:
* Setting up Kubernetes nodes.
* Updated CI/CD approach
* Elastic Search

**Summary:** We have changed our CI/CD approach and we started building each of our microservices independently. Each microservice had its own build and deploy jobs which were automatically trigged based on code change and docker image change in docker hub automatically. We have also setup a kuberenetes cluster which would maintain 3 replicas of each of our microservice at any point of time. By doing this we achieved zero downtime and were able to rollout changes without bringing the system down. We also acheieved high availability and fault tolerance as our kuberenetes deployments make sure to run 3 replicas at any point of time.



## QuickLinks:
* [Jenkins URL](http://js-170-230.jetstream-cloud.org:8080/login?from=%2F)
* [RabbitMQ Management Console](http://js-170-230.jetstream-cloud.org:15672/)
* [ZeusTube](http://js-170-230.jetstream-cloud.org:30009/)
* [ZeusTube Website Demo Video](https://www.youtube.com/watch?v=EKs7HZsVyzA&feature=youtu.be)
* [CI/CD Demo](https://www.youtube.com/watch?v=u1nUsIOf2pI&feature=youtu.be)
* [DockerHub Repository](https://hub.docker.com/search/?isAutomated=0&isOfficial=0&page=1&pullCount=0&q=aravindbharatha&starCount=0)


