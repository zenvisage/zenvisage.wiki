In order to build a Docker container for Zenvisage, you need to first install Docker [here](https://docs.docker.com/engine/installation/). 

Download Zenvisage 

```git clone https://github.com/zenvisage/zenvisage.git```

```git checkout v2.0```

#### Running Docker
Start Docker daemon (in ubuntu):
     
     sudo service docker start
     
Check Docker daemon is running (in ubuntu): 

     sudo service docker status
     
TO BUILD codebase:
     Make sure Dockerfile is in the same folder:
    
          docker build -t zenvisage .

Note the period at the end, i.e. current path, zenvisage is the name of the image, it can be versioned e.g., zenvisage:2.0, etc...

TO RUN:
    
     docker run --name zenv -d -p 8080:8080 zenvisage

zenv is the name of the container,  -d is for daemon and -p 8080:8080 is exposing the 8080 from the container to the localhost (it can be 8888:8080, which will expose the app in 8888)

Wait a few seconds and go to  localhost:8080

TO SEE THE LOGS:

     docker logs zenv

Will print the logs from inside the container....

To make sure the container is running:
     
      docker ps

TO STOP IT AND REMOVE

      docker stop zenv
      docker rm zenv
