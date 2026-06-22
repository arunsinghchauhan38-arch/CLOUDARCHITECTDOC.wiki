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

## Step 3. Create Instance using OCI Code editor 

<img width="1911" height="156" alt="image" src="https://github.com/user-attachments/assets/23ae00a1-8b74-451a-a0d0-39cde6b9ffd4" />

<img width="1904" height="1017" alt="image" src="https://github.com/user-attachments/assets/ef25a01a-6b76-4c21-bf81-23529abd31e8" />

Now Create a new file Name instance.tf

<img width="445" height="170" alt="image" src="https://github.com/user-attachments/assets/654704a4-63ce-4b73-955a-bf7e8095396f" />

<img width="1482" height="617" alt="image" src="https://github.com/user-attachments/assets/f83fe6a0-3ff4-43cc-b941-d76ca43f5d07" />

Next we copy the all the script and paste here 

<img width="1918" height="1043" alt="image" src="https://github.com/user-attachments/assets/47e06335-7fd4-48f5-9351-d4f7c14f7f2d" />

<img width="1463" height="756" alt="image" src="https://github.com/user-attachments/assets/1c20d540-09a8-4be3-ab13-5b973c9552cb" />

 
