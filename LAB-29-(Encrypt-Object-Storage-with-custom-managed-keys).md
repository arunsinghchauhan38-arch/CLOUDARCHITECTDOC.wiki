# Encrypt Object Storage with custom managed keys

## Steps to Encrypt Object Storage with custom managed keys

### 1.  Go to storage and click on bucket under the Object Storage & Archive Storage. Afer click on "Test_Bucket"
 
<img width="1911" height="717" alt="image" src="https://github.com/user-attachments/assets/f68f2b03-4908-41b5-a996-f6b1d5bc1d8f" />

<img width="1917" height="562" alt="image" src="https://github.com/user-attachments/assets/3af68a3e-f917-4cca-be9e-442a3e97afff" />

### 2. Click on Assign key Button and select the Vault and select master encryption key and click on Assign key

<img width="1907" height="892" alt="image" src="https://github.com/user-attachments/assets/51d15332-42a2-4cbd-9169-b21e377d45e4" />

<img width="1500" height="895" alt="image" src="https://github.com/user-attachments/assets/55545b5e-09e9-4045-aed3-ad28e45fab6b" />
 
we can't assign key due to permission error.  

<img width="1512" height="87" alt="image" src="https://github.com/user-attachments/assets/246e1205-fa9d-4c52-b2d6-bd42be6ae56a" />

Now first we create a policy and grant permission for key assign.

<img width="1892" height="917" alt="image" src="https://github.com/user-attachments/assets/40657595-470a-4db7-b386-25e6fbfa1468" />

<img width="1576" height="546" alt="image" src="https://github.com/user-attachments/assets/58e2cd18-a549-44c2-a8bb-4636f426b2f4" />

We Add this Policy 

```
allow service objectstorage-us-ashburn-1 to use keys in compartment Hub_Compute_and_storage_compartment
```

Now we retry to assign custom manage key into the object storage

<img width="1510" height="912" alt="image" src="https://github.com/user-attachments/assets/af7b16e8-985b-4aa0-9621-bbfceee7b95a" />

We successfully assigned key to the object storage

<img width="1881" height="907" alt="image" src="https://github.com/user-attachments/assets/e86773da-60dd-43b6-86e6-d2bd82e1975b" />


