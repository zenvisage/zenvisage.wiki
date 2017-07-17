In order to build a Docker container for Zenvisage, you need to first install Docker [here](https://docs.docker.com/engine/installation/). Make sure you are running the Docker application. 
<blockquote class="imgur-embed-pub" lang="en" data-id="a/NwPi1"><a href="//imgur.com/NwPi1"></a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>

If you have the Dockfile already, you can directly build from the file location that contains this Dockfile.
Otherwise, you can download the  Dockfile from [here](https://github.com/zenvisage/zenvisage/blob/v2.0/Dockerfile).

Create a directory for zenvisage and put the Dockerfile into that directory. 
     mkdir zenvisage
     mv Dockerfile zenvisage


TO BUILD codebase:
     Make sure Dockerfile is in the same folder:
    
          docker build -t zenvisage .
     This builds the stable release of Zenvisage based on the main branch in Github.
Note the period at the end, i.e. current path, zenvisage is the name of the image, it can be versioned e.g., zenvisage:2.0, etc...

TO RUN:
    
     docker run --name zenv -d -p 8080:8080 zenvisage

zenv is the name of the container,  -d is for daemon and -p 8080:8080 is exposing the 8080 from the container to the localhost (it can be 8888:8080, which will expose the app in 8888)

Wait a few seconds and go to `localhost:8080` in your browser. 

TO SEE THE LOGS:

     docker logs zenv

Will print the logs from inside the container....

To make sure the container is running:
     
      docker ps

TO STOP IT AND REMOVE

      docker stop zenv
      docker rm zenv