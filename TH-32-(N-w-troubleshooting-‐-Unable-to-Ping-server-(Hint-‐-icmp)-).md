# Network troubleshooting - Unable to Ping server (Hint - icmp).

In Oracle Cloud Infrastructure (OCI), if we are unable to ping a server, the root cause is almost always related to ICMP traffic being blocked. Ping relies on ICMP Echo Request/Reply, and by default OCI blocks ICMP unless we explicitly allow it in our Security Lists or Network Security Groups (NSGs).

In this lab we create own security list and troubleshoot the main issue of ping by using icmp protocol 

## Steps to create security list

### 1. GO TO Networking and click on virtual Cloud network 

<img width="1902" height="781" alt="image" src="https://github.com/user-attachments/assets/bb61bdf2-0ffa-4125-9e3f-7f89a38444cf" />

### 2. Click on HUB_NETWORK

<img width="1917" height="618" alt="image" src="https://github.com/user-attachments/assets/99c7b99e-fd5c-476b-ad93-af52beb07016" />

### 3. click on security and after click on create security list

<img width="1566" height="778" alt="image" src="https://github.com/user-attachments/assets/87a0e344-168e-48ad-ac07-4222e02c287b" />

### 4. Now we give the same of our security list hub_publicsubnet_SL. 

In this security list we give specific namespace name to our public subnet to identify by "SL" mean security list for public subnet. 
create the security list without adding any ingress rules or egress rules.

<img width="1887" height="913" alt="image" src="https://github.com/user-attachments/assets/4878f2be-9723-4367-86ab-d5714ad47d0f" />

<img width="1562" height="840" alt="image" src="https://github.com/user-attachments/assets/3a38aced-7653-453c-8d06-bce5dcff6496" />
