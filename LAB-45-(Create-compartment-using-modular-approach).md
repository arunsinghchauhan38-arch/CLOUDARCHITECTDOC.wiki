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





