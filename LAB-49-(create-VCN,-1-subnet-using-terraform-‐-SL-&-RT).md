# OCI Networking Design Question

You are tasked with designing the networking for a new Spoke VCN in Oracle Cloud Infrastructure (OCI).

**Background**

The Network Team has allocated 10.0.0.0/16 exclusively for all OCI networking.

This allocation represents the maximum address space available for OCI.

Not all of this space should be consumed by a single Spoke VCN, as additional Spoke VCNs will be required in the future.

**Existing Allocation**

Hub VCN: 10.0.0.0/24 (CIDR reserved)

## **Requirements**

### 1. Spoke VCN

* Create a Spoke VCN with sufficient IP address space to support approximately 256 IP addresses.

* Ensure the Spoke VCN CIDR does not overlap with the Hub VCN (10.0.0.0/24) or any future Spoke VCNs.

### 2. Subnets within the Spoke VCN

* **Application Private Subnet:**

> Must support **60 instances**.

> Allocate a CIDR block that provides adequate usable IP addresses.

* **Future Subnet 1:**

> Reserve IP address space for a subnet capable of supporting **30 IP addresses**.

> CIDR block should be allocated now to prevent future IP conflicts and redesign.

* **Future Subnet 2:**

> Reserve IP address space for a subnet capable of supporting **20 IP addresses**.

> CIDR block should be allocated now to ensure scalability and avoid overlap in future deployments.

### 3.Route Tables

* Create the required route tables for the Spoke VCN.

* Do not add any route rules at this stage.

**Constraints**

* The Spoke VCN CIDR must not overlap with the existing Hub VCN **(10.0.0.0/24)**.

* The design must leave sufficient address space within the reserved **10.0.0.0/16** range for additional **Spoke VCNs** in the future.

* No CIDR overlap should occur anywhere in the design.


## 📐 OCI Spoke VCN Subnetting Plan

### 1. Spoke VCN CIDR

CIDR Block: 10.0.1.0/24

* Rationale:

> Provides 256 IP addresses (usable ~251 after OCI reservations).

> Avoids overlap with Hub VCN (10.0.0.0/24).

> Leaves sufficient space in the overall 10.0.0.0/16 range for future Spoke VCNs.

### 2. Subnet Allocation within Spoke VCN

<img width="898" height="358" alt="image" src="https://github.com/user-attachments/assets/2e82f51a-5925-41ba-b1c0-6c922d0bb0a9" />


<img width="1024" height="1536" alt="Copilot_20260721_210834" src="https://github.com/user-attachments/assets/5e8c6540-347a-457b-a7cc-07a16919d097" />



### Step 1 Create VCN from oci console 


<img width="1907" height="872" alt="image" src="https://github.com/user-attachments/assets/11351300-79ba-4a84-a2ae-d384a5990320" />


### Step 2 Open Code editor and  Create VCN template Folder 

<img width="1847" height="247" alt="image" src="https://github.com/user-attachments/assets/ef1931a9-51fa-4e3d-a6b4-31e41544a0a3" />

### Step 3 Create asus_app.tf file inside vcn template folder


### Step 4. Create main.tf file inside vc template folder


### Step 5. Create provider.tf file inside vcn template folder



