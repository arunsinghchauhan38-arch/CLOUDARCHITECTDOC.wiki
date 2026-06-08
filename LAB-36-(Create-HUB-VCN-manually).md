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

### Now we add security rules 

1. First we add Ingress Rules, to add ingress rules click on add ingress rules

<img width="1567" height="740" alt="image" src="https://github.com/user-attachments/assets/4eb5a439-4cff-466a-ad37-7b926c5aa0f4" />

<img width="1900" height="899" alt="image" src="https://github.com/user-attachments/assets/76f87450-4e32-48d6-9934-69fd1c854a6f" />

<img width="1353" height="491" alt="image" src="https://github.com/user-attachments/assets/f50db7f8-00e8-428c-8dae-c07c79084ec8" />


2. Now we add egress rules

<img width="1510" height="443" alt="image" src="https://github.com/user-attachments/assets/53c93586-b380-4d1b-b44d-394a0dbe8b8b" />

Here we allow all traffic 0.0.0.0/0

<img width="1898" height="912" alt="image" src="https://github.com/user-attachments/assets/21e582c6-622c-4582-adcb-2cce37fb937b" />

<img width="1516" height="467" alt="image" src="https://github.com/user-attachments/assets/b988c55f-3d68-4d81-a9d2-f92bbc8dc34a" />

## 5. Create Subnet

<img width="1581" height="728" alt="image" src="https://github.com/user-attachments/assets/f9a6654c-093f-4f36-b889-d65c24019099" />

### 1. hub public subnet

* Name :- hub_manual_vcn_public_subnet

* Create in compartment : Hub_Network_Compartment

* Subnet type : Regional 

* IPv4 CIDR Block : 10.0.0.0/25

* IPv6 Prefixes : route table - hub_manual_vcn_pubsubnet_rt

* Subnet Access : Public subnet

* Security Lists : hub_manual_vcn_sl

<img width="1882" height="661" alt="image" src="https://github.com/user-attachments/assets/e03ebbf6-f078-4d35-a975-613fe585f52b" />

<img width="1885" height="708" alt="image" src="https://github.com/user-attachments/assets/4c1d4be3-f274-460c-ad54-b5ededd57553" />

<img width="1893" height="793" alt="image" src="https://github.com/user-attachments/assets/cc5e6df1-2f5a-4ea8-b621-9596e0dbbe1b" />


### 2. hub private subnet

* Name :- hub_manual_vcn_private_subnet

* Create in compartment : Hub_Network_Compartment

* Subnet type : Regional 

* IPv4 CIDR Block : 10.0.0.128/25

* IPv6 Prefixes : route table - hub_manual_vcn_pubsubnet_rt

* Subnet Access : Private subnet

* Security Lists : hub_manual_vcn_sl

<img width="1901" height="671" alt="image" src="https://github.com/user-attachments/assets/2e8db9ab-e8f2-400a-9126-c01d8ad536a9" />

<img width="1902" height="711" alt="image" src="https://github.com/user-attachments/assets/0f110ba1-d2ab-4bb6-ab4a-64c681ced231" />

<img width="1887" height="801" alt="image" src="https://github.com/user-attachments/assets/04ad7bf4-5635-4bed-8a7f-c0e9a4265c67" />

<img width="1570" height="795" alt="image" src="https://github.com/user-attachments/assets/b33f29d2-fe27-4177-a7c8-c0cd5e258878" />

Both Subnet successfully created and configured. 

we already assign custom route table and also assign custom security list with subnets in previous steps. 

## 6.now we create a new instance with using our "hub_manual_vcn".

<img width="1682" height="951" alt="image" src="https://github.com/user-attachments/assets/c74177b6-f683-49d9-87fe-7c9193bdc9cd" />

## 7. Login into the putty application

As we see, we login into the server successfully 

<img width="818" height="511" alt="image" src="https://github.com/user-attachments/assets/c50acdff-8d23-4030-8e01-bee9e6be644f" />


## 8. Now we check connectivity of ip using ping command

```
ping 129.213.132.138
```
```
ping google.com
```

<img width="802" height="380" alt="image" src="https://github.com/user-attachments/assets/dac9fc06-c51c-42b0-b4d4-05fd1aed0783" />
  
<img width="853" height="581" alt="image" src="https://github.com/user-attachments/assets/35ad4471-e3ef-4dc3-ab20-fc5784a3a4b6" />

