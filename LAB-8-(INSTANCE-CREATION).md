# INSTANCE

In Oracle Cloud Infrastructure (OCI), an instance is the fundamental compute resource you create to run applications. Think of it as your virtual machine (VM) or bare metal server in the cloud.

## What an OCI Instance Is

1. A compute host that can be either:

* Virtual Machine (VM): Runs on shared physical infrastructure, flexible and cost‑efficient.

* Bare Metal: Gives you full access to a physical server for maximum performance and isolation.

2. It’s where you install your operating system, deploy applications, and manage workloads.

3. You control its lifecycle: start, stop, reboot, terminate.


# Step to Create Instance 

## Step-1. Go to the Navigation menu/burger menu , Click on Compute Option and Click on "Instances" 

<img width="1813" height="749" alt="image" src="https://github.com/user-attachments/assets/5a077b8f-8ffd-4a1f-83bc-af081366b64f" />

## Step-2. Now click on Create Instance before click on create instance we select compartment Hub_Compute_and_storage_compartment, then click on "Create Instance"

<img width="1808" height="779" alt="image" src="https://github.com/user-attachments/assets/1b6daba5-83a1-44d8-af2f-34fc65d55d86" />

## Step-3. Now Fill the Name of Instance "Bastion-server" ( As per the choice)  and  In Create in Compartment Box select the Compartment name which we already created -  Hub_Compute_and_storage_compartment.

<img width="1813" height="591" alt="image" src="https://github.com/user-attachments/assets/1c25cbbd-2724-42fe-8e74-15f090a787a8" />

## Step-4. Now in Placement Section we select  Availability domain (AD) as per our choice, here 3 ADS available for select. We select AD 1 for our instance.

### What Availability Domain means
* An AD is a physically isolated data center within a region
* OCI regions typically have 3 Availability Domains :-  AD1,AD2 and AD3.

<img width="1808" height="452" alt="image" src="https://github.com/user-attachments/assets/6ea9a1ea-8a07-4e39-a9e1-eb7197580204" />

## Step-5. Next , In Adavance Options we select our Capicity Type asper our choice but before selecting any capicity type we know about both available capicity

1. **On-demand capacity:** Pay for only the compute capacity that you use. With on-demand capacity, you pay for compute capacity by the second, and depending on the shape, you pay only for the seconds that your instances are running. 
 
2. **Preemptible capacity:** Preemptible capacity allows you to save money by using preemptible instances to run workloads that only need to run for brief periods or that can be interrupted when the capacity is reclaimed. Preemptible instances behave the same as regular compute instances, but the capacity is reclaimed when it's needed elsewhere, and the instances are terminated.

3. **Reserved capacity:** Reserve capacity for future usage, and ensure that capacity is available to create Compute instances whenever you need them. The reserved capacity is used when you launch instances against the reservation. When these instances are terminated, the capacity is returned to the reservation, and the unused capacity in the reservation increases. Unused reserved capacity is metered differently than used reserved capacity

4. **Dedicated capacity:** Run VM instances on dedicated servers that are a single tenant and not shared with other customers. This feature lets you meet compliance and regulatory requirements for isolation that prevent you from using shared infrastructure. You can also use this feature to meet node-based or host-based licensing requirements that require you to license an entire server. For more information

Note : We will chose the capicity type as per our client need  so be carefull before selecting any capicity type. This Time we select Capicity type On Demand Capicity

<img width="1813" height="731" alt="image" src="https://github.com/user-attachments/assets/90a1ebce-c91c-4b8a-8707-2e86f1f9b513" />

**Cluster Placement Group:** we never change it we leave it as off condition.

**Fault Domin:** Here is 3 Options available (AD1,AD2 and AD3)  for select but we leave it as default mode. 

<img width="1823" height="300" alt="image" src="https://github.com/user-attachments/assets/2c31e526-7152-46e5-9b70-3716de38d992" />

## Step-6. Image and shape

### Image
In Oracle Cloud Infrastructure (OCI), an Image is the software environment your compute instance will boot with. It’s essentially the operating system (and sometimes additional pre-installed software) that defines what runs on your virtual machine or bare metal server.

What an Image Is

* Definition: A template that contains the operating system and optionally applications or configurations.

**Select Image** When we click on this button, A window open with multipule image open infront of us. we will chose image as per our application need.
By Default we chose Oracle Linux for smoth operation and support becuase oracle provide us direct support and help instead of other image and it will available free of cost in oci. we can also chose another image but support and problem-solving may be slower if issues arise.

A common rule **N-1** used when we select image name or verison of operationg systems. We always select one less version instead of new due to its reliability or uses.

**Why N‑1 Is Recommended in OCI**

