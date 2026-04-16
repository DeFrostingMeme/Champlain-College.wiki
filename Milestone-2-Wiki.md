### Milestone 2 Goals: <br>

Redundant Linux DHCP works <br>
Ansible Controller and nodes are configured <br>
Util is domain joined <br>
MGMT02 configured <br>
Reference Updated Network Diagram, different from Milestone 01 <br>
All Team Members present on their GitHub repo portions referencing their features listed above <br>

### Redundant Linux DHCP:
We set up two Ubuntu servers to act as DHCP servers so our network has redundancy. We installed and configured both the dhcpd.conf & isc-dhcp-server on both machines and gave them static IP addresses so they stay consistent on the network. We then set up the DHCP configuration file to define the IP range, gateway, and DNS settings for Windows 11 clients so they can automatically get network settings. The only troubleshooting I had to do was for a syntax error in the DNS configuration that stopped the service from starting. In the end, we worked toward a split-scope setup so both servers can hand out IP addresses without overlapping, making the network more reliable if one server goes down.


### Ansible Controller
We set up Ansible to manage the cc environment by first building out a clean inventory file with all target hosts and their IP addresses:
dc01-cc (192.168.1.2), 
dc02-cc (192.168.1.3), 
mgmt01-cc (192.168.1.4), 
mgmt02-cc (192.168.1.5), 
dhcp01-cc (192.168.1.6), 
dhcp02-cc (192.168.1.7), 
dfs01-cc (192.168.1.8), 
dfs02-cc (192.168.1.9), 
util01-cc (192.168.1.10), 
and docker01-cc (192.168.1.11). 
Before Ansible could communicate with these systems, we manually downloaded and installed OpenSSH on each host and configured the service to allow remote connections. We then set up key-based authentication from the Ansible control node to each machine, ensuring consistent and secure access. After verifying connectivity between all nodes, we organized the inventory into logical groups (ubuntu and windows) to make playbook execution more efficient. With connectivity confirmed, we were able to begin using Ansible to centrally manage configuration and automate tasks across the entire environment.


### Util Domain join



### MGMT02 Configured



### Network Diagram
<img width="980" height="705" alt="image" src="https://github.com/user-attachments/assets/286140a7-f34c-4559-8f3c-a62eb7263121" />





