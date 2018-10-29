In order to build a Docker container for Zenvisage, you need to first install Docker [here](https://docs.docker.com/docker-for-mac/install/#download-docker-for-mac). On Macs, make sure you are running the Docker application, as shown [here](http://imgur.com/a/NwPi1).

To build and run the multi-container distribution containing Postgres and zenvisage installations: 

```
cd docker
docker-compose up
```
Then the zenvisage webapp can be accessed at `http://localhost:8080`. To modify the port number or other configuration properties, please edit the `docker-compose.yml` file and `docker/zenvisage/config.properties`.

Special thanks to [@ABeltramo](https://github.com/ABeltramo/) and [@mgckind](https://github.com/mgckind) for developing the Docker container scripts for zenvisage.