* **Reliability:** The N‑1 version has already gone through patches, bug fixes, and stability improvements.

* **Support:** Oracle and many vendors provide stronger support for N‑1 versions because they are widely used.

* **Compatibility:** Applications and middleware often lag behind the very latest OS release, so N‑1 ensures fewer compatibility issues.

* **Risk Management:** Avoids potential downtime caused by untested features or regressions in the newest release.

<img width="1808" height="863" alt="image" src="https://github.com/user-attachments/assets/4888f748-7469-43be-9df4-4c872561e3c0" />

<img width="1694" height="775" alt="image" src="https://github.com/user-attachments/assets/d88fa499-05e6-4f8f-b6de-d53834ce50cd" />

<img width="1092" height="487" alt="image" src="https://github.com/user-attachments/assets/78095548-e5f3-472c-9c2c-6ba8abf2fe60" />

### SHAPE 
In Oracle Cloud Infrastructure (OCI), a Shape defines the hardware configuration of your compute instance. It’s essentially the “size” of the machine you’re creating—how many CPUs, how much memory, what kind of storage, and whether it includes GPUs or special networking.

When we click on change shape that time a window open with multipule options. we select options as per our requirment.

### Instance type

In Oracle Cloud Infrastructure (OCI), the term instance type refers to the kind of compute resource you are launching. It defines whether your instance is a virtual machine (VM) or a bare metal server. 2 types of instance avaialbe in oracle.

**VM (Virtual Machine) Instance**

* Runs on shared physical hardware with a virtualization layer.

* Resources (CPU, memory, network) are allocated virtually.

* Flexible scaling: You can adjust OCPUs and memory (especially with Flex shapes).

* Cost‑efficient: Pay only for what you use.

* Isolation: Logical isolation, but hardware is shared with other tenants.

* Best for: General workloads, web apps, dev/test environments, and applications that don’t need direct hardware access.


**Bare Metal Instance**

* Runs directly on physical hardware with no virtualization layer.

* Full access to all resources of the server (CPU, memory, storage, networking).

* Maximum performance: No overhead from virtualization.

* Isolation: Dedicated hardware, not shared with other tenants.

* Best for: High‑performance computing, large databases, workloads needing hardware control (e.g., custom hypervisors, specialized drivers).

<img width="1078" height="259" alt="image" src="https://github.com/user-attachments/assets/3468b030-e8ed-4a16-996d-d3316ed1e5e5" />

### Shape series
In this option we select AMD as processor due to his flexiblity. 

<img width="1068" height="225" alt="image" src="https://github.com/user-attachments/assets/69088e0a-1d7a-412e-a8ee-3b4d47eea02a" />


<img width="1078" height="397" alt="image" src="https://github.com/user-attachments/assets/a06cc0e7-386b-47f6-bc52-59b86802cb5a" />

### Shape Name 

In this option we select   VM.Standard.E5.Flex because this a latest one cpu and in this we can increase the number of ocpu as per our requirement and also increase memory. 

<img width="2070" height="751" alt="image" src="https://github.com/user-attachments/assets/3cf764ab-6db9-4d58-b218-bd8443d40ec0" />

## Step-7. Security 
we do not change anything in security options.  we leave it by default mode. 

## Step-8. Networking
In this step we setup networking for our instance 

1. **Primary network:** we go with Select existing virtual cloud network because we already create it. 

* In Virtual Cloud Compartment we select Hub_Network_Compartment by going through parent compartment in every time.

* In virtual cloud network we select HUB_COMPARTMENT  


<img width="1351" height="452" alt="image" src="https://github.com/user-attachments/assets/426b04ee-9386-4db7-8995-54befc2d81d7" />

**Subnet**

* Select existing subnet

<img width="1353" height="172" alt="image" src="https://github.com/user-attachments/assets/b5a54fcf-4f4b-45df-99a0-cd12bacfc80a" />


**Private IPv4 address assignment**

* Private IPv4 address : In this option we select **Automatically assign private IPv4 address** . OCI assign us automatically an private ip.  

<img width="1348" height="408" alt="image" src="https://github.com/user-attachments/assets/cac84867-f196-4a88-b7d9-9230bb9d0fec" />

<img width="1350" height="448" alt="image" src="https://github.com/user-attachments/assets/343dfd7a-6e85-4a27-af31-e86eb22c5fc1" />

**Add SSH keys**

In Oracle Cloud Infrastructure (OCI), SSH keys are a secure way to access your compute instances remotely — without using passwords.

Here’s the meaning in simple terms:

SSH (Secure Shell) is a protocol that lets you log in to a Linux server safely over the internet.

SSH keys are like digital “locks and keys.”

The public key is stored in OCI when you create your instance.

The private key stays on your computer.

