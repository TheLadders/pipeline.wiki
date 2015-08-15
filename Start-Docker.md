* You need to be able to run Docker containers, which probably means a virtual machine (unless you are running Linux) with at least 5GB, preferably 8GB of RAM in it, and need to be configured for multiple cores. 
* If you already have Docker, skip to the second step.

## 1. USB Install: Install using Docker Toolbox

* Follow [this README](usbstick/README.md) in the `usbstick/` folder.  
* This will download all of the things needed to install Docker, Docker Toolbox, and get your environment up and running on OSX.

## 2: You already have Docker, or are running Linux, do the following
* Pull the pipeline image
```
docker pull bythebay/pipeline
```
* Verify image is downloaded
```
docker images
```

### Start the Docker Container:
* **THIS A VERY LONG COMMAND.  BE SURE TO COPY/PASTE ALL OF IT!**
```
docker run -it -m 8g -v ~/pipeline/notebooks:/root/pipeline/notebooks -p 30080:80 -p 34042:4042 -p 39160:9160 -p 39042:9042 -p 39200:9200 -p 37077:7077 -p 36060:6060 -p 36061:6061 -p 32181:2181 -p 38090:8090 -p 38099:8099 -p 30000:10000 -p 30070:50070 -p 30090:50090 -p 39092:9092 -p 36066:6066 -p 39000:9000 -p 39999:19999 -p 36081:6081 -p 35601:5601 -p 37979:7979 -p 38989:8989 -p 34040:4040 bythebay/pipeline bash
```
* Ignore the following if you see it...
```
WARNING: Your kernel does not support swap limit capabilities, memory limited without swap.
```