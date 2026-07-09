# Advance Modular approach to create instance

## Stage 1. Create Instance Module (Template)

### Step 1. Create the instance module folder (template folder)

* Create a new folder to store the Terraform configuration files.

* Inside the folder, create the required Terraform files that will be used to provision an OCI Instance.

<img width="646" height="311" alt="image" src="https://github.com/user-attachments/assets/2892f143-980f-4394-871b-0546b9c2843b" />
 
### Step 2 – Create the provider.tf File inside the instance_module folder

Configure the OCI Terraform Provider

The OCI Terraform provider is configured by specifying the authentication credentials and the target region that Terraform uses to connect to Oracle Cloud Infrastructure (OCI).

The following parameters are required:

* **Tenancy OCID** – The unique identifier of your OCI tenancy.

* **User OCID** – The unique identifier of the OCI user associated with the API key.

* **Fingerprint** – The fingerprint of the API signing key uploaded to OCI.

* **Private Key Path** – The local file path to the private key used for API authentication.

* **Region** – The OCI region where Terraform will create and manage resources.

<img width="215" height="132" alt="image" src="https://github.com/user-attachments/assets/83050e93-3561-4eca-916c-b4fc710da79f" />

<img width="920" height="210" alt="image" src="https://github.com/user-attachments/assets/fe7a7252-30d2-4b64-b31e-197e71ce942e" />


### Step 3. Add the priv.pem File inside instance_module folder

Private Key File

The private key file stores the OCI API private key used by the Terraform provider for secure authentication with Oracle Cloud Infrastructure (OCI). During Terraform operations, this private key is used along with the API key fingerprint to verify the user's identity and authorize access to OCI resources.

The path to this private key is specified in the provider configuration using the private_key_path parameter.

<img width="205" height="134" alt="image" src="https://github.com/user-attachments/assets/e0fed909-7655-49f5-8bdc-44c93730d66a" />

<img width="637" height="393" alt="image" src="https://github.com/user-attachments/assets/f056609b-04cf-47ac-a28c-0fb84b0a05cd" />

### Step 4 – Create the variable.tf File inside the instance_module folder

The variables.tf file declares the input variables used throughout the Terraform configuration, making the code reusable, flexible, and easy to configure for different environments.

It includes:

* Definitions of all required input variables.

* The data type for each variable (such as string, number, or bool).

* Descriptions that explain the purpose of each variable.

These variables are referenced in the main.tf file, allowing the configuration to accept different values without modifying the core Terraform code. This approach improves reusability, maintainability, and consistency across multiple deployments.


<img width="197" height="137" alt="image" src="https://github.com/user-attachments/assets/14aad46a-451c-43ea-971a-7d08185d38bb" />

<img width="592" height="351" alt="image" src="https://github.com/user-attachments/assets/5c03eb00-5c22-449e-a659-0f116f414e75" />


### Step 5. Create the main.tf File inside the instance_module folder

The main.tf file contains the main Terraform configuration used to define and provision Oracle Cloud Infrastructure (OCI) resources.

In this file, the OCI Compute Instance resource is configured along with its associated settings, such as:

* Availability Domain
* Compartment ID
* Shape and Compute Configuration (OCPUs and Memory)
* Source Image
* Virtual Cloud Network (VCN) and Subnet
* SSH Public Key
* Display Name
* Metadata and other instance-specific settings

The main.tf file references the input variables defined in variables.tf, making the configuration reusable and allowing different values to be supplied for different environments without modifying the core Terraform code.

<img width="218" height="136" alt="image" src="https://github.com/user-attachments/assets/eecc8a8c-b904-4f53-b368-b45137939564" />

<img width="926" height="411" alt="image" src="https://github.com/user-attachments/assets/a222cbe1-8ea9-445e-b397-945f8b2f602f" />

## Stage 2. Create Instance Code Folder

<img width="269" height="209" alt="image" src="https://github.com/user-attachments/assets/f9a6b1c5-c3c1-42f3-95af-5ee728df022e" />

### Step 1. Create the Dev environment Folder

we create this folder for contains Terraform configuration for the Dev environment.

