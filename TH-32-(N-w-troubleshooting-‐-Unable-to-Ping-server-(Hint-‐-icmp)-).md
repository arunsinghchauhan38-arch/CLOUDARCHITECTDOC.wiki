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

### 5. Now we add new security list to our public subnet network and remove the default security list. before removing old list we can first add new security list and after it we can remove the old security list. 

<img width="1575" height="787" alt="image" src="https://github.com/user-attachments/assets/25c2eca4-dc1c-40ca-815a-56d4d6d7e35a" />

<img width="1570" height="707" alt="image" src="https://github.com/user-attachments/assets/d7e448ce-49aa-47ba-ac18-c138d22f5736" />

we can add new security list by clicking on "add security list"

<img width="1902" height="900" alt="image" src="https://github.com/user-attachments/assets/35e579c4-f0ba-49ef-9b7a-f30d1cbcaf91" />

<img width="1592" height="782" alt="image" src="https://github.com/user-attachments/assets/3d62a2a2-4151-43df-b210-21bc641be1e5" />

Now we remove Default security list 

<img width="1537" height="525" alt="image" src="https://github.com/user-attachments/assets/d80b60c9-be7b-43cf-9906-32a89e6f64b4" />

<img width="747" height="270" alt="image" src="https://github.com/user-attachments/assets/33288b8d-cff3-477e-8526-8af7033ca152" />

<img width="1581" height="498" alt="image" src="https://github.com/user-attachments/assets/b141cb66-42ae-4a61-8e3e-5813eb590f1a" />

### 6. Now we try to login in our putty application but we can't login due an error come over the login the screen as "Network Error : Connection time out" because here ingree ssh rule not available to communication.

<img width="831" height="532" alt="image" src="https://github.com/user-attachments/assets/5926738b-5e7a-4838-b46f-9a24b2645389" />


### 7. In this step we add Ingress rules in security list

<img width="1588" height="707" alt="image" src="https://github.com/user-attachments/assets/df3c58ab-3a5a-4aeb-ad9a-74896ea6a4c6" />

Here we can add a customize Source CIDR as our individual Public IP address and select IP Protocol as TCP for communication and Destination Port Range 22 to connection.

<img width="1905" height="908" alt="image" src="https://github.com/user-attachments/assets/b8ed90e9-ab77-4cd0-94e6-eef587bb0835" />

<img width="1542" height="757" alt="image" src="https://github.com/user-attachments/assets/edf4a117-4350-4104-96f0-52a751332482" />

### 8. After Adding ingress rules in security list we can again try to login into the putty application. This time we can successfully login into out server without facing any issue. due to we added ingress rules in our security list. 

<img width="818" height="515" alt="image" src="https://github.com/user-attachments/assets/54b3c95a-5ba7-42f5-8c29-ada771639fd3" />


### 9. Now we try to ping google.com and we see we are not able to ping google because we have only allow incoming traffic in our server. we have not give permission to outgoing traffic. so to add this we need to add egress rules in our security list.

<img width="809" height="512" alt="image" src="https://github.com/user-attachments/assets/0dc224c9-d3e0-4a63-a989-fe3a1c433b6e" />

To add Egress rules in security list go to security list and click on add egress rules.

<img width="1497" height="450" alt="image" src="https://github.com/user-attachments/assets/18068116-ef3c-4bd9-9a94-d7dd59c53da4" />

Added the Destination CIDR as "0.0.0.0/0" and IP Protocol as "ICMP" to allow all the port to ping.

<img width="1882" height="906" alt="image" src="https://github.com/user-attachments/assets/8addad98-bfab-48e8-a54f-1c9cfec37f8a" />


### 10. Now we again ping the google.com and this time its ping properly but here some connectivity packet loss found due to security list missing here.

<img width="1037" height="1132" alt="image" src="https://github.com/user-attachments/assets/5f2414cb-23db-4191-b78c-d67bdf3392c2" />

Now we again try to ping google.com and in this time its response properly and here no packet loss showing. 

<img width="1066" height="625" alt="image" src="https://github.com/user-attachments/assets/e5bbd94f-6a1c-41bc-8adf-f95b15068f0d" />


## server to server ping 

### Here we try to ping Bastion_server with Bastion_test_server but we are not able to ping. 

<img width="816" height="224" alt="image" src="https://github.com/user-attachments/assets/8041e38e-81da-419c-b04a-b773a3bb24f5" />

### We add here ingress and egress rule in our security list for ping.

### First we add ingress rule and here we add our source ip from bastion_server private ip 10.0.0.70/32 and select ip protocol as ICMP for ping.

<img width="1901" height="912" alt="image" src="https://github.com/user-attachments/assets/ba2bfc26-43c0-46b8-acb1-4d71da843324" />


### Now we add egress rules and here we add our destination ip from bastion_test_server private ip 10.0.0.54/32 and select ip protocol as ICMP for ping.

<img width="1916" height="920" alt="image" src="https://github.com/user-attachments/assets/b1377a74-f8ac-4b61-b79d-c8e960921520" />

### Now we try again to ping and this time we are successfully ping the bastion_server with bastion_test_server.

<img width="765" height="452" alt="image" src="https://github.com/user-attachments/assets/f680a098-a48d-4341-aead-f39694384345" />



