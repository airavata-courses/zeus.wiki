## Architecture Diagram

![](https://github.com/airavata-courses/zeus/blob/master/Architecture3redefined.png)

## Things Achieved

* Configured zookeeper for every microservice
* Configured LoadBalancer
* Configured Google OAuth
* FrontEnd to display Recommended Videos

## Quick Links
* [Jenkins URL](http://149.165.170.230:8080/)
* [ZeusTube](http://149.165.170.230:3001/)

Inorder to test our zookeeper and loadbalancing service, you can hit the below end points and observe the count value getting changed:
 #### Each time you Login: 
 * http://149.165.170.230:3051/getRequestHitCount vs http://149.165.168.221:3051/getRequestHitCount
 #### Each time you fetch the videos:
 * http://149.165.170.230:4000/getServerHitCount vs http://149.165.168.221:4000/getServerHitCount
 #### Each time you search the videos:
 * http://149.165.170.230:8090/search/v2 vs http://149.165.168.221:8090/getServerHitCount/search/v2

## Zookeeper Tree
We have used docker for zookeeper. Once we trigger the build through jenkins, the microservices gets build. During building, each microservice gets attached to the parent in the zookeeper tree. Whenever any request comes from the node controller, it queries the existing child nodes of the requested microservice and picks one of the child and routes the request to that child node.

![](https://github.com/airavata-courses/zeus/blob/master/zookeeper%20tree.png)

![](https://github.com/airavata-courses/zeus/blob/master/ZookeeperTree.png)

## Scalability
In the above tree, all the instances(leaf nodes) are maintained as ephemeral. Thus if the connection from the client is lost or deleted, the child node also gets deleted by itself from the tree.
Also if we need to bring up another node to serve, we just have to configure Jenkins in a machine and trigger the build. Automatically new nodes get created and get attached to the parent node in the zookeeper tree. Thus we achieved Scalability.

For example, I have brought down the node microservice on 149.165.168.221:3051 and brought up the same on my local machine(The ip address of my local machine is 149.160.172.67) You can observe the changes here.

![](https://github.com/airavata-courses/zeus/blob/master/Scalability.png)




## LoadBalancing Charts
![](https://github.com/airavata-courses/zeus/blob/master/LoadBalancing-LoginMicroservice.png)
![](https://github.com/airavata-courses/zeus/blob/master/LoadBalancing-PythonMicroservice.png)
![](https://github.com/airavata-courses/zeus/blob/master/LoadBalancing-SearchMicroservice.png)

