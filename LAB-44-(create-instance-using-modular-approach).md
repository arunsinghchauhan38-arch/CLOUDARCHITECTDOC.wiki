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

## Steps will follow to Create instance using modular approach 

### 1. Prepare terraform for using module approach

First we separate the provider block from the **insatnce.tf** file and create new file name **provider.tf** and move all the details of provider block here.

Note :- terraform reads only files with **.tf** name other than .tf if we give other name like .tf1  to the file so terraform can't read it. 

Every terraform file should be end with .tf .  


<img width="697" height="197" alt="image" src="https://github.com/user-attachments/assets/dbcd22ac-7d1c-4e10-bc52-03e64a937edb" />


<img width="1871" height="516" alt="image" src="https://github.com/user-attachments/assets/b0e59fa0-8256-4143-af7d-5fd298f01479" />

### 2.  Create New Folder Name Dev

<img width="772" height="265" alt="image" src="https://github.com/user-attachments/assets/22a60868-45da-4752-b09c-9a3792f0d175" />

after creating dev folder we drag our instance.tf, priv.pem, provider.tf, terraform.tfstate and terraform.tfstatebackup file in to the dev folder

<img width="381" height="347" alt="image" src="https://github.com/user-attachments/assets/3d6626d8-a090-4555-98b1-6c33f3a0ef43" />

Now we try to plan and its work

<img width="1478" height="592" alt="image" src="https://github.com/user-attachments/assets/9df9fc2d-9595-4f36-815e-1b3f9b266b31" />

<img width="1476" height="587" alt="image" src="https://github.com/user-attachments/assets/2ec9a88e-be6b-4b78-90ba-5671045b2d80" />

     
### 3. Create New Folder for Instance Module 

Instance module folder we create for our module preparation 
 
<img width="437" height="167" alt="image" src="https://github.com/user-attachments/assets/806c8a90-3ae1-43b0-9b22-d1640eae1984" />

Instance Module Folder created. 

<img width="376" height="267" alt="image" src="https://github.com/user-attachments/assets/f6ee4336-d950-47e9-9aee-9c15c44eaabd" />
 
when we create a module or template so we bound to create a file named **main.tf** for get ready a template 

<img width="441" height="162" alt="image" src="https://github.com/user-attachments/assets/45b61b8b-8b5f-4bc8-a454-ed641eb5b64f" />

**main.tf** file created under instance module folder

<img width="371" height="267" alt="image" src="https://github.com/user-attachments/assets/27e768cd-7a29-41db-baad-28d374c713eb" />

Next we move the instance.tf file  resource code in to the main.tf file 

<img width="1686" height="797" alt="image" src="https://github.com/user-attachments/assets/8d8e2dd6-f409-4e5e-b7ce-b6ca305ca3bd" />

Here we try to create a template where we will only pass the parameter which are changing and that template will add the rest all the parameter and then our code reuse will increase.

Now in instance.tf file we will add parameter to pass by instance.tf as template 

We generally add here

1. copy the entire display name from main.tf file and paste into the instance.tf file.

2. copy the entire memory value and paste into the instance.tf file.
 
3. copy the entire ocpus value and paste into the instance.tf file.
 
<img width="1325" height="231" alt="image" src="https://github.com/user-attachments/assets/81eca3d8-590e-4c1d-9f16-03e6b3b70057" />

next we will also copy the priv.pem private key and  provider.tf file from dev folder and paste into the instance_module folder. because provider is the one file which in bound to keep it in to every folder which we create. 

<img width="1837" height="502" alt="image" src="https://github.com/user-attachments/assets/2a483370-8d1d-49bb-b853-aac78005f93b" />

<img width="1827" height="392" alt="image" src="https://github.com/user-attachments/assets/fbae6997-25f9-439f-9073-77e0dabce194" />

Now in dev folder in instance.tf file we give the name of our parameter a name - env

```
env_display_name = "teraform_server"
env_memory_in_gbs = "12"
env_ocpus = "1"
```
Here **env_display name** is variable and **"teraform_server"** is variable value.

“Next, copy the env_display_name variable from the instance.tf file and paste it into the main.tf file under the display_name section, replacing the hardcoded value. This ensures that the display name is dynamically referenced from instance.tf instead of being fixed as a static value.”