<img width="321" height="71" alt="image" src="https://github.com/user-attachments/assets/f918f734-993c-4ab1-8e80-63429a8f543b" />

### Step 2. Create the provider.tf file inside the dev folder

<img width="312" height="106" alt="image" src="https://github.com/user-attachments/assets/532498ef-e6b0-4bbd-abf6-a4a31c8f2944" />

<img width="1091" height="282" alt="image" src="https://github.com/user-attachments/assets/9aa13230-543d-4246-b111-fd6949c148ce" />


### Step 3. Create the instance.tf file inside dev folder

<img width="321" height="54" alt="image" src="https://github.com/user-attachments/assets/58955f88-b662-4df9-b498-b03c5635b5f6" />

<img width="787" height="216" alt="image" src="https://github.com/user-attachments/assets/9a2b0714-8cdf-4a4a-9fd7-3613b57c674d" />

### Step 4. Create "terraform.tfvars" File Under the "dev" Folder

The terraform.tfvars file is created under the environments/dev folder to provide values for the input variables defined in variables.tf.

The main purpose of this file is to replace hardcoded values in the Terraform configuration with variables. This makes the code reusable, easier to maintain, and allows the same Terraform code to be deployed across different environments by simply changing the values in the terraform.tfvars file.

We copied the values that were previously hardcoded in the instance.tf file and moved them into the terraform.tfvars file. In this example, we moved the following three configuration values:

```
env_display_name = "terraform_server"
env_memory_in_gbs = "12"
env_ocpus = "1"
```  

and also change the variable name 

```
dev_display_name = "terraform_server"
dev_memory_in_gbs = "12"
dev_ocpus = "1"
```  

<img width="1291" height="312" alt="image" src="https://github.com/user-attachments/assets/ba69edde-71aa-48b8-87cb-0a7a66f7be91" />

### Step 5. now we call those variable in dev folder instance.tf file by "var."

```
env_display_name  = var.dev_display_name
env_memory_in_gbs = var.dev_memory_in_gbs
env_ocpus         = var.dev_ocpus
``` 

<img width="1312" height="165" alt="image" src="https://github.com/user-attachments/assets/3ec88b3a-37b6-4389-9034-fe2864415a51" />

Next we define  and declare those variable in new file variable.tf. 

### Step 6. Create variable.tf file inside dev folder 

In variable.tf file we declare and define the instance.tf file variable

```
variable "dev_display_name" {
  type = string
description = "this variable defines instance name"
}

variable "dev_memory_in_gbs" {
 type = string
 description = "this variable defines memory size"
}

variable "dev_ocpus" {
  type = string
  description = "this variable defines ocpus count"
}
```

<img width="1080" height="357" alt="image" src="https://github.com/user-attachments/assets/eab8480e-c74e-43c0-bada-89926836e87c" />
  
**Note:**

In the terraform.tfvars file, you don’t need to specify the source path. This file is advanced enough to automatically detect the source from the environment.

If we create an instance using the available code, it will work smoothly without errors because the code is well‑structured and validated.

However, if we try to create another instance within the same environment and run terraform init and terraform plan, it will show a duplicate error. This happens because the parameters are already registered in memory.

To resolve this issue, we will move forward with the next step in the process.

### Step 7. Create new variable inside variable.tf file inst_var and give its type as map.

A **Map** is a variable that stores multiple values together in a single variable. Each value is associated with a **unique key**, which is used to identify and access that value.

A map must have a defined type. We often use the **object** type because an object can store multiple key–value pairs. The values in an object can also be of different data types, such as strings, numbers, booleans, arrays, or even other objects.

```
variable "inst_var" {
  type = map(object({
     dev_display_name = string
     dev_memory_in_gbs = string
     dev_ocpus = string
  })
  )
}
```
**Step:**

Add a new variable named inst_var in the variable.tf file.

Set its type to map(object) so that each entry in the map is a unique object.

Insert the required data inside this map variable.

Remove all other variable definitions from the file, keeping only this new map variable.

<img width="432" height="233" alt="image" src="https://github.com/user-attachments/assets/a97b44bf-3ab6-401a-a27d-95c43d86890b" />

