1) Installed Jenkins on our JetStream
2) Below are the steps followed

   https://websiteforstudents.com/install-jenkins-on-ubuntu-16-04-17-10-18-04-lts-server/

   - Made sure Jenkins user is added to sudoers file
   
   - And below commands are run to prepare the environment
   
   - `sh 'apt-cache search maven'`
   
   - `sh 'sudo apt-get install maven'`

3) configured the webhooks on our repository to the below systems to CI/CD for the branch releasebranch2_assign2

   [JenkinsURL1](http://149.165.168.221:8080)
   
   [JenkinsURL2](http://149.165.170.188:8080)
   

4) Polled Jenkins to detect changes made on branch `releasebranch2_assign2`

4) Jenkins Pipeline looks for Jenkinsfile on our repository on branch releasebranch2_assign2 and starts deploying

4) Below are the screenshots for reference



![Jenkins Build System1](https://github.com/airavata-courses/zeus/blob/master/Jenkins%20build.PNG)


![Jenkins Build System2](https://github.com/airavata-courses/zeus/blob/master/JenkinsPipeline.png)


# Configuring WebHook
Before configuring webhook from Settings page on git repository made sure, firewall adjustments are done on the remote server

  `https://linuxize.com/post/how-to-install-jenkins-on-ubuntu-18-04/`

    
   