## Solution 1: Vmware VMs  


## Solution 2: Swarm nodes deployed in DIND (Docker-in-Docker) Containers:
  
  
## Solution 3: GNS3  

I am using GNS3 for the lab.  
This way I can seamlessly create the entire infrastructure with a unified tool.  
  
**Note: **
_To spare system resources consumed by the lab, except swarm, nodes which run on Vmware VMs, everything else run on containers._ 
     
    
![GNS3 Topology](http://hpnouri.free.fr/misc/Selection_003_16_01.jpg)


The entire lab is configured from an endhost container CLI (gns3/endhost) with tmux installed for SSH sessions to swarm cluster:  
  
![tmux cli](http://hpnouri.free.fr/misc/Selection_004_16_01.jpg) 
  
  
To browse UCP/DTR, your web services or Internet, you can access your nodes from your host or deploy a Firefox GUI container 
   
  
![](https://camo.githubusercontent.com/0855ef5e793b89b9c643836f18ec154ea20d6d38/687474703a2f2f68706e6f7572692e667265652e66722f6d6973632f53656c656374696f6e5f3030365f31365f30312e6a7067)
     
### **a)- DNS server for name resolution**:  
All nodes in the lab are configured to use the local DNS server (deployed using a DNS BIND container):

![dns server](http://hpnouri.free.fr/misc/Selection_005_16_01.jpg)

### **b)- Local host resolution**:  
If you don't want to deploy entire DNS server, you still can add the necessary host resolutions on all nodes in the cluster :    
  
_**/etc/hosts:**_  
```
192.168.0.104 manager1.ajnouri.com manager1  
192.168.0.104 ucp.ajnouri.com ucp  
192.168.0.155 worker1.ajnouri.com worker1  
192.168.0.155 dtr.ajnouri.com dtr  
192.168.0.134 worker2.ajnouri.com worker2  
```
  
   

