# Network Path Analyzer

Oracle Cloud Infrastructure (OCI) Network Path Analyzer (NPA) is a diagnostic tool that helps you troubleshoot and validate network connectivity by analyzing routing and security configurations—without sending actual traffic. It identifies how traffic would flow between endpoints (OCI, on-premises, or internet) and highlights misconfigurations that could block connectivity.

## 🔑 Key Features of OCI Network Path Analyzer

* **Configuration-based analysis:** Examines routing tables, security lists, NSGs, and Zero Trust Packet Routing policies to determine if traffic is allowed or denied.

* **No live traffic required:** Uses configuration snapshots to simulate connectivity, avoiding disruptions.

* **Supported scenarios:**

> OCI ↔ OCI

> OCI ↔ On-premises

> On-premises ↔ OCI* * 

> OCI ↔ Internet

* **Protocol and port checks:** Supports TCP, UDP, ICMP, and custom port definitions with bidirectional/unidirectional testing.

* **Visibility into network hops:** Shows each hop along the path, including routing and security decisions.

* **Integration with Batfish:** Uses the open-source Batfish engine for reachability analysis and error detection.

## Steps to Use Network Path Analyzer

### 1. Go to Networking - Network Path Analyzer

<img width="1351" height="578" alt="image" src="https://github.com/user-attachments/assets/2b2e0ab2-80ce-484f-ab40-531a0a9fffa3" />

### 2. Set up Network Path Analyzer policies

<img width="1340" height="556" alt="image" src="https://github.com/user-attachments/assets/576883e9-7fba-416c-b47f-ae28c4abb396" />

we select Root Compartment before Setup the policy for Path Analyzer

<img width="1342" height="540" alt="image" src="https://github.com/user-attachments/assets/c8a7e3a3-bc64-4d74-9679-2d568b3e24a8" />

<img width="1343" height="574" alt="image" src="https://github.com/user-attachments/assets/119c4a55-6b14-4e73-91c1-955874daa635" />

<img width="1353" height="606" alt="image" src="https://github.com/user-attachments/assets/6f4ecde8-7e2c-4992-b6bd-88b68d257d43" />

### 3. Create the Path Analysis 

<img width="1341" height="543" alt="image" src="https://github.com/user-attachments/assets/7f4c7075-d0e0-46e1-a197-c717973a3e4f" />

<img width="1335" height="479" alt="image" src="https://github.com/user-attachments/assets/23c70941-a293-4152-b78c-f766313ca580" />

First We give Source Ip (Bastion_server) Pvt IP

<img width="1335" height="386" alt="image" src="https://github.com/user-attachments/assets/9a7775d3-daa1-4ddc-835a-d192724f9fa3" />

Now we give Destination IP (App server) Pvt IP

<img width="1342" height="485" alt="image" src="https://github.com/user-attachments/assets/5f42b96d-bad8-43ea-b5f0-4b6e0d6cb82f" />

<img width="1330" height="352" alt="image" src="https://github.com/user-attachments/assets/6f6d80c2-b4b1-4521-bb58-1d07f206e1f3" />

As result we see that our port reacheable both side.

<img width="1339" height="344" alt="image" src="https://github.com/user-attachments/assets/9a4de308-91fe-454f-8239-00dfe74732bc" />
