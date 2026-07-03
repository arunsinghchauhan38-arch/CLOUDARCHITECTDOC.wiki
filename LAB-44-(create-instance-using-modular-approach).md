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

<img width="1179" height="348" alt="image" src="https://github.com/user-attachments/assets/ead09d73-9bcf-409e-ad84-21d86c0c5928" />

<img width="1291" height="444" alt="image" src="https://github.com/user-attachments/assets/797e7476-6cf3-4b5c-99ae-ecb053cf8e78" />

Now in dev folder in instance.tf file we give the name of our variable - env

```
env_display_name = "teraform_server"
env_memory_in_gbs = "12"
env_ocpus = "1"
```
Here **env_display name** is variable and **"teraform_server"** is variable value.

<img width="1152" height="287" alt="image" src="https://github.com/user-attachments/assets/5256c81b-2276-4b85-9e4b-b96f8c0ddc0f" />

“Next, copy the env_display_name variable from the instance.tf file and paste it into the main.tf file resource block under the display_name section, replacing the hardcoded value. This ensures that the display name is dynamically referenced from instance.tf instead of being fixed as a static value.”

when we paste the variable file in to the resource block that time we use var. in the start of the variable name.  This Var. full form is Variable and in shortform we use as var. .

<img width="1400" height="102" alt="image" src="https://github.com/user-attachments/assets/6e1eae16-7954-4a3c-945c-9fed73270000" />

<img width="1397" height="132" alt="image" src="https://github.com/user-attachments/assets/055bd372-cb31-468c-beaf-709f7bd5e46e" />

**Whenever we pass variable in terraform that time we need to declare variable and after that define it. so we first create a new file name variable.tf**

<img width="457" height="162" alt="image" src="https://github.com/user-attachments/assets/3d009a38-9c13-48b8-89fa-c1eb24625c2f" />

<img width="971" height="167" alt="image" src="https://github.com/user-attachments/assets/5acf2eca-4669-4e42-8be8-88a432b3df19" />

In the variable.tf file we declare that what is this variable and what is the type of this variable.

In this file declare variable and its type by given proper type of variable. 

Here anything comes with double inverted commas (" ") is string and any thing comes without any inverted commas is number.

<img width="1851" height="442" alt="image" src="https://github.com/user-attachments/assets/af4812e6-fbfb-4db3-a339-a96587ba3570" />
 
Now our file ready to create instance by using this module or template. 

but we see in the instance.tf file red lines showing under the our variables. it mean its a error so first we need to clear it. 

<img width="1695" height="461" alt="image" src="https://github.com/user-attachments/assets/46254302-9e7d-48ef-bcc4-8ff526ddf733" />

Error comes due to we are not provide any path to the template file to perform and take parameter from the dev.

Now we first give the path for it. To know the location of the our template we use command **pwd**.

```
pwd
```
and we know our template location 

```
/home/arunsinghc/instance_module
```

<img width="997" height="127" alt="image" src="https://github.com/user-attachments/assets/0952b7dc-b1d2-487b-8d3f-047eb2fd6b0e" />
    
after knowing our template location we will give this into the instance.tf file with keyword **source**.

In source we define where is the template 

```
source = "/home/arunsinghc/instance_module"
```

<img width="1027" height="366" alt="image" src="https://github.com/user-attachments/assets/d2988add-2595-4095-a7c5-3adb7caac8fb" />

but our error now not clear, As we know in terraform, terraform read or understand anything starting with curly brackets  **{**  and ending with **}** curly brackets. so we add the curly brackets.

<img width="1382" height="382" alt="image" src="https://github.com/user-attachments/assets/c202c220-3ed1-4f71-9d65-37e7fb12b6bb" />

We added curly bracket but our error still showing. To solve this error we add 

Whenever we pass something from resource block we called it is as a module and we must give the name to this module.

We add module and give name dev_instance and we see that our all error clear and our module ready to create instance. 

<img width="1316" height="299" alt="image" src="https://github.com/user-attachments/assets/f007d01b-07bc-4524-84fe-3570e471e1ea" />

## Step 4. Create test,uat and prod Folder and copy paste the provide.tf and instance.tf file in to each folder

<img width="772" height="378" alt="image" src="https://github.com/user-attachments/assets/aaf58f76-83d5-43dc-914c-50910be9ca15" />

Now we update both test,uat and prod instance as per our requirement. 

### Prod 

<img width="1020" height="184" alt="image" src="https://github.com/user-attachments/assets/010db60b-3e24-4c82-976b-22ec21ec6ebd" />

### test

<img width="1028" height="194" alt="image" src="https://github.com/user-attachments/assets/a0e4e884-8eee-4094-b7c0-d135ac93bce7" />

### uat

<img width="1023" height="184" alt="image" src="https://github.com/user-attachments/assets/0875349c-25b8-4af8-999a-be567a8713c7" />

Now we are ready to create our instance by our module.

We Create our Dev, Prod, test and uat instance by using our module template 

Commands

```
terraform init
``` 

```
terraform plan
``` 

```
terraform apply
``` 



As we seen we are successfully created our instance using terraform module approach

<img width="1901" height="771" alt="image" src="https://github.com/user-attachments/assets/c9943286-1f49-4d6d-b257-147779695fbd" />

Now we Destroy our instance 

For Destroy

```
terraform destroy
``` 

Our instances start to terminating 

<img width="1882" height="583" alt="image" src="https://github.com/user-attachments/assets/de6909f8-baf5-4a0e-9154-6217474cd9c6" />

Now our instances successfully terminated 

<img width="1901" height="585" alt="image" src="https://github.com/user-attachments/assets/1eb19298-5664-45a2-81c7-cc0053e63762" />



