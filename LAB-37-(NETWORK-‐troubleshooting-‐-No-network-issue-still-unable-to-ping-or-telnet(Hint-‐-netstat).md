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

Since the connection is refusing, it means no application is running on the server.

### 6. Now in this step we check our application running or not in both port, port 22 and port 80.

```
netstat -plan | grep -i 22
```

```
netstat -plan | grep -i 80
```
We seen in port 22 application running and listen actively, it means its work properly and its in up position.

<img width="822" height="512" alt="image" src="https://github.com/user-attachments/assets/1fbbddc7-4772-4ae4-bf4a-55c32b12791b" />


But when we check port 80, there are no active listen available here. its main reason is there are no application in port 80 running right now. 

<img width="1118" height="320" alt="image" src="https://github.com/user-attachments/assets/e5a8dc78-6f19-4378-a087-bef62d7c0d07" />

### 7. To resolve this issue now we install **HTTPD** application.

```
yum install httpd
```

<img width="1893" height="446" alt="image" src="https://github.com/user-attachments/assets/7293e901-2158-4f63-9392-8a8923bd5ac5" />

<img width="1897" height="1043" alt="image" src="https://github.com/user-attachments/assets/8ddcddc9-8b29-4278-b0ee-5d3c1ddd3b3c" />

<img width="1896" height="130" alt="image" src="https://github.com/user-attachments/assets/87516d0f-7de3-4bcd-8e22-8a1ba79394f6" />

httpd installed successfully.

### 8. Now we check the status of installed httpd

```
systemctl status httpd
``` 

as we see httpd right now is **inactive(dead)**

<img width="1095" height="122" alt="image" src="https://github.com/user-attachments/assets/cb2ef79f-9a4f-4670-9e3c-260b2bbdffd3" />

First we start httpd and check the status of httpd

```
systemctl start httpd
```

```
systemctl status httpd
``` 

<img width="1152" height="457" alt="image" src="https://github.com/user-attachments/assets/3c90f7a9-1811-4af6-8cdb-692155f91b68" />

after start the httpd we also enable it and check the status of httpd.

```
systemctl enable httpd
```

```
systemctl status httpd
``` 

we see httpd now active and also enable as well. 

<img width="1152" height="467" alt="image" src="https://github.com/user-attachments/assets/fc3f1a49-167e-439b-949d-6f9f815df6fa" />

### 9. Now we check telnet again in sever a 

```
telnet 10.0.0.30 80
```

Our telnet working fine and connected successfully with port 80.

<img width="736" height="97" alt="image" src="https://github.com/user-attachments/assets/3460eaeb-601c-4f9c-945b-f1fa59e6b685" />

