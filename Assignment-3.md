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

## Zookeeper Tree
We have used docker for zookeeper. Once we trigger the build through jenkins, the microservices gets build. During building, each microservice gets attached to the parent in the zookeeper tree. Whenever any request comes from the node controller, it queries the existing child nodes of the requested microservice and picks one of the child and routes the request to that child node.

![](https://github.com/airavata-courses/zeus/blob/master/zookeeper%20tree.png)
![](https://github.com/airavata-courses/zeus/blob/master/ZookeeperTree.png)
## LoadBalancing Charts
![](https://github.com/airavata-courses/zeus/blob/master/LoadBalancing-LoginMicroservice.png)
![](https://github.com/airavata-courses/zeus/blob/master/LoadBalancing-PythonMicroservice.png)
![](https://github.com/airavata-courses/zeus/blob/master/LoadBalancing-SearchMicroservice.png)

