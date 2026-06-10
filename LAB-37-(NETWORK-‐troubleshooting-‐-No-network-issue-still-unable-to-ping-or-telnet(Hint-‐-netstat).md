# NETWORK ‐troubleshooting ‐ No network issue still unable to ping or telnet


## Troubleshooting Steps 

### 1. Login to Server A and Server B

<img width="1677" height="526" alt="image" src="https://github.com/user-attachments/assets/f9daee03-8feb-49bc-8c6b-4d1cf2196a30" />

### 2. Check Port Connectivity of sever B Port 80 in Server A.

```
telnet <target_server_ip> <Port_Number>
```

```
telnet 10.0.0.68 80
```
Here we see that telnet not responding and its getting error **Connection Time Out**.
 
<img width="813" height="217" alt="image" src="https://github.com/user-attachments/assets/f072a190-8e06-4c66-9572-cbcfbe5fef06" />

### 3. Now we check firewall status in Destination Server B.

```
systemctl status firewalld
```
Firewall running and active 

<img width="826" height="521" alt="image" src="https://github.com/user-attachments/assets/8d127189-d7db-4829-8fdc-c15a5ee37c0e" />

### 4. Next, we check available port list in destination sever b

```
firewall-cmd --list-ports
```
as we see here port 80 available in port list 

<img width="715" height="93" alt="image" src="https://github.com/user-attachments/assets/a61cd013-8c52-47b6-9590-a2ab86561883" />

### 5. Now we check our security list for specific source ip and destination port. 

We Check Both Ingress and Egress Rules.

We first check security list ingress rules. here we check is source ip and destination port is added in security list or not. if not so first we add the source ip and port 80 in to the security list ingress rule.

<img width="1882" height="907" alt="image" src="https://github.com/user-attachments/assets/d5f219ec-4785-4a9e-a4c8-171d2a0e5eb9" />

In ingress rules we added the source ip and port 80 successfully.

<img width="1553" height="733" alt="image" src="https://github.com/user-attachments/assets/033f8d7d-0719-4b65-ae52-934ab87956a3" />


after adding ingress rules we check ip connectivity of server b in server a by ping command 

```
ping 10.0.0.68
```
Ping working here successfully 

<img width="672" height="336" alt="image" src="https://github.com/user-attachments/assets/573184b0-c86e-4c81-bb40-f19589b7af65" />

Now in Egress rule we add destination ip and port 80 with tcp protocol.

<img width="1541" height="508" alt="image" src="https://github.com/user-attachments/assets/f5cf63aa-1d8b-4b47-878d-d52fb42e39dc" />

After adding egress rules in security list we can now check port connectivity in server A, by telnet.

but this time also telnet not response and give a different error **connection refused**

<img width="806" height="82" alt="image" src="https://github.com/user-attachments/assets/24cc1782-2445-46b0-9e32-e29b5ace7fe7" />



