# Troubleshoot -Connection issue ( Recreate Security list, Gateway, Route)

## Troubleshoot Recreate Security list (Firewall) 

### Step 1. Go to Networking - Virtual cloud networks - 

<img width="1354" height="589" alt="image" src="https://github.com/user-attachments/assets/8c968f9e-619e-4324-a397-66265592780f" />

### Step 2. Now Select Hub_Network_Compartment becuase our Virtual Network we create in Network compartment. 

<img width="1365" height="462" alt="image" src="https://github.com/user-attachments/assets/ad16ca85-72e9-4b9a-b9f6-af52fb012088" />

### Step 3. Now Click on Subnets after this click on Public subnet-HUB_NETWORK becuase our instance connected with the public network.

<img width="1351" height="521" alt="image" src="https://github.com/user-attachments/assets/890f4caa-d5ec-4a50-85e8-e535cd445c8c" />

<img width="1300" height="510" alt="image" src="https://github.com/user-attachments/assets/7c4fdf04-6a14-4d62-a849-24b7a5d127c6" />

<img width="1350" height="487" alt="image" src="https://github.com/user-attachments/assets/4f20669c-b8a5-479b-9a22-9031ec7a8c1e" />

### Step 4. Click on Default Security List for HUB_NETWORK and after this click on security rules

<img width="1347" height="536" alt="image" src="https://github.com/user-attachments/assets/e9fa0b63-52fc-48dd-aa07-d70f67dd6868" />

<img width="1530" height="507" alt="image" src="https://github.com/user-attachments/assets/50d5d9da-0340-4bff-98d3-cf2c0f0562e0" />

Inside the Default Security List for HUB_NETWORK we found 2 important rules for instance connectivity.

### **Egress Rule & Ingress Rule**

**🔹 Ingress Rules (Inbound Traffic)**

**Purpose:** Control traffic coming into your subnet or instance.

**Example:** Allow SSH (port 22) from your office IP.

**Key Fields:**

**Source:** Defines where the traffic originates (CIDR block, IP, or NSG).

**Protocol & Port:** e.g., TCP, UDP, ICMP, with specific port ranges.

**Action:** Always "Allow" (OCI doesn’t support explicit deny in security lists).

👉 Ingress rules protect your resources by restricting who can connect to them.

**🔹 Egress Rules (Outbound Traffic)**

Purpose: Control traffic going out from your subnet or instance.

Example: Allow all outbound traffic to the internet (0.0.0.0/0).

**Key Fields:**

**Destination:** Defines where the traffic is allowed to go (CIDR block, IP, or NSG).

**Protocol & Port:** Same as ingress, you can restrict by protocol/port.

**Action:** Always "Allow."

👉 Egress rules prevent instances from sending traffic to unwanted destinations.

To connect or login into putty highlighted rules compulsory.
 
<img width="1532" height="592" alt="image" src="https://github.com/user-attachments/assets/6dc06831-be1a-4357-a34d-212eb464ae6a" />

In the highlighted area We can see ""TCP traffic for ports: 22 SSH Remote Login Protocol"" these rules allow us to login into the putty or server. 

We login into the server successfully. 

<img width="817" height="526" alt="image" src="https://github.com/user-attachments/assets/c3ee8f05-2614-415b-ab75-1a7332cbfcf6" />

### Step 5. Now we check when we remove these rules and check what happened next .

<img width="742" height="280" alt="image" src="https://github.com/user-attachments/assets/e5219b58-ed7b-446e-9bbe-fc90f40c196c" />

### Step 6. After remove the rule we show we are not able to login and get an error.
 
<img width="822" height="520" alt="image" src="https://github.com/user-attachments/assets/60b1a571-82f7-4bf8-9941-20202e2ac4e3" />

Step 7. In this step we recreate the rule Ingrees rule.

<img width="1497" height="441" alt="image" src="https://github.com/user-attachments/assets/a5a1b61f-789b-4a21-84d6-d4dc2eae2656" />

<img width="1917" height="909" alt="image" src="https://github.com/user-attachments/assets/cc16c638-737c-4ab8-8b6d-0935dadc7bb6" />

