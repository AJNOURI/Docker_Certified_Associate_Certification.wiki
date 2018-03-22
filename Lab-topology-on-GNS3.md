## Solution 1:  

I am using GNS3 for the lab.  
This way I can seamlessly create the entire infrastructure with a unified tool.  
  
**Note: **
_To spare system resources consumed by the lab, except swarm, nodes which run on Vmware VMs, everything else run on containers. _    
    
  
![GNS3 Topology](http://hpnouri.free.fr/misc/Selection_003_16_01.jpg)


The entire lab is configured from an endhost container CLI (gns3/endhost) with tmux installed for SSH sessions to swarm cluster:  
  
![tmux cli](http://hpnouri.free.fr/misc/Selection_004_16_01.jpg) 
     
  
All nodes in the lab are configured to use the local DNS server (deployed using a DNS BIND container):

![dns server](http://hpnouri.free.fr/misc/Selection_005_16_01.jpg)


Web browsing to UCP, DTR, services or to Internet is done on a GUI browser container (gns3/webterm):  

![browsing](http://hpnouri.free.fr/misc/Selection_006_16_01.jpg)