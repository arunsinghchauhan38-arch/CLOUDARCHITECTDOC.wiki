# Steps to Create Instance through terraform and stack

## Step 1. Create instance in Oracle console 

<img width="1892" height="757" alt="image" src="https://github.com/user-attachments/assets/69b4af5c-36ca-4bdb-8220-b6606f04902f" />

<img width="1647" height="477" alt="image" src="https://github.com/user-attachments/assets/6db426f3-7d21-4343-9c46-ebfc263eb12c" />

<img width="1917" height="712" alt="image" src="https://github.com/user-attachments/assets/fe382314-832e-462e-937b-df88e0c1b8cd" />

<img width="1485" height="742" alt="image" src="https://github.com/user-attachments/assets/741fb5cf-98b6-42bf-ba90-e68860f9b1de" />

<img width="1422" height="751" alt="image" src="https://github.com/user-attachments/assets/ade0ec10-5336-4f77-97a6-d5f14fc8b1dd" />

<img width="1487" height="746" alt="image" src="https://github.com/user-attachments/assets/7633406e-9d10-447e-a59e-ed867970a7d0" />

<img width="1486" height="585" alt="image" src="https://github.com/user-attachments/assets/359a7f67-37dd-4855-8548-35b2e79950e8" />

<img width="1091" height="697" alt="image" src="https://github.com/user-attachments/assets/e16beff3-50a1-4a8e-9f87-2f9483889079" />

Now Click on **Save as Stack**

<img width="1902" height="930" alt="image" src="https://github.com/user-attachments/assets/212d7fce-9ebd-4f59-a06e-f84b49a61e06" />

## Step 2 Create Stack 

In Stack everything by default set, so we don't want to change anything here. We press only next button here 

**Things to Check** 

1. Name of the Stack :-  teraform_server

2. Compartment :-  Hub_compute_and_storage_compartment 

3. Terraform version :-  1.5.x (This is a Latest version of stack)

 
<img width="1895" height="933" alt="image" src="https://github.com/user-attachments/assets/7d403729-35de-4dec-bbf6-b8b8dfe69c34" />

In final Review page we check the details of stack and click on Create 


<img width="1917" height="938" alt="image" src="https://github.com/user-attachments/assets/9b2b283e-99fa-46e6-bdc6-693695690615" />

<img width="1025" height="180" alt="image" src="https://github.com/user-attachments/assets/aceb8d9c-f52c-4611-8d18-757916c0a3cd" />

Important Note :-  In Review Page a option available with check box Named **Run apply**. we can't click on this check box because if we click on it and click on create so its create instance quicky. 

In this Lab we only want scripts from stacks for our instance so we avoid to click on it. we directly click on create button.
  
Our Stack Create Successfully

<img width="1906" height="581" alt="image" src="https://github.com/user-attachments/assets/88d596a5-c543-4862-a4ec-5bb15ad3357d" />

Now we Download the Terraform configuration File in our local computer drive. 

<img width="1632" height="587" alt="image" src="https://github.com/user-attachments/assets/52bf13f3-950f-4dc1-90c4-6eea328f3a68" />

<img width="428" height="246" alt="image" src="https://github.com/user-attachments/assets/52645886-d39d-4e7c-bd42-ce273b846b10" />

Downloaded file we unzip and open

We See file shows as **Main.tf** this is a Terraform file and its Decoded by **.TF**.

<img width="1050" height="276" alt="image" src="https://github.com/user-attachments/assets/c0800b28-add8-4a3b-978e-33a71f91b4e3" />

In terraform file we see the all the scripts for instance creation. with help of this script we will create the instance 

<img width="1417" height="1107" alt="image" src="https://github.com/user-attachments/assets/c7cab4e4-217d-453f-87a3-7a41d20eafa3" />

## Step 3.  Modify  script by OCI Code editor  

<img width="1911" height="156" alt="image" src="https://github.com/user-attachments/assets/23ae00a1-8b74-451a-a0d0-39cde6b9ffd4" />

<img width="1904" height="1017" alt="image" src="https://github.com/user-attachments/assets/ef25a01a-6b76-4c21-bf81-23529abd31e8" />

Now Create a new file Name instance.tf

<img width="445" height="170" alt="image" src="https://github.com/user-attachments/assets/654704a4-63ce-4b73-955a-bf7e8095396f" />

<img width="1482" height="617" alt="image" src="https://github.com/user-attachments/assets/f83fe6a0-3ff4-43cc-b941-d76ca43f5d07" />

Next we copy the all the script and paste here 

<img width="1918" height="1043" alt="image" src="https://github.com/user-attachments/assets/47e06335-7fd4-48f5-9351-d4f7c14f7f2d" />

<img width="1463" height="756" alt="image" src="https://github.com/user-attachments/assets/1c20d540-09a8-4be3-ab13-5b973c9552cb" />

After pasting script we edit the provider row with give details 

