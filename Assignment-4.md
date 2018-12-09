### CI/CD Approach
## System Overview

The main idea of the project is to develop a video playing website using micro service architecture providing the user with functionalities to log in, signup, display all videos from the repository, search for a video, play a video and suggest a list of videos.

## Architecture
![Final Architecture](https://github.com/airavata-courses/zeus/blob/master/Images/Architecture2-Zeus%20(2)%20(2).png)

## Implementation Details:

### Microservices and Controller Implementations:
* The three microservices are implemented in SpringBoot, NodeJS/Express, and Python/Flask.
* The SpringBoot microservice handles the search requests of the application. It queries the Elasticsearch cluster to get the results. It is also used as the producer to add user preferences to the RabbitMQ.
* The NodeJS/Express microservice handles the login and Signup feature.
* The Python/Flask Microservice provides data for homepage and data for the recommendations screen from MySQL database. It also acts as Consumer for the RabbitMQ and generates user recommendations.
* The Controller is another Node/Express application which maintains a client-side session using cookies. It utilizes the endpoints exposed by these microservices and generates views for the application. Since we have a client-side authentication in our controller we were able to maintain session even after having replicas of our controller.

### CI/CD Approach:
### Sign in with Google Account using Google OAuth2:
### Asynchronous Messaging using RabbitMQ:
### ElasticSearch Cluster:
### Zookeeper(replaced with Kubernetes):
### Kubernetes:
* LoadBalancing:
* HighAvailability:
* Scalability:
* Fault Tolerance:

## Steps to deploy System

## Evolution

## QuickLinks:
* [Jenkins URL](http://js-170-230.jetstream-cloud.org:8080/login?from=%2F)
* [RabbitMQ Management Console](http://js-170-230.jetstream-cloud.org:15672/)
* [ZeusTube](http://js-170-230.jetstream-cloud.org:30009/)
* [ZeusTubeWebsiteVideo](https://www.youtube.com/watch?v=EKs7HZsVyzA&feature=youtu.be)
* [CI/CD Demo](https://www.youtube.com/watch?v=u1nUsIOf2pI&feature=youtu.be)

