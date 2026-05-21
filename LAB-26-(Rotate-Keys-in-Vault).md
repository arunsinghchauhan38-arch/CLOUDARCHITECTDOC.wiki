# Rotate Keys in Vault

In OCI Vault, key rotation means creating a new version of an existing master encryption key while keeping older versions available for decrypting data that was encrypted with them.

## 🔑 What Key Rotation Does

* **Generates a new key version:** OCI automatically creates a new cryptographic material for the key.

* **Maintains old versions:** Older versions remain usable for decryption, ensuring no data loss.

* **Uses latest version for encryption:** Any new data encrypted with that key will use the newest version.

## ⚙️ Why It Matters

* **Security best practice:** Regular rotation reduces the risk of long-term exposure if a key is compromised.

* **Compliance:** Many standards (PCI DSS, HIPAA, ISO) require periodic key rotation.

* **Transparency for apps:** Applications reference the key by its OCID, not version, so they automatically use the latest version without code changes.

## 📌 Rotation Options

1. **Manual Rotation:** You trigger rotation in the OCI Console or via CLI/API.

2. **Automatic Rotation:** You set a rotation policy (e.g., every 90 days), and OCI handles it on schedule.

## 🔑 What Happens During Key Rotation

* **New Version Creation:** When you rotate a key, OCI generates a new cryptographic material (new version) for that key.

* **Versioning System:** Each key has multiple versions. The latest version is always used for encryption, while older versions remain available for decryption.

* **Transparent to Applications:** Apps reference the key by its OCID, not by version. This means they automatically use the newest version without needing code changes.

## Steps to Rotate Key in Vault

1. Go to identity and security and click on vault and after click on Test Vault

<img width="1886" height="765" alt="image" src="https://github.com/user-attachments/assets/162783c4-e415-488a-9a6f-caf77976e854" />

<img width="1917" height="717" alt="image" src="https://github.com/user-attachments/assets/67301543-0f2b-4d6d-aeec-344617494067" />

2. Now click master encryption keys and click on 3 dots (...) available on Test_Vault_Key right side and click on Rotate key and click on confirm.

<img width="1917" height="777" alt="image" src="https://github.com/user-attachments/assets/80a1938e-c459-46e7-a155-fca5c3f62235" />
 
<img width="1536" height="912" alt="image" src="https://github.com/user-attachments/assets/1f15ce0f-b9c3-4c8f-9239-fbb3e958ee7b" />

## To view the key details 

### click on 3 dots and click on View key Details 

<img width="1912" height="772" alt="image" src="https://github.com/user-attachments/assets/7ed71eaa-15b6-4cf6-9862-d628b12b7b67" />

### Now Click on Versions and  In open particular screen we show the both versions of the key one is old and one is new.

<img width="1911" height="802" alt="image" src="https://github.com/user-attachments/assets/f61e6d0b-f8a2-4fd7-baf7-446ca4ac8ad2" />