```
provider "oci" {
    auth                = "APIKey" 
    tenancy_ocid        = "ocid1.tenancy.oc1..aaaaaaaae264lss2tpg5w3rc6ktkttm22tjyzy46tgfnwihjdaw7x5csbkea"
    user_ocid           = "ocid1.user.oc1..aaaaaaaapqcjvc574ck55obqyviqetxyx4xtoazcio2hwvl3ux7a55wqcrqa"
    fingerprint         = "35:b1:f1:67:e7:dc:ef:af:67:1e:5d:64:5d:c5:bd:25"
    private_key_path    = "priv.pem"
    region              = "us-ashburn-1"
}
```
 
for fingerprint, private key path and region we generate token and key from the console

<img width="1917" height="382" alt="image" src="https://github.com/user-attachments/assets/ccac571f-bb25-45b0-86b9-7a07358d58c4" />

<img width="1591" height="462" alt="image" src="https://github.com/user-attachments/assets/f5727c16-0be3-4552-92c8-548c177e2d0c" />

<img width="1535" height="912" alt="image" src="https://github.com/user-attachments/assets/d7801c9a-9d0d-470f-8cd0-84001d7f6119" />

<img width="1557" height="392" alt="image" src="https://github.com/user-attachments/assets/4dc28f9f-a300-44bb-8114-de3815519813" />

<img width="1502" height="445" alt="image" src="https://github.com/user-attachments/assets/4a99071d-f9ad-46fd-b48e-a1fb73ab1717" />

After generate token & key from console. we fill the details in code editor and for private key we create a new file in code editor named **priv.pem** and paste the downloaded key here. 

And in Private key Path mention the key name as **priv.pem.

<img width="443" height="155" alt="image" src="https://github.com/user-attachments/assets/7edd1320-d4f9-4fca-beae-5e6811eb5520" />

<img width="1665" height="827" alt="image" src="https://github.com/user-attachments/assets/bd2a24ee-7fce-4635-89b1-82f9484de0ea" />

Ones all the details filled than we go for next step 

<img width="1721" height="892" alt="image" src="https://github.com/user-attachments/assets/3ec18e91-d294-4b8d-8a02-01050474a137" />

## Step 4. Create Instance (VM) by Code Editor

First we open it in to the integrated Terminal

<img width="555" height="432" alt="image" src="https://github.com/user-attachments/assets/8dc5dc01-eac0-494d-9c14-3a056de5a9df" />


1. Use command for initialization of terraform software 

```
terraform init
```

<img width="756" height="286" alt="image" src="https://github.com/user-attachments/assets/e36b07c6-2d29-475b-8728-b0561320673a" />

2. Use Command for Plan, for Showing the over all  plan for instance creation

```
terraform plan
```

<img width="1480" height="587" alt="image" src="https://github.com/user-attachments/assets/a3d1ffdd-5348-4a74-b77e-b212cc559d24" />

<img width="581" height="207" alt="image" src="https://github.com/user-attachments/assets/afb684a6-4f8e-4e65-9e6b-34e1c4924126" />

<img width="703" height="502" alt="image" src="https://github.com/user-attachments/assets/48706bcd-d087-44fe-b946-1fa275536010" />

<img width="1487" height="596" alt="image" src="https://github.com/user-attachments/assets/62c3a9a3-64c2-4008-87ed-4ada994bef9f" />

After verify all the plan with our requirement we will procced for the next step. 

3. Use command Apply, for Create instance 

```
terraform apply
```
and press **"Yes"**

<img width="1865" height="807" alt="image" src="https://github.com/user-attachments/assets/b808eeb6-0907-4951-9c27-b05ff187f753" />

After perform this command our instance created by terraform 

<img width="1625" height="522" alt="image" src="https://github.com/user-attachments/assets/91e0d4ba-a988-4b2d-9769-eb60bdf31ec5" />

Now we try to log in to created server 

We successfully login in to the newly created instance or server by terraform 

<img width="818" height="522" alt="image" src="https://github.com/user-attachments/assets/6d20a52c-a6fb-42f1-8251-db104bccd524" />

## Step 5. Destroy the Instance via Terraform

To Destroy the instance use command 

```
terraform destroy
```
Next Press **"yes"**

<img width="1481" height="464" alt="image" src="https://github.com/user-attachments/assets/1df0fc65-4018-46c1-b0b6-b98bb1fa2fb3" />

<img width="1622" height="592" alt="image" src="https://github.com/user-attachments/assets/823930d7-5122-4c1f-9efd-850d9fadcd3f" />

<img width="1498" height="592" alt="image" src="https://github.com/user-attachments/assets/b1a0965d-5331-4a18-9515-c9850189c38f" />

<img width="1625" height="531" alt="image" src="https://github.com/user-attachments/assets/60b7d437-9bb9-467d-ae42-5d5663b57386" />

Instance successfully destroyed.


