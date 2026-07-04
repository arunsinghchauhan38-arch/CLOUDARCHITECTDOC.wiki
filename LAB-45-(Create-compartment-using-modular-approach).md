# Steps to Create Compartment Using Modular Approach 

## Step 1. Create Compartment_template folder 

“This folder contains reusable Terraform configurations for creating Oracle Cloud Infrastructure (OCI) compartments.”

<img width="895" height="282" alt="image" src="https://github.com/user-attachments/assets/f80c3e2d-89cb-4e01-9783-f34d33ed17a0" />

## Step 2. Create provider.tf file

“Create a provider.tf file inside the compartment_template folder and add the OCI provider configuration.

<img width="1827" height="322" alt="image" src="https://github.com/user-attachments/assets/0b4f29a5-cae9-4c56-9410-ca26b72e1618" />

## Step 3. Create private key file in compartment_template folder 

<img width="1677" height="733" alt="image" src="https://github.com/user-attachments/assets/2c271c81-ad95-4662-b481-d874ddfe8a42" />

## Step 4. Create variable.tf file inside compartment_template folder 

Create a `variables.tf` file inside the `compartment_template` folder.

Define all input variables required for creating the compartment in this file. These variables will be referenced in the `main.tf` file, enabling the Terraform module to be reusable, configurable, and easier to maintain.

```
variable "parent_compartment_ocid" {
  type = string
description = "the ocid of parent compartment where the new compartment will be created"
}

variable "compartment_name" {
  type = string
  description = "the name assigned to compartment"
}

variable "compartment_description" {
type = string
description = "the description of the comparment"
}

variable "enable_delete" {
  type = bool
  description = "specified whether the compartment deleted"
}
```

<img width="915" height="373" alt="image" src="https://github.com/user-attachments/assets/47a770f2-dc0c-4849-ae81-1593c07a48cd" />


## Step 5. Create main.tf file inside the compartment_template folder 

Define the OCI Identity Compartment resource in this file and reference the input variables declared in the `variables.tf` file using the `var.<variable_name>` syntax. This approach ensures the module remains reusable, configurable, and easy to maintain.

```
resource "oci_identity_compartment" "compartment" {
  compartment_id = var.parent_compartment_ocid  
  name           = var.compartment_name
  description    = var.compartment_description
  enable_delete  = var.enable_delete
}
```

<img width="918" height="219" alt="image" src="https://github.com/user-attachments/assets/ea0f1663-c2f9-4b00-bd2b-4ccdcf4d64b8" />

## Step 6. Create New folder - Compartment 

<img width="277" height="357" alt="image" src="https://github.com/user-attachments/assets/feee5e05-50a3-4ed1-9b9f-de4cc03ef3cf" />

## Step 7. Create provider.tf file inside compartment folder


<img width="260" height="291" alt="image" src="https://github.com/user-attachments/assets/195ecc8f-0739-4bbd-8ae4-8e20512efa9d" />

<img width="917" height="229" alt="image" src="https://github.com/user-attachments/assets/e6ba52c7-e9ad-4b44-a43d-ea5385c0b11b" />

## Step 8. Create file mantra.tf inside the compartment folder

Configure a module block that references the reusable Terraform module located in the `compartment_template` folder. Provide all required input values for the module.

The module configuration must include the following parameters:

* The module source path that references the reusable Terraform module.
* The Parent Compartment OCID where the new compartment will be created.
* The compartment name.
* The compartment description.
* The **enable delete** option, which specifies whether the compartment can be deleted.

## Step 9. Initialize the Terraform

```
terraform init
```

<img width="516" height="439" alt="image" src="https://github.com/user-attachments/assets/d477d499-0788-4ce1-b478-e615206ec5e4" />

<img width="1032" height="237" alt="image" src="https://github.com/user-attachments/assets/f6f6c732-fd7d-4f39-b1af-3777fbe1436a" />

## Step 10. Review the Execution Plan

```
terraform plan
```

<img width="1050" height="314" alt="image" src="https://github.com/user-attachments/assets/a2a06ff6-1a5a-40b5-ac8a-8e632ebf2ebe" />

<img width="1044" height="391" alt="image" src="https://github.com/user-attachments/assets/88370a71-3493-4a82-887e-d74802d32104" />

## Step 11. Create mantra compartment

```
terraform apply
```
When prompted, type:

```
yes
```

<img width="1056" height="327" alt="image" src="https://github.com/user-attachments/assets/86a33601-0d0e-4be6-9891-762a9e5d49bb" />

<img width="1055" height="271" alt="image" src="https://github.com/user-attachments/assets/ff2754ff-4ea2-410d-906f-b3b0fc321d54" />

## Step 12. Verify the mantra Compartment

Now navigate to the oracle console and verifiy in the comparment section, our mantra comparment successfully created with terraform moduler approach.

<img width="1305" height="509" alt="image" src="https://github.com/user-attachments/assets/a660292f-390b-4154-9cfe-78f3decf366f" />

<img width="1304" height="503" alt="image" src="https://github.com/user-attachments/assets/23ca3a2c-4b6a-4c6a-92ba-6023f9efc82e" />

## Step 13. View the Terraform State

```
terraform state list
```
<img width="1036" height="63" alt="image" src="https://github.com/user-attachments/assets/610ff474-fe49-4e4f-a973-82f152175e6e" />

## Step 14. Destroy the mantra compartment


```
terraform destroy -target=<resource_address>
```

```
terraform destroy -target=module.parent_compartment.oci_identity_compartment.compartment
```

<img width="1201" height="558" alt="image" src="https://github.com/user-attachments/assets/bd45edd9-a62b-4044-b793-c7a252e3c7d9" />

## Step 15. Creating Child Compartment by same terraform approach

Here we use same method to create child compartment.

Module configuration for compute and storage compartment

```
module "mantra_compute_and_storage_compartment" {

source = "/home/arunsinghc/compartment_template"
## mantra ocid will given as parent compartment ocid
parent_compartment_ocid = "ocid1.compartment.oc1..aaaaaaaa4hideke6wljorp4annfsgcv2flrcueptqppo5ymg7wf6mlqoulja"
compartment_name        = "mantra_compute_and_storage"
compartment_description = "this compartment use for mantra application"
enable_delete           = true
}
```

Module configuration for network compartment

```
module "mantra_network" {

source = "/home/arunsinghc/compartment_template"
## mantra ocid will given as parent compartment ocid
parent_compartment_ocid = "ocid1.compartment.oc1..aaaaaaaa4hideke6wljorp4annfsgcv2flrcueptqppo5ymg7wf6mlqoulja"
compartment_name        = "mantra_network"
compartment_description = "this compartment use for mantra application"
enable_delete           = true
}
```

<img width="363" height="336" alt="image" src="https://github.com/user-attachments/assets/1daa8cda-9faa-4c67-9e24-e26189828ffb" />


<img width="824" height="280" alt="image" src="https://github.com/user-attachments/assets/fc46e4e3-de1b-47af-8aa8-09beb42ac376" />

<img width="910" height="323" alt="image" src="https://github.com/user-attachments/assets/27dd5f8a-54e1-4d56-b9c7-abd135aab6a0" />

After Configure all details we will process for comparment creation by ussing command 

```
terraform init
```

```
terraform plan
```

```
terraform apply
```

When prompted, type:

```
yes
```

<img width="1174" height="565" alt="image" src="https://github.com/user-attachments/assets/8f4f1776-0d1c-45d5-879f-2ea048b6465d" />


