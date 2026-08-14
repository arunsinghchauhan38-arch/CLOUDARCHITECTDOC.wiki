# Dynamic Routing Gateway (DRG)

A Dynamic Routing Gateway (DRG) is a virtual router within Oracle Cloud Infrastructure (OCI) that establishes a centralized connectivity hub for Virtual Cloud Networks (VCNs), on-premises networks, and alternative supported network environments.

In a Hub-and-Spoke topology, the DRG serves as the core transit point that efficiently manages traffic flow between a central Hub VCN and multiple Spoke VCNs.

Routing within this framework is governed by a dual-table mechanism: DRG Route Tables dictate traffic forwarding behavior across attachments, while VCN Route Tables determine the specific conditions under which traffic is directed to the DRG.

**Key Benefits**

* **Centralized Connectivity:** Streamlines network topology by consolidating access points.

* **Secure Private Communication:** Ensures secure, isolated traffic exchange between all interconnected networks.

* **Scalable Architecture:** Facilitates seamless expansion using a robust Hub-and-Spoke framework.

## Steps to Configuration connection between Hub Public instanc and Spoke Private Instance 

### Step 1. Create a Dynamic Routing Gateway (DRG)

Navigate to:

OCI Console → Networking → Dynamic Routing Gateways → Create DRG

Create the DRG.

<img width="1356" height="577" alt="image" src="https://github.com/user-attachments/assets/af822dee-08de-4b1a-8e9e-455e0abf6ff8" />

<img width="1368" height="500" alt="image" src="https://github.com/user-attachments/assets/50d8e0fd-a1ef-4d8f-8c8c-985d79a69ad5" />

<img width="1321" height="491" alt="image" src="https://github.com/user-attachments/assets/b0bba028-b85a-4fd3-8ae9-5196fcf0af30" />

### Step 2. Attach the Hub VCN to the DRG

Navigate to:

**Hub VCN → Resources → Gateway → DRG Attachments → Create DRG Attachment**

Select the DRG and create the attachment.

<img width="1354" height="500" alt="image" src="https://github.com/user-attachments/assets/9bad7ac7-e35a-479a-876a-854115f4654c" />

<img width="1347" height="428" alt="image" src="https://github.com/user-attachments/assets/db880eb1-7c9a-4983-93cf-c971b7f4188d" />

### Step 3. Attach the Spoke VCN to the DRG

Navigate to:

**ASUS VCN → Resources → Gateway → DRG Attachments → Create DRG Attachment**

Select the DRG and create the attachment.

<img width="1348" height="493" alt="image" src="https://github.com/user-attachments/assets/4686022d-a77d-48b3-ba00-925ce2ac795b" />

<img width="1249" height="207" alt="image" src="https://github.com/user-attachments/assets/bd59ea61-bc5d-40d6-9f0f-e445c817542e" />


### Step 4 Verify Hub and Spoke Connectivity Using Network Visualizer

<img width="939" height="508" alt="image" src="https://github.com/user-attachments/assets/1d580e24-e938-406e-8d8e-cdf2dcd22616" />


### Step 5 