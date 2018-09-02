# Welcome to the Zeus wiki!

## Ideation
Develop a video playing website using microservices architecture providing the user with functionalities to log in, browse the videos, play a video and suggest a list of videos

## Planning to use below technologies:

1)NodeJS 
2)Java(SpringBoot)
3)Python/Flask

## Highlevel Overview/ Napkin diagram

![](https://github.com/airavata-courses/zeus/blob/master/Architecture.png)

## User Stories

1) Database Setup
    * Installation of MySQL
    * Creation of DB tables
    * UserTable (ID,Email,Password) - used for the user to login
      VideoTable (ID,Link,Name,Description,UploadedBy_userid) - used to search the videos
      CategoryTable(ID,ID_Video,Category) - used by the video table 
      UserPreferences(ID,ID_Category,Category) - entries are created on backend.Used to display recommended videos
2) Screens
    * Login screen
    * Signup screen
    * Homepage screen
    * video playing- 2nd level screen  

Yet to decide on the languages

## Value proposition

We want to incorporate and learn the advantages of developing an application based on microservices architecture instead of traditional monolithic architecture








