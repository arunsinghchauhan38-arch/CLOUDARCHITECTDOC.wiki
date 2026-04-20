# INSTANCE

In Oracle Cloud Infrastructure (OCI), an instance is the fundamental compute resource you create to run applications. Think of it as your virtual machine (VM) or bare metal server in the cloud.

## What an OCI Instance Is

1. A compute host that can be either:

* Virtual Machine (VM): Runs on shared physical infrastructure, flexible and cost‑efficient.

* Bare Metal: Gives you full access to a physical server for maximum performance and isolation.

2. It’s where you install your operating system, deploy applications, and manage workloads.

3. You control its lifecycle: start, stop, reboot, terminate.


# Step to Create Instance 

## Step 1 Go to the Navigation menu/burger menu , Click on Compute Option and Click on "Instances" 

<img width="1813" height="749" alt="image" src="https://github.com/user-attachments/assets/5a077b8f-8ffd-4a1f-83bc-af081366b64f" />

## Step 2 Now click on Create Instance before click on create instance we select compartment Hub_Compute_and_storage_compartment, then click on "Create Instance"

<img width="1808" height="779" alt="image" src="https://github.com/user-attachments/assets/1b6daba5-83a1-44d8-af2f-34fc65d55d86" />

## Step 3 Now Fill the Name of Instance "Bastion-server" ( As per the choice)  and  In Create in Compartment Box select the Compartment name which we already created -  Hub_Compute_and_storage_compartment.

<img width="1813" height="591" alt="image" src="https://github.com/user-attachments/assets/1c25cbbd-2724-42fe-8e74-15f090a787a8" />

## Step 4 Now in Placement Section we select  Availability domain (AD) as per our choice, here 3 ADS available for select. We select AD 1 for our instance.

### What Availability Domain means
* An AD is a physically isolated data center within a region
* OCI regions typically have 3 Availability Domains :-  AD1,AD2 and AD3.

<img width="1808" height="452" alt="image" src="https://github.com/user-attachments/assets/6ea9a1ea-8a07-4e39-a9e1-eb7197580204" />

## Step 5 Next , In Adavance Options we select our Capicity Type asper our choice but before selecting any capicity type we know about both available capicity

1. **On-demand capacity:** Pay for only the compute capacity that you use. With on-demand capacity, you pay for compute capacity by the second, and depending on the shape, you pay only for the seconds that your instances are running. 
 
2. **Preemptible capacity:** Preemptible capacity allows you to save money by using preemptible instances to run workloads that only need to run for brief periods or that can be interrupted when the capacity is reclaimed. Preemptible instances behave the same as regular compute instances, but the capacity is reclaimed when it's needed elsewhere, and the instances are terminated.

3. **Reserved capacity:** Reserve capacity for future usage, and ensure that capacity is available to create Compute instances whenever you need them. The reserved capacity is used when you launch instances against the reservation. When these instances are terminated, the capacity is returned to the reservation, and the unused capacity in the reservation increases. Unused reserved capacity is metered differently than used reserved capacity

4. **Dedicated capacity:** Run VM instances on dedicated servers that are a single tenant and not shared with other customers. This feature lets you meet compliance and regulatory requirements for isolation that prevent you from using shared infrastructure. You can also use this feature to meet node-based or host-based licensing requirements that require you to license an entire server. For more information

Note : We will chose the capicity type as per our client need  so be carefull before selecting any capicity type. This Time we select Capicity type On Demand Capicity
