# Create instance using modular approach

The Terraform modular approach in OCI is a method of structuring your Infrastructure as Code (IaC) so that it is organized, reusable, and environment‑agnostic.

## 📖 Definition

In Oracle Cloud Infrastructure (OCI), the **modular approach** means:

* Breaking down Terraform configurations into modules (self‑contained packages of resources).

* Each module represents a logical unit (e.g., compute instance, VCN, subnet, security list).

* These modules can be reused across multiple environments (Dev, Test, UAT, Prod) by passing different variable values.

* It ensures consistency in deployments, reduces duplication, and makes infrastructure easier to maintain.


## 🧩 Key Characteristics

* **Reusable:** One module can be applied to different environments.

* **Composable:** Complex infrastructure is built by combining smaller modules.

* **Maintainable:** Updates in the module automatically propagate to all environments using it.

* **Scalable:** Easy to add new environments without rewriting code.

## Steps to Create instance using modular approach 

### 1. 

### 2. Crate New Folder for Instance Module 

<img width="437" height="167" alt="image" src="https://github.com/user-attachments/assets/806c8a90-3ae1-43b0-9b22-d1640eae1984" />

<img width="376" height="267" alt="image" src="https://github.com/user-attachments/assets/f6ee4336-d950-47e9-9aee-9c15c44eaabd" />

Now in instance module folder create a file named **main.tf**

<img width="441" height="162" alt="image" src="https://github.com/user-attachments/assets/45b61b8b-8b5f-4bc8-a454-ed641eb5b64f" />

<img width="371" height="267" alt="image" src="https://github.com/user-attachments/assets/27e768cd-7a29-41db-baad-28d374c713eb" />

 
