I set up the React app to use docker (will do the same with Java app soon) so that I can run it in the same EC2 instance as the Java app (so we can stay in free tier). Here's the cmds I used to build and run the image:

`docker build -t testing-stuff .`

```
docker run \            
    -itd \
    --rm \
    -v ${PWD}:/app \
    -v /app/node_modules \
    -p 3000:3000 \
    -e CHOKIDAR_USEPOLLING=true \
    testing-stuff
```

"testing-stuff" can be replaced with whatever image name

also i followed this guide: https://mherman.org/blog/dockerizing-a-react-app/

inside the EC2 instance, i'm following this to install docker and get the daemon running: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/create-container-image.html

- u can run `docker ps` to see all the current running images
- u can run `docker images` to see all the built images
- u can run `docker stop [container id]` to stop one of the images

ok and with the java app we run this to build:

`./gradlew bootBuildImage --imageName=testing-java`

and this to run: 

`docker run -itd -p 8080:8080 testing-java`

and of course the image name "testing-java" can be replaced with whatever