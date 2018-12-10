
## System Overview

The main idea of the project is to develop a video playing website using microservice architecture providing the user with functionalities to log in, signup, display all videos from the repository, search for a video, play a video and suggest a list of videos.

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
* Coming to our deployment part, once the images are updated in the dockerhub, we have configured a webhook in dockerhub repository and used Cloudbees docker pluguin in Jenkins to watch for changes in the dockerhub repositories.
* Once our Jenkins job notices changes in the dockerhub repository it runs kuberenetes commands to update the docker images of the existing pods in our deployments with the newer(latest) image in docker hub. We have configured our Jenkins user to run Kuberentes commands.
* We have made a quick demo video showing our CI/CD approach ([Demo Video](https://www.youtube.com/watch?v=u1nUsIOf2pI&feature=youtu.be)).

### Sign in with Google Account using Google OAuth2:
* We have implemented Sign in with Google account using Google OAuth2 Web SDK. Once the client clicks on the sign in with Google button he/she will be redirected to the google authentication portal using the client keys.
* After the user is authenticated by google the user will be redirected back to our application using the redirect URL mentioned in the Google Application console and the user we will be able to access our application 

### Asynchronous Messaging using RabbitMQ:
*  We have implemented messaging service between our java microservice and python microservice, to recommend videos for a particular user. Whenever the user searches for a particular video in the website,an entry is pushed into the queue with userid and categoryid by java microservice. Thus it acts as producer. The consumer(Python Microservice) collects the data from queue and creates a record in recommendations table. This table data is later used to recommend videos for a user.

### ElasticSearch Cluster:
### Zookeeper(replaced with Kubernetes):
* In our Project 3 milestone, we have implemented zookeeper for service discovery and load balancing. We have used kazoo client library for python, curator framework for java, zkClient library for Node Js to implement zookeeper in the respective microservice. Below is the structure of our Zookeeper tree.

![](https://github.com/airavata-courses/zeus/blob/master/Images/zookeeper%20tree.png)

* Whenever a microservice is live, it attaches itself as an ephemeral node to the respective node in the zookeeper tree. Whenever a request needs to be served, controller queries the corresponding zookeeper node and gets one of the ephemeral child nodes where the actual IP address and port no. of the microservice is present to which the controller forwards the request. 

### Kubernetes:
In our Project 4, we have changed our service discovery and load balancing to Kubernetes from zookeeper. We have moved this move to achieve high availability and fault tolerance which was difficult to implement with zookeeper. Using Kuberenetes we have achieved zero downtime by rolling update strategy which is the default strategy in Kubernetes.
**LoadBalancing:** 
We have used services of type load balancer which randomly redirects the request to any one of the pods running inside the deployments. We have 4 deployments one each for the three microservices and one for the controller which. All three deployments maintain 3 pods.
**High Availability:**
Our system has almost zero downtime as we update our pods using the kubernetes default rolling update strategy. The Kubernetes node makes sure it brings up one node before terminating an existing node.
**Scalability:**
We can easily scale our application by incrementing the no.of pods in each deployment by running kuberenetes commands to increase the number of replicas.
**Fault Tolerance:**
Kuberenetes deployments ensure that at any point of time in application state 3 replicas of each of our microservices and controller is maintained.

## Steps to deploy System

## Evolution

## QuickLinks:
* [Jenkins URL](http://js-170-230.jetstream-cloud.org:8080/login?from=%2F)
* [RabbitMQ Management Console](http://js-170-230.jetstream-cloud.org:15672/)
* [ZeusTube](http://js-170-230.jetstream-cloud.org:30009/)
* [ZeusTubeWebsiteVideo](https://www.youtube.com/watch?v=EKs7HZsVyzA&feature=youtu.be)
* [CI/CD Demo](https://www.youtube.com/watch?v=u1nUsIOf2pI&feature=youtu.be)


