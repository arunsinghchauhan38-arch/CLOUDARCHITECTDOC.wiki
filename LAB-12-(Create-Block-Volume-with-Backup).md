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

### **Step 1** 
Goto Burger Menu then click on **Storage** and now click on **Block Volumes**

<img width="1354" height="477" alt="image" src="https://github.com/user-attachments/assets/375619aa-5e1b-4c02-9035-ad9d51707f79" />

### Step 2
Select Compartment - **Hub_compute_and_storage_compartment** and click on **Create Block Volume** Button

<img width="1363" height="455" alt="image" src="https://github.com/user-attachments/assets/a84af1f0-9a2b-4096-abe7-76c93020d956" />

### Step 3

Fill Details and select compartment where we create our block volume-**Hub_compute_and_storage_compartment** and select avaiblility domin **(AD-1)**

<img width="1340" height="298" alt="image" src="https://github.com/user-attachments/assets/a8cb0047-b681-4026-a260-e5c3ffe2ee41" />

### Step 4

Now in Volume size and performance we select **Custom** tab because we choose Volume Size as per our application requirement. Here we create **50 GB** Volume size. 

**Note** :-  In Block Volume, volume size chargeable when we create it. so choose volume size very carefully when we create block volume. 

<img width="1350" height="212" alt="image" src="https://github.com/user-attachments/assets/82dad1f5-4163-458a-a438-da043212d906" />

### Step 5

In Backup policies we first select our backup policy compartment as **hub_compute_and_storage_compartment** and in Select Backup Policy we select **Gold**

<img width="1347" height="275" alt="image" src="https://github.com/user-attachments/assets/85022775-46bc-42e5-a578-634c1351c930" />

<img width="1342" height="211" alt="image" src="https://github.com/user-attachments/assets/93abfe16-cd6b-4985-89de-c91121489de8" />

### Step 6
Now we attached instances with our created block volume 

Goto Bastion-Block Volume, inside it click on Attached instances 

<img width="2110" height="915" alt="image" src="https://github.com/user-attachments/assets/4bb28527-b841-4eba-8c14-b3f60a1b50bf" />

Now Click on Attached instance 

<img width="1686" height="610" alt="image" src="https://github.com/user-attachments/assets/c24e36a1-bdc5-4206-9960-9fd22b5ea4bf" />


<img width="1686" height="610" alt="image" src="https://github.com/user-attachments/assets/39f062e4-479f-4297-82ff-faa80f6800e0" />

Now we Select Attachement type  **iSCSI** this storage protocol work with the multipal operatiog systems like Window,linux,redhat etc.
 
<img width="1689" height="359" alt="image" src="https://github.com/user-attachments/assets/873389f0-c057-4ec7-807a-94a332870aeb" />

Next we select Access Type : **Read/Write**

<img width="1685" height="329" alt="image" src="https://github.com/user-attachments/assets/ab032b01-ee9a-4985-8381-020f35205c0a" />

Next, now select instance , after this click on attach

<img width="1674" height="638" alt="image" src="https://github.com/user-attachments/assets/b163e628-3781-4768-9ed5-011fea270def" />

<img width="884" height="320" alt="image" src="https://github.com/user-attachments/assets/78521d15-96e7-4328-826b-65ee1acab50d" />

<img width="1731" height="699" alt="image" src="https://github.com/user-attachments/assets/e92a64f0-ba3e-494a-a550-6f1bca0c89fa" />

Now we attach block volume by use of putty application

First login into the putty applicaiton and run command 

```
lsblk
```

<img width="1031" height="428" alt="image" src="https://github.com/user-attachments/assets/51b8ace8-05b3-455c-bf8e-f057f19464e9" />

**Attach Block Volume**
 
to attach block volume we go to the created block volume and click on avaialbe ... 3 dot and click on iSCSI /Pv4 Commands & Information
and copy all 3 command and paste into the putty


<img width="1031" height="428" alt="image" src="https://github.com/user-attachments/assets/51b8ace8-05b3-455c-bf8e-f057f19464e9" />


<img width="1149" height="1097" alt="image" src="https://github.com/user-attachments/assets/515b6c58-f964-4baf-8ceb-4c14bc8641a7" />

Now we can run the command df-h to check if this volume is showing or not

```
df -h
```

<img width="995" height="325" alt="image" src="https://github.com/user-attachments/assets/39843bcd-0f69-4618-b629-63d3478c6a46" />

Its is still not showing, so now we have to mount this volume to be ready for the use.

To Create a new partition and format the disk, we run the command fdisk /dev/sdb and type m for help

```
fdisk /dev/sdb
```


<img width="919" height="247" alt="image" src="https://github.com/user-attachments/assets/e866b8b6-33b1-473a-a792-fd76047f4bd3" />

<img width="2064" height="1020" alt="image" src="https://github.com/user-attachments/assets/412f9488-ca8a-4e99-96b7-8de6a89bf89a" />


<img width="1117" height="1106" alt="image" src="https://github.com/user-attachments/assets/c28b694d-8900-449d-b02b-776118f7c04f" />

Now press N to create new partition, select the default options, and type w to save the changes

<img width="1317" height="302" alt="image" src="https://github.com/user-attachments/assets/a5facada-7f80-424e-9418-3e1bd0eeaab2" />


<img width="1317" height="301" alt="image" src="https://github.com/user-attachments/assets/e2630a19-fb31-4992-9de5-765a7fdd7783" />

