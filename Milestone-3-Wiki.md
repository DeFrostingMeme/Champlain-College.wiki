## Final Project (Milestone 03) Goals
Incorporating the following GitHub features: Wiki, Issues, Labels, Milestones and Boards <br>
Docker service is deployed <br>
DFS based profiles <br>
Ansible Services <br>
Ansible Users <br>
Group Policy completed <br>
Final Documentation Complete <br>

### DFS based profiles <br>
User profiles are stored centrally using DFS, allowing users to access their files and settings from any device they log into. This setup improves reliability through replication and makes it easier to manage and back up user data across the network. In short the users profiles are now set up for roaming and can be used to log on to the devices they have permission to use.
### Ansible Users & Services <br>
This project documents the setup and automation of a small enterprise-style IT environment using Ansible, Active Directory, and a mixed Windows and Linux infrastructure. The goal was to simulate a real-world domain environment with redundancy, centralized administration, and automated configuration management across multiple systems. The environment consists of two Active Directory Domain Controllers (DC1 and DC2), Windows workstations (W1 and W2), and multiple Ubuntu-based Linux servers including management and utility systems. All systems are joined to a domain structured as groupname.local, allowing centralized authentication and policy management across the network.

Ansible was configured on MGMT2 as the central automation controller. From this node, SSH was used to manage Linux systems while WinRM was configured for Windows hosts. Connectivity was validated using Ansible ping modules, confirming reliable communication between the control node and all managed systems. Automation tasks included package management and user provisioning on Linux systems using Ansible modules such as apt. Software installation and system configuration were deployed consistently across multiple hosts. Linux user accounts were also created and configured through automated playbooks with secure password handling.

On the Windows side, Active Directory was used to manage users and groups. Domain users were created on the domain controllers, and security groups such as linux-admins were configured to support role-based access control. These groups were intended to integrate with Linux sudo permissions for centralized administrative access control.


### Group Policy Completed
Group Policy has been updated and deployed across all devices. Permissions were configured so specific accounts can access certain systems while being restricted from others, improving security and control over the network.
### Docker service is deployed <br>