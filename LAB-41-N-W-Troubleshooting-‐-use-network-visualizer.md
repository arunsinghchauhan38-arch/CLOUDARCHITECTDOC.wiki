# Network visualizer

In Oracle Cloud Infrastructure (OCI), the Network Visualizer is a built-in tool that provides interactive maps of your virtual network topology, helping you understand, troubleshoot, and validate configurations across regions, VCNs, and subnets. It’s especially useful for visualizing routing, gateways, and security relationships in complex cloud environments. 

### 🔑 Key Uses of Network Visualizer in OCI

* **Regional Network Topology**

> Displays a high-level map of all Virtual Cloud Networks (VCNs), Dynamic Routing Gateways (DRGs), Customer Premises Equipment (CPEs), Internet Gateways, and FastConnect circuits in a region.

> Helps identify routing paths and connectivity between on-premises and cloud resources.

* **VCN Topology**

> Shows the structure of a single VCN, including subnets, VLANs, gateways, and routing tables.

> Useful for validating subnet segmentation and gateway configurations.

* **Subnet Topology**

> Provides detailed resource-level views: instances, load balancers, File Storage Service (FSS), and Oracle Kubernetes Engine (OKE) clusters.

> Enables quick troubleshooting of subnet-specific issues.

* **Security & Routing Validation**

> Visualizes route tables, security lists, and NSGs to confirm ingress/egress rules.

> Helps ensure compliance and detect misconfigurations.


## Steps to Use Network Visualizer

### 1. Go to Networking - Click on Network Visualizer 

<img width="1356" height="571" alt="image" src="https://github.com/user-attachments/assets/8eec8a78-3654-4941-94c9-9085aeff12dd" />

### 2.Select the Compartment in Hub_Network_Compartment

Here we see the available network in the screen

<img width="1354" height="553" alt="image" src="https://github.com/user-attachments/assets/20936b8e-0b9c-463c-8e16-660bd4c1af19" />

When we Click on the network diagram so we will able to see details of the particular network,

<img width="352" height="333" alt="image" src="https://github.com/user-attachments/assets/6b3a53d7-6938-4518-8e7b-9b05d53c73c6" />

<img width="1315" height="532" alt="image" src="https://github.com/user-attachments/assets/664be49c-71e2-4189-bb27-70d9c3200c4e" />

When we Check in other compartment named Hub_Compute_and_storage_compartment here we get an error due to in this compartment no network configuration done. So its not show us any details.   

<img width="1317" height="525" alt="image" src="https://github.com/user-attachments/assets/48b2540e-1dc2-45a0-9d1d-64d7e27de29c" />

