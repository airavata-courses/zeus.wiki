## Steps followed to deploy on jetstream

1) Login to jetstream with xsede credentials
2) Create a project and launch an Ubuntu instance
3) Install MySQL and set the root user and password

   `cd /tmp/ && wget https://dev.mysql.com/get/mysql-apt-config_0.8.10-1_all.deb`

   `sudo dpkg -i mysql-apt-config_0.8.10-1_all.deb`

   `sudo apt update`

   `sudo apt install mysql-server mysql-client`

   `sudo mysql`
  
   `ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'root';`
  
   `flush privileges;`

4) Install npm and node

   ` sudo apt-get install npm`

   ` sudo apt install nodejs`

   `sudo apt install curl`

   `curl -sL https://deb.nodesource.com/setup_10.x | sudo bash -`
   
   `sudo apt install nodejs`

5) Install maven
   
   ` apt-cache search maven`
   ` sudo apt-get install maven`

  
6) Install JDK

    `apt-get install default-jdk`

7) Install Pip

    `sudo apt install python3-pip`

8) Follow the instructions specified on Assignment-1 Wiki

    `git clone -b releasebranch1_assgn1 https://github.com/airavata-courses/zeus.git cd zeus/scripts`

    `chmod u+x */*`

    `./GetProject.sh`
 
    Note: Make sure to change username and password in constants.js as configured for MySQL on jetstream

    `./Run-Micorservices.sh `

    ` 129.114.17.154:3001` 

    (you need to replace with your ipaddress of machin in jetstream)