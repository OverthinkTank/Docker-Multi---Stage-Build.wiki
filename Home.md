Welcome to the Docker-MultiStage-Build wiki. This is a simple demonstration of multi-stage-build for docker go lang http server to reduce image size. 

**#Goal: _To reduce Docker Image Size using multi-Stage Build for faster build and deployment into a container._**

Before starting make sure your installation is correct and your present working directory is configured properly.Run all below commands in Docker Quickstart Terminal for Windows.

# Download
```
git clone https://github.com/OverthinkTank/Docker-Multi---Stage-Build.git
```
#Change the current working directory (depending on where you have stored in your system). Make sure you change directory to Docker-Multi---stage-Build/Team_Ace_It by the following command.
```
cd Docker-Multi---Stage-Build/Team_Ace_it
```
# Multi-stage Image reduction
#Build Multi-stage docker file. You can give any name instead of _Dockerfile.multi_. We have used it just for easy understanding. 
```
cat > Dockerfile.multi
```
#Paste this code in Dockerfile.multi and save it. (Ctrl + c) to exit for windows.
```
#Stage 1 - Change Base image to Alpine
FROM golang:1.6-alpine

RUN mkdir /app
ADD . /app/
WORKDIR /app
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o main .

#Stage 2 
FROM alpine
EXPOSE 80
CMD ["/app"]

# Copy from 1st Stage
COPY --from=0 /app/main /app
```
# Build
#Building Docker Image. 
```
docker build -f Dockerfile.multi -t my-docker-go-app .
```
-You can replace _my-docker-go-app_ with any tag of your choice.

#Check Build Images
```
docker images
```
```
my-docker-go-app         latest     62d8e83e6825        6 days ago        13.1MB   
<none>                   <none>     35098251d2da        6 days ago        293MB   
```
-You will see 2 docker images build at the same time and can compare size differences in both images.

#The image can be launched and deployed without any changes.
```
docker run -d -p 80:80 my-docker-go-app
curl localhost
```

#You can play around if you already have your own docker image. It might not work for every docker image. 

## Additional Reference
Another implementation reference: https://blog.alexellis.io/mutli-stage-docker-builds/ \
---END---





