# 🔐 Dynamic Routing Gateway (DRG) Setup


## 1. Overview

* A Dynamic Routing Gateway (DRG) is a virtual router in Oracle Cloud Infrastructure (OCI).

* It acts as a centralized connectivity hub for:

> Virtual Cloud Networks (VCNs)

> On‑premises networks

> Other supported network environments

**Hub‑and‑Spoke Topology**

* **Hub VCN** = central transit point.

* **Spoke VCNs** = connected networks.

* **Routing Control:**

> **DRG Route Tables** → govern traffic forwarding across attachments.

> **VCN Route Tables** → determine when traffic is directed to the DRG.

**Key Benefits**

* **Centralized Connectivity** → simplifies topology.

* **Secure Private Communication** → isolated traffic exchange.

* **Scalable Architecture** → supports seamless expansion.


## 2. Configuration Steps: Hub Public Instance ↔ Spoke Private Instance 

### Step 1. Create a Dynamic Routing Gateway (DRG)

Console Path: Networking → Dynamic Routing Gateways → Create DRG

Action: Create and name the DRG.

<img width="1356" height="577" alt="image" src="https://github.com/user-attachments/assets/af822dee-08de-4b1a-8e9e-455e0abf6ff8" />

<img width="1368" height="500" alt="image" src="https://github.com/user-attachments/assets/50d8e0fd-a1ef-4d8f-8c8c-985d79a69ad5" />

<img width="1321" height="491" alt="image" src="https://github.com/user-attachments/assets/b0bba028-b85a-4fd3-8ae9-5196fcf0af30" />

### Step 2. Attach Hub VCN

Path: Hub VCN → Resources → Gateway → DRG Attachments → Create DRG Attachment

Action: Select DRG → Create attachment.

<img width="1354" height="500" alt="image" src="https://github.com/user-attachments/assets/9bad7ac7-e35a-479a-876a-854115f4654c" />

<img width="1347" height="428" alt="image" src="https://github.com/user-attachments/assets/db880eb1-7c9a-4983-93cf-c971b7f4188d" />

### Step 3. Attach Spoke VCN

* Path: Spoke VCN → Resources → Gateway → DRG Attachments → Create DRG Attachment

* Action: Select DRG → Create attachment.

<img width="1348" height="493" alt="image" src="https://github.com/user-attachments/assets/4686022d-a77d-48b3-ba00-925ce2ac795b" />

<img width="1249" height="207" alt="image" src="https://github.com/user-attachments/assets/bd59ea61-bc5d-40d6-9f0f-e445c817542e" />


### Step 4. Verify Connectivity

Use Network Visualizer to confirm Hub ↔ Spoke connectivity.

<img width="939" height="508" alt="image" src="https://github.com/user-attachments/assets/1d580e24-e938-406e-8d8e-cdf2dcd22616" />


### Step 5. Add Route Rules

**a) Hub Public Subnet**

```
Target Type: Dynamic Routing Gateway
Destination Type: CIDR Block
Destination CIDR: 10.0.1.0/26 (Spoke App Private Subnet)
Target DRG Compartment: Hub_Network_Compartment
Target DRG: hub_drg
```

<img width="1898" height="870" alt="image" src="https://github.com/user-attachments/assets/8bf9fabe-d6a5-43f6-927d-81bf78b08f00" />

<img width="1615" height="722" alt="image" src="https://github.com/user-attachments/assets/f18aa863-6a45-400b-b70e-e2692f2821bc" />

**b) Spoke Private Subnet**

```
Target Type: Dynamic Routing Gateway
Destination Type: CIDR Block
Destination CIDR: 10.0.0.0/25 (Hub Public Subnet)
Target DRG Compartment: Hub_Network_Compartment
Target DRG: hub_drg
```
<img width="1892" height="870" alt="image" src="https://github.com/user-attachments/assets/98f5b480-b4ef-4d69-ab6b-9ffef2d5e137" />

<img width="1621" height="596" alt="image" src="https://github.com/user-attachments/assets/22787e4a-60ef-4462-808f-cf3b081f2731" />


### Step 6. Configure Security Rules

**a) Hub VCN Public Subnet (Egress Rule)**

```
Protocol: ICMP
Destination CIDR: 10.0.1.0/26 (Spoke App Private Subnet)
```

<img width="1501" height="783" alt="image" src="https://github.com/user-attachments/assets/d94e9828-5e2e-4521-a44b-414760a46262" />


**b) Spoke VCN Private Subnet (Ingress Rule)**

```
Protocol: ICMP
Destination CIDR: 10.0.0.0/25 (Hub Public Subnet)
```

<img width="1497" height="790" alt="image" src="https://github.com/user-attachments/assets/22143922-e276-4b51-bb65-d6fad33077ce" />

<img width="1562" height="372" alt="image" src="https://github.com/user-attachments/assets/3730db02-c9be-47a7-ac0f-4f3d8ac27861" />


### Step 7. Validate Hub-to-Spoke Connectivity

Login into the hub instance  

Ping Test (ICMP)

From the Hub public instance, run:


```
ping 10.0.1.51 <Spoke Private Instance IP>
```

Hub and spoke connectivity paired successfully and its work well.

<img width="832" height="529" alt="image" src="https://github.com/user-attachments/assets/51886118-9a06-45f7-b20c-1332e4dbea3d" />


### Step 8. Update Port 

Now we Update port in our security list.

To Update Port we first go to the public subnet and update the port 22 in egress rules.

Public Subnet Egress Rules

Destination CIDR - 10.0.1.0/26 (asus Pvt subnet)

IP Protocol - TCP

Destination Port Range - 22

<img width="1506" height="643" alt="image" src="https://github.com/user-attachments/assets/018322fc-f9e7-4c89-9fab-4ef8ff3d30ad" />


Now we update Ingress Rules of ASUS Private subnet

Private Subnet Ingress Rules

CIDR Rang 10.0.0.0/25 (HUB Public Subnet)

Protocol - TCP

Destination Port - 22


<img width="1556" height="477" alt="image" src="https://github.com/user-attachments/assets/1f4a9b8d-50d6-420a-8afc-2643da114652" />


After Adding port in both Hub Public and Asus Private subnet. We Try to check port Connectivity by the telnet Command in hub Public Subnet.

```
telnet 10.0.1.51 22
```

Port 22 connected Successfully

<img width="805" height="163" alt="image" src="https://github.com/user-attachments/assets/6e782ef9-2184-47a1-b912-ce5e0af28a7f" />



## 3. 🔐 SSH Connectivity & Custom Image Validation

### 1. Add SSH Public Key During Instance Creation

* While creating the private instance, add the required SSH public key under the SSH Keys section.

* Verify that the instance is provisioned with the correct public key.


### 2. Configure SSH Key on Bastion Server


1. Create a Directory and Store the SSH Private Key :

```
mkdir keys
```
<img width="801" height="23" alt="image" src="https://github.com/user-attachments/assets/8727a2d2-c4b5-4b2a-922c-d3c2e0c9541b" />

Check the created Directory

```
ls -lrth
```

Directory Name keys created

<img width="802" height="77" alt="image" src="https://github.com/user-attachments/assets/233bb8de-6859-416d-8adb-96cb9ff5fb8b" />

2. Now we go into directory key

```
cd keys
```

<img width="1817" height="57" alt="image" src="https://github.com/user-attachments/assets/ad082fac-3d65-4b27-8422-6e195197ab51" />

4. Next we create file in keys directory

```
vi privkey.pem
```

5. Now we insert the our private Key here

To Enter the key press

```
ESC key + i Key
```

To Save the File Press

```
ESC key + : + wq + ! (esc:wq!)
```

<img width="772" height="586" alt="image" src="https://github.com/user-attachments/assets/e16590b8-d92f-4e21-93f2-8ed923915f6f" />

we save the key and exit from the vi editor.

Now Check key and its permission

```
ls -lrth
```

<img width="808" height="78" alt="image" src="https://github.com/user-attachments/assets/c2935d62-c860-4e13-9164-4f51a618555d" />

6. Now we have to change the permission of the Private key and give permission only to the owner

```
chmod 600 privkey.pem
```

```
ls -lrth
```

<img width="806" height="101" alt="image" src="https://github.com/user-attachments/assets/0120009c-a253-4b62-9d60-7e9e51efe4ba" />

7. Login in Asus spoke Private Subnet

```
ssh -i /home/opc/keys/privkey.pem opc@10.0.1.51
```

Type Yes

Now we successfully login into the asus spoke Application server by hub pvt subnet.

<img width="1704" height="196" alt="image" src="https://github.com/user-attachments/assets/82ecb236-2747-4c4a-a455-8205b4dfa454" />

8. Validate the Custom Image Software


After launching a new instance using the Custom Image, log in to the system and verify that all required software packages and configurations are correctly applied.

To verify installation

```
yum list installed unzip curl httpd telnet
```


<img width="1898" height="180" alt="image" src="https://github.com/user-attachments/assets/3ff688b0-f305-4cf6-9dae-2d6834aaefda" />
