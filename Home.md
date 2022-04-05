 # Docker Commands 
###  Example downloading a docker image and running containers 

## Basic Docker Commands

Pull a redis image from docker hub and run it

* `docker pull redis`
* `docker run redis`

To see all your running images and container

 * `docker image`
 * `docker ps`

To run a docker container from an image use

 * `docker run redis:4.0`    ///The : is a version

This command run the redis container in a detached mode and binding port 6000 on host to port 6379 inside the container

 * `docker run -dp 6000:6379 redis`

To run and stop the container in the background or detach mode

* `docker run -d redis`
* `docker stop <container id>`
* `docker run redis 5dgfhytjjk`
* `docker run redis don-cho`

To see all containers including ones that are not running

* `docker ps -a`

##  Docker basic debug commands

Use this command to see the logs of a docker container
* `docker logs <container id>` of `docker logs <container name>`

Example

 * `docker log redis 5dgfhytjjk`
 * `docker log redis don-cho`

This command enters the container bash and we can use it to execute commands inside the container. The -it flag means interactive terminal

* `docker exec -it <container_id> /bin/bash`

## Docker network commands
Docker containers communicate with each other through docker networks.

To see all networks in your system use
* `docker network ls`

To create a new network use 

* `docker network create mongo-network`

## start MongoDB
* `docker run -d\`

`-p 27017:27017 \`

`-e MONGO_INITDB_ROOT_USERNAME=admin \`

`-e MONGO_INITDB_ROOT_PASSWORD=password \`

`--net mongo-network`

`--name MongoDB \`

`mongo`

## start mongo-express and connect it to MongoDB

* `docker run -d \`

`-p 8080:8081 \`

`-e ME_CONFIG_MONGODB_ADMINUSERNAME=admin \`

`-e ME_CONFIG_MONGODB_ADMINPASSWORD=password \`

`-e ME_CONFIG_MONGODB_SERVER=mongodb \`

`--net mongo-network \`

`--name mongo-express \`

`mongo-express`

 