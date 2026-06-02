# Custom Route Table

## Steps to Create Route Table 

### 1. Navigate to Network and click on Virtual Cloud Network and after click on Hub Network

<img width="1910" height="626" alt="image" src="https://github.com/user-attachments/assets/06012bb8-bb83-4154-9592-58a4da783325" />

### 2. Go to  Routing option  and click on Create Route Table

<img width="1586" height="795" alt="image" src="https://github.com/user-attachments/assets/3046258f-8dc2-4303-a0ab-c9ee63153e5e" />

### 3. Now give the name of route table and select the compartment Hub_Network_Compartment and add tag and click on create.

<img width="1893" height="913" alt="image" src="https://github.com/user-attachments/assets/9f33abd3-f948-4749-86c0-ea7e2bc10062" />

### 4. Go to newly created route table and click on it and here we add route rules

<img width="1586" height="830" alt="image" src="https://github.com/user-attachments/assets/56f853c6-e30e-4d3d-9296-48309c20d779" />

<img width="1582" height="752" alt="image" src="https://github.com/user-attachments/assets/a70538ee-a42e-4491-9a2b-c580876d402a" />

### 5. In Add Route rules 

* Target type : Internet Gateway, 

* Destination CIDR Block : 0.0.0.0/0,

* Target Internet Gateway Compartment : Hub_Network_Compartment

* Target Internet Gateway :  Hub_IG

<img width="1897" height="902" alt="image" src="https://github.com/user-attachments/assets/6b719735-af0f-4129-9093-4abdbd300176" />

<img width="1586" height="717" alt="image" src="https://github.com/user-attachments/assets/d605687e-a9b6-4bae-b69a-4e5694c734ab" />

### 6. Now, we navigate to subnet and click on Public subnet-HUB_NETWORK and here we click on action button and then click on Edit here we update new route table instead of default route table.  

<img width="1563" height="800" alt="image" src="https://github.com/user-attachments/assets/9679fcb9-feb4-4f88-a938-951a0c041946" />

<img width="1592" height="905" alt="image" src="https://github.com/user-attachments/assets/6ea9334d-9458-4e25-80d8-91fa6634da24" />

<img width="1517" height="912" alt="image" src="https://github.com/user-attachments/assets/d23f5ba0-423f-4194-84f0-15cbbab9a37d" />

<img width="1503" height="911" alt="image" src="https://github.com/user-attachments/assets/a0a166f2-2bd7-4028-8d76-34845ec13097" />

Now our new Customized route table attached with our subnet successfully.

<img width="1596" height="871" alt="image" src="https://github.com/user-attachments/assets/5fbbe08c-059c-44f9-9892-0810a83a7782" />


## 📊 Why This Matters

**Default Route Table:** Usually has basic routes (like local VCN traffic).

**Custom Route Table:** Lets you control traffic flow, e.g. sending private subnet traffic through a NAT Gateway for outbound internet access, or through a Service Gateway for OCI services.
 