When you connect to your instance, OCI checks that your private key matches the public key — if it does, you’re allowed in.


**Generate a key pair for me:** When we create VCM first time that time we select this option. in this option we generate two type of key 1. Private key & 2. Public key. 

When we generate key both key first time so we save both key in our system. 

Both Key work for each other because its like a lock and key in a simple language. for example if we want to connect with our vcm so we need a private key for login if we have not a key so we not able to login in our virtual machine. 

Private key stored in your local computer drive and Public key saved inside your vcm server. With combination of both sever will work. 


<img width="1813" height="688" alt="image" src="https://github.com/user-attachments/assets/7bbd84e4-c750-42d1-a7a2-492463c7a4f1" />

## Step-9 Storage

**Boot Valume

In Oracle Cloud Infrastructure (OCI), a boot volume is the primary storage disk that contains the operating system and is automatically created when you launch a compute instance. It is essential for starting (booting) the instance, unlike block volumes which are used for additional data storage.

<img width="1813" height="798" alt="image" src="https://github.com/user-attachments/assets/10da9a69-088d-49f3-85ce-dbe0b1f892bd" />

After Set Boot Valume in storage we process for further move and click on create and review details carefully and filal click on create. when we process for create its take a time for creating the instance and showing **provisioning**. 

<img width="2131" height="711" alt="image" src="https://github.com/user-attachments/assets/eb42cedc-1d21-403a-86ca-9562e9073c9e" />

When we check after some time its created succesfully and showing us as a **Running**

<img width="1808" height="827" alt="image" src="https://github.com/user-attachments/assets/955cfa87-c4b5-42dc-823b-d17c2310df92" />

We will check all the details in our instance section. 

<img width="2122" height="786" alt="image" src="https://github.com/user-attachments/assets/e7726329-cd5d-4ac2-b4d0-42a62a305f9a" />

<img width="2092" height="860" alt="image" src="https://github.com/user-attachments/assets/61f3d3ea-be20-465c-b4be-c5a1bb5bf3e6" />

<img width="2113" height="872" alt="image" src="https://github.com/user-attachments/assets/a047ad39-8238-46d7-bad8-f90c5b728a60" />

<img width="2100" height="823" alt="image" src="https://github.com/user-attachments/assets/f22267cb-3333-463c-9a8e-f7222d4fbb5f" />

<img width="2113" height="758" alt="image" src="https://github.com/user-attachments/assets/81daf667-116f-4c10-b18f-c4501fd748e3" />

<img width="2113" height="748" alt="image" src="https://github.com/user-attachments/assets/1f2f022b-3e2c-4cc8-b836-1e6581aa21fe" />

<img width="2128" height="886" alt="image" src="https://github.com/user-attachments/assets/cc38b51e-5e3d-4c62-ba4d-a73085221768" />

## Step-10. Login in Server by Using Putty Application 

1. Before login in our server we want to convert our public key into the ppk. formate. for this we use **Putty Key Generator**

First we open Putty key Generator and Load our private key into the putty software and Save Private key in our computer. 

<img width="616" height="662" alt="image" src="https://github.com/user-attachments/assets/9a733871-c2c8-460a-9491-f851a951a271" />

<img width="598" height="469" alt="image" src="https://github.com/user-attachments/assets/8fa9e064-d63e-4c3c-8d95-4bd01340df83" />

2. **Now we setup our putty application for server login** 
 
We enter our public ip into the Host Name (IP Address) -

<img width="708" height="685" alt="image" src="https://github.com/user-attachments/assets/967fa5b7-1222-41e0-9ebe-b08b72e97bea" />
 
**Now we configure SSH Key into the SSH - Auth - Credentials  and insert our private key by click into Browse button.** 

<img width="703" height="685" alt="image" src="https://github.com/user-attachments/assets/e8fee3bb-bf87-47e5-9471-318e3251fed3" />

After Successfully enter the private key into the putty we can now process for login by click on Open button. 

<img width="703" height="685" alt="image" src="https://github.com/user-attachments/assets/5b1ade12-0cb4-461d-adf3-e782ba8a907c" />

 
<img width="1030" height="647" alt="image" src="https://github.com/user-attachments/assets/7b84b53d-a38e-48b1-9b6e-3648be923076" />

<img width="1024" height="647" alt="image" src="https://github.com/user-attachments/assets/b2d9fd97-2405-45df-b014-bd75714e32ae" />

<img width="1028" height="653" alt="image" src="https://github.com/user-attachments/assets/5ce46183-2826-4560-bb9a-72e6ef9cdce6" />

**Note :- In this our default user name is opc, when we enter this into the login window and press enter its login into the our server without asking for the password. becuaes its already stored into the our server.**  


