# Project Overview

# Architecture
![](https://github.com/airavata-courses/zeus/blob/master/Images/architechture-redefined.png)
# Steps to start the application

![](https://api.travis-ci.org/airavata-courses/zeus.svg?branch=devbranch_assgn1)
# Install Steps
## PreRequisites and Tested using following versions.
    * Install Maven(3.5.4)
    * Install MySQL8 and configure root user and password(using nativesql password)
    * Install Node and npm
    * Install Python 3, virtualenv
    * Install Java 8

### clone the repo into it and navigate to the scripts directory
   `git clone -b releasebranch1_assgn1 https://github.com/airavata-courses/zeus.git`

   `cd zeus/scripts`

### change the permission to execute scripts 
   `chmod u+x *.*`

### Run the file. This will pull all the branches to your local
   `./GetProject.sh`

### Open constants.js at the below location and update MySql User and Password 
    /zeus/scripts/CompleteProject/NodeRestController/zeus/noderest_controller/constants.js
    update username and password with your Mysql username and password to do the initial data load.

### Run the below script file
   `./Run-Micorservices.sh`

### Open your webbrowser and enter 
    `localhost:3001`

# Manual Way - without downloading the script: Follow the below steps
-------------------------------------------------------------------------------------------------
### Create a directory on your desktop
    mkdir MILESTONE1
    cd MILESTONE1
### Create 4 different directories 
    mkdir NodeControllerWork
    mkdir NodeExpressWork
    mkdir SpringBootWork
    mkdir PythonFlaskWork
### Navigate to each directory and checkout respective branches
    cd NodeControllerWork
    git clone -b dev_node_controller https://github.com/airavata-courses/zeus.git
    cd zeus
    
    cd ../../NodeExpressWork/ 
    git clone -b devbranch_node_express_ms https://github.com/airavata-courses/zeus.git
    cd zeus
    
    cd ../../SpringBootWork/
    git clone -b dev_aravind https://github.com/airavata-courses/zeus.git
    cd zeus
    
    cd ../../PythonFlaskWork/
    git clone -b python_flask_ms https://github.com/airavata-courses/zeus.git
    cd zeus
    

### Now we need to run each microservice
### To bring NodeController up 
    cd NodeControllerWork/zeus/noderest_controller
    open constants.js (Update username and password for the database)
    npm install
    node app.js

### To bring NodeExpress up
    cd NodeExpressWork/zeus/node_express_ms
    npm install
    node app.js
    check1: Now if you hit localhost:3001, it should display login page

### To bring SpringMicroService up
    Download and install maven
    check it by: mvn --version
    installation instructions for Mac
    sudo mv /Users/haritha/Downloads/apache-maven-3.5.4/ /Users/haritha/
    export M2_HOME=/Users/haritha/apache-maven-3.5.4/
    export PATH=$PATH:/Users/haritha/apache-maven-3.5.4/bin/
    mvn --version

    cd zeus/Java_Spring_Ms
    mvn clean install
    cd target
    java -jar Java_Spring_Ms-0.0.1-SNAPSHOT.jar



### To bring PythonMicroService up
    cd PythonFlaskWork/zeus/
    virtualenv venv
    source bin/activate
    cd venv
    pip install -r python_flask_ms/requirements.txt  
    cd python_flask_ms/app
    python server.py

### Open the web browser and hit the URL 
    localhost:3001
        
 
    
     
    




