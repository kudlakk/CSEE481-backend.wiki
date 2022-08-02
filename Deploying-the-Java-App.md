****NOTE**** I no longer have the Java server deployed like this. It's now deployed using docker

Log in to AWS, go to EC2, find the backend app instance and click on it:

<img width="1461" alt="Screen Shot 2022-06-29 at 10 13 35 AM" src="https://user-images.githubusercontent.com/46248021/176458469-37d81686-3eb0-4fba-8f93-eefa76ca1f49.png">

Click the connect button:

<img width="1189" alt="Screen Shot 2022-06-29 at 10 14 15 AM" src="https://user-images.githubusercontent.com/46248021/176458604-12cad1b8-ebe7-4851-bc4c-9d7be8b15806.png">

cd into the CSEE481-backend directory

run `sudo service backend-app stop`

run `./gradlew bootJar`

run `sudo service backend-app start`


to set this up, I followed the guide here to install as an init.d service:
https://docs.spring.io/spring-boot/docs/current/reference/html/deployment.html

