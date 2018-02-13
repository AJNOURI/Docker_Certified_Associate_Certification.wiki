**Q1- Start a container in deamon mode (anyone you like)**

     docker run -d httpd

**Q2- Using a single command to get the IP address of the running container as an output, such command can be later used in a Shell script to assign a variable:**

    [ajn@manager1 ~]$ docker inspect --format="{{.NetworkSettings.IPAddress}}" nervous_keller
    172.17.0.13
