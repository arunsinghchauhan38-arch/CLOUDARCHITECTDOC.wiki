# Advance Modular approach to create instance

## Steps to create instance using advance modular approach

### Step 1. Create "terraform.tfvars" File Under the "dev" Folder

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
  