### Step 8. Define the map variable in terraform.tfvars 

In the terraform.tfvars file, define the inst_var map variable.

Inside this map, create entries for our instances ( instance1, instance2).

Each entry include parameters like display name, memory, and OCPUs, customized as per our environment needs.

```
inst_var = {
  "instance1" = {
    dev_display_name = "dev_instance"
    dev_memory_in_gbs = "12"
    dev_ocpus = "1"  
}

instance2 = {
    dev_display_name = "dev2_instance"
    dev_memory_in_gbs = "24"
    dev_ocpus = "2" 
  }
}
```
 
<img width="807" height="279" alt="image" src="https://github.com/user-attachments/assets/e2f7ce8a-df47-423f-aeb4-aeb9066d40c2" />


### Step 9. Add for_each block in instance.tf

Insert a for_each block inside the instance.tf file.

This allows Terraform to loop through the inst_var map defined in terraform.tfvars and create multiple instances sequentially.

Each entry (like instance1, instance2) will be read from the map and a compute instance will be created for it.


```
module "dev_instance" {
source = "/home/arunsinghc/instance_codes/instance_module"
for_each = var.inst_var
env_display_name = each.value.dev_display_name
env_memory_in_gbs = each.value.dev_memory_in_gbs
env_ocpus = each.value.dev_ocpus   
}
```
<img width="1367" height="227" alt="image" src="https://github.com/user-attachments/assets/0fd33390-25ad-4c76-9123-f9fd45b8abbc" />




### Step 10. Remove provider.tf file from the instance_module folder before use init command

* Before running the terraform init command, delete the provider.tf file from the instance_module folder.

* This step ensures that the provider configuration is not duplicated inside the module.

* The provider should only be defined once at the root level of your Terraform project (not inside individual modules).

* By removing it, you avoid conflicts and initialization errors when Terraform sets up the environment.

 
<img width="1721" height="516" alt="image" src="https://github.com/user-attachments/assets/fb87d37c-78dd-41d9-aa8f-c9d6dc9ab49f" />

### Step 11. Initialize the Terraform Working Directory

```
terraform init
```

<img width="1457" height="407" alt="image" src="https://github.com/user-attachments/assets/d65f4bb7-a5bb-4d1c-88c3-1a6961a9bdf9" />

### Step 12.Review the Execution Plan

```
terraform plan
```

<img width="1490" height="651" alt="image" src="https://github.com/user-attachments/assets/a02e67a3-d967-4c88-ad73-749c3dfea69f" />

<img width="1468" height="691" alt="image" src="https://github.com/user-attachments/assets/2dfe3889-2cea-42f1-8514-8b31236a1dc1" />

### Step 13. Provision the Instance

```
terraform apply
```

When prompted, type:

```
yes
```

<img width="1485" height="442" alt="image" src="https://github.com/user-attachments/assets/9902f8c1-cfd9-4f38-89ce-5b7a3d02c7a0" />

### Step 14. Verify the Compute Instance in OCI Console

After the terraform apply command completes successfully, sign in to the OCI Console.

Navigate to:
Menu → Compute → Instances

Check that the new Compute Instance has been created.

Verify the configuration details match what you defined in your terraform.tfvars file:

Display Name (e.g., dev_instance, dev2_instance)

Shape (VM type)

OCPUs

Memory (GBs)


<img width="1621" height="582" alt="image" src="https://github.com/user-attachments/assets/fc97a56e-b183-482a-bad2-162900bb4a72" />


### Step 15.  Destroy the Compute Instance

```
terraform destroy
```

When prompt type: 

```
yes
```

<img width="1613" height="576" alt="image" src="https://github.com/user-attachments/assets/53f8347c-a4c6-4fba-8b82-3f735c7d1922" />

<img width="1502" height="723" alt="image" src="https://github.com/user-attachments/assets/3b7848e4-752d-4132-b7a6-1b558d62282e" />

<img width="1621" height="582" alt="image" src="https://github.com/user-attachments/assets/9d5ecfbb-4bff-4022-8067-6055238b86bf" />





