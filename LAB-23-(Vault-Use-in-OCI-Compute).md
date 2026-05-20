# Vault Use in OCI Compute


Vault in OCI Compute refers to deploying Oracle Key Vault on Oracle Cloud Infrastructure (OCI) VM instances, enabling secure, scalable, and flexible key management for databases and applications hosted in OCI. It provides encryption key lifecycle management, cluster deployments, and hybrid setups across on-premises and cloud environments.

## 🔑 What is Oracle Key Vault in OCI Compute?

* Oracle Key Vault (OKV) is Oracle’s centralized key management solution.

* In OCI Compute, it is deployed as a VM instance from the Oracle Cloud Marketplace.

* It manages encryption keys, secrets, and credentials for OCI-based databases and applications.

## 🚀 Benefits of Using Vault in OCI Compute
* Quick Deployment: Launch directly from Oracle Cloud Marketplace without hardware procurement.

* Scalability: Supports standalone, clustered, and hybrid deployments (cloud + on-premises).

* Flexibility: Same look and feel as on-premises OKV, but cloud-native.

* Security: Centralized key lifecycle management (generation, rotation, expiration).

* Integration: Works seamlessly with Oracle Database Transparent Data Encryption (TDE) and other OCI services


## Steps to Create Vaulte

### 1. Go to Indentity & Security and Click on Vault under the Key Management

<img width="1355" height="616" alt="image" src="https://github.com/user-attachments/assets/9dd1f934-16a7-4c23-b6e1-2230ffad3c41" />

### 2. Select the Compartment Hub_Compute_and_storage_compartment and click on Create Vault

<img width="1359" height="529" alt="image" src="https://github.com/user-attachments/assets/55fd5183-6ee7-4cd0-91ca-b7f48c62b1ef" />

### 3. Give the Name of Vault and click on Create Vault 

<img width="1347" height="546" alt="image" src="https://github.com/user-attachments/assets/fe784ef3-0968-4dd0-91f1-9e2522e90229" />
 
Note :- Into the Create Vault a option Named **Make it a virtual private vault** available to make the vault virtual. Virtual Vault also work in other region as well as same region.

<img width="1354" height="608" alt="image" src="https://github.com/user-attachments/assets/11ee7c4b-eec7-4e28-9734-c72e40c1d49c" />

<img width="1357" height="481" alt="image" src="https://github.com/user-attachments/assets/4ed77938-f56f-4d70-967d-f842e6f37214" />


## Steps to Create Encryption Key in Vault 

### 1. Go to Created Vault and click on Created Vault ""Test_vault" and click on  "Master encryption keys" and after click on "Create key"

<img width="1354" height="549" alt="image" src="https://github.com/user-attachments/assets/539e4794-3c1b-4c60-b22e-9dd5c9373f11" />

<img width="1355" height="556" alt="image" src="https://github.com/user-attachments/assets/a78e053a-565c-42e4-8e94-f785089c7b57" />

### 2. In Protection Mode select "Software" , In Key Shape Algorithm select - "AES (Symmetric key used for Encrypt and Decrypt)", In Key Shape length select 256 bits. and click on create.

<img width="1348" height="551" alt="image" src="https://github.com/user-attachments/assets/0fb466fc-829a-4618-9edc-2ec6d829a721" />

<img width="1345" height="486" alt="image" src="https://github.com/user-attachments/assets/8de531eb-d9fc-4e31-91b5-6537a61a9978" />



