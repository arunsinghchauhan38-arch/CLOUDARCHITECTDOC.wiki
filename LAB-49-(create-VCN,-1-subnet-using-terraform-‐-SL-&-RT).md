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


<img width="1887" height="867" alt="image" src="https://github.com/user-attachments/assets/a4e9b533-984e-4eb7-933d-a80e3d73c887" />


### Step 2 Open Code editor and  Create the project directory named vcn_codes

<img width="446" height="37" alt="image" src="https://github.com/user-attachments/assets/d0424413-803a-402e-9f84-78c493de2410" />


### Step 3 Create folder terraform_network_template inside vcn_codes directory

Create and configure the following files inside the folder:

```
terraform_network_template/
├── vcn.tf
├── variable.tf
└── priv.pem
```

vcn.tf – Configure the OCI Virtual Cloud Network (VCN) resource by replacing all hardcoded values with input variables.

```
resource "oci_core_vcn" "generated_oci_core_vcn" {
        cidr_blocks     = [var.vcn_cidr]
        compartment_id  = var.compartment_ocid
        display_name    = var.vcn_name
        dns_label       = var.dns_label
        is_ipv6enabled  = var.is_ipv6enabled
}
```

**variables.tf – Declare all necessary input variables for the VCN module configuration.**

```
variable "compartment_ocid" {
  description = "OCI Compartment OCID"
  type        = string
}

variable "vcn_name" {
  description = "VCN Display Name"
  type        = string
}

variable "vcn_cidr" {
  description = "VCN CIDR Block"
  type        = string
}

variable "is_ipv6enabled" {
  description = "Enable IPv6"
  type        = bool
}

variable "dns_label" {
  description = "VCN DNS Label"
  type        = string
}
```

**priv.pem** – Store the OCI API private key used for authentication.

### Step 4. Create the Root Module Folder and Configure the Files  

Within the **network_codes directory**, create a new folder named **network.**

Create and configure the following files inside the folder:

```
vcn/
├── asus_vcn.tf
├── provider.tf
├── variable.tf
└── terraform.tfvars
```

**provider.tf** – Configure the OCI Terraform provider.


```
provider "oci" {
    auth                = "APIKey" 
    tenancy_ocid        = "ocid1.tenancy.oc1..aaaaaaaae264lss2tpg5w3rc6ktkttm22tjyzy46tgfnwihjdaw7x5csbkea"
    user_ocid           = "ocid1.user.oc1..aaaaaaaapqcjvc574ck55obqyviqetxyx4xtoazcio2hwvl3ux7a55wqcrqa"
    fingerprint         = "95:fc:ce:5c:4e:2e:dd:80:10:67:03:57:20:47:28:a6"
    private_key_path    = "/home/arunsinghc/compartment_template/priv.pem"
    region              = "us-ashburn-1"
}
```


**asus_vcn.tf** – Invoke the reusable terraform_network_template module and provide the required input variables.

```
module "network" {
    source = "/home/arunsinghc/network_codes/terraform_network_templates"

    compartment_ocid = var.compartment_ocid
    vcn_name         = var.vcn_name
    vcn_cidr         = var.vcn_cidr
    dns_label        = var.dns_label
    is_ipv6enabled   = var.is_ipv6enabled
}
```

**variables.tf** – Define all input variables required by the root module.


```
variable "compartment_ocid" {
  description = "OCI Compartment OCID"
  type        = string
}

variable "vcn_name" {
  description = "VCN Display Name"
  type        = string
}

variable "vcn_cidr" {
  description = "VCN CIDR Block"
  type        = string
}

variable "dns_label" {
  description = "VCN DNS Label"
  type        = string
}

variable "is_ipv6enabled" {
  description = "Enable IPv6"
  type        = bool
}
```

terraform.tfvars – Specify the values for all input variables declared in the root module.

```
vcn_cidr         = "10.0.1.0/24"
compartment_ocid = "ocid1.compartment.oc1..aaaaaaaaslhysntcuboaatapizdunlujrgrwojffc6idqbcbbiioe6kk3qea"
vcn_name         = "asus_vcn"
dns_label        = "asusvcn"
is_ipv6enabled   = false
```

### Step 5. Verify the Project Structure  

After completing the configuration, the project directory should be organized as follows:

```
network_codes/
│
├── terraform_network_template/
│   ├── vcn.tf
│   ├── priv.pem
│   └── variable.tf
│
└── network/
    ├── asus_vcn.tf
    ├── provider.tf
    ├── terraform.tfvars
    └── variable.tf
```

<img width="455" height="516" alt="image" src="https://github.com/user-attachments/assets/72b9eea0-fbf0-4464-a8d7-9c2208ad66d4" />



