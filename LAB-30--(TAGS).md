# TAGS

Tags in Oracle Cloud Infrastructure (OCI) are metadata labels attached to resources that help with organization, governance, cost management, and automation. They are critical for large-scale cloud environments because they enable consistent tracking, reporting, and policy enforcement across compartments and services.

## 🏷️ What Tags Are in OCI

Tags in OCI are metadata labels you attach to resources (instances, buckets, VCNs, etc.). They’re defined in tag namespaces and can be:

* **Free-form tags** → simple key-value pairs, flexible but not enforced.

* **Defined tags** → centrally created by administrators, enforce consistency, and can be required by policies.



## 🔖 Detailed Breakdown of Defined tags

### 1. Flip Tag

* Purpose: Acts like a toggle or switch.

* Usage: Often used to mark whether a resource is billable vs non-billable, active vs inactive, or eligible vs ineligible for automation.

Example:

* Flip: "On" → Resource is included in nightly shutdown automation.

* Flip: "Off" → Resource is excluded.

### 2. App Owner Tag

* Purpose: Identifies the application owner or responsible team.

* Usage: Helps with accountability, incident response, and chargeback.

Example:

* AppOwner: "PaymentsTeam"

* AppOwner: "AnalyticsDept"

* This ensures every resource has a clear owner, preventing “orphaned” resources.

### 3. Env Tag (Environment Tag)

* Purpose: Classifies resources by environment type.

* Usage: Critical for governance, cost tracking, and applying policies.

* Common Values: Dev, Test, Stage, Prod.

Example:

* Env: "Prod" → stricter IAM policies, higher monitoring.

* Env: "Dev" → cheaper shapes, auto-shutdown at night.

### 4. Business Unit Tag

* Purpose: Associates resources with a business unit or department.

* Usage: Enables cost allocation and reporting across divisions.

Example:

* BusinessUnit: "Finance"

* BusinessUnit: "HR"

* This helps finance teams split cloud bills by department.


📊 Example of Tag Usage

<img width="911" height="268" alt="image" src="https://github.com/user-attachments/assets/ef084cea-99b7-420a-a0b8-d7af0e04d391" />


<img width="1058" height="694" alt="image" src="https://github.com/user-attachments/assets/2e9896d1-3806-4fc5-9042-3b0350bf358e" />

### Before Creating Namespace tag we must know, namespace tag always create at tenancy root level. in case we create a namespace tag under child compartment level so its bounded only in child compartment level and its not use full in case we need tag for entire tenancy.

### When we create a tag namespace in OCI, the name should reflect organization’s identity rather than a project or compartment. This ensures clarity, consistency, and avoids confusion when multiple teams or business units are tagging resources.


## Steps to Create Tag Namespaces

### 1. Go to Governance & Administration and under Tenancy management click on Tag Namespaces

<img width="1907" height="843" alt="image" src="https://github.com/user-attachments/assets/7addea7d-7e87-4727-87e0-8ff27575c292" />

### 2. Select root compartment and click on create tag namespaces

<img width="1910" height="511" alt="image" src="https://github.com/user-attachments/assets/00cd73d0-5eef-4721-abaa-dbaddcbe3089" />

### 3. Fill the name of tag namespace as equivalent to the organization name, fill the description and click on create.

<img width="1912" height="913" alt="image" src="https://github.com/user-attachments/assets/437f2369-68e9-4471-a513-6f458373f4b2" />
 
<img width="1590" height="462" alt="image" src="https://github.com/user-attachments/assets/8cfd6b64-41b3-4396-a65c-93fdf4f1b660" />


## Steps to Create Tags

### 1. click on created tag namespace and click Create tag key definition

<img width="1917" height="555" alt="image" src="https://github.com/user-attachments/assets/beaa71b4-56df-4ef1-ac1c-a125dcf128bf" />

<img width="1861" height="897" alt="image" src="https://github.com/user-attachments/assets/6d855649-3d79-4fdf-9cc1-10e43bf9e182" />

### 2. now we fill the tag key name and give description of tag key and also enable the Cost-tracking tag button. now we select the list of value option.
in this option we can create list of value and use them when we need it without facing any case sensitivity and without typos issue.

<img width="1905" height="906" alt="image" src="https://github.com/user-attachments/assets/eb38b363-2ec7-4baf-b8db-9105d33a4b23" />
 

### 3. now create another tag for app owner

In this we create tag for the app owner and fill the name of owners.  

<img width="1890" height="904" alt="image" src="https://github.com/user-attachments/assets/c73d041e-a834-4a1a-827a-bd21e137b310" />
 

## Add tags

### To add tags into the new instance or service we can go to create instance in basic information we found the tagging option. here click on add tag.

<img width="1557" height="323" alt="image" src="https://github.com/user-attachments/assets/b635f243-dc12-450e-b9e9-9d49c32df9b7" />

Here we can use tag as per the need and we also add multiple tags here.

<img width="1566" height="495" alt="image" src="https://github.com/user-attachments/assets/75625036-62cc-45d7-bf22-fc5745a94d82" />


### Add Tags into service - Boot Volume 

<img width="1542" height="870" alt="image" src="https://github.com/user-attachments/assets/3a93666b-759e-4147-b08a-d08d7560feb4" />

<img width="1523" height="902" alt="image" src="https://github.com/user-attachments/assets/cc4005c1-1f17-4747-b34f-5a5bcfd42f56" />

<img width="1558" height="822" alt="image" src="https://github.com/user-attachments/assets/2f208c79-cfee-4d8c-9506-941f030c57bd" />
