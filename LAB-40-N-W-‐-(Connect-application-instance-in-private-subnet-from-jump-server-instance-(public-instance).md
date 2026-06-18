# N/W - connect application instance in private subnet from jump server instance(public instance)

## Steps we Follow to connect app instance with jump server 

### 1. Create Application Instance in private Subnet

<img width="1915" height="706" alt="image" src="https://github.com/user-attachments/assets/02b41eba-c9af-47c5-9196-d74283d1a64e" />

Change Image 

<img width="1877" height="552" alt="image" src="https://github.com/user-attachments/assets/6c9bc894-dc38-4acb-8e5f-02d18d93a81e" />

Here we select Custom Hardened image shape for our Application instance 
 
<img width="1493" height="910" alt="image" src="https://github.com/user-attachments/assets/18641b0b-828e-424b-b30d-8ca5478dee09" />

In Networking we select Private subnet 

<img width="1900" height="841" alt="image" src="https://github.com/user-attachments/assets/67bdad79-6a0a-4f10-9ac0-e56593a0f362" />

<img width="1887" height="767" alt="image" src="https://github.com/user-attachments/assets/ea7338cf-d3bc-4a83-b89a-bcb730374d07" />

<img width="1896" height="842" alt="image" src="https://github.com/user-attachments/assets/33ff9a33-7854-4bdc-b953-e170b882a2b6" />

Application instance Created Successfully.
 
<img width="1612" height="492" alt="image" src="https://github.com/user-attachments/assets/4ba6502c-f019-4036-aef4-c42d951b1034" />

### 2. Console Level Setup for Connect

<img width="1917" height="636" alt="image" src="https://github.com/user-attachments/assets/8072c2be-55d6-4601-85af-09c751e5cd21" />

<img width="1912" height="712" alt="image" src="https://github.com/user-attachments/assets/d58a9e54-9de7-417f-9711-80ca2f0d9a77" />

We check the security list and configure the Public subnet and Pvt Subnet Security Rules for connectivity 

1. Add Rules in Public subnet

<img width="1590" height="790" alt="image" src="https://github.com/user-attachments/assets/0ab50331-cc32-4921-95e4-8211dd1bc85d" />

We add here Egress Rules for Traffic go out 

**CIDR Range 10.0.0.128/25 (IP CIDR OF PVT SUBNET)**

**Protocol - ICMP**

We add this because here we try to connect with pvt subnet and our traffic want to go out from the public subnet to pvt subnet.

<img width="1917" height="930" alt="image" src="https://github.com/user-attachments/assets/98cac678-9a11-4757-b7f4-67357aae9797" />

<img width="1487" height="570" alt="image" src="https://github.com/user-attachments/assets/42c2e0be-1680-4645-a4b3-575112761f77" />


 2. Add Rules in Private Subnet 

<img width="1590" height="802" alt="image" src="https://github.com/user-attachments/assets/edefcb08-5de8-41b3-8767-0dec6b792d58" />

**CIDR Rang 10.0.0.0/25 (Public Subnet)**

**Protocol - ICMP**
 
<img width="1896" height="912" alt="image" src="https://github.com/user-attachments/assets/ca597c1f-02fa-4166-80ba-4173083f3c41" />

**CIDR Rang 10.0.0.0/25 (Public Subnet)**

**Protocol - TCP**

**Destination Port - 22**

<img width="1912" height="912" alt="image" src="https://github.com/user-attachments/assets/e295f029-d8a6-4e72-b036-8ae659071a14" />

<img width="1547" height="772" alt="image" src="https://github.com/user-attachments/assets/3470eb6f-eb8c-46d6-b653-920861170d2b" />

After successfully  configure security rules We go to our next setup. 

### 3. Login in to Public subnet and try to ping Pvt Instance IP

```
ping 10.0.0.192
```

As we seen that ping command successfully work here and communication with public subnet.

<img width="742" height="548" alt="image" src="https://github.com/user-attachments/assets/99cabe92-9cb9-4dda-8286-75fda95892af" />

### 4. Update port

Now we Update port in our security list. 

To Update Port we first go to the public subnet and update the port 22 in egress rules.

1. **Public Subnet Egress Rules**

**Destination CIDR - 10.0.0.128/25 (Pvt subnet)**

**IP Protocol - TCP**

**Destination Port Range - 22**

<img width="1907" height="915" alt="image" src="https://github.com/user-attachments/assets/48c5ccf2-aa1e-4219-9d02-3bf876c02530" />
 
<img width="1487" height="625" alt="image" src="https://github.com/user-attachments/assets/ee0085e7-8815-4aab-b267-b48b7b6a58f2" />

Now we update Ingress Rules of Private subnet

2. Private Subnet Ingress Rules 

**CIDR Rang 10.0.0.0/25 (Public Subnet)**

**Protocol - TCP**

**Destination Port - 22**

<img width="1912" height="912" alt="image" src="https://github.com/user-attachments/assets/e295f029-d8a6-4e72-b036-8ae659071a14" />

<img width="1535" height="797" alt="image" src="https://github.com/user-attachments/assets/cb738d7e-eac5-4556-9c2d-cc59ed534aad" />

After Adding port in both Public and Private subnet. We Try to check port Connectivity by the telnet Command in Public Subnet

```
telnet 10.0.0.192 22
```

Port 22 connected Successfully 

<img width="511" height="130" alt="image" src="https://github.com/user-attachments/assets/b36ad4f4-460e-400f-acfe-62cec1831b6c" />

### 5. Prepare to login into the Private subnet via Public Subnet

1. Create Directory with Name of Keys

```
mkdir keys
```

Check the created Directory 

```
ls - lrth
```

Directory Name **keys** created 

<img width="444" height="110" alt="image" src="https://github.com/user-attachments/assets/d367d043-2695-4d6d-9be0-bdb6fe34159a" />

Now we go into directory key 

```
cd keys
```

<img width="355" height="53" alt="image" src="https://github.com/user-attachments/assets/c05a41cb-fe5e-4d19-88be-4e59c9612392" />

Next we create file in keys directory 

```
vi privkey.pem
```

Here we use original private key in .pem formate because server does not understand the .ppk formate.  

<img width="435" height="30" alt="image" src="https://github.com/user-attachments/assets/22133fcc-8744-4c61-9c77-099f61fe7c7b" />

Now we insert the our private Key here

To Enter the key press

```
ESC key + i Key
``` 

To Save the File Press

```
ESC key + : + wq + ! (esc:wq!)
```

For copy the Private key go to the folder in our local computer where we save the key and click on the .pem file and open it on Notepad and copy the enter key and insert it into the vi editor.  

Important Note :-  When we paste the key into the vi editor that time remove all the extra space from the editor because if we leave any extra space so our key not working when we try to login. 

<img width="1496" height="725" alt="image" src="https://github.com/user-attachments/assets/47481fc2-2b1d-4d57-b188-85bb6e770640" />

<img width="1027" height="748" alt="image" src="https://github.com/user-attachments/assets/e031d1e8-9337-44b0-8f38-80c8b362b25c" />

<img width="772" height="586" alt="image" src="https://github.com/user-attachments/assets/e715c213-9633-45d1-9fa6-0df7ba3412e6" />

we save the key and exit from the vi editor.

 Now Check key and its permission 

```
ls - lrth
```

<img width="474" height="65" alt="image" src="https://github.com/user-attachments/assets/30f618cb-0ae0-4887-931a-85cd0681787e" />

Now we have to change the permission of the Private key and give permission only to the owner

```
chmod 600 privkey.pem
```

```
ls - lrth
```

<img width="506" height="107" alt="image" src="https://github.com/user-attachments/assets/eda8956f-7aac-406c-83f7-0883870f39dd" />

Here we check the our present working directory 

```
pwd
```
<img width="278" height="53" alt="image" src="https://github.com/user-attachments/assets/53f00b7c-e444-408d-ad20-7e283ceb555f" />

### 6. Login in Private Subnet

```
ssh -i /root/keys/privkey.pem opc@10.0.0.192
```

Type Yes

Now we successfully login into the Applicaiton server by pvt subnet

<img width="627" height="19" alt="image" src="https://github.com/user-attachments/assets/b8c5c45e-22c8-4d60-b05c-3293dde05996" />

<img width="645" height="76" alt="image" src="https://github.com/user-attachments/assets/cf8ac8a7-c030-480f-9c74-a6f7bcf31b45" />

<img width="356" height="50" alt="image" src="https://github.com/user-attachments/assets/521f3c52-333c-47eb-8292-64e2689f95b0" />

