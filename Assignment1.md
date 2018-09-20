# Steps to start the application

![](https://api.travis-ci.org/airavata-courses/zeus.svg?branch=devbranch_assgn1)
# Install Steps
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
    git clone https://github.com/airavata-courses/zeus.git
    cd zeus
    git checkout remotes/origin/dev_node_controller

    cd ../../NodeExpressWork/ 
    git clone https://github.com/airavata-courses/zeus.git
    cd zeus
    git checkout remotes/origin/devbranch_node_express_ms

    cd ../../SpringBootWork/
    git clone https://github.com/airavata-courses/zeus.git
    cd zeus
    git checkout remotes/origin/dev_aravind

    cd ../../PythonFlaskWork/
    git clone https://github.com/airavata-courses/zeus.git
    cd zeus
    git checkout remotes/origin/python_flask_ms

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
    Launch eclipse
### To bring PythonMicroService up
    cd PythonFlaskWork/zeus/
    virtualenv venv
    source bin/activate
    pip install -r python_flask_ms/requirements.txt
    cd python_flask_ms/app
    python server.py
        
 
    
     
    



### Step 5) Open the folder noderest_controller
          update constants.js
          run the command npm install
### Step 6) Open the folder node_express_ms
         
        run the command npm install
### Step 7) Import Java_Spring_Ms folder to eclipse
         run the project as Java Application (JavaSpringBootApplication.java)
### Step 8) Open the folder pyton_flask_ms in pyCharm(any editor of choice or from the terminal)
         
         run virtualenv venv
         run source bin/activate
         run pip install -r requirements.txt to install all the dependencies
        

### Step 9) Open the web browser and hit the URL localhost:3001/login
