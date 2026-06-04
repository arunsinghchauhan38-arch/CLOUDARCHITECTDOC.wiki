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

Here we create our custome route table for control traffice as per our term of traffic control.

 
<img width="1360" height="532" alt="image" src="https://github.com/user-attachments/assets/ea55c318-c81a-40aa-aeec-532a3bdded04" />









