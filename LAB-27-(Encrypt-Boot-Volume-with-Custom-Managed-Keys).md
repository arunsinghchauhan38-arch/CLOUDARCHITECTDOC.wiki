# Encrypt Boot Volume with Custom Managed Keys

Encrypting a boot volume with Customer-Managed Keys (CMKs) in OCI (Oracle Cloud Infrastructure) is a powerful way to maintain control over your data security. 

## 🔑 Reasons for Using CMKs on Boot Volumes

### 1. Enhanced Security Control

By default, OCI encrypts boot volumes with Oracle-managed keys.

With CMKs, you own the keys — meaning you decide when to rotate, disable, or revoke them.

If the key is disabled, the boot volume becomes inaccessible, giving you ultimate control over data exposure.

### 2. Compliance & Regulatory Requirements

Many industries (finance, healthcare, government) require customer-controlled encryption keys to meet standards like:

* GDPR

* HIPAA

* PCI-DSS

Using CMKs ensures you meet these strict compliance mandates.

### 3. Separation of Duties

* Security teams often want to separate data ownership from cloud provider control.

* CMKs allow you to enforce that only authorized groups can use/decrypt volumes, independent of Oracle’s default key management.

### 4. Key Lifecycle Management

* You can rotate keys periodically to reduce risk.

* You can audit key usage via OCI Vault logs.

* You can disable or delete keys if a workload is retired, ensuring data is permanently inaccessible.

### 5. Multi-Tenant & Enterprise Control

* In large organizations, different teams may need different encryption policies.

* CMKs let you assign specific keys per compartment/project, aligning with enterprise governance.


## Steps to encrypt Boot Volume with Custom managed keys

### 1.Go to Storage and click on Block Volumes and click on Boot Volumes

<img width="1901" height="762" alt="image" src="https://github.com/user-attachments/assets/518b2e8a-7883-4482-9a49-28fe333c3543" />

<img width="1912" height="620" alt="image" src="https://github.com/user-attachments/assets/26374d9e-8b27-43ef-8f0f-a253fa7eacba" />


### 2. Click on Assign Button

<img width="1902" height="870" alt="image" src="https://github.com/user-attachments/assets/109010e7-19c7-4c08-82af-f78afa953432" />

<img width="1535" height="936" alt="image" src="https://github.com/user-attachments/assets/3e08aecf-a0b2-4ab6-a7df-dffc9f531321" />

<img width="1536" height="77" alt="image" src="https://github.com/user-attachments/assets/eb584975-f054-4fb4-9d44-227fb6923afe" />

When me click on assign button that time an error comes in front of us due to permission not granted for do this. so we first create policy to give permission.

<img width="1901" height="692" alt="image" src="https://github.com/user-attachments/assets/d886b790-df2a-4b19-885c-af3149101bc5" />

<img width="1895" height="606" alt="image" src="https://github.com/user-attachments/assets/388f8576-4268-4b99-b849-a9ad99f9deee" />

Now we add this policy

```
allow service blockstorage to use keys in compartment Hub_Compute_and_storage_compartment
```


<img width="1905" height="827" alt="image" src="https://github.com/user-attachments/assets/2fa7ec19-365d-49b0-bf28-fb7f91326da6" />

<img width="1917" height="537" alt="image" src="https://github.com/user-attachments/assets/f32fe810-07e7-4479-b58a-44d1d68322dd" />

after adding policy we try to assign key again.

<img width="1517" height="922" alt="image" src="https://github.com/user-attachments/assets/74e189d1-47d0-47dd-afec-796e5e18e3bd" />

Now we successfully assign key to boot volume.

<img width="1891" height="902" alt="image" src="https://github.com/user-attachments/assets/8a78e87b-b7ac-42bd-9542-86f9ea5751bd" />





 



