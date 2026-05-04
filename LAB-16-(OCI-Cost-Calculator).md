# OCI Cost Calculator

The OCI Cost Estimator is a free online tool provided by Oracle that helps us to calculate and forecast our expenses when using Oracle Cloud Infrastructure (OCI). It works by letting us input details like compute instances, memory, storage, and bandwidth, then generating an estimated monthly or yearly cost so we can plan our cloud budget effectively.

## What the OCI Cost Estimator Does

* **Forecast Costs:** Lets you estimate how much you’ll spend on OCI services before deploying them.
* **Custom Configurations:** You can select compute shapes (Flex, GPU, HPC), number of OCPUs, memory, storage, and bandwidth.
* **Compare Options:** Helps you evaluate different configurations (e.g., AMD vs Intel vs Ampere processors) to find the best price-performance ratio.
* **Budget Planning:** Useful for IT teams, startups, and enterprises to avoid unexpected bills.
* **Transparency:** OCI pricing is simpler than some competitors—no charge for data ingress, and OCPU pricing includes both hardware threads (equivalent to 2 vCPUs)

To Access or use the OCI Estimator go to the this link

https://www.oracle.com/cloud/costestimator.html

Now we Create a Virtual Machin and know its estimate as per our requirement 

### Step 1 

Go to Virual machin opetion and click on Load Button

<img width="1350" height="545" alt="image" src="https://github.com/user-attachments/assets/645aecda-d624-47bc-aac7-0fbc7feab3a3" />

### Step 2

Now we select following point 
1. Processor :-  we select AMD
2. Shape :-  VM.Standard.E5.Flex
3. Number of OCPU :-  2
4. Memory [GB] :- 16
5. OS Image :-  Autonomous Linux
6. Capacity Type :- On Demand 

<img width="1328" height="476" alt="image" src="https://github.com/user-attachments/assets/c925855c-7c33-4ca1-92e3-26c8ba4b0fef" />

### Step 3

Now we set our Boot Volume (Storage - Block Volumes)

<img width="1283" height="180" alt="image" src="https://github.com/user-attachments/assets/18491143-fbba-45ce-85ff-d22506ce4bbc" />

### Step 4

We now costomize it as per our requirment. 

For Costomization we goto Utilization tab and click on edit option 

<img width="1281" height="159" alt="Untitled" src="https://github.com/user-attachments/assets/61db3bd1-897a-4dda-95b0-69f05268c4ec" />

Hear we costomize is as 

* In Instance - fill 1
* In Hours per Day and Days per Month - Hrs/day - 2hrs  and Days/month - 1 day
* After it click on Save Button

<img width="330" height="411" alt="image" src="https://github.com/user-attachments/assets/3c9c4b66-93b2-4617-9150-848589bfd6ba" />

Now its show us estimate cost of our required virtual machine 

<img width="1291" height="183" alt="image" src="https://github.com/user-attachments/assets/a6d4ef6c-b236-4d6d-8dda-285d8a26d708" />

if we want this virtual machine for 24 hrs so its cost will change. 

<img width="1302" height="186" alt="image" src="https://github.com/user-attachments/assets/7d487d96-4735-48e1-b2d1-ee4400f5b5be" />

### Step 5

Now we add Block Volume 

Clck on Add configuration Button and search for Block volume and click on load button to load 

<img width="743" height="528" alt="image" src="https://github.com/user-attachments/assets/6f92cd39-0335-4af8-8ffd-544be4e757b5" />

Now we fill 100 gb storage capacity see the cost of it.

<img width="1279" height="316" alt="image" src="https://github.com/user-attachments/assets/caba0430-f7af-483b-8462-d4f3d9515e15" />


Here its show us  the overall cost of virtual machine and block volume for the period of 2 hrs in a day for 1 instance.

<img width="1352" height="330" alt="image" src="https://github.com/user-attachments/assets/23199d0c-6ab1-4f8d-b38d-53efc246822a" />

if we want to know the estimated cost for the month for virtual machine and block volume. we can costomize it by edit option. 

<img width="1322" height="323" alt="image" src="https://github.com/user-attachments/assets/6910e092-4b70-440d-8317-4e509b72cf70" />





