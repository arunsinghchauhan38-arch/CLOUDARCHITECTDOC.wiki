# Port reachability within subnet (telnet)


## Steps to Create Security List

## 1. We try to run telnet with ip address 142.251.129.174 for checking port connectivity with port range 443  but we can't connect with it because in our server telnet not installed. 

<img width="803" height="59" alt="image" src="https://github.com/user-attachments/assets/20d843d1-2d0a-4d81-b31c-61d313a6e7fd" />

### 2 Now we first install the telnet by going to root by using the command "sudo su - root" and after this use command "yum install telnet"

```
sudo su - root
```

```
yum install telnet
```

As we see we are not able to download or install the telnet software because we have only Egress specific rule for only for ping as ICMP. for download the telnet software we need to add new rule in egress and set protocol as TCP. 

<img width="1891" height="183" alt="image" src="https://github.com/user-attachments/assets/599e70ec-b93b-4929-9eee-4d40fdbcef3e" />

### 3.here in destination CIDR put 0.0.0.0/0 and in IP Protocol set as "TCP" to allow all ports and added egress rules

<img width="1878" height="901" alt="image" src="https://github.com/user-attachments/assets/499dac9b-f685-43c7-b3f3-e28f3fa43c7f" />

### 4.After adding we can run command again to install telnet and this time we successfully download the software and also intall it.  

<img width="1904" height="1100" alt="image" src="https://github.com/user-attachments/assets/8ba32e24-6c3a-4611-84bf-ea260b534d6e" />

### 5. Now again we try to run command telnet to check the port connectivity. and this time we connect with port successfully

<img width="813" height="119" alt="image" src="https://github.com/user-attachments/assets/22ce5257-d0fb-4340-b32c-6bb42276ab8a" />

### 6. Now we try to make it restrictive, in destination CIDR put 0.0.0.0/0 and in IP Protocol set as "TCP" and in Destination port range as 443.

<img width="1525" height="897" alt="image" src="https://github.com/user-attachments/assets/08bbad5f-cc1f-4f9a-8d26-ea9339650c16" />

<img width="1516" height="466" alt="image" src="https://github.com/user-attachments/assets/5d2d6a92-3612-4788-b8d0-4889d3cfa110" />

<img width="596" height="129" alt="image" src="https://github.com/user-attachments/assets/235b2d9c-2cc2-4a39-a017-a21f02cecdbf" />


## Server to Server port connectivity by telnet

Here we try to check  port connectivity of target ip address 10.0.0.54 with port range  22, but we can't connected. Because here ingress security rules not available.


<img width="502" height="63" alt="image" src="https://github.com/user-attachments/assets/d02142ba-7266-44b2-b44e-185daa6df52b" />


So first  here  we add ingress rule in security list

<img width="1917" height="917" alt="image" src="https://github.com/user-attachments/assets/45c71de5-28e1-403b-bab3-8a24cef02781" />

Now we can add egress rule in security list 

<img width="1912" height="917" alt="image" src="https://github.com/user-attachments/assets/d419cddb-52e8-420f-98dc-4996794f541b" />

Now we try to connect with telnet and this time we successfully connected with telnet

<img width="823" height="176" alt="image" src="https://github.com/user-attachments/assets/94122e17-96df-4cea-a765-1aad40c23cc8" />
