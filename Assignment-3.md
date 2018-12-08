## Architecture Diagram

![](https://github.com/airavata-courses/zeus/blob/master/Images/Architecture3redefined.png)

## Things Achieved

* Configured zookeeper for every microservice
* Configured LoadBalancer
* FrontEnd to display Recommended Videos
* Sign in with Google feature using oauth2

## Quick Links
* [Jenkins URL](http://149.165.170.230:8080/)
* [ZeusTube](http://149.165.170.230:3001/)

## Google SignIn using Oauth2:
We have added Sign In with Google feature. To achieve this we have used Google Plus API using OAuth2 client id and secret key.
https://developers.google.com/identity/protocols/OAuth2

## Zookeeper Structure
We have used official zookeeper docker image. Once we trigger the build through Jenkins, the microservices gets build. During building, each microservice gets attached to the parent in the zookeeper tree. Whenever any request comes from the node controller, it queries the existing child nodes of the requested microservice and picks one of the child nodes and routes the request to that child node.

![](https://github.com/airavata-courses/zeus/blob/master/Images/zookeeper%20tree.png)

![](https://github.com/airavata-courses/zeus/blob/master/Images/ZookeeperTree.png)

In order to test our zookeeper and load balancing service, you can hit the below endpoints and observe the count value getting changed each time you access our website:
 #### Each time you fetch the videos:
 * http://149.165.170.230:4000/getServerHitCount vs http://149.165.168.221:4000/getServerHitCount
 #### Each time you search the videos:
 * http://149.165.170.230:8090/search/v2 vs http://149.165.168.221:8090/search/v2


## Scalability and Fault Tolerance
In the above tree, all the instances(leaf nodes) are ephemeral nodes. Thus if the connection from the client is lost or deleted, the child node also gets deleted by itself from the tree.
Also if we need to bring up another node to serve, we just have to run the docker image of the microservice and they get attached to the zookeeper node. Automatically new nodes get created and get attached to the parent node in the zookeeper tree. Thus if we want to scale our search feature we run our Dockerfile for Java Microservice and they get attached to the zookeeper java node.

**Service Discovery (Auto-Register and Unregister of MicroServices.)**
1. Initially, we have two nodes attached to the zookeeper "Node" and we have stopped one of the microservice on 149.165.168.221:3051. You can see that the node gets automatically disconnected. Even when the docker container is stopped the controller will not be affected as it will pick the container which is running. 
2. In a similar way if we run the node docker image in a different VM which has the following IP address is 149.160.172.67. It gets attached as an ephemeral node under zookeeper "Node" node.

![](https://github.com/airavata-courses/zeus/blob/master/Images/Scalability.png)


## Profiling (Observations made on our application):

**Load Balancing:**
We have written our controller in nodejs which picks one of the ephemeral nodes in the respective tree structure and serves the request. The below is the observations we made as you can see the request are being served to both the microservices almost evenly.
![](https://github.com/airavata-courses/zeus/blob/master/Images/LoadBalancing-LoginMicroservice.png)
![](https://github.com/airavata-courses/zeus/blob/master/Images/LoadBalancing-PythonMicroservice.png)
![](https://github.com/airavata-courses/zeus/blob/master/Images/LoadBalancing-SearchMicroservice.png)

**Performance Test with parallel users**

* We have used JMeter to hit our endpoints with parallel users. We have increased the load by increasing the parallel user count from 50 to 100/150.
* Our application began to send bad responses when we more than 150 users for python microservice and 100 users for Java Microservice tried to access the users.
* We felt the reason behind this was the database connection and querying operation was too heavy. We can overcome this problem by scaling up our microservices or using a cache to reduce the number of calls made to the database.

Below are the observations we made

![](https://github.com/airavata-courses/zeus/blob/master/Images/JmeterStatistics.png)



 