# Advance Modular approach to create instance

## Stage 1. Create Instance Module (Template)

### Step 1. Create the instance module folder (template folder)

1. Create a new folder to store the Terraform configuration files.

2. Inside the folder, create the required Terraform files that will be used to provision an OCI Instance.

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

### Step 1. Create the Dev envirenment Folder


































Step 1. Create "terraform.tfvars" File Under the "dev" Folder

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

now we call those variable in dev folder instance.tf file by "var."

```
env_display_name  = var.dev_display_name
env_memory_in_gbs = var.dev_memory_in_gbs
env_ocpus         = var.dev_ocpus
``` 

<img width="1312" height="165" alt="image" src="https://github.com/user-attachments/assets/3ec88b3a-37b6-4389-9034-fe2864415a51" />

Next we define the and declare those variable in new file variable.tf. 

### Step 2. Create variable.tf file inside dev folder 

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
  
Note :-  In terraform.tfvars file we don't need to give path for the source. tf.vars file very advance file it will search its source automatcally from the envirnement. if we try to create a instance by available codes. so we will create instance smoothly without getting any error. beucase our code structured well and working fine. 

if we try create another instance within same envirenment and try to intiate and plan it so it will shows us a duplicasy error. becuase given parameter already registered in there memory. so solve this issue we will process for next step. 

### Step 3. Create new variable inside variable.tf file inst_var and give its type as map.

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
Here we add new variable and give name inst_var and select its type map and also give map it unique type object.

we add data side the map variable and remove all other variable data from the file. 

<img width="432" height="233" alt="image" src="https://github.com/user-attachments/assets/a97b44bf-3ab6-401a-a27d-95c43d86890b" />

### Step 4. Define the map variable inside terraform.tfvars file 

Here we also define our instance by give name instance1 and instance2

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

We customize both instance parameter as per our requirement. 

<img width="807" height="279" alt="image" src="https://github.com/user-attachments/assets/e2f7ce8a-df47-423f-aeb4-aeb9066d40c2" />

### 5. Add "for_each" block inside instance.tf file 

We add "for_each" block inside the instance.tf file becuase we will run instance sequentially  in loop formate. 

for_each          = var.inst_var    #Reads each instance configuration from the terraform.tfvars file 
                                     		#and creates a compute instance for each entry



```
module "dev_instance" {
source = "/home/arunsinghc/instance_codes/instance_module"
for_each = var.inst_var
env_display_name = each.value.dev_display_name
env_memory_in_gbs = each.value.dev_memory_in_gbs
env_ocpus = each.value.dev_ocpus   
}
```

### 6. Remove provider.tf file from the instance.tf file before use init command 




