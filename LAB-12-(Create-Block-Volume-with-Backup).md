# Block Volume with Backup

In Oracle Cloud Infrastructure (OCI), a Block Volume is a managed, high‑performance, network‑attached storage device that you can provision, attach to compute instances, and use like a physical hard drive. It provides persistent, durable, and scalable storage for workloads such as databases, enterprise applications, and virtual machines.

### Key Characteristics of OCI Block Volume
* Persistent Storage: Data remains intact even if the compute instance is stopped or terminated.

* Detachable & Portable: Volumes can be detached from one instance and reattached to another without data loss.

* Scalable Capacity: Ranges from 50 GB to 32 TB, expandable online without downtime.

* High Performance: Supports up to 480,000 IOPS for demanding workloads. Performance is tuned using Volume Performance Units (VPUs).

* Durability & Availability: Data is automatically replicated across multiple fault domains within an availability domain.

* Encryption by Default: Integrated with OCI Vault for customer-managed keys.

* Backup & Cloning: Snapshots stored in Object Storage; cloning enables fast duplication of volumes.

### Types of Volumes in OCI

1. **Block Volume**: General-purpose storage for application data, databases, and workloads.

2. **Boot Volume**: Contains the operating system image used to boot a compute instance.


## Steps to Create Block Volume

**Step 1** Goto Burger Menu then click on **Storage** and now click on **Block Volumes**

<img width="1354" height="477" alt="image" src="https://github.com/user-attachments/assets/375619aa-5e1b-4c02-9035-ad9d51707f79" />