### Step 8. After adding the rules we try to login again into the putty and we show that we are now able to login into the putty successfully without any error.

<img width="827" height="515" alt="image" src="https://github.com/user-attachments/assets/e661838d-f64b-4edb-a7e9-a414c6d6f78f" />

## Troubleshooting Route & Gateway

### Step 1. Inside public subnet-HUB_NETWORK we will see the route table-  default route table for HUB_NETWORK  click on this.

<img width="1612" height="932" alt="image" src="https://github.com/user-attachments/assets/eae36679-cb0e-43d7-bab6-262a6ea70683" />

This Highlighted Internet Gateway rule able to us connect with the server. if we remove this rule so we can't login into the server.

<img width="1612" height="652" alt="image" src="https://github.com/user-attachments/assets/e95f652f-2895-4857-9a4e-24d209231de3" />

<img width="1592" height="636" alt="image" src="https://github.com/user-attachments/assets/48cbf3bf-cc9e-4670-b221-61d1047663b8" />

After removing this rule we try to login into putty, but we can't login and getting a error.

<img width="817" height="512" alt="image" src="https://github.com/user-attachments/assets/5c101fb2-5434-4c67-97bc-838af8890b02" />


### Step 2. Go to HUB_NETWORK  and click on Gateway after we terminate the internet gateway and try to login into the putty application.

<img width="1610" height="922" alt="image" src="https://github.com/user-attachments/assets/a9ca0f6e-000a-4a77-8d43-b81b0bbea105" />

<img width="1561" height="635" alt="image" src="https://github.com/user-attachments/assets/109be726-e39a-4161-b5ee-8635239b943c" />

<img width="1547" height="422" alt="image" src="https://github.com/user-attachments/assets/419916a4-e51b-4ba3-a31e-bed3d566cc55" />

After removing this internet gateway rule we try to login into putty, but we can't login and getting a error.

<img width="817" height="512" alt="image" src="https://github.com/user-attachments/assets/5c101fb2-5434-4c67-97bc-838af8890b02" />

### Step 3 Now recreate route 

<img width="1592" height="690" alt="image" src="https://github.com/user-attachments/assets/57d2b48f-d655-43e7-aa2a-69c11c239b41" />
 
 
<img width="1425" height="697" alt="image" src="https://github.com/user-attachments/assets/c209629c-bc67-429f-b1f2-cf39ea384c5b" />

<img width="1625" height="582" alt="image" src="https://github.com/user-attachments/assets/07210524-30bf-4830-baf7-0db6a8f37575" />

We see that here is not gateway found. so we can't create a rout without a gateway so now first we create gateway and after this we create rout.

### Step 4. Create Internet Gateway 

<img width="1553" height="471" alt="image" src="https://github.com/user-attachments/assets/76f95457-430d-4e15-b8f4-c43a126baed7" />

<img width="1882" height="927" alt="image" src="https://github.com/user-attachments/assets/ff70263b-35af-4b46-9cf3-91f1af4f40e5" />

<img width="1547" height="407" alt="image" src="https://github.com/user-attachments/assets/7ebbc12e-0303-4908-b118-7543d85f62c2" />

### Step 5. Now we create Route

<img width="1632" height="722" alt="image" src="https://github.com/user-attachments/assets/43d5ee40-ca06-4370-b7f7-e4169cf58c66" />

<img width="1620" height="667" alt="image" src="https://github.com/user-attachments/assets/5f3bd72b-4523-457e-9ac7-7120aa4fc9b6" />

<img width="1892" height="929" alt="image" src="https://github.com/user-attachments/assets/d9f4c800-8b22-4579-af60-96573bb0ef61" />

<img width="1602" height="667" alt="image" src="https://github.com/user-attachments/assets/87e57ddb-a759-4e9f-99f3-f66d04736440" />

### Step 6. now we again try to login in putty and we see that now we can login successfully into the putty.

<img width="820" height="513" alt="image" src="https://github.com/user-attachments/assets/f8b3f584-6909-4e75-b6ae-b7626bc3d572" />




