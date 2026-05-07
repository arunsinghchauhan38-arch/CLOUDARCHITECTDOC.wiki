# Object Storage Configuration

In Oracle Cloud Infrastructure (OCI), Object Storage configuration refers to the process of setting up and managing buckets, policies, and access methods so you can store and retrieve data securely and efficiently.

## Core Components of Object Storage Configuration

### 1. Buckets
* Buckets are logical containers for objects (files).

* You configure:

> Name (unique within a namespace).

> Compartment (to organize resources).

> Storage tier (Standard or Archive).

> Encryption (default is Oracle-managed keys, but you can use your own).



### 2. Namespaces

* Each tenancy has a unique namespace

* The namespace is part of the Object Storage URL and ensures uniqueness across regions.

### 3. Access Control

* Managed through OCI Identity and Access Management (IAM).

* You define policies to grant users/groups permissions like:

* read buckets

* manage objects

* write objects

* Fine-grained access can be controlled with pre-authenticated requests or PARs.

### 4. Authentication 

* Options include:

> Console access (via OCI web interface).

> Auth tokens (for CLI or SDKs).

> API keys (for programmatic access).

> Pre-authenticated requests (temporary public access).

### 5. Lifecycle Rules

* Automate object transitions:

* Move objects to Archive Storage after a set time.

* Delete objects after retention periods.

* Helps with compliance and cost optimization.

### 6. Networking & Security

* Configure private endpoints if you want Object Storage accessible only within your VCN.

* Use encryption at rest and in transit (enabled by default).


## Steps to Create Bucket

### Step 1
Go to burger menu - storage - Object Storage & Archive Storage - Click on Bucket 

<img width="1904" height="823" alt="image" src="https://github.com/user-attachments/assets/7af5d696-2974-48f2-83ba-fac10f4e785f" />

Before click on Create bucket select the compartment **Hub_Compute_and_storage_compartment**, now click on **Create Bucket**

<img width="1917" height="555" alt="image" src="https://github.com/user-attachments/assets/ae9e7be2-39cd-4087-a628-649048e650d1" />


### Step 2

Fill the all details and select bucket scope as **namespace** and Default storage tier as **Standard**. 

After done everything click on Create Bucket.

<img width="1890" height="374" alt="image" src="https://github.com/user-attachments/assets/f8568af2-5cf9-4e8e-a5fb-3080fd12ade7" />


<img width="1918" height="570" alt="image" src="https://github.com/user-attachments/assets/384c55a9-d512-43f4-b5e9-58f85ead9330" />

### Step 3

Now we upload object into the bucket 

Click on Created Test_Bucket - Object - click on Upload Objects after this we select the select file or image from our computer and upload it and click on next and in last click on upload objects.

<img width="1903" height="813" alt="image" src="https://github.com/user-attachments/assets/d8cdbbd3-a45b-4a34-a6be-8fdcb1a3750d" />

<img width="1904" height="907" alt="image" src="https://github.com/user-attachments/assets/8314b74f-b607-4e4e-9bc3-e99d71e8346c" />

<img width="1899" height="815" alt="image" src="https://github.com/user-attachments/assets/a708bf90-6385-4d65-9449-395b92c957aa" />

<img width="1912" height="477" alt="image" src="https://github.com/user-attachments/assets/dac47f92-da3d-4c40-bdfa-418df2ea5039" />

<img width="1919" height="708" alt="image" src="https://github.com/user-attachments/assets/aa5559ad-c3e5-4789-a031-472c6c106681" />

## Step 4 

**Create pre-authenticated request**

To Create Pre-authenticated request we go to management option and click on **Create pre-authenticated request** button 

<img width="1919" height="704" alt="image" src="https://github.com/user-attachments/assets/b0e534cc-4266-4585-ba82-acf91baacbf9" />

* Now fill the name - Test-bucket-20260507

* Pre-authenticated request target  **Object** 

* Object name -  image.png (fill the name same as per the object created)

* Access Type - Select permit object reads

We select expiration date and time for the object file. because its very important for data safety. 

After click on create and popup window open with some details from this page we will copy the link before closing it because if we close it without copying it, its not available for view again. 
 
<img width="1919" height="900" alt="image" src="https://github.com/user-attachments/assets/bc458378-4b60-48fc-83b3-e3d79dbec0d2" />
 
<img width="1533" height="909" alt="image" src="https://github.com/user-attachments/assets/6ff3241c-88fa-4b96-908a-89991d61488d" />

https://objectstorage.us-ashburn-1.oraclecloud.com/p/hCipQMWsnYZ74GrjIvJLLpQ-JH91IJv4ny0uTJKP59-gApPYaHnWrJNvqoEj41vw/n/idbeq2eev32c/b/Test_Bucket/o/image.png

<img width="1533" height="1135" alt="image" src="https://github.com/user-attachments/assets/bf13a043-dc3c-4d53-ad68-6567ad384e8a" />














