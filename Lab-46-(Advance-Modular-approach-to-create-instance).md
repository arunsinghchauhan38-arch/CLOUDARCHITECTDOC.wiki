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