<img width="1335" height="435" alt="image" src="https://github.com/user-attachments/assets/b6e28e09-e0db-4076-bb8d-1ba6a4abf832" />

<img width="1260" height="488" alt="image" src="https://github.com/user-attachments/assets/7a628518-cdf1-45fe-9dcf-f1119892e19f" />


Now we Create physical volume, to create it run the command 

```
pvcreate /dev/sdb1
```
after this command to display the created physical volume use command

```
pvdisplay /dev/sdb1
```

<img width="1189" height="456" alt="image" src="https://github.com/user-attachments/assets/21b2e18b-3f96-444b-a5b0-cfe10cf54dbd" />

<img width="799" height="293" alt="image" src="https://github.com/user-attachments/assets/e9d20d0d-d030-4a05-9d65-c34890eb6ee3" />

Now we create a Volume Group for this run command

```
vgcreate vg_u01 /dev/sdb1
```
After this to display the created Volume group

```
vgdisplay vg_u01
```
<img width="708" height="107" alt="image" src="https://github.com/user-attachments/assets/f65d0395-f878-4ecd-871c-48ae3caf5395" />


<img width="960" height="539" alt="image" src="https://github.com/user-attachments/assets/2f068a7c-465d-47c8-8215-c4785b5f8219" />

Here Number 12799 represents the extent size in the volume group vg_u01. Each extent equal to 4MB. so this would create a logical volume of approximately 51.2GB (12799 extents* 4MB per extents)

Next we create logical volume and map it to our volume group. Use command to create logical volume is

```
lvcreate -l 12799 -n lv_u01 vg_u01
```
<img width="900" height="97" alt="image" src="https://github.com/user-attachments/assets/17cbf189-b0fa-4f83-8902-276c2a76fca6" />

<img width="841" height="302" alt="image" src="https://github.com/user-attachments/assets/9fb74247-00b7-4843-89cc-04308d3e4b35" />

To check, logical volume is created inside our volume group run the command 

```
ls -l /dev/mapper/vg_u01-lv_u01
```

<img width="1025" height="83" alt="image" src="https://github.com/user-attachments/assets/15e18274-b1d2-4211-ac7d-ed56b7ee200c" />


Now Run the command to format the logical volume using a file system

```
mkfs.ext4 /dev/mapper/vg_u01-lv_u01
```

<img width="1116" height="361" alt="image" src="https://github.com/user-attachments/assets/7b6cb497-8d49-442f-b5a5-ec2f8e9a77c1" />

Now we create a Directory and mount the logical volume **mkdir/u01** and mount ext4 file system

```
mkdir /u01
```
<img width="905" height="689" alt="image" src="https://github.com/user-attachments/assets/cc2d0473-4450-42ef-b885-8855f98eb579" />

<img width="1172" height="328" alt="image" src="https://github.com/user-attachments/assets/cbae76ec-7c8c-44a8-9f85-c9fb3f6800b6" />

```
mount -t ext4 /dev/mapper/vg_u01-lv_u01 /u01
```

<img width="1060" height="402" alt="image" src="https://github.com/user-attachments/assets/4ebf15af-ce4e-4c0c-98a8-2c9634d521e8" />

<img width="947" height="305" alt="image" src="https://github.com/user-attachments/assets/7d0522e1-0ce3-4556-ba47-32b6c5a8b7ce" />

final step is to mount volume permanently. for mounting we run the command vi/etc/fstab or else after server reboot this volume will be removed.

```
vi /etc/fstab
```

<img width="1592" height="1099" alt="image" src="https://github.com/user-attachments/assets/cfc756f2-53a1-4a14-b74e-994f4acfd802" />

The fstab file now open in vi editor now we need to add a command into the last line of the editor **/dev/mapper/vg_u01-lv_u01 /u01 ext4 defaults,_netdev,nofail 0 2** and save the file. 

for write in vi editor we use  **press Esc key + i + press Enter key** 

To save (:wq!)  **press Esc key + : + wq + ! + press Enter key**

```
/dev/mapper/vg_u01-lv_u01 /u01 ext4 defaults,_netdev,nofail 0 2
```
<img width="2083" height="1097" alt="image" src="https://github.com/user-attachments/assets/c16e3d8b-4559-4eb0-9463-63af48bd8c05" />

<img width="1666" height="1096" alt="image" src="https://github.com/user-attachments/assets/bfb3f7c0-d006-4edf-a446-7c790404afd1" />

Now run the mount -a command, if no error after the command so it means our volume mounted successfully. after this run command df -h

```
mount -a
```

```
df -h
```
<img width="1056" height="375" alt="image" src="https://github.com/user-attachments/assets/054dcc33-655a-45ed-9c54-0bf9be8eeb5d" />

After done everything  we need to reboot the instance server. 

To Reboot the Instance : Go to Instance - Bastion-server-actions -click on Reboot - Click on check box force reboot and finally click on reboot.

<img width="2125" height="869" alt="image" src="https://github.com/user-attachments/assets/d235b50c-318a-4e99-bdee-2d2014ab5066" />

<img width="1706" height="860" alt="image" src="https://github.com/user-attachments/assets/56f38b19-c36b-4839-b78c-0597817194fd" />

<img width="2092" height="858" alt="image" src="https://github.com/user-attachments/assets/21f102b5-e673-450f-a619-beb2d78f67ca" />

<img width="2117" height="941" alt="image" src="https://github.com/user-attachments/assets/fe62ca29-7425-4194-ba1d-ab6c72d99115" />
 
















