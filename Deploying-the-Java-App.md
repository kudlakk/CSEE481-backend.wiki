Here's how to deploy the Java app to docker

with the java app we run this to build:

`./gradlew bootBuildImage --imageName=testing-java`

and this to run: 

`docker run -itd -p 8080:8080 testing-java`

and of course the image name "testing-java" can be replaced with whatever


I tried this on the EC2 instance (which has very minimal memory allocated to it so that we can stay in the free tier of AWS). After attempting to run the container, I get the following error:
![Screen Shot 2022-08-03 at 10 09 37 AM](https://user-images.githubusercontent.com/46248021/182629324-d9a0abd3-cd03-41ee-8802-2e49f5fb2f88.png)

I did a whole bunch of googling to figure out how to fix this. I believe the solution is to override the `JAVA_TOOL_OPTIONS` environment variable and set the following flags:
`-XX:MaxDirectMemorySize=, -XX:MaxMetaspaceSize=, -XX:ReservedCodeCacheSize=`
Doing so should cause the Java container to require less memory and will hopefully allow it to run. 

Here's the command I ended up using to run it on the EC2 instance:
`sudo docker run -itd -p 8080:8080 --env JAVA_TOOL_OPTIONS='-Xss256K -XX:ReservedCodeCacheSize=64M -XX:MaxMetaspaceSize=64M -Xmx64M' 59eacacd966c `

^ Ok this *was* the command to use, but I have since changed up the environment a bit. We need environment variables, so do cd into the CSEE481-backend directory in the AWS host. Then run the same command as above, but also point it to the .env file in that directory.

`sudo docker run -itd -p 8080:8080 --env JAVA_TOOL_OPTIONS='-Xss256K -XX:ReservedCodeCacheSize=64M -XX:MaxMetaspaceSize=64M -Xmx64M' --env-file .env 59eacacd966c `






Some resources as well:
https://stackoverflow.com/questions/67593945/how-to-solve-memory-issues-with-paketo-buildpack-used-to-build-a-spring-boot-app
https://paketo.io/docs/howto/java/
https://spring.io/guides/gs/spring-boot-docker/

Below is how to set it up as a service (we no longer do this)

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

