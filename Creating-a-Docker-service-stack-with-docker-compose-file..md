
Make sure serviecs you've created are removed from your swarm cluster 

**Q1- Install the latest docker-compose**

    sudo curl -L https://github.com/docker/compose/releases/download/1.19.0/docker-compose-`uname -s`-`uname -m -o /usr/local/bin/docker-compose
    
    sudo chmod +x /usr/local/bin/docker-compose
    
    docker-compose --version

**Q2- Build a docker-compose yaml file "docker-compose.yaml" according to the following conditions:**

 - docker-compose version 3   
 - the first service named "srv1"   
   - uses any  http server image (ex: ajnouri/nginx)   
   - In case the image doesn't exist, it must be built from local Dockerfile   
   - map the host port 81 to the container port 80   
 - the second service named "srv2"   
   - uses the same http server image as the first service   
   - map the host port 82 to the container port 80
- the third service is named "load-balancer"
  - uses the latest nginx image
  - map the host port 80 to the container port 80

   
   
**cat docker-compose.yaml**

    version: '3'
    services:
       srv1:
          image: myhttpd:v1
          build: .
          ports:
             -  "81:80"
       srv2:
          image: myhttpd:v1
          ports:
             -  "82:80"
       load-balancer:
          image: nginx:latest
          ports:
             - "80:80"

**Q3- Bring up all container using docker-compose**

    docker-compose up -d

*Notice where the services are deployed*

    docker ps 
    docker-compose ps

**Q4- Bring down the services with docker-compose** 

    docker-compose down --volumes
    docker service ls


**Q5- Build a stack of services usign the docker-compose file. Name it "mystack"**

    docker stack deploy --compose-file docker-compose.yml <mystack>

*Notice where the services are deployed*

    docker service ls
    
**Q5- Build a stack of services usign the docker-compose file. Name it "mystack"**

    docker stack rm  <mystack>
  
**Use the following official doc:**  
https://docs.docker.com/compose/compose-file/#build  
