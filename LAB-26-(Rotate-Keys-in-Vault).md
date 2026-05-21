Rotate Keys in Vault

In OCI Vault, key rotation means creating a new version of an existing master encryption key while keeping older versions available for decrypting data that was encrypted with them.

🔑 What Key Rotation Does

* * Generates a new key version: OCI automatically creates a new cryptographic material for the key.

* * Maintains old versions: Older versions remain usable for decryption, ensuring no data loss.

* * Uses latest version for encryption: Any new data encrypted with that key will use the newest version.

##⚙️ Why It Matters

* * Security best practice: Regular rotation reduces the risk of long-term exposure if a key is compromised.

* * Compliance: Many standards (PCI DSS, HIPAA, ISO) require periodic key rotation.