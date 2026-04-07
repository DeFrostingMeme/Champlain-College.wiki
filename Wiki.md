Overview

This document outlines the initial setup of virtual machines (VMs) in the lab environment, including:

Static IP configuration
Active Directory setup (partial deployment)


Network Diagram: <br>
<img width="2045" height="1211" alt="Screenshot 2026-04-06 205347" src="https://github.com/user-attachments/assets/12cb591a-8ec4-4558-a557-808cf7bc7a89" />


At this stage:

All VMs have been assigned static IPv4 addresses
Only the following systems are joined to Active Directory:
DC01
DC02
MGMT01
Remaining VMs will be joined later

Each VM is configured with a static IPv4 address.

Standard Settings
IP Address: Unique per VM (e.g., 192.168.1.x)
Subnet Mask: 255.255.255.0 (/24)
Default Gateway: 192.168.1.1

We did have a problem towards the end
Like 3 VMs showed an additional IP like:

169.254.x.x

Windows assigns this when:

No valid network route exists
Gateway is missing or unreachable
DHCP fallback triggers (even with static IP)
Fix
Ensure default gateway is set (192.168.1.1)
Verify connectivity:

In short For some reason (that we have narrowed down to the way the OS was copied over to dfs01 & dc02 was causing the issue) we were not able to change the VMs IPs due to this even thought DCHP as disabled for both IPv4 and IPv6. We eventually got it to work by rolling back each VM and rebooting it after every command.

