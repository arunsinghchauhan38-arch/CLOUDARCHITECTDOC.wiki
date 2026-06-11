# NETWORK ‐troubleshooting ‐ No network issue still unable to ping or telnet


## Troubleshooting Steps 

### 1. Login to Server A and Server B

<img width="1617" height="510" alt="image" src="https://github.com/user-attachments/assets/ea384090-73aa-4ef0-9088-37a9965fd22a" />

<img width="1651" height="521" alt="image" src="https://github.com/user-attachments/assets/351c2969-c134-4470-bb4a-34a72718c099" />

### 2. Run ping command in Server A for server B Ip. to check connectivity 

```
ping 10.0.0.30
```

<img width="734" height="443" alt="image" src="https://github.com/user-attachments/assets/1f73a2ce-8c6c-4eae-a2e1-e19c319c9ad1" />


### 3.Check Port Connectivity of sever B Port 80 in Server A.

```
telnet <target_server_ip> <Port_Number>
```

```
telnet 10.0.0.30 80
```
Here we see that telnet not responding
 
<img width="575" height="105" alt="image" src="https://github.com/user-attachments/assets/43887e64-0f52-4699-a70d-428291a3d658" />

### 3. Now we check firewall status in Destination Server B.

```
systemctl status firewalld
```
Firewall running and active 

<img width="825" height="516" alt="image" src="https://github.com/user-attachments/assets/5178ab0d-06f8-4481-ae28-00e33a01ddd1" />

### 4. Next, we check available port list in destination sever b

```
firewall-cmd --list-ports
```
as we see here port 80 available in port list 

<img width="715" height="93" alt="image" src="https://github.com/user-attachments/assets/a61cd013-8c52-47b6-9590-a2ab86561883" />

### 5. Now we check our security list for specific source ip and destination port. 

We Check Both Ingress and Egress Rules.

We first check security list ingress rules. here we check is source ip and destination port is added in security list or not. if not so first we add the source ip and port 80 in to the security list ingress rule.

In ingress rules we added the source ip and port 80 successfully.

<img width="1573" height="471" alt="image" src="https://github.com/user-attachments/assets/7fe6532c-24e4-4c0a-b7ff-53df30e10d95" />


after adding ingress rules we check ip connectivity of server b in server a by ping command 

```
ping 10.0.0.30
```
Ping working here successfully 

<img width="667" height="331" alt="image" src="https://github.com/user-attachments/assets/e93f6d60-973a-44b9-b6c2-854c5747d3b7" />

Now in Egress rule we add destination ip and port 80 with tcp protocol.

<img width="1552" height="498" alt="image" src="https://github.com/user-attachments/assets/ebf8601d-be34-4340-b939-9685077f88b4" />

After adding egress rules in security list we can now check port connectivity in server A, by telnet.

but this time also telnet not response and give a different error **connection refused**

<img width="670" height="80" alt="image" src="https://github.com/user-attachments/assets/ca82f4b4-25ea-46d9-89f2-cc1defdd1f57" />


