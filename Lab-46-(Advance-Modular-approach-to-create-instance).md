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




