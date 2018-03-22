## Install UCP:

Make sure domain resolution on all nodes is correctly configured:

### Manager1
[root@manager1 ~]# `cat /etc/hosts`  
> 127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4  
> ::1         localhost localhost.localdomain localhost6 localhost6.localdomain6  
  
> 192.168.0.104   manager1.ajnouri.com    manager1  

### Worker1
[root@worker1 ~]# `cat /etc/hosts`  
> 127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4  
> ::1         localhost localhost.localdomain localhost6 localhost6.localdomain6  
  
> 192.168.0.155   worker1.ajnouri.com     worker1  

### Worker2
[root@worker2 ~]# `cat /etc/hosts`  
> 127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4  
> ::1         localhost localhost.localdomain localhost6 localhost6.localdomain6  
  

> 192.168.0.134   worker2.ajnouri.com     worker2  

-------------

[root@manager1 ~]# `docker container run --rm -it --name ucp -v /var/run/docker.sock:/var/run/docker.sock docker/ucp:2.2.4 install --host-address 192.168.0.104 --interactive`

> Unable to find image 'docker/ucp:2.2.4' locally
> 2.2.4: Pulling from docker/ucp
> b56ae66c2937: Pull complete 
> 68de5ce90bd1: Pull complete 
> d2de1fff8042: Pull complete 
> Digest: sha256:2b819b92d2209c0a5680fcee3f99c1090a9d4f1e6fea3003a9a661cbd16cc851
> Status: Downloaded newer image for docker/ucp:2.2.4
> INFO[0000] Verifying your system is compatible with UCP 2.2.4 (168ec746e) 
> INFO[0000] Your engine version 17.12.0-ce, build c97c6d6 (3.10.0-693.11.6.el7.x86_64) is compatible 
> WARN[0000] Your system does not have enough memory.  UCP suggests a minimum of 2.00 GB, but you only have 1.87 GB.  You may have unexpected errors. 
> Admin Username: admin
> Admin Password: 
> Confirm Admin Password: 
> INFO[0018] Pulling required images... (this may take a while) 
> INFO[0018] Pulling docker/ucp-etcd:2.2.4                
> INFO[0026] Pulling docker/ucp-auth:2.2.4                
> INFO[0031] Pulling docker/ucp-metrics:2.2.4             
> INFO[0046] Pulling docker/ucp-controller:2.2.4          
> INFO[0056] Pulling docker/ucp-swarm:2.2.4               
> INFO[0062] Pulling docker/ucp-compose:2.2.4             
> INFO[0078] Pulling docker/ucp-auth-store:2.2.4          
> INFO[0094] Pulling docker/ucp-hrm:2.2.4                 
> INFO[0098] Pulling docker/ucp-dsinfo:2.2.4              
> INFO[0256] Pulling docker/ucp-cfssl:2.2.4               
> INFO[0264] Pulling docker/ucp-agent:2.2.4               
> We detected the following hostnames/IP addresses for this system [manager1.ajnouri.com 127.0.0.1 172.17.0.1 192.168.0.104]
> 
> You may enter additional aliases (SANs) now or press enter to proceed with the above list.
> Additional aliases: 
> INFO[0006] Establishing mutual Cluster Root CA with Swarm 
> INFO[0009] Installing UCP with host address 192.168.0.104 - If this is incorrect, please specify an alternative address with the '--host-address' flag 
> INFO[0009] Generating UCP Client Root CA                
> INFO[0009] Deploying UCP Service                        
> INFO[0036] Installation completed on manager1.ajnouri.com (node n8mjia4g9xms5gia4tsyn9qiv) 
> INFO[0040] Installation completed on worker1.ajnouri.com (node 9mnk92mclj128e2pufgo6j7pb) 
> INFO[0041] Installation completed on worker3.ajnouri.com (node ehkvgk48xhwl8ggw5ndzlxjwu) 
> INFO[0041] UCP Instance ID: nrfmr3mxr56ov64k1mt4cfuar   
> INFO[0041] UCP Server SSL: SHA-256 Fingerprint=7D:0E:17:CB:4B:95:37:8C:CA:FE:33:A0:70:C3:A2:D6:A6:08:6F:42:BD:48:F4:1B:1C:00:50:9D:BC:5E:9A:7A 
> INFO[0041] Login to UCP at https://192.168.0.104:443    
> INFO[0041] Username: admin                              
> INFO[0041] Password: (your admin password)              
> [root@manager1 ~]# 
> 

## Uninstall UCP:

`docker container run --rm -it -v /var/run/docker.sock:/var/run/docker.sock --name ucp docker/ucp:2.2.4 uninstall-ucp --interactive`  
> INFO[0000] Your engine version 17.12.0-ce, build c97c6d6 (3.10.0-693.11.6.el7.x86_64) is compatible   
> INFO[0000] We're about to uninstall from this swarm cluster. UCP ID: nrfmr3mxr56ov64k1mt4cfuar    
> Do you want to proceed with the uninstall? (y/n): yes     
> INFO[0000] Uninstalling UCP on each node...      
  