# Create HUB VCN manually

## Steps to Create VCN Manually 

## Step 1 Create VCN

### 1. Go to the Network and click on the Virtual Cloud Networks than click on Create VCN

Before Clcik on Create VCN select the correct comparment Hub_network_compartment.

<img width="1354" height="532" alt="image" src="https://github.com/user-attachments/assets/d54ff294-71e6-4f2e-bae1-d7d12d2e93e1" />


### 2. Fill the Details as 

* VCN Name : hub_manual_vcn

* Create in Comparment : Hub_Network_Compartment

* IPv4 CIDR Block : 10.0.0.0/24

* Click on Crete VCN

<img width="1333" height="551" alt="image" src="https://github.com/user-attachments/assets/72f9184f-7cb3-47ea-8e8b-9d7c7da94f1d" />

After Create VCN we go inside the Newly Created vcn **hub_manual_vcn** and click on gateway. Here we create gatway for the vcn.

## Step 2. Create Gateway 

Here we click on Gateway and next we go to Internet Gateways and click on Create Internet Gateway.

<img width="1333" height="450" alt="image" src="https://github.com/user-attachments/assets/13e021e9-ce58-4dc5-b6fc-ce4c1512dd16" />

Inside Create Internet Gateway 

* Name: hub_manual_vcn_ig

* Create in compartment: Hub_Network_Compartment

* Click Create Internet Gateway

<img width="1352" height="455" alt="image" src="https://github.com/user-attachments/assets/8ee4e9e7-138f-4283-ad89-a1efe8f45287" />

## Step 3. Create Custom Route Tables

Here we create our custom route table for control traffic as per our term of traffic control.

 
<img width="1360" height="532" alt="image" src="https://github.com/user-attachments/assets/ea55c318-c81a-40aa-aeec-532a3bdded04" />

<img width="1897" height="902" alt="image" src="https://github.com/user-attachments/assets/dc787404-d4ad-41e2-b723-98e6ce88502b" />

<img width="1575" height="698" alt="image" src="https://github.com/user-attachments/assets/3ebdb0e4-4e55-4244-872f-38bda720a3e6" />

Click on new created route table and inside the route table click on route rules and click on add route rules

<img width="1582" height="717" alt="image" src="https://github.com/user-attachments/assets/ac03517a-d9ac-4532-a12f-92866306b892" />

Inside route Rules Add  the following rules:

• Target Type: Internet Gateway

• Destination CIDR: 0.0.0.0/0

• Target internet gateway : hub_manual_vcn_ig

<img width="1893" height="895" alt="image" src="https://github.com/user-attachments/assets/330fba34-f58c-4717-b5f8-07dee3d512a1" />

<img width="1587" height="752" alt="image" src="https://github.com/user-attachments/assets/98ca0d61-0909-45a2-80c2-8f1b4a667bac" />


## 4. Create Security List

Go to Security and click on Create security list

<img width="1537" height="731" alt="image" src="https://github.com/user-attachments/assets/382540b0-da48-41de-af30-4dafddcb0ddf" />

<img width="1893" height="897" alt="image" src="https://github.com/user-attachments/assets/ff3f0436-8931-47ed-8b1a-6d20064ddb8b" />


<img width="1567" height="740" alt="image" src="https://github.com/user-attachments/assets/4eb5a439-4cff-466a-ad37-7b926c5aa0f4" />